# Indicadores Técnicos Clássicos

Fórmulas **como implementadas** em `indicator/*` e `feature/FeatureExtractor`. Todos são incrementais (um `update` por candle), em `BigDecimal`, normalmente com 8 casas e `HALF_EVEN`.

Os períodos padrão são os clássicos de 15m **multiplicados por 15** para candles de 1m: cobrem a mesma janela de tempo e são recalculados a cada minuto. **Não foram calibrados** para 1m, com exceção dos limites de ATR% e do limiar de entrada.

Convenção de aquecimento: enquanto um indicador não tem histórico suficiente, o `FeatureVector` recebe **0** (ou **50** para RSI e MFI). As regras tratam esses valores como "sem opinião".

| Indicador | Propriedade | Padrão | Janela real | Candles até o 1º valor |
| :--- | :--- | ---: | :--- | ---: |
| SMA | `indicator.sma.period` | 750 | 12,5 h | 750 |
| EMA | `indicator.ema.period` | 390 | 6,5 h | 1 (semente) |
| RSI | `indicator.rsi.period` | 210 | 3,5 h | 211 |
| ATR | `indicator.atr.period` | 210 | 3,5 h | 210 |
| MACD | `indicator.macd.{fast,slow,signal}.period` | 180/390/135 | 3 h / 6,5 h / 2,25 h | 1 |
| ADX, +DI, −DI | `indicator.adx.period` | 210 | 3,5 h | ≈ 420 |
| Bollinger | `indicator.bollinger.period`, `.stddev` | 300, 2,0 | 5 h | 300 |
| VWAP | `indicator.vwap.anchor`, `.rolling.periods` | daily, 300 | sessão UTC | 1 (daily) / 300 (rolling) |
| MFI | `indicator.mfi.period` | 210 | 3,5 h | 211 |
| Donchian | `indicator.donchian.period` | 300 | 5 h | 300 |
| Inclinação da EMA | `indicator.ema.slope.periods` | 15 | 15 min | 16 |

---

## 1. SMA: Média Móvel Simples (`SmaIncremental`)

$$SMA_t = \frac{1}{p}\sum_{i=t-p+1}^{t} close_i$$

- Soma corrente: soma o novo valor e subtrai o que sai da janela (exato em `BigDecimal`).
- Vazio até `p` valores.
- **Feature:** `smaDistance = (close − SMA) / close × 100`; 0 se a SMA ainda não existe.
- **Uso:** `SmaMomentumRule`.

## 2. EMA: Média Móvel Exponencial (`Ema`)

$$\alpha = \frac{2}{n+1} \quad(\text{8 casas}), \qquad EMA_1 = close_1, \qquad EMA_t = \alpha \cdot close_t + (1-\alpha)\cdot EMA_{t-1}$$

- Semente = primeiro preço (não a SMA dos n primeiros). O viés inicial some com o aquecimento: o peso da semente após 1000 candles com n = 390 é ≈ 0,6%.
- **Features:**
  - `emaDistance = (close − EMA) / close × 100`
  - `emaSlope = (EMA_t − EMA_{t−k}) / EMA_{t−k} × 100`, com k = `indicator.ema.slope.periods`; 0 até existirem k+1 valores.
- **Uso:** `emaSlope` no `MarketRegimeClassifier` (só o sinal).

## 3. RSI: Índice de Força Relativa (`Rsi`)

Variante com **médias simples** (RSI de Cutler), **não** a suavização de Wilder. É uma escolha deliberada, pela coerência com ATR, ADX e MFI.

$$\Delta_i = close_i - close_{i-1}$$
$$G = \frac{1}{n}\sum \max(\Delta_i, 0), \qquad L = \frac{1}{n}\sum \max(-\Delta_i, 0) \quad(\text{últimos } n\ \Delta)$$
$$RSI = \begin{cases}100 & L = 0\\ 100 - \dfrac{100}{1 + G/L} & \text{caso contrário}\end{cases}$$

- Δ = 0 conta como ganho de 0 (entra na contagem).
- Vazio até n deltas (n+1 candles); o feature usa **50** enquanto isso.
- **Feature:** `rsiValue` ∈ [0, 100]. **Uso:** `RsiRule`.

## 4. ATR: Average True Range (`AtrIndicator`)

$$TR_t = \max\big(high_t - low_t,\ |high_t - close_{t-1}|,\ |low_t - close_{t-1}|\big), \qquad TR_1 = high_1 - low_1$$
$$ATR_t = SMA_p(TR)$$

- Média simples, não Wilder.
- **Features:** `atrValue` (em USDT) e `atrPercent = ATR / close × 100`.
- **Uso:** `AtrRule` (ATR%), `MacdRule` (normaliza o histograma), `Absorption` (movimento permitido).
- Distribuição medida em 90 dias de BTCUSDT 1m com ATR(210): p25 ≈ 0,023%, p75 ≈ 0,060%, p95 ≈ 0,119%. Esses são os limites da `AtrRule`.

## 5. MACD (`MacdIndicator`)

$$MACD = EMA_{fast}(close) - EMA_{slow}(close)$$
$$Signal = EMA_{signal}(MACD), \qquad Histograma = MACD - Signal$$

- Sempre devolve valor (EMAs com semente no primeiro preço). No 1º candle MACD = 0.
- **Features:** `macdValue`, `macdSignal`. O histograma é recalculado na regra.
- **Uso:** `MacdRule` com `|hist| / ATR` contra `prediction.macd.histogram.strong.atr.ratio`.

## 6. ADX, +DI e −DI (`AdxIndicator`)

Suavização por **média simples** em todas as etapas.

$$upMove = high_t - high_{t-1}, \qquad downMove = low_{t-1} - low_t$$
$$+DM = \begin{cases} upMove & upMove > downMove \text{ e } upMove > 0\\ 0\end{cases} \qquad -DM = \begin{cases} downMove & downMove > upMove \text{ e } downMove > 0\\ 0\end{cases}$$
$$\overline{TR} = SMA_p(TR), \quad +DI = 100\cdot\frac{SMA_p(+DM)}{\overline{TR}}, \quad -DI = 100\cdot\frac{SMA_p(-DM)}{\overline{TR}}$$
$$DX = 100\cdot\frac{|{+DI} - {-DI}|}{{+DI} + {-DI}}, \qquad ADX = SMA_p(DX)$$

- O 1º candle só serve de semente. `TR = 0` ⇒ DI = 0; `+DI + −DI = 0` ⇒ DX = 0.
- O primeiro ADX sai após ≈ 2p candles; até lá `adx = plusDi = minusDi = 0`.
- Valores diferem um pouco de um ADX de Wilder com o mesmo período.
- **Uso:** `AdxRegimeRule` (ADX < 20 veta) e `MarketRegimeClassifier` (ADX, +DI, −DI).

## 7. Bandas de Bollinger (`BollingerBands`)

$$middle = SMA_p(close), \qquad \sigma = \sqrt{\frac{1}{p}\sum (close_i - middle)^2}\ \ (\text{populacional})$$
$$upper = middle + k\sigma, \qquad lower = middle - k\sigma$$
$$width = \frac{upper - lower}{middle}\times 100, \qquad \%B = \frac{close - lower}{upper - lower}$$

- `%B = 0,5` quando as bandas colapsam (σ = 0).
- Com k = 2: `width = 4σ / preço × 100`. Em 300 candles de 1m, BTCUSDT costuma ficar em 1,2–2,0.
- **Features:** `bbWidth` (regime), `bbPercentB` (contexto; não vota).
- **Uso:** `bbWidth < 0,5` ⇒ squeeze (veto e regime `SQUEEZE`). O limiar 0,5 foi **derivado, não medido**.

## 8. VWAP (`Vwap`)

$$TP = \frac{high + low + close}{3}, \qquad VWAP = \frac{\sum TP_i \cdot volume_i}{\sum volume_i}$$

| Âncora | Regra |
| :--- | :--- |
| `DAILY` (padrão ao vivo) | Zera quando muda a data UTC de `closeTime`. Vale desde o 1º candle |
| `ROLLING` | Janela deslizante de `indicator.vwap.rolling.periods` candles. Vazio até encher |

- Volume acumulado 0 ⇒ VWAP = TP do candle.
- Valor inválido na propriedade ⇒ `DAILY`.
- **Features:** `vwap`, `vwapDistance = (close − VWAP) / VWAP × 100` (sobre o VWAP, **não** sobre o close). Contexto; não vota.

> Os candles ao vivo têm `closeTime` = HH:MM:00.000 do minuto seguinte. O último candle do dia (23:59) cai na sessão seguinte ao vivo, mas na mesma sessão em backtest (AUDITORIA M2).

## 9. MFI: Money Flow Index (`MfiIndicator`)

$$TP_t = \frac{high+low+close}{3}, \qquad RMF_t = TP_t \cdot volume_t$$
$$PF = \sum_{TP_t > TP_{t-1}} RMF_t, \qquad NF = \sum_{TP_t < TP_{t-1}} RMF_t \quad(\text{últimos } p)$$
$$MFI = \begin{cases} 100 & NF = 0,\ PF > 0\\ 50 & NF = 0,\ PF = 0\\ 100 - \dfrac{100}{1 + PF/NF} & \text{caso contrário}\end{cases}$$

- TP igual ao anterior não conta em nenhum lado.
- 50 durante o aquecimento (p+1 candles).
- **Feature:** `flow.mfi`. **Uso:** `MfiRule` (única feature de volume que vota).

## 10. Canal de Donchian (`DonchianChannel`)

$$upper = \max_{p}(high), \qquad lower = \min_{p}(low) \quad(\text{inclui o candle atual})$$
$$position = \frac{close - lower}{upper - lower} \in [0,1] \quad(0{,}5 \text{ se } upper = lower)$$

- **Features:** `donchianUpper`, `donchianLower`, `donchianPosition`. Contexto; não vota.

## 11. Features básicas do candle (`CoreFeatures`)

| Feature | Fórmula | Observação |
| :--- | :--- | :--- |
| `returnPct1m` | `(close − open) / open × 100` | Retorno intra-candle |
| `volatility5m` | desvio-padrão populacional × 100 dos retornos simples dos últimos 75 closes | Nome herdado; hoje são 75 candles (75 min) |
| `volatility20m` | idem com 300 closes | **Sempre 0**: buffer de 100 candles (AUDITORIA A4) |
| `volumeRatio` | `volume / média(volume, 300)` | **Sempre 1** pelo mesmo motivo |
| `highLowRatio` | `(high − low) / low × 100` | Amplitude % |
| `closePosition` | `(close − low) / (high − low)` | 0 se high = low |
| `hourOfDay` | hora UTC de `closeTime` | 0–23 |
| `dayOfWeek` | dia ISO de `closeTime` | 1 = segunda … 7 = domingo |

A raiz quadrada da volatilidade usa Newton-Raphson com até 10 iterações e 10 casas.

## 12. Onde cada indicador entra na decisão

| Indicador | Vota no score | Filtro (veto) | Regime | Guarda | Só informativo |
| :--- | :---: | :---: | :---: | :---: | :---: |
| RSI | ✓ | | | | |
| SMA (distância) | ✓ | | | | |
| MACD (+ ATR) | ✓ | | | | |
| MFI | ✓ | | | | |
| ATR% | | ✓ | | | |
| Razão de volatilidade | | ✓ (inativo) | | | |
| ADX | | ✓ | ✓ | | |
| +DI / −DI, inclinação da EMA | | | ✓ | | |
| Largura de Bollinger | | ✓ | ✓ | | |
| %B, VWAP, Donchian, EMA distance | | | | | ✓ |
