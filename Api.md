# API REST e WebSocket

Servidor Spring Boot embutido, porta **8080** (padrão do Spring; `server.port` não está configurado).

Serialização:

- **REST:** `ObjectMapper` do Spring Boot; `Instant` em ISO-8601.
- **WebSocket:** `ObjectMapper` próprio (`findAndRegisterModules`); `Instant` provavelmente sai como número em segundos decimais (AUDITORIA M14).

## 1. Páginas estáticas

| Caminho | Conteúdo |
| :--- | :--- |
| `/` ou `/index.html` | Dashboard ao vivo (preço, candles, indicadores, sinal, posição, trades) |
| `/backtest.html` | Formulário de backtest com todos os parâmetros |

## 2. Endpoints REST (`/api`)

### 2.1 Mercado e sinal

| Método | Caminho | Parâmetros | Resposta |
| :--- | :--- | :--- | :--- |
| GET | `/api/candles/latest` | — | `200 CandleEvent` ou `204` |
| GET | `/api/candles/history` | `limit` (100; limitado a 1–500) | `200 CandleEvent[]` |
| GET | `/api/metrics/current` | — | `200 FeatureVector` ou `204` |
| GET | `/api/prediction/current` | — | `200 PredictionVector` ou `204` |

**`CandleEvent`**

```json
{
  "instrument": "BTCUSDT",
  "openTime": "2026-09-14T12:00:00Z",
  "closeTime": "2026-09-14T12:01:00Z",
  "open": 0, "high": 0, "low": 0, "close": 0, "volume": 0,
  "tickCount": 0,
  "flow": { "source": "TRADES", "takerBuyVolume": 0, "takerSellVolume": 0,
            "largeBuyVolume": 0, "largeSellVolume": 0 }
}
```

**`FeatureVector`**
```json
{
  "instrument": "BTCUSDT", "timestamp": "…", "price": 0, "tickCount": 0,
  "core":    { "returnPct1m", "volatility5m", "volatility20m", "smaDistance", "emaDistance", "rsiValue",
               "macdValue", "macdSignal", "atrValue", "volumeRatio", "highLowRatio", "closePosition",
               "hourOfDay", "dayOfWeek" },
  "regime":  { "adx", "plusDi", "minusDi", "atrPercent", "bbWidth", "emaSlope" },
  "context": { "vwap", "vwapDistance", "bbPercentB", "donchianUpper", "donchianLower", "donchianPosition" },
  "flow":    { "mfi", "volumeDelta", "deltaRatio", "cvd", "cvdRatio", "largeCvd", "largeVolumeShare",
               "vpin", "absorption", "absorptionSum", "orderBookImbalance" },
  "deriv":   { "openInterest", "fundingRate", "basisPercent", "openInterestChangePercent", "longShortRatio" },
  "priceAction": { "bodyRatio", "upperWickRatio", "lowerWickRatio", "candleStreak", "previousCandleBreak",
                   "recentHighDistance", "recentLowDistance", "swingHighTrend", "swingLowTrend",
                   "supportDistance", "resistanceDistance" }
}
```

**`PredictionVector`**

```json
{
  "instrument": "BTCUSDT", "timestamp": "…",
  "signal": "BUY | SELL | HOLD",
  "probabilityUp": 0.563, "probabilityDown": 0.437, "confidence": 0.127,
  "price": 0, "modelVersion": "rules-v1-score-sigmoid",
  "marketRegime": "UNKNOWN | SQUEEZE | RANGE | TRANSITION | TREND_UP | TREND_DOWN",
  "entryAllowed": true,
  "reason": "regime=…; RSI(210)=…; … avg=…;"
}
```

### 2.2 Posições

| Método | Caminho | Parâmetros | Resposta |
| :--- | :--- | :--- | :--- |
| GET | `/api/trades/open` | — | `200 Position` ou `204` |
| GET | `/api/trades/closed` | `limit` (50; limitado a 1–500) | `200 Position[]` (mais antigas primeiro) |
| GET | `/api/stats` | — | `200 Stats` |
| POST | `/api/trades/manual/buy` | — | `200` / `400` `{ "success", "message" }` |
| POST | `/api/trades/manual/close` | — | `200` / `400` `{ "success", "message" }` |

**`Position`** (serialização por getters)

```json
{
  "positionId": "POS_12", "signal": "BUY",
  "entryPrice": 0, "entryTime": "…", "currentPrice": 0,
  "exitPrice": null, "exitTime": null, "exitReason": null,
  "status": "OPEN", "open": true,
  "targetPercent": 2.0, "stopLossPercent": 1.5,
  "targetPrice": 0, "stopLossPrice": 0,
  "quantity": 0, "targetQuantity": 0, "remainingQuantity": 0, "fullyFilled": false,
  "pnL": 0, "pnLPercent": 0
}
```

**`Stats`**: `{ "totalTrades", "winningTrades", "totalPnl", "sharpe", "maxDrawdown" }` 
Mensagens de erro das ordens manuais:

| Mensagem | Causa |
| :--- | :--- |
| `Position manager is not ready` | Pipeline ainda iniciando |
| `Waiting for a current market price` | Nenhum tick recebido |
| `A position is already open or trading is blocked` | Posição aberta ou drawdown |
| `Position could not be closed` | Sem posição, ou falha da ordem real de saída |

### 2.3 Backtest

`GET /api/backtest`

| Parâmetro | Tipo | Padrão |
| :--- | :--- | :--- |
| `days` | int | 30 (limitado a 1–180) |
| `sizeSplit` | boolean | false |
| `smaPeriod`, `emaPeriod`, `rsiPeriod`, `atrPeriod` | int | Config |
| `macdFastPeriod`, `macdSlowPeriod`, `macdSignalPeriod` | int | Config |
| `volatilityShortPeriods`, `volatilityLongPeriods`, `volumeAveragePeriods` | int | Config |
| `adxPeriod`, `bollingerPeriod`, `mfiPeriod`, `donchianPeriod` | int | Config |
| `bollingerStdDev` | decimal | Config |
| `vwapAnchor` | `DAILY` \| `ROLLING` | Config |
| `vwapRollingPeriods`, `priceActionLookback`, `priceActionSwingStrength`, `cvdPeriod`, `emaSlopePeriods` | int | Config |
| `vpinBuckets`, `vpinBucketCandles`, `absorptionWindow` | int | Config |
| `absorptionDeltaMin`, `absorptionVolumeRatioMin`, `absorptionMaxMoveAtr` | decimal | Config |
| `rsiOversold`, `rsiNeutralLow`, `rsiNeutralHigh`, `rsiOverbought` | decimal | Config |
| `smaDistanceExtreme`, `smaDistanceModerate` | decimal | Config |
| `macdStrongHistogramAtrRatio` | decimal | Config |
| `atrVolatilityLow`, `atrVolatilityNormal`, `atrVolatilityHigh`, `volatilityRatioHigh` | decimal | Config |
| `mfiOversold`, `mfiNeutralLow`, `mfiNeutralHigh`, `mfiOverbought` | decimal | Config |
| `adxTrendMin`, `adxTrendStrong`, `bollingerSqueezeThreshold` | decimal | Config |
| `regimeGatingEnabled`, `vpinFilterEnabled` | boolean | Config |
| `vpinHighThreshold` | decimal | Config |
| `buyThreshold`, `sellThreshold` | double | Config |
| `confirmationSnapshots` | int | Config |
| `targetPercent`, `stopLossPercent`, `commissionRate` | decimal | Config |

Respostas: `200`, `400 {"error"}` sem candles, `500 {"error": "Backtest failed: …"}`.

A requisição é **síncrona**: com `days=180` e `sizeSplit=true` pode levar minutos e baixar GBs.

Exemplos:

```bash
curl -s "http://localhost:8080/api/backtest?days=90" | jq '.report | {totalTrades, winRate, profitFactor, totalPnL}'
curl -s "http://localhost:8080/api/backtest?days=90&regimeGatingEnabled=true"
curl -s "http://localhost:8080/api/backtest?days=90&vpinFilterEnabled=true&vpinHighThreshold=0.4"
```

## 3. WebSocket `/ws/live`

- URL: `ws://localhost:8080/ws/live`.
- Origem aceita: `*` (qualquer site).
- Protocolo: só servidor → cliente; mensagens do cliente são ignoradas.
- Cadência: a cada 50 ms, envia o **último** evento pendente de cada tipo (eventos intermediários do mesmo tipo são descartados).
- Envelope: `{ "type": "<tipo>", "data": <payload> }`

| `type` | `data` | Gatilho |
| :--- | :--- | :--- |
| `price` | `NormalizedPriceEvent` `{instrument, price, eventTimestamp, receiptTimestamp, quantity, aggressorSide}` | Cada tick (coalescido) |
| `candle` | `CandleEvent` | Candle fechado (inclusive no aquecimento) |
| `metrics` | `FeatureVector` | Features de cada candle (inclusive no aquecimento) |
| `prediction` | `PredictionVector` | Cada candle ao vivo |
| `trades` | `{ "open": Position \| null, "closed": Position[] }` | Cada tick e cada candle |

Uma sessão que falha no envio é removida.

Cliente mínimo:

```js
const ws = new WebSocket('ws://localhost:8080/ws/live');
ws.onmessage = ({ data }) => {
  const { type, data: payload } = JSON.parse(data);
  if (type === 'prediction') console.log(payload.signal, payload.reason);
};
```
