# Regras de Negócio: Predição de Sinais

Como um `FeatureVector` vira um `PredictionVector` (BUY / SELL / HOLD + `entryAllowed`). Código: `prediction/RuleBasedPredictor.java`, `prediction/rules/*`, `MarketRegimeClassifier`, `VpinEntryGuard`, `OrderBookEntryGuard`.

## 1. Visão geral

```text
FeatureVector
   │
   ├─ 1. MarketRegimeClassifier.classify            → regime (sempre calculado)
   ├─ 2. Regras direcionais (addRule)               → score médio  (gating opcional por regime)
   ├─ 3. scoreToSignal(avg)                         → candidato BUY/SELL/HOLD
   ├─ 4. Confirmação temporal (N candles)           → sinal final
   ├─ 5. Se sinal final ≠ HOLD:
   │       a. Filtros (addFilterRule): média < 0    → entryAllowed = false
   │       b. senão EntryGuard (VPIN, order book)   → entryAllowed = false com motivo
   └─ 6. PredictionVector (sinal, probabilidades, confiança, regime, entryAllowed, reason)
```

Princípio desde a correção de 2026-09-13: **filtros e guardas nunca transformam o sinal em HOLD.** Eles só bloqueiam **novas entradas**. O mesmo sinal ainda fecha, por reversão, uma posição aberta no sentido oposto.

## 2. Regras direcionais (votam no score)

Cada regra devolve um score em [−1, +1]. Positivo favorece compra, negativo favorece venda.

### 2.1 RSI: `RsiRule` (família MEAN_REVERSION)

| Condição (RSI) | Score |
| :--- | ---: |
| `< prediction.rsi.oversold` (30) | **+0,8** |
| `[30, prediction.rsi.neutral.low (40))` | +0,3 |
| `[40, prediction.rsi.neutral.high (60)]` | 0,0 |
| `(60, prediction.rsi.overbought (70)]` | −0,3 |
| `> 70` | **−0,8** |

Durante o aquecimento o RSI vale 50, que cai na faixa neutra.

### 2.2 Distância da SMA: `SmaMomentumRule` (família MEAN_REVERSION)

`smaDistance = (close − SMA750) / close × 100`.

| Condição (%) | Score |
| :--- | ---: |
| `> prediction.sma.distance.extreme` (3) | **−0,5** |
| `(1, 3]` (`moderate = 1`) | +0,2 |
| `[−1, 1]` | 0,0 |
| `(−3, −1)` | +0,3 |
| `≤ −3` | **+0,7** |

Apesar do nome "Momentum", é reversão à média. A faixa (1, 3] é a exceção: acompanha a alta com +0,2. Sem SMA pronta a distância é 0, que dá score neutro.

### 2.3 MACD: `MacdRule` (família TREND)

```text
se macd == 0 ou signal == 0 → 0
se ATR ≤ 0                  → 0
hist  = macd − signal
ratio = |hist| / ATR
hist > 0 : ratio > prediction.macd.histogram.strong.atr.ratio (0,20) ? +0,7 : +0,3
hist ≤ 0 : ratio > 0,20 ? −0,7 : −0,3
```

Com MACD e ATR disponíveis, a regra **sempre vota ±0,3 no mínimo**. Nunca devolve 0 (inclusive com `hist = 0`, que dá −0,3).

### 2.4 MFI: `MfiRule` (família MEAN_REVERSION)

| Condição (MFI) | Score |
| :--- | ---: |
| `< prediction.mfi.oversold` (20) | **+0,8** |
| `[20, prediction.mfi.neutral.low (40))` | +0,3 |
| `[40, prediction.mfi.neutral.high (60)]` | 0,0 |
| `(60, prediction.mfi.overbought (80)]` | −0,3 |
| `> 80` | **−0,8** |

## 3. Score, confiança e probabilidades

```text
votantes  = regras não desligadas pelo gating
avg       = Σ score(votantes) / |votantes|        (0 se ninguém votar)
confidence      = min(|avg|, 1)                    → 3 casas, HALF_UP
probabilityUp   = 1 / (1 + e^(−2·avg))             → 3 casas, HALF_UP
probabilityDown = 1 − probabilityUp
```

Teto teórico com as 4 regras: (0,8 + 0,7 + 0,7 + 0,8) / 4 = **0,75**. Na prática, RSI/MFI/SMA (reversão) e MACD (tendência) costumam discordar.

Invariantes validadas no construtor de `PredictionVector` (violação lança exceção e a predição é descartada com log):

- `probabilityUp`, `probabilityDown` e `confidence` em [0, 1]
- `probabilityUp + probabilityDown = 1` (comparação exata)
- `price > 0`
- nenhum campo obrigatório nulo

Sem nenhuma regra registrada: HOLD, probabilidades 0,5/0,5, confiança 0, `reason = "No rules configured"`.

## 4. Do score ao candidato

| Condição | Candidato |
| :--- | :--- |
| `avg ≥ prediction.buy.threshold` (0,28) | BUY |
| `avg ≤ prediction.sell.threshold` (−0,28) | SELL |
| demais casos | HOLD |

`prediction.hold.min` e `prediction.hold.max` são lidos, mas todos os ramos resultantes dão HOLD: **não têm efeito** (AUDITORIA B2).

Validação na partida: `0 < buy ≤ 1`, `−1 ≤ sell < 0`, `hold.min < hold.max`, ambos em [−1, 1].

## 5. Confirmação temporal

Estado: `lastSignal` (inicia HOLD) e `signalConfirmationCount`. N = `prediction.confirmation.snapshots` (2).

```text
se candidato ≠ lastSignal:
    lastSignal = candidato; count = 1
    retorna HOLD                       ← sempre, mesmo com N = 1
se candidato == lastSignal ≠ HOLD:
    count++
    retorna candidato se count ≥ N, senão HOLD
se candidato == HOLD == lastSignal:
    count = 0; retorna HOLD
```

Exemplo com N = 2:

| Candle | avg | Candidato | count | Sinal final |
| :--- | ---: | :--- | ---: | :--- |
| 1 | 0,10 | HOLD | 0 | HOLD |
| 2 | 0,30 | BUY | 1 | HOLD |
| 3 | 0,29 | BUY | 2 | **BUY** |
| 4 | 0,31 | BUY | 3 | **BUY** (continua emitindo) |
| 5 | 0,20 | HOLD | 1 | HOLD |
| 6 | −0,30 | SELL | 1 | HOLD |

Observações:

- Um único candle abaixo do limiar zera a sequência.
- Com N = 1 o comportamento é igual a N = 2 (AUDITORIA B1).
- O estado não é persistido: após reinício, a confirmação recomeça.

## 6. Filtros (veto de entrada)

Avaliados **apenas quando o sinal final é BUY ou SELL**, na ordem ATR, Volatility, ADX.

```text
filterAvg = (score_ATR + score_Volatility + score_ADX) / 3
filterAvg < 0  ⇒  entryAllowed = false, motivo "filter rules"
```

Os filtros ficam fora da média direcional por um motivo registrado no código: a faixa de score deles é pequena, e incluí-los tornava o limiar de entrada matematicamente inalcançável.

### 6.1 `AtrRule`

`atrPercent = ATR / close × 100` (limites calibrados para ATR(210) em 1m).

| Condição (ATR%) | Score |
| :--- | ---: |
| `== 0` (aquecendo) | 0,0 |
| `< prediction.atr.volatility.low` (0,023) | **−0,3** |
| `[0,023, normal 0,060)` | 0,0 |
| `[0,060, high 0,119)` | +0,1 |
| `≥ 0,119` | +0,2 |

### 6.2 `VolatilityRule`

`ratio = volatility5m / volatility20m` (desvio-padrão de retornos em 75 e 300 candles).

| Condição | Score |
| :--- | ---: |
| `volatility20m == 0` | 0,0 |
| `ratio > prediction.volatility.ratio.high` (1,5) | 0,0 |
| `ratio ∈ (1, 1,5]` | +0,1 |
| `ratio ≤ 1` | −0,1 |

> **Hoje esta regra sempre devolve 0.** O `FeatureBuffer` guarda 100 candles e a janela longa pede 300, então `volatility20m` é sempre 0 (AUDITORIA A4).

### 6.3 `AdxRegimeRule`

```text
score = 0
se gating DESLIGADO e 0 < ADX < prediction.adx.trend.min (20):  score = −0,3   (sem tendência)
se 0 < bbWidth < prediction.bollinger.squeeze.threshold (0,5):  score = min(score, −0,2)   (squeeze)
```

- Com o gating ligado, o veto por ADX baixo é pulado, porque o gating já remove MACD em RANGE.
- O veto de squeeze vale nos dois modos.

### 6.4 Consequência prática

A média tem denominador fixo 3. Qualquer filtro negativo, com os outros em 0, já veta:

- ATR% < 0,023 **ou** ADX < 20 **ou** squeeze ⇒ veto, a menos que o ATR alto (+0,1/+0,2) compense.
- ATR% ≥ 0,119 (+0,2) e ADX < 20 (−0,3): média −0,033 ⇒ veto.
- ATR% ≥ 0,119 (+0,2) e squeeze (−0,2): média 0 ⇒ **permite**.

## 7. Guardas de entrada (`EntryGuard`)

Avaliados só se os filtros não vetaram. O primeiro que bloquear define o motivo.

### 7.1 VPIN: `VpinEntryGuard` (`prediction.vpin.filter.enabled=false`)

- Bloqueia BUY e SELL se `0 < VPIN` e `VPIN ≥ prediction.vpin.high` (0,35).
- VPIN = 0 (aquecendo) nunca bloqueia.
- Motivo: `VPIN=<valor>`.
- Validação: `prediction.vpin.high ∈ (0, 1]`.

### 7.2 Order book: `OrderBookEntryGuard` (`prediction.orderbook.filter.enabled=false`)

- Imbalance `null` (sem dado) nunca bloqueia.
- BUY bloqueado se `bid share < prediction.orderbook.buy.min` (0,35).
- SELL bloqueado se `bid share > prediction.orderbook.sell.max` (0,65).
- Validação: `buy.min < sell.max`.
- **Existe só ao vivo**: `BacktestRunner` não recebe order book e usa apenas o guarda de VPIN.

## 8. Regime de mercado

### 8.1 Classificação (`MarketRegimeClassifier`), avaliada em ordem

| # | Condição | Regime |
| :--- | :--- | :--- |
| 1 | `ADX ≤ 0` | `UNKNOWN` |
| 2 | `0 < bbWidth < squeeze.threshold` (0,5) | `SQUEEZE` |
| 3 | `ADX < adx.trend.min` (20) | `RANGE` |
| 4 | `ADX < adx.trend.strong` (25) | `TRANSITION` |
| 5 | `+DI > −DI` e `emaSlope ≥ 0` | `TREND_UP` |
| 6 | `+DI < −DI` e `emaSlope ≤ 0` | `TREND_DOWN` |
| 7 | demais casos (DI e inclinação divergem, ou +DI = −DI) | `TRANSITION` |

Validação: `adx.trend.min ≤ adx.trend.strong`.

### 8.2 Gating (`prediction.regime.gating.enabled=false`)

| Regime | Famílias desligadas |
| :--- | :--- |
| `TREND_UP`, `TREND_DOWN` | MEAN_REVERSION (RSI, SMA, MFI): só o MACD vota |
| `RANGE` | TREND (MACD) |
| `SQUEEZE`, `TRANSITION`, `UNKNOWN` | nenhuma |

Com o gating ligado, em tendência só o MACD vota: um MACD fraco (±0,3) sozinho já passa do limiar de 0,28. O número de entradas muda muito, por isso a propriedade vem desligada.

## 9. Texto `reason`

Formato montado em ordem:

```text
regime=TREND_UP; RSI(210)=0.00; SMA750-Distance=off; MACD=0.70; MFI(210)=-0.30;
sum=0.40; avg=0.133; ATR-Volatility=0.10; Volatility-Ratio=0.00; Regime-ADX+BBWidth=0.00;
filterAvg=0.033;  [candidate=BUY, need=1/2 confirms] [new entries blocked: VPIN=0.41]
```

- Os scores dos filtros só aparecem quando o sinal final ≠ HOLD.
- Os nomes das regras usam os períodos de `Config` também no backtest, mesmo com outros parâmetros na requisição.
