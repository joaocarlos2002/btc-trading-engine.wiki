# Configuração

Arquivo: `btctradingengine/src/main/resources/application.properties`, lido do classpath por `config.Config` (sem perfis e sem substituição de `${...}`). Alterar exige rebuild ou restart com o classpath atualizado.

- **Padrão no arquivo:** valor versionado.
- **Padrão no código:** usado se a chave for removida. Quando diverge do arquivo, está em **negrito**.
- A validação roda em `Config.validate()` na partida e em `BacktestEngine.configured()`.

## 1. Mercado

| Propriedade | Arquivo | Código | Validação | Descrição |
| :--- | :--- | :--- | :--- | :--- |
| `market.symbol` | BTCUSDT | BTCUSDT | não vazio | Par negociado |
| `market.interval.seconds` | 60 | **5** | > 0 | Duração do candle ao vivo |
| `market.binance.interval` | 1m | 1m | — | Intervalo das klines (aquecimento, backtest, basis). Deve corresponder ao anterior |
| `market.history.candles` | 1000 | 1000 | > 0 | Candles de aquecimento (REST limita a 1000) |

## 2. Indicadores

| Propriedade | Padrão | Validação |
| :--- | ---: | :--- |
| `indicator.sma.period` | 750 | > 0 |
| `indicator.ema.period` | 390 | > 0 |
| `indicator.rsi.period` | 210 | > 0 |
| `indicator.atr.period` | 210 | > 0 |
| `indicator.macd.fast.period` | 180 | > 0 e < slow |
| `indicator.macd.slow.period` | 390 | > 0 |
| `indicator.macd.signal.period` | 135 | > 0 |
| `indicator.adx.period` | 210 | > 0 |
| `indicator.bollinger.period` | 300 | > 0 |
| `indicator.bollinger.stddev` | 2.0 | > 0 |
| `indicator.mfi.period` | 210 | > 0 |
| `indicator.donchian.period` | 300 | > 0 |
| `indicator.vwap.anchor` | daily | `daily` \| `rolling` (outro valor ⇒ daily) |
| `indicator.vwap.rolling.periods` | 300 | > 0 |
| `indicator.priceaction.lookback` | 300 | > 0 |
| `indicator.priceaction.swing.strength` | 30 | > 0 |
| `indicator.cvd.period` | 300 | > 0 |
| `indicator.ema.slope.periods` | 15 | > 0 |
| `indicator.vpin.buckets` | 50 | > 0 |
| `indicator.vpin.bucket.candles` | 20 | > 0 |

## 3. Features

| Propriedade | Padrão | Validação | Descrição |
| :--- | ---: | :--- | :--- |
| `feature.volatility.short.periods` | 75 | > 0 | Janela de `volatility5m` |
| `feature.volatility.long.periods` | 300 | > 0 | Janela de `volatility20m` (> 100 não funciona, A4) |
| `feature.volume.average.periods` | 300 | > 0 | Média de volume (> 100 não funciona, A4) |
| `feature.absorption.delta.min` | 0.3 | (0, 1] | \|deltaRatio\| mínimo |
| `feature.absorption.volume.ratio.min` | 1.5 | > 0 | Volume relativo mínimo |
| `feature.absorption.max.move.atr` | 0.25 | ≥ 0 | Movimento máximo em ATRs |
| `feature.absorption.window` | 15 | > 0 | Soma de absorção |
| `feature.flow.large.trade.notional` | 100000 | > 0 | USDT por aggTrade para contar como grande |

## 4. Predição

| Propriedade | Padrão | Validação | Uso |
| :--- | ---: | :--- | :--- |
| `prediction.rsi.oversold` / `neutral.low` / `neutral.high` / `overbought` | 30 / 40 / 60 / 70 | — | `RsiRule` |
| `prediction.sma.distance.extreme` / `moderate` | 3 / 1 | — | `SmaMomentumRule` (%) |
| `prediction.atr.volatility.low` / `normal` / `high` | 0.023 / 0.060 / 0.119 | — | `AtrRule` (ATR%). Calibrados para ATR(210) 1m |
| `prediction.macd.histogram.strong.atr.ratio` | 0.20 | — | `MacdRule` |
| `prediction.volatility.ratio.high` | 1.5 | — | `VolatilityRule` |
| `prediction.adx.trend.min` / `trend.strong` | 20 / 25 | min ≤ strong | Regime e veto |
| `prediction.mfi.oversold` / `neutral.low` / `neutral.high` / `overbought` | 20 / 40 / 60 / 80 | oversold < overbought | `MfiRule` |
| `prediction.bollinger.squeeze.threshold` | 0.5 | — | Squeeze (menos validado) |
| `prediction.regime.gating.enabled` | false | — | Desliga famílias por regime |
| `prediction.vpin.filter.enabled` | false | — | Guarda VPIN |
| `prediction.vpin.high` | 0.35 | (0, 1] | Limite VPIN |
| `prediction.orderbook.filter.enabled` | false | — | Guarda de order book |
| `prediction.orderbook.buy.min` / `sell.max` | 0.35 / 0.65 | buy.min < sell.max | Bid share |
| `prediction.buy.threshold` | 0.28 | (0, 1] | Score para BUY |
| `prediction.sell.threshold` | -0.28 | [-1, 0) | Score para SELL |
| `prediction.hold.min` / `hold.max` | -0.3 / 0.3 | min < max, em [-1,1] | **Sem efeito** (B2) |
| `prediction.confirmation.snapshots` | 2 | nenhuma (B1) | Candles consecutivos |

## 5. Trading e risco

| Propriedade | Arquivo | Código | Validação | Descrição |
| :--- | :--- | :--- | :--- | :--- |
| `trading.target.percent` | 2.0 | 2.0 | > 0 | Alvo % |
| `trading.stop.loss.percent` | 1.5 | 1.5 | > 0 | Stop % |
| `trading.real.enabled` | false | false | exige chaves | Envia ordens reais |
| `trading.confirm.mainnet` | false | false | obrigatório com URL sem "testnet" | Trava contra Mainnet acidental |
| `trading.initial.capital.usdt` | 100 | **10** | > 0 | Capital do backtest (o modo real usa o saldo) |
| `trading.max.drawdown.percent` | 5 | 5 | > 0 | Kill switch de saldo (modo real) |
| `trading.max.data.staleness.seconds` | 60 | 60 | > 0 | Kill switch de feed parado |
| `backtest.commission.rate` | 0.001 | 0.001 | ≥ 0 | Taxa por lado |
| `backtest.aggtrades.cache.dir` | (vazio) | `<tmp>/btc-trading-engine/aggtrades` | — | Cache do `sizeSplit` |

## 6. Binance

| Propriedade | Arquivo | Código | Descrição |
| :--- | :--- | :--- | :--- |
| `binance.ws.url` | wss://stream.testnet.binance.vision:9443/ws/ | **wss://stream.binance.com:9443/ws/** | Feed aggTrade e user data |
| `binance.rest.url` | https://testnet.binance.vision | **https://api.binance.com** | Aquecimento, ordens, conta |
| `binance.api.key` / `binance.api.secret` | (vazio) | (vazio) | Credenciais (prefira variável de ambiente) |
| `binance.max.retries` | 10 | 10 | Reconexão e retry de rate limit |
| `binance.initial.backoff.ms` / `binance.max.backoff.ms` | 1000 / 60000 | idem | Backoff exponencial (×2 até 2⁶) |
| `binance.futures.rest.url` | https://fapi.binance.com | idem | Derivativos (sempre Mainnet) |
| `binance.data.url` | https://data.binance.vision | idem | Dumps diários |

## 7. Derivativos e order book

| Propriedade | Padrão | Validação | Descrição |
| :--- | ---: | :--- | :--- |
| `derivatives.enabled` | true | — | Desligue onde `fapi` é bloqueado |
| `derivatives.poll.seconds` | 60 | > 0 | Funding, OI, long/short |
| `derivatives.basis.poll.seconds` | 5 | > 0 | Preço do perpétuo |
| `derivatives.stale.seconds` | 300 | > 0 | Idade máxima de uma leitura |
| `derivatives.open.interest.change.minutes` | 60 | > 0 | Janela da variação de OI |
| `derivatives.metrics.cache.dir` | (vazio ⇒ `<tmp>/btc-trading-engine/metrics`) | — | Cache dos zips de métricas |
| `orderbook.enabled` | true | — | Polling de profundidade |
| `orderbook.rest.url` | https://api.binance.com | — | Mainnet |
| `orderbook.poll.seconds` | 5 | > 0 | Intervalo |
| `orderbook.depth.levels` | 100 | ∈ {5,10,20,50,100,500,1000,5000} | Níveis |

## 8. Banco de dados

| Propriedade | Arquivo | Código |
| :--- | :--- | :--- |
| `db.url` | jdbc:postgresql://localhost:5432/polymarket_btc | **jdbc:postgresql://localhost:5432/btc-trading-engine_btc** |
| `db.user` | polymarket | **btc-trading-engine** |
| `db.password` | senha@123 (versionada, A6) | (vazio) |
| `db.pool.size` | 10 | 10 |
| `db.pool.idle.timeout.ms` | 300000 | 300000 |
| `db.pool.max.lifetime.ms` | 1800000 | 1800000 |

## 9. Alertas

| Propriedade | Padrão | Descrição |
| :--- | :--- | :--- |
| `alert.discord.webhook.url` | (vazio) | Vazio ⇒ o alerta só vai para o log |

## 10. Variáveis de ambiente

Têm precedência sobre o arquivo quando não estão vazias.

| Variável | Substitui |
| :--- | :--- |
| `btc-trading-engine_DB_PASSWORD` | `db.password` |
| `btc-trading-engine_BINANCE_API_KEY` | `binance.api.key` |
| `btc-trading-engine_BINANCE_API_SECRET` | `binance.api.secret` |
| `btc-trading-engine_ALERT_DISCORD_WEBHOOK_URL` | `alert.discord.webhook.url` |

Os nomes contêm hífen e não podem ser definidos com `export` em shells POSIX. A proposta de renomear para `BTC_ENGINE_*` está em AUDITORIA A6.

## 11. Perfis sugeridos

**Paper trading com preço real** (recomendado para validar sinais):

```properties
binance.ws.url=wss://stream.binance.com:9443/ws/
binance.rest.url=https://api.binance.com
trading.real.enabled=false
```

**Testnet com ordens:**

```properties
binance.ws.url=wss://stream.testnet.binance.vision:9443/ws/
binance.rest.url=https://testnet.binance.vision
trading.real.enabled=true
# chaves via variável de ambiente
```

**Rede sem acesso a futuros:**

```properties
derivatives.enabled=false
orderbook.enabled=false
```
