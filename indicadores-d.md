# Indicadores de Fluxo, Derivativos e Price Action

Features das fases mais recentes do projeto (issues #6, #10, #11, #12, #13, #51, #53, #54). **Nenhuma delas vota no score.** VPIN e order book atuam como guardas desligadas; as demais são informativas. Todos os limites estão marcados no código como **não calibrados**.

Convenção de ausência:

- Grupos `flow` (exceto order book) e `priceAction`: **0** = "sem dado ou neutro".
- `flow.orderBookImbalance` e todo o grupo `deriv`: **`null`** = sem dado, porque 0 é uma leitura real.

---

## 1. Fluxo de agressão: CVD (`CumulativeVolumeDelta`)

Entrada por candle (`TradeFlow`): `takerBuy`, `takerSell`, `largeBuy`, `largeSell` (moeda base). Candles `NONE` contribuem 0 para tudo.

| Feature | Fórmula | Faixa |
| :--- | :--- | :--- |
| `volumeDelta` | `takerBuy − takerSell` do candle | base |
| `deltaRatio` | `volumeDelta / (takerBuy + takerSell)` do candle | [−1, 1] |
| `cvd` | `Σ volumeDelta` nos últimos `indicator.cvd.period` (300) candles | base |
| `cvdRatio` | `cvd / Σ(takerBuy + takerSell)` na janela | [−1, 1] |
| `largeCvd` | `Σ (largeBuy − largeSell)` na janela | base |
| `largeVolumeShare` | `Σ (largeBuy + largeSell) / Σ volume taker dos candles TRADES` na janela | [0, 1] |

- A janela é **deslizante**, não acumulada desde a partida, para não depender de quando o bot ou o backtest começou.
- Divisão por 0 ⇒ 0.
- `largeCvd` e `largeVolumeShare` exigem fluxo `TRADES`: sempre ao vivo, e no backtest só com `sizeSplit=true`.
- Limite de "negócio grande": `feature.flow.large.trade.notional` = 100.000 USDT por aggTrade (heurístico, subestima ordens que varrem níveis).

## 2. VPIN aproximado (`Vpin`)

*Volume-Synchronized Probability of Informed Trading*, aproximado pela divisão taker.

Parâmetros: `B = indicator.vpin.buckets` (50) e `c = indicator.vpin.bucket.candles` (20).

```text
para cada candle com fluxo e volume taker V > 0:
    guarda V na janela de B × c candles (1000)
    buyShare = takerBuy / V
    despeja V em baldes:
        ao abrir um balde: tamanho = c × média(V na janela)     (fixo até fechar)
        cada porção despejada: compra = porção × buyShare; venda = porção − compra
        balde cheio: imbalance = |compra − venda| / tamanho; guarda os últimos B
VPIN = média dos últimos B imbalances   (0 até existirem B baldes)
```

$$VPIN = \frac{1}{B}\sum_{k=1}^{B}\frac{|V^{buy}_k - V^{sell}_k|}{V_k}\in[0,1]$$

- Com os padrões: baldes de ~20 min e janela de ~16 h. `market.history.candles = 1000` é o mínimo para aquecer.
- **Não é uma probabilidade**, e herda todo erro da classificação comprador/vendedor.
- **Uso:** `VpinEntryGuard`, que bloqueia entradas com `VPIN ≥ 0,35` quando `prediction.vpin.filter.enabled=true`.

## 3. Absorção (`Absorption`)

Agressão forte de um lado que **não move o preço**.

```text
qualifica se:
    candle tem fluxo
    ATR > 0
    volumeRatio ≥ feature.absorption.volume.ratio.min   (1,5)
    |deltaRatio| ≥ feature.absorption.delta.min           (0,3)
e:
    move = close − open;   permitido = ATR × feature.absorption.max.move.atr (0,25)
    deltaRatio < 0 (venda agressiva) e move ≥ −permitido  → strength = −deltaRatio  (> 0, bullish)
    deltaRatio > 0 (compra agressiva) e move ≤ +permitido → strength = −deltaRatio  (< 0, bearish)
senão strength = 0
absorptionSum = Σ strength nos últimos feature.absorption.window (15) candles
```

| Feature | Faixa | Leitura |
| :--- | :--- | :--- |
| `absorption` | [−1, 1] | +0,6 = "60% de venda líquida, absorvida" (compradores passivos) |
| `absorptionSum` | soma | Pressão de absorção acumulada |

> **Inativo hoje:** `volumeRatio` vale sempre 1 (AUDITORIA A4), então a condição de volume nunca passa e `absorption` é sempre 0.

Validação: `delta.min ∈ (0, 1]`, `volume.ratio.min > 0`, `max.move.atr ≥ 0`, `window > 0`.

## 4. Imbalance do order book (`OrderBookHistory`)

$$imbalance_{snapshot} = \frac{\sum_{níveis} qtd_{bid}}{\sum qtd_{bid} + \sum qtd_{ask}}\in[0,1]$$
$$orderBookImbalance_{candle} = \text{média dos snapshots com } openTime \le t < closeTime$$

- Top `orderbook.depth.levels` (100) níveis, a cada `orderbook.poll.seconds` (5 s) ⇒ ~12 snapshots por candle de 1m.
- 0,5 = equilibrado; 1 = só bids; `null` sem snapshots.
- Só ao vivo: não existe histórico gratuito, mas cada snapshot vai para `order_book_snapshots` para formar um.
- Os 20 primeiros níveis de BTCUSDT cobriram só ~0,005% do preço em 2026-09-13. Por isso a média por candle e 100 níveis.
- **Uso:** `OrderBookEntryGuard`: BUY exige `≥ 0,35`, SELL exige `≤ 0,65`.

## 5. Derivativos (`DerivFeatures`)


| Feature | Fórmula / origem | Unidade | Leitura |
| :--- | :--- | :--- | :--- |
| `openInterest` | `/fapi/v1/openInterest` (ao vivo) ou `sum_open_interest` (backtest) | BTC (contratos) | Alavancagem em aberto |
| `fundingRate` | Última taxa **liquidada** (`/fapi/v1/fundingRate`) | fração por 8 h (0,0001 = 0,01%) | > 0: comprados pagam vendidos |
| `basisPercent` | `(close perpétuo − close spot) / close spot × 100` com o mesmo `openTime` | % | Prêmio do perpétuo |
| `openInterestChangePercent` | `(OI_t − OI_{t−60min}) / OI_{t−60min} × 100` | % | Entrada ou saída de posições |
| `longShortRatio` | `globalLongShortAccountRatio` 5m (ao vivo) ou `count_long_short_ratio` (backtest) | razão | Contas compradas / vendidas |

- Leituras de OI e long/short mais velhas que `derivatives.stale.seconds` (300 s) ⇒ `null`.
- Funding vale até 8 h + 300 s após a liquidação.
- A janela de variação do OI é configurável: `derivatives.open.interest.change.minutes`.
- Diferenças esperadas entre ao vivo e backtest: basis (preço do perpétuo com até 5 s de defasagem ao vivo contra o close final no backtest) e OI (instantâneo contra soma de 5 min).

## 6. Price action (`PriceAction` → `PriceActionFeatures`)

Parâmetros: `L = indicator.priceaction.lookback` (300) e `s = indicator.priceaction.swing.strength` (30).

### 6.1 Anatomia do candle (sem histórico)

$$range = high - low$$
$$bodyRatio = \frac{|close-open|}{range}, \quad upperWickRatio = \frac{high - \max(open,close)}{range}, \quad lowerWickRatio = \frac{\min(open,close) - low}{range}$$

As três somam 1; todas valem 0 se `range = 0`.

### 6.2 Sequência e rompimento

| Feature | Regra |
| :--- | :--- |
| `candleStreak` | +n após n candles de alta seguidos (`close > open`), −n após n de baixa; doji (`close = open`) zera |
| `previousCandleBreak` | +1 se `close > high` anterior; −1 se `close < low` anterior; 0 caso contrário (pavio não conta) |

### 6.3 Distância das máximas e mínimas recentes

Referência: os `L` candles **anteriores** ao atual (0 até existirem L).

$$recentHighDistance = \frac{close - \max(high_{L\ anteriores})}{close}\times100 \quad(>0 \Rightarrow \text{rompimento})$$
$$recentLowDistance = \frac{close - \min(low_{L\ anteriores})}{close}\times100 \quad(<0 \Rightarrow \text{perda da mínima})$$

### 6.4 Swings (pivôs)

- Janela de `2s + 1` candles; o candidato é o do meio.
- **Topo:** high estritamente maior que os `s` à esquerda e **≥** os `s` à direita. **Fundo:** simétrico com low. Empates favorecem o candle mais antigo, então topo duplo gera um pivô.
- Um pivô só é conhecido `s` candles depois de formado. Todos os campos de swing têm **atraso de s candles** de propósito, para não haver lookahead.
- Pivôs mais velhos que `L` candles são descartados.

| Feature | Regra |
| :--- | :--- |
| `swingHighTrend` | +1 se o último topo > o penúltimo; −1 se menor; 0 se igual ou desconhecido |
| `swingLowTrend` | idem para fundos |
| `marketStructure()` | +1 (topos e fundos ascendentes), −1 (descendentes), 0 caso contrário. Método derivado, não serializado |
| `supportDistance` | `(close − maior pivô abaixo do close) / close × 100` (≥ 0); 0 se não houver |
| `resistanceDistance` | `(menor pivô acima do close − close) / close × 100` (≥ 0); 0 se não houver |

Topos e fundos contam como nível nos dois sentidos: resistência rompida vira suporte.

## 7. Resumo de ativação atual

| Feature | Calculada | Afeta decisão | Validável em backtest |
| :--- | :---: | :---: | :---: |
| CVD e deltas | ✓ | ✗ | ✓ (tamanho só com `sizeSplit`) |
| VPIN | ✓ | Guarda desligada | ✓ |
| Absorção | Sempre 0 (bug A4) | ✗ | ✓ |
| Imbalance do book | ✓ (ao vivo) | Guarda desligada | ✗ |
| Derivativos | ✓ | ✗ | ✓ |
| Price action | ✓ | ✗ | ✓ |
