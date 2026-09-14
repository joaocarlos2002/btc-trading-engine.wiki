# Arquitetura

Visão técnica do processo: componentes, threads, ordem de inicialização e fluxos de dados. Para as regras de decisão, ver os arquivos `REGRAS_NEGOCIO_*.md`.

## 1. Estilo arquitetural

- **Monólito orientado a eventos, em um único processo.** Os componentes se comunicam por interfaces de listener (`PriceEventListener`, `CandleEventListener`, `FeatureEventListener`, `PredictionEventListener`).
- **Montagem manual em `Main`.** O Spring Boot (`DashboardApplication`) serve só o dashboard. Os componentes do pipeline não são beans; `Main` injeta neles o bean `DashboardState`.
- **Configuração estática.** `Config` lê `application.properties` do classpath em um bloco `static` e expõe getters estáticos. O mesmo arquivo é carregado também pelo Spring (porta, etc.).
- **Mesmo código ao vivo e no backtest.** `FeatureExtractor`, `RuleBasedPredictor` e as regras são compartilhados. Só a origem dos candles e o executor de trades mudam (`PositionManager` ao vivo, `BacktestEngine` no backtest).

## 2. Componentes por pacote

| Pacote | Classe | Responsabilidade |
| :--- | :--- | :--- |
| `adapter` | `BinanceAdapter` | WebSocket `<symbol>@aggTrade`: monta mensagens fragmentadas, normaliza e reconecta com backoff |
| | `PriceEventBus` | Fan-out de ticks: um `SingleThreadExecutor` por assinante; modo "latest-only" para o dashboard |
| | `CandleAggregator` | Agrupa ticks em candles pelo timestamp da corretora; timer fecha o candle sem trades |
| | `BinanceKlineClient` | Klines REST (spot e USD-M), paginação para trás e cache de 5 min |
| | `BinanceAggTradeArchive` | Dumps diários de aggTrades → volume por faixa de notional por candle, com cache em disco |
| `feature` | `FeatureExtractor` | Alimenta todos os indicadores uma vez por candle e monta o `FeatureVector` |
| | `FeatureBuffer` | Últimos 100 candles para volatilidade e volume médio |
| `indicator` | 17 classes | Indicadores incrementais em `BigDecimal` |
| `derivatives` | `DerivativesPoller`, `DerivativesHistory`, `BinanceFuturesClient`, `BinanceMetricsArchive` | Funding, OI, long/short, basis; mesma regra de lookup ao vivo e no backtest |
| `orderbook` | `OrderBookPoller`, `OrderBookHistory`, `BinanceDepthClient` | Profundidade a cada 5 s → média do bid share por candle |
| `prediction` | `RuleBasedPredictor`, `MarketRegimeClassifier`, `EntryGuard`s | Score, confirmação, veto e guardas |
| `trading` | `PositionManager` | Máquina de estados da posição (única) |
| | `BinanceOrderExecutor` | REST assinado HMAC-SHA256: ordens, saldo, ordens abertas, filtros |
| | `OrderConfirmationManager`, `BinanceUserDataStreamClient` | Confirmação de execução via stream de usuário e timeout |
| | `BinanceReconciliationService` | Reconciliação na partida |
| | `PortfolioManager`, `ConnectivityGuard` | Kill switches por drawdown e por falta de dados |
| | `TradeJournal` | Tabelas `trades` e `execution_log` |
| `persistence` | `DatabaseWriter` | Fila limitada (10.000) → batches de 100 em uma transação |
| | `DataSourceManager`, `DatabaseInitializer`, `DatabaseCandleReader`, `*SnapshotWriter` | Pool, schema e leituras/escritas pontuais |
| `dashboard` | `DashboardController`, `DashboardState`, `DashboardWebSocketConfig` | REST, backtest sob demanda e broadcast WS |
| `alerting` | `DiscordAlertNotifier` | Webhook assíncrono, com log sempre |

Código sem uso no fluxo principal: `marketstate.MarketState`, `indicator.Sma` (só em teste), `adapter.FakeBinanceSource`, `adapter.BinanceSpike`, `persistence.PersistedCandle/PersistedTick`, `backtest.BacktestValidator`, `OrderConfirmationManager.pollOrderStatus`.

## 3. Threads

| Thread | Origem | O que executa |
| :--- | :--- | :--- |
| `main` | `Main` | Inicialização; depois bloqueia em `CountDownLatch.await()` |
| `HttpClient-*` | `BinanceAdapter` | Callbacks do WebSocket; publica no `PriceEventBus` |
| `PriceBus-CandleAggregator` | `PriceEventBus` | Agregação; ao virar o candle, chama **na mesma thread** o `FeatureExtractor`, o `RuleBasedPredictor` e o `PositionManager.processPrediction` (inclusive ordens reais) |
| `PriceBus-DatabaseWriter` | `PriceEventBus` | Só enfileira na fila do `DatabaseWriter` |
| `PriceBus-Main$$Lambda` | `PriceEventBus` | `ConnectivityGuard.recordPriceEvent` + `PositionManager.processPriceEvent` (alvo/stop por tick) |
| `PriceBus-DashboardState` | `PriceEventBus` | Último tick (coalescido) |
| `CandleAggregator-Timer` | `CandleAggregator` | Fecha o candle expirado (a cada `interval`, sem alinhamento ao relógio) e aciona o pipeline do candle |
| `DatabaseWriter` | `DatabaseWriter` | Loop de gravação em batch |
| `DerivativesPoller` ×2 | `DerivativesPoller` | Basis (5 s) e leituras (60 s) |
| `OrderBookPoller` | `OrderBookPoller` | Profundidade (5 s) |
| `DashboardPublisher` | `DashboardState` | Flush dos eventos pendentes para as sessões WS a cada 50 ms |
| `ConnectivityGuardWatchdog` | `ConnectivityGuard` | Loga o estado a cada 15 s |
| `pool-*` | `OrderConfirmationManager` | Timeout de confirmação (60 s) |
| `ListenKeyRefresh` | `BinanceUserDataStreamClient` | PUT do listenKey a cada 20 min |
| `http-nio-8080-exec-*` | Tomcat | REST, incluindo o backtest (síncrono) e as ordens manuais |

O `PositionManager` é `synchronized`, e três caminhos disputam o lock: candle, tick e requisições HTTP manuais. Chamadas HTTP à Binance feitas dentro do lock bloqueiam os outros dois.

## 4. Sequência de inicialização (`Main.main`)

```text
Config.validate()
SpringApplication.run(DashboardApplication)          # porta 8080
DatabaseInitializer.initializeSchema()               # db-schema.sql
DatabaseWriter.start()
TradeJournal.createTableIfNotExists() / createExecutionLogTableIfNotExists()
new PositionManager(target, stop, persistência)
ConnectivityGuard (staleness 60 s; acompanha o user stream só em modo real)
DiscordAlertNotifier
TradeJournal.loadOpenPosition()  → restoreOpenPosition
[modo real]
   getBalance(USDT) > 0 ?  senão alerta + aborta
   getSymbolFilters válido ? senão aborta
   PortfolioManager(saldo, maxDrawdown)
   setRealTradingMode (reconciliationComplete=false)
   BinanceReconciliationService.reconcile() → falha aborta
   markReconciliationComplete()
   OrderConfirmationManager + BinanceUserDataStreamClient.connect()
restoreClosedPositions(últimas 500)
RuleBasedPredictor + regras (RSI, SMA, MACD, MFI | ATR, Volatility, ADX)
DerivativesHistory.forLive() + DerivativesPoller.seed(1000)
OrderBookHistory(retenção 1 h) + OrderBookPoller
FeatureExtractor(periods, derivatives, orderBook, listener)
Warmup: BinanceKlineClient.loadClosedCandles(1000)  | fallback DatabaseCandleReader
BinanceAdapter + CandleAggregator + PriceEventBus (4 assinantes)
derivativesPoller.start(); orderBookPoller.start(); aggregator.start(); source.start()
shutdown hook
CountDownLatch.await()
```

## 5. Fluxos de dados

### 5.1 Tick (`aggTrade`)

```text
JSON {p,q,T,s,m} → NormalizedPriceEvent(price, eventTs=T, receiptTs=now, qty, side = m ? SELL : BUY)
   ├─ CandleAggregator.onEvent        (atualiza OHLCV + fluxo por lado e tamanho)
   ├─ DatabaseWriter.onEvent          (fila → ticks)
   ├─ PositionManager.processPriceEvent (alvo/stop ao preço do tick)
   └─ DashboardState.onEvent          (evento "price")
```

### 5.2 Candle

```text
CandleEvent
   ├─ DashboardState.onCandle (buffer de 500)
   ├─ DatabaseWriter (ON CONFLICT DO NOTHING)
   └─ FeatureExtractor.onEvent
          ├─ indicadores + DerivativesHistory.featuresFor + OrderBookHistory.imbalanceFor
          └─ FeatureVector → DashboardState.onFeatures + RuleBasedPredictor.onEvent
                   └─ PredictionVector → log + DashboardState.onPrediction
                                         + PositionManager.processPrediction(pred, lastCandle)
```

### 5.3 Execução real

```text
PositionManager.openNewPosition
   → executeRealOrder: qty = 50% USDT / preço → BinanceSymbolValidationService
   → POST /api/v3/order MARKET (newClientOrderId=btce-SYMBOL-POS_n-entry)
   → OrderConfirmationManager.registerOrder
   → User Data Stream executionReport → processExecutionReport → onOrderConfirmed
   → timeout de 30–90 s sem confirmação ⇒ assume FILLED
Saída: POST MARKET do lado oposto (sem clientOrderId) → syncPortfolioBalance
```

### 5.4 Backtest

```text
GET /api/backtest → BinanceKlineClient.loadClosedCandlesRange (mainnet, 1..180 dias)
   [sizeSplit] → BinanceAggTradeArchive.load → TradeFlow TRADES por candle
   DerivativesHistory.forBacktest ← klines USD-M + fundingRate REST + dumps de métricas
   BacktestRunner: FeatureExtractor → RuleBasedPredictor → BacktestEngine
   → BacktestReport (JSON)
```

## 6. Integrações externas

| Serviço | Endpoint | Autenticação | Uso |
| :--- | :--- | :--- | :--- |
| Binance Spot WS | `binance.ws.url` + `btcusdt@aggTrade` | — | Ticks ao vivo |
| Binance Spot WS | `binance.ws.url` + `listenKey` | listenKey | Execution reports |
| Binance Spot REST | `binance.rest.url` `/api/v3/klines`, `/order`, `/account`, `/openOrders`, `/exchangeInfo`, `/userDataStream` | HMAC nas rotas privadas | Warmup e execução |
| Binance Spot REST Mainnet | `api.binance.com` `/api/v3/klines`, `/api/v3/depth` | — | Backtest e order book |
| Binance USD-M | `fapi.binance.com` `/fapi/v1/klines`, `/fundingRate`, `/openInterest`, `/futures/data/globalLongShortAccountRatio` | — | Derivativos |
| Binance Data | `data.binance.vision` `/data/spot/daily/aggTrades`, `/data/futures/um/daily/metrics` | — | Histórico para backtest |
| Discord | `alert.discord.webhook.url` | URL secreta | Alertas |

## 7. Estado e recuperação

| Estado | Onde vive | Recuperação após reinício |
| :--- | :--- | :--- |
| Indicadores | Memória (`FeatureExtractor`) | Warmup com 1000 candles |
| Confirmação de sinal | Memória (`RuleBasedPredictor`) | Recomeça do zero |
| Posição aberta | Memória + `trades` (sem quantidade) | `loadOpenPosition`; em modo real, reconciliação |
| Posições fechadas | Memória + `trades` | Últimas 500 |
| Derivativos | Memória (retenção = warmup + 8 h + 60 min + 5 min) | `seed` recarrega klines e funding |
| Order book | Memória (1 h) + `order_book_snapshots` | Não recarrega |
| Candles do dashboard | Memória (500) | Recarregados no warmup |
