# Métricas e KPIs de Desempenho

Todos os KPIs calculados pelo sistema, com fórmula, unidade e ressalvas. Há quatro calculadores independentes que **não compartilham código** e dão números diferentes para a mesma lista de trades:

| # | Classe | Onde aparece |
| :--- | :--- | :--- |
| 1 | `backtest.BacktestReport` | `GET /api/backtest` → `report`; tela `backtest.html` |
| 2 | `dashboard.DashboardState.stats()` | `GET /api/stats`; resumo do dashboard |
| 3 | Dashboard (JavaScript) | Curva de patrimônio e tabela de trades |
| 4 | `trading.TestnetValidationReport` | Só por código (`PositionManager.getValidationReport()`) |

Mais o `PortfolioManager` (drawdown de saldo real) e as métricas de sinal e operação.

---

## 1. Relatório de backtest (`BacktestReport`)

Base: lista de `Trade` fechados. P&L de cada trade **por 1 unidade do ativo** (USDT/BTC).

```text
comissão(t) = (entrada + saída) × commissionRate
P&L líquido(t) = P&L(t) − comissão(t)
vencedor(t) ⇔ P&L líquido(t) > 0
```

| KPI (JSON) | Fórmula | Unidade | Ressalva |
| :--- | :--- | :--- | :--- |
| `totalTrades` | nº de trades | — | Inclui o trade fechado à força no fim da janela |
| `winTrades` | nº com P&L líquido > 0 | — | Líquido de comissão |
| `loseTrades` | `total − win` | — | P&L líquido = 0 conta como perdedor |
| `winRate` | `win / total × 100` (4 casas antes do ×100) | % | |
| `totalPnL` | `Σ P&L líquido` | USDT por 1 BTC | |
| `averagePnL` | `totalPnL / total` | USDT por 1 BTC | |
| `returnPercent` | `totalPnL / capitalInicial × 100` | % | ⚠ **Mistura unidades** (A5): P&L por 1 BTC ÷ 100 USDT. Sem significado |
| `profitFactor` | `Σ P&L líquido dos vencedores / Σ \|P&L líquido\| dos perdedores` | razão | Sem perdas: 999 se houve lucro, senão 0 |
| `maxDrawdown` | pico − vale da curva `capital + Σ P&L líquido`, ÷ pico × 100 | % | ⚠ Mesma mistura de unidades (A5) |
| `sharpeRatio` | `média(P&L líquido) / desvio-padrão populacional(P&L líquido)` | por trade | Não anualizado, taxa livre de risco 0; 0 se < 2 trades |
| `averageBarsPerTrade` | `Σ barCount / total` | candles | `barCount` começa em 1 |

Interpretação recomendada enquanto A5 não é corrigido:

- **Profit factor > 1** e **win rate** são comparáveis entre execuções.
- **Total P&L por BTC** mostra direção e ordem de grandeza.
- Retorno e drawdown em % **não devem** orientar decisões.

Campos de contexto da resposta: `candleCount`, `rangeStart`, `rangeEnd`, `params`, `derivativesLoaded` (algum dado de derivativos foi carregado) e `sizeSplitCandles` (candles com divisão por tamanho).

## 2. Estatísticas do dashboard (`DashboardState.Stats`)

Base: `PositionManager.getClosedPositions()` (restauradas do banco + da sessão). P&L por unidade, **sem comissão**.

| KPI | Fórmula | Ressalva |
| :--- | :--- | :--- |
| `totalTrades` | nº de posições fechadas | Fechamentos por falha de ordem (P&L 0) entram na conta |
| `winningTrades` | nº com P&L > 0 | |
| `totalPnl` | `Σ P&L` | USDT por 1 BTC, bruto |
| `sharpe` | `média(P&L) / σ populacional(P&L)` | 0 com < 2 trades ou variância 0 |
| `maxDrawdown` | curva começa em **0**; `(pico − vale) / pico × 100` | ⚠ O pico é de P&L acumulado, não de patrimônio. Nunca lucrou ⇒ 0% mesmo com perdas |

## 3. Métricas visuais do dashboard (JavaScript)

| Métrica | Cálculo |
| :--- | :--- |
| Curva de patrimônio | Soma acumulada de `pnL` das posições fechadas, em ordem |
| Cor da curva | Verde se o acumulado final ≥ 0 |
| P&L da posição aberta | `pnL` e `pnLPercent` do backend (sinal invertido para SELL, M11) |
| Latência do feed | `receiptTimestamp − eventTimestamp` do último tick (ms) |
| Confiança exibida | `confidence × 100` |

## 4. Relatório de validação em testnet

`TestnetValidationReport` sobre posições fechadas.

| KPI | Fórmula |
| :--- | :--- |
| `totalTrades`, `winTrades`, `loseTrades`, `winRate` | Como no dashboard (bruto) |
| `totalPnL` | `Σ P&L` por unidade |
| `totalNotionalPnL` | `Σ P&L × quantity`: única métrica em USDT reais. Fica 0 enquanto `quantity` for zerada (C1/C2) |
| `averagePnL` | `totalPnL / total` |
| `incompleteFillCount` | posições com `targetQuantity > 0` e `quantity < targetQuantity` |
| `exitReasonBreakdown` | contagem por `exitReason` (reversões aparecem como `MANUAL_CLOSE`, M13) |
| `averageHoldingDuration` | média de `exitTime − entryTime` (s) |
| `meetsMinimumTradeCount(n)` | `total ≥ n` |
| `allFillsConfirmed()` | `incompleteFillCount == 0` |

## 5. Portfólio real (`PortfolioManager`)

| KPI | Fórmula |
| :--- | :--- |
| `calculateDrawdownPercent` | `(capitalInicial − saldoUSDT) / capitalInicial × 100` (4 casas antes do ×100) |
| `getTotalPnL` | `saldoUSDT − capitalInicial` |
| `getTotalPnLPercent` | `getTotalPnL / capitalInicial × 100` |
| `canTrade` | falso após `drawdown ≥ max`; volta a verdadeiro com `drawdown < 0,8 × max` |

⚠ Considera só USDT, não o BTC em carteira (M8).

## 6. Métricas do sinal

| Métrica | Fórmula | Faixa |
| :--- | :--- | :--- |
| `avg` (no `reason`) | média dos scores das regras votantes | [−1, 1] |
| `confidence` | `min(\|avg\|, 1)` | [0, 1] |
| `probabilityUp` | `1 / (1 + e^{−2·avg})` | [0,119; 0,881] com \|avg\| ≤ 1 |
| `probabilityDown` | `1 − probabilityUp` | idem |
| `filterAvg` | média dos 3 filtros | [−0,3; 0,1] na prática |
| `entryAllowed` | `filterAvg ≥ 0` e nenhum guarda bloqueia | booleano |

`probabilityUp` é **monotônica em `avg`**: não acrescenta informação, só muda a escala.

## 7. Métricas operacionais (só em log)

| Métrica | Onde |
| :--- | :--- |
| Eventos descartados (fila cheia) | `DatabaseWriter` WARN |
| Eventos pendentes no shutdown | `DatabaseWriter` INFO/ERROR |
| Estado do feed (stale, desconectado) | `ConnectivityGuard` a cada 15 s |
| Falhas e recuperação de polling | `DerivativesPoller`, `OrderBookPoller` (só na transição) |
| Saldo e drawdown após cada ordem | `PortfolioManager` INFO |
| Candles duplicados ignorados | `DatabaseWriter` DEBUG |
