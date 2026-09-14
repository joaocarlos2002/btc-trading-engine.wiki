# Regras de Negócio: Backtest

Simulação sob demanda da estratégia sobre histórico real. Código: `dashboard/DashboardController#backtest`, `backtest/*`.

## 1. Entrada (`GET /api/backtest`)

| Regra | Valor |
| :--- | :--- |
| Janela | `days` (padrão 30), limitado a **[1, 180]** |
| Símbolo e intervalo | Sempre `market.symbol` e `market.binance.interval` da configuração |
| Fonte dos candles | **Mainnet** `api.binance.com/api/v3/klines`, independente de `binance.rest.url` |
| Paginação | Páginas de 1000 para trás via `endTime`, com pausa de 120 ms entre páginas |
| Recorte | Descarta candles com `openTime < agora − days` e candles ainda abertos |
| Cache | Em memória por `(symbol, interval, days)` durante **5 min** |
| Parâmetros | Qualquer campo de `BacktestParams` por query string; ausente ⇒ valor de `Config` |
| Capital inicial | `trading.initial.capital.usdt` (100), **não** configurável pela requisição |
| Validação dos parâmetros | **Nenhuma** além dos tipos (ver AUDITORIA M10) |

Opcional `sizeSplit=true`: substitui o fluxo `KLINE` de cada candle pelo fluxo `TRADES` reconstruído dos dumps de aggTrades. Candles sem dump mantêm `KLINE`. Uma falha geral devolve os candles originais.

Derivativos (com `derivatives.enabled`):

- Klines USD-M da mesma janela → basis.
- Funding de `primeiro openTime − 8 h` até o último `closeTime`.
- Dumps de métricas desde `primeiro openTime − 60 min` → OI e long/short.
- Cada fonte falha isoladamente, e o backtest segue com o que carregou.

## 2. Pipeline

```text
para cada candle (em ordem):
    currentCandle = candle
    FeatureExtractor.onEvent(candle)
        → RuleBasedPredictor.onEvent(features)
            → BacktestEngine.processPrediction(prediction, currentCandle)
engine.finalize(close do último candle, closeTime do último candle)
BacktestReport(trades fechados, capital, comissão)
```

- **Não há aquecimento separado:** os primeiros candles da janela aquecem os indicadores e já podem gerar sinais com indicadores parciais (ex.: SMA750 = 0 nos primeiros 750 candles, que dá distância 0 e score neutro).
- O preditor é montado com as regras e filtros da versão ao vivo, `MarketRegimeClassifier` e gating dos parâmetros, e **só o guarda de VPIN** (sem order book).

## 3. Regras do `BacktestEngine`

Ordem por candle:

```text
se há trade aberto: barCount++
se há trade aberto:
    preço de risco = findRiskExitPrice(trade, candle)
    se existe  → fecha ao preço de risco, marca closedByRisk
    senão se reversão (BUY aberto + SELL, ou SELL aberto + BUY) → fecha ao close do candle
se NÃO closedByRisk e não há trade aberto e entryAllowed:
    sinal BUY  → abre BUY  ao close do candle
    sinal SELL → abre SELL ao close do candle
```

### 3.1 Alvo e stop intra-candle

```text
BUY : stop = entrada × (1 − stop%)   alvo = entrada × (1 + alvo%)
      low ≤ stop  → sai no STOP (prioridade)
      high ≥ alvo → sai no ALVO
SELL: stop = entrada × (1 + stop%)   alvo = entrada × (1 − alvo%)
      high ≥ stop → sai no STOP (prioridade)
      low ≤ alvo  → sai no ALVO
```

- Se alvo e stop cabem no mesmo candle, **o stop vence** (pessimista).
- A saída é no preço exato do nível, sem slippage nem gap.
- Com `targetPercent ≤ 0` ou `stopLossPercent ≤ 0`, não há saída por risco.
- O risco só é avaliado a partir do candle **seguinte** ao da entrada.

### 3.2 Fim da janela

Um trade ainda aberto é fechado no close do último candle.

### 3.3 Trade

```text
P&L  (BUY)  = saída − entrada          (por 1 unidade do ativo)
P&L  (SELL) = entrada − saída
P&L% = P&L / entrada × 100
barCount começa em 1 e soma 1 por candle processado com o trade aberto
```

### 3.4 Comissão

`comissão = (entrada + saída) × commissionRate` (0,001 = 0,1% por lado), aplicada no relatório por unidade do ativo.

## 4. Diferenças em relação ao ao vivo

| Aspecto | Ao vivo (`PositionManager`) | Backtest (`BacktestEngine`) |
| :--- | :--- | :--- |
| Alvo/stop | A cada tick, ao preço do tick | High/low do candle, preço exato, stop primeiro |
| Entrada no candle da saída por risco | Não (retorna) | Não (`closedByRisk`) |
| Entrada no candle da reversão | Sim | Sim |
| Drawdown do portfólio | Bloqueia em modo real | Não existe |
| Conectividade | Bloqueia entradas | Não existe |
| Guarda de order book | Sim (se ligado) | Não (sem dado) |
| Comissão | Não modelada | 0,1% por lado |
| Tamanho da posição | 50% do USDT (real) ou nenhum (simulação) | 1 unidade do ativo |
| `closeTime` dos candles | `open + interval` | `open + interval − 1 ms` |
| Fluxo | `TRADES` (lado + tamanho) | `KLINE` (só lado), ou `TRADES` com `sizeSplit` |
| Open interest | Instantâneo | Soma de 5 min, publicada 5 min depois |
| Aquecimento | 1000 candles antes do ao vivo | Início da própria janela |
| SELL | Short simulado; em spot real não funciona | Short simulado |

## 5. Resposta

```json
{
  "symbol": "BTCUSDT",
  "interval": "1m",
  "requestedDays": 30,
  "candleCount": 43200,
  "rangeStart": "…",
  "rangeEnd": "…",
  "params": { "…todos os BacktestParams…" },
  "derivativesLoaded": true,
  "sizeSplitCandles": 0,
  "report": { "totalTrades": 0, "winRate": 0, "…": "…" }
}
```

Erros: `400` sem candles; `500` com `{"error": "Backtest failed: <mensagem>"}`.

## 6. Classe `BacktestValidator`

Contém verificações de vazamento de dados, custos, sanidade dos trades, divisão treino/teste, drawdown, win rate e Sharpe, mas **não é chamada** por nenhum fluxo.
