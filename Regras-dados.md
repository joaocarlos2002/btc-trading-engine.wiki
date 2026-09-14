# Regras de Negócio: Dados de Mercado

Como os dados entram, são validados, transformados em candles e enriquecidos com derivativos e order book. Valores entre crases são as propriedades de `application.properties` (padrões em [CONFIGURACAO.md](CONFIGURACAO.md)).

## 1. Ingestão de negócios (`BinanceAdapter`)

**Fonte:** WebSocket `binance.ws.url + <symbol minúsculo>@aggTrade` (padrão: Testnet).

| Campo Binance | Campo interno | Regra |
| :--- | :--- | :--- |
| `p` | `price` | `BigDecimal` a partir do texto, sem arredondar |
| `q` | `quantity` | idem |
| `T` | `eventTimestamp` | Horário do negócio na corretora (ms). **É a base de toda a agregação** |
| — | `receiptTimestamp` | `Instant.now()` na chegada. Latência exibida = recebimento − evento |
| `s` | `instrument` | Símbolo como a Binance envia (`BTCUSDT`) |
| `m` | `aggressorSide` | `m=true` (comprador foi o maker) ⇒ **SELL** agressor; `m=false` ⇒ **BUY** |

Regras:

- Mensagens fragmentadas (`last=false`) são acumuladas até o último fragmento.
- Mensagem inválida: o erro vai para `stderr`, o buffer é descartado e o stream continua.
- **Reconexão:** em `onError` ou `onClose` com o adaptador ativo, uma thread espera 1 s e tenta conectar até `binance.max.retries` vezes. Espera entre tentativas: `min(initialBackoff × 2^min(tentativa−1, 6), maxBackoff)`.
- Esgotadas as tentativas, o status `failed` é publicado: o `ConnectivityGuard` passa a bloquear entradas e um alerta é enviado. **Não há novas tentativas depois disso.**
- Negócios perdidos durante a queda **não são recuperados** (não há backfill por REST).

Status publicados: `connected`, `error`, `closed`, `failed`.

## 2. Distribuição de ticks (`PriceEventBus`)

- Cada assinante tem uma thread própria e uma fila **sem limite**. Um assinante lento não trava os outros, mas acumula memória.
- `subscribeLatest` (dashboard) mantém só o último tick pendente: os intermediários são descartados.
- Uma exceção em um assinante é logada e não afeta os demais.

Assinantes na ordem de registro: `CandleAggregator`, `DatabaseWriter`, lambda de posição/conectividade, `DashboardState`.

## 3. Agregação de candles (`CandleAggregator`)

Intervalo: `market.interval.seconds` (60). Deve ser positivo e ter ao menos 1 ms.

### 3.1 Janela

```text
bucketStart = floor(eventTimestamp_ms / interval_ms) × interval_ms
closeTime   = bucketStart + interval            (ex.: 12:00:00.000 → 12:01:00.000)
```

> Klines da Binance usam `closeTime = openTime + interval − 1 ms` (12:00:59.999). Os candles ao vivo terminam 1 ms depois dos candles de aquecimento e de backtest (ver AUDITORIA M2).

### 3.2 OHLCV

| Campo | Regra |
| :--- | :--- |
| `open` | Preço do primeiro tick da janela |
| `high` / `low` | Máximo / mínimo dos preços |
| `close` | Preço do último tick recebido (ordem de chegada) |
| `volume` | Soma das quantidades (moeda base, BTC) |
| `tickCount` | Número de aggTrades |

### 3.3 Fluxo (`TradeFlow`)

- Por tick: `notional = price × quantity`. É **grande** se `notional ≥ feature.flow.large.trade.notional` (100.000 USDT; o limite é inclusivo).
- BUY soma em `takerBuyVolume` (e em `largeBuyVolume` se grande); SELL soma nos equivalentes de venda.
- **Um único tick com lado desconhecido anula o fluxo do candle inteiro:** `TradeFlow.none()`.
- Candle ao vivo com todos os lados conhecidos ⇒ `Source.TRADES` (tem divisão por lado e por tamanho).

| `Source` | Origem | Lado | Tamanho |
| :--- | :--- | :--- | :--- |
| `NONE` | Sem dado de agressor | ✗ (tudo 0, ignorar) | ✗ |
| `KLINE` | Klines REST (aquecimento, backtest) | ✓ (`takerBuy` = índice 9; `takerSell = volume − takerBuy`) | ✗ (`large* = 0`) |
| `TRADES` | aggTrades ao vivo ou dumps diários | ✓ | ✓ |

Um aggTrade agrupa os fills de uma ordem taker **no mesmo preço**. Uma ordem a mercado que varre vários níveis vira vários aggTrades menores, então negócios grandes são **subestimados**.

### 3.4 Fechamento

1. **Por evento:** chega um tick de janela diferente ⇒ emite o candle anterior e abre um novo.
2. **Por timer:** a cada `interval`, contado a partir de `start()` e sem alinhamento ao relógio, se `agora ≥ bucketStart + interval`, emite o candle e zera o estado.

Consequências:

- Minuto sem nenhum negócio ⇒ **nenhum candle** (os indicadores tratam o candle seguinte como consecutivo).
- Com o timer, o candle pode sair até ~1 intervalo depois do fim da janela.
- Um tick atrasado, que chega depois do fechamento pelo timer mas pertence à janela antiga, abre um **segundo candle com o mesmo `openTime`** (AUDITORIA M1).

Cada candle emitido vai para: `lastCandle` (usado pelo `PositionManager`), `DashboardState` (500 últimos), `DatabaseWriter` e `FeatureExtractor`.

## 4. Aquecimento dos indicadores

1. `BinanceKlineClient.loadClosedCandles(symbol, market.binance.interval, market.history.candles)`, na URL `binance.rest.url` (Testnet por padrão).
   - `limit` limitado a [1, 1000]; candles com `closeTime > agora` (ainda abertos) são descartados.
2. Se falhar: `DatabaseCandleReader.loadRecentClosedCandles` (até 5000, do mais antigo ao mais novo).
3. Se falhar de novo: segue ao vivo **sem aquecimento** (indicadores ficam em 0 ou no neutro até encher).
4. Cada candle passa por `FeatureExtractor.warmUp`: atualiza todos os indicadores e publica as features no dashboard, **sem chamar o preditor**.

Regra de configuração: `market.history.candles` deve cobrir o maior período (SMA 750, ADX ≈ 420, VPIN ≈ 1000). O padrão de 1000 fica no limite para o VPIN.

## 5. Derivativos (USD-M perpétuo)

Ligado por `derivatives.enabled`. Sempre na **Mainnet** (`binance.futures.rest.url`): a Testnet de futuros é sintética.

### 5.1 Coleta ao vivo (`DerivativesPoller`)

| Agenda | Chamada | Armazenado como |
| :--- | :--- | :--- |
| Partida (`seed`) | Klines USD-M (até 1000) | `perpCloses[openTime] = close` |
| Partida (`seed`) | Funding de `agora − (interval × candles + 8 h)` até agora | `fundingRates[fundingTime]` |
| A cada `derivatives.basis.poll.seconds` (5 s) | 2 últimas klines, incluindo a aberta | `perpCloses` (sobrescreve o candle aberto) |
| A cada `derivatives.poll.seconds` (60 s) | Último funding **liquidado** | `fundingRates[fundingTime]` |
| idem | `openInterest` | `openInterest[horário de recebimento]` |
| idem | Long/short global de contas (período 5m, limit 1) | `longShortRatios[horário de recebimento]` |

- Cada chamada falha isoladamente: a falha só deixa aquele campo `null`.
- OI e long/short usam o **horário de recebimento pelo bot**, nunca o timestamp da Binance. Assim uma leitura nunca é associada a um candle que fechou antes de ela ser conhecida (sem lookahead).
- Se ao menos um valor veio, a leitura é gravada em `derivatives_snapshots`.
- Retenção ao vivo: `interval × history.candles + 8 h + change.minutes + stale.seconds`.

### 5.2 Regra de associação a um candle (`DerivativesHistory.featuresFor`)

Única para ao vivo e backtest:

| Campo | Regra |
| :--- | :--- |
| `openInterest` | Última leitura com `t ≤ closeTime`, se `closeTime − t ≤ derivatives.stale.seconds` (300 s); senão `null` |
| `fundingRate` | Último funding liquidado com `t ≤ closeTime`, com idade até 8 h + 300 s |
| `openInterestChangePercent` | `(OI(closeTime) − OI(closeTime − 60 min)) / OI(closeTime − 60 min) × 100`, com a mesma regra de idade nas duas pontas; `null` se alguma faltar ou se o anterior for 0 |
| `longShortRatio` | Mesma regra do OI |
| `basisPercent` | `(perpClose[openTime do candle] − spotClose) / spotClose × 100`; `null` sem kline perpétua do mesmo `openTime` |

Pré-condição do basis: `market.interval.seconds` deve corresponder a `market.binance.interval`.

> Com o feed spot na Testnet, o basis ao vivo compara o preço **sintético** da Testnet com o perpétuo da Mainnet (AUDITORIA M3).

### 5.3 Histórico para backtest

- Klines USD-M e funding via REST.
- OI e long/short dos dumps diários `data.binance.vision/data/futures/um/daily/metrics/<SYMBOL>/<SYMBOL>-metrics-<data>.zip`:
  - `create_time` é o **início** do período de 5 min; o valor passa a valer em `create_time + 5 min`.
  - Colunas por nome: `sum_open_interest` (OI) e `count_long_short_ratio` (long/short). A falta de uma delas é erro.
  - O zip é gravado em cache (`derivatives.metrics.cache.dir`, via `.part` + move). HTTP 404 (dia ainda não publicado) é ignorado e não entra no cache.
- O OI do backtest é a soma de 5 min; o ao vivo é o instantâneo. Pequenas diferenças são esperadas.

## 6. Order book

Ligado por `orderbook.enabled`, na **Mainnet** (`orderbook.rest.url`).

- A cada `orderbook.poll.seconds` (5 s): `GET /api/v3/depth?limit=orderbook.depth.levels` (100).
- `levels` deve ser 5, 10, 20, 50, 100, 500, 1000 ou 5000. Até 100 níveis custa peso 5.
- `bidVolume = Σ qtd dos bids`, `askVolume = Σ qtd dos asks` (só quantidade, sem ponderar por preço).
- `imbalance = bid / (bid + ask)`; `null` se o livro vier vazio.
- Todo snapshot é gravado em `order_book_snapshots`, mesmo com imbalance `null`.
- Valor por candle: **média simples** dos imbalances com `openTime ≤ t < closeTime`; `null` sem snapshots (aquecimento, backtest, falha).
- Retenção em memória: 1 h.
- Logs só na mudança de estado (falhou / recuperou).

## 7. Dumps de aggTrades para backtest (`BinanceAggTradeArchive`)

Usado só com `/api/backtest?sizeSplit=true`.

- URL: `binance.data.url/data/spot/daily/aggTrades/<SYMBOL>/<SYMBOL>-aggTrades-<data>.zip` (~12 MB/dia).
- CSV sem cabeçalho: `agg_id, price, quantity, first_id, last_id, timestamp, is_buyer_maker, is_best_match`. Linhas que não começam com dígito são ignoradas.
- Timestamp ≥ 10¹⁴ é tratado como **microssegundos** (÷1000); abaixo disso, milissegundos.
- Volume agregado por candle, lado e faixa de notional: `[0,1k)`, `[1k,10k)`, `[10k,100k)`, `[100k,1M)`, `[1M,∞)`. Um valor igual à borda vai para a faixa superior.
- "Grande" = faixas cuja **borda inferior ≥** `feature.flow.large.trade.notional`. Um limite fora das bordas é **arredondado para cima** até a próxima borda.
- O cache guarda só o agregado (`<SYMBOL>-aggTrades-<data>-<interval>ms.csv`), então mudar o limite não exige novo download.
- Dia sem dump (404): ignorado. O candle mantém o fluxo `KLINE`.

## 8. Persistência dos dados de mercado (`DatabaseWriter`)

| Regra | Valor |
| :--- | :--- |
| Fila | `LinkedBlockingQueue` com capacidade de 10.000; cheia ⇒ o evento é **descartado** com warning |
| Lote | Até 100 eventos por transação |
| Falha do lote | Rollback e nova tentativa **evento a evento** (uma linha ruim não derruba as outras) |
| Candle duplicado | `ON CONFLICT (symbol, open_time_ms) DO NOTHING` |
| Tick | Insert simples (sem deduplicação) |
| Fluxo desconhecido | Colunas de fluxo `NULL`, nunca 0 |
| Shutdown | `join` de 5 s → `interrupt` → mais 1 s; eventos restantes são descartados com log |
