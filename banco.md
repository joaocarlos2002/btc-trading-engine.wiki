# Banco de Dados

PostgreSQL 16, acessado por JDBC puro com pool HikariCP (`persistence/DataSourceManager`). Não há ORM nem ferramenta de migração.

## 1. Criação do schema

| Origem | Tabelas | Quando |
| :--- | :--- | :--- |
| `src/main/resources/db-schema.sql` via `DatabaseInitializer` | `candles`, `ticks`, `derivatives_snapshots`, `order_book_snapshots` | Partida, antes de tudo |
| `TradeJournal.createTableIfNotExists` | `trades` | Partida |
| `TradeJournal.createExecutionLogTableIfNotExists` | `execution_log` | Partida (falha só é logada) |

Regras do inicializador:

- Remove linhas que **começam** com `--` e divide o script em `;`.
- Por isso não aceita blocos `DO $$ … $$` nem `;` dentro de strings. A deduplicação usa `CREATE UNIQUE INDEX IF NOT EXISTS` em vez de `ADD CONSTRAINT`.
- Tudo é idempotente (`IF NOT EXISTS`, `ADD COLUMN IF NOT EXISTS`).

## 2. Diagrama

```mermaid
erDiagram
    candles {
        bigserial id PK
        varchar symbol
        bigint open_time_ms
        bigint close_time_ms
        numeric open
        numeric high
        numeric low
        numeric close
        numeric volume
        int tick_count
        numeric taker_buy_volume
        numeric large_buy_volume
        numeric large_sell_volume
        varchar flow_source
        timestamptz created_at
    }
    ticks {
        bigserial id PK
        varchar symbol
        bigint time_ms
        numeric price
        numeric quantity
        varchar aggressor_side
        timestamptz created_at
    }
    derivatives_snapshots {
        bigserial id PK
        varchar symbol
        bigint time_ms
        numeric open_interest
        numeric long_short_ratio
        numeric funding_rate
        timestamptz created_at
    }
    order_book_snapshots {
        bigserial id PK
        varchar symbol
        bigint time_ms
        int levels
        numeric bid_volume
        numeric ask_volume
        timestamptz created_at
    }
    trades {
        bigserial id PK
        varchar position_id UK
        varchar symbol
        varchar signal
        numeric entry_price
        timestamptz entry_time
        numeric exit_price
        timestamptz exit_time
        varchar exit_reason
        numeric pnl
        numeric pnl_percent
        numeric target_percent
        numeric stop_loss_percent
        timestamptz created_at
    }
    execution_log {
        bigserial id PK
        varchar position_id
        varchar symbol
        varchar action
        varchar signal
        numeric price
        timestamptz event_time
        numeric value
        timestamptz created_at
    }
    trades ||--o{ execution_log : "position_id (lógico, sem FK)"
```

## 3. Tabelas

### 3.1 `candles`

Candles agregados ao vivo (as klines do aquecimento **não** são gravadas).

| Coluna | Tipo | Nulo | Significado |
| :--- | :--- | :---: | :--- |
| `symbol` | VARCHAR(20) | não | `BTCUSDT` |
| `open_time_ms` / `close_time_ms` | BIGINT | não | Época em ms. Ao vivo, `close = open + intervalo` |
| `open`, `high`, `low`, `close`, `volume` | NUMERIC(20,8) | não | OHLCV; volume na moeda base |
| `tick_count` | INTEGER | não | Nº de aggTrades |
| `taker_buy_volume` | NUMERIC(20,8) | sim | Volume de compra agressiva; `NULL` sem dado de lado |
| `large_buy_volume`, `large_sell_volume` | NUMERIC(20,8) | sim | Só com `flow_source = 'TRADES'` |
| `flow_source` | VARCHAR(10) | sim | `KLINE`, `TRADES` ou `NULL` (sem fluxo) |

Índices:

- `idx_candles_symbol_time (symbol, close_time_ms DESC)`
- `idx_candles_close_time (close_time_ms DESC)`
- **`uq_candles_symbol_open_time UNIQUE (symbol, open_time_ms)`**, alvo do `ON CONFLICT DO NOTHING`

Volume de venda agressiva: `volume − taker_buy_volume`.

### 3.2 `ticks`

Cada aggTrade recebido.

| Coluna | Tipo | Significado |
| :--- | :--- | :--- |
| `time_ms` | BIGINT | Horário do negócio na corretora |
| `price`, `quantity` | NUMERIC(20,8) | |
| `aggressor_side` | VARCHAR(7) | `BUY`, `SELL` ou `NULL` |

Índices: `idx_ticks_symbol_time`, `idx_ticks_time`. **Sem chave única e sem retenção**: na Mainnet BTCUSDT são milhões de linhas por dia (AUDITORIA M12).

### 3.3 `derivatives_snapshots`

Uma linha por poll de 60 s em que ao menos um valor veio.

| Coluna | Tipo | Significado |
| :--- | :--- | :--- |
| `time_ms` | BIGINT | **Horário de recebimento pelo bot** (evita lookahead no replay) |
| `open_interest` | NUMERIC(28,8) | BTC; `NULL` se a chamada falhou |
| `long_short_ratio` | NUMERIC(20,8) | idem |
| `funding_rate` | NUMERIC(20,10) | Última taxa liquidada |

Índice: `idx_derivatives_symbol_time`.

### 3.4 `order_book_snapshots`

Uma linha por poll de 5 s (~17.280/dia).

| Coluna | Tipo | Significado |
| :--- | :--- | :--- |
| `time_ms` | BIGINT | Horário da requisição |
| `levels` | INTEGER | Nº de níveis de bid retornados |
| `bid_volume`, `ask_volume` | NUMERIC(28,8) | Soma das quantidades |

Índice: `idx_order_book_symbol_time`. Imbalance: `bid_volume / (bid_volume + ask_volume)`.

### 3.5 `trades`

Posições (simuladas ou reais), gravadas com upsert por `position_id`.

| Coluna | Tipo | Significado |
| :--- | :--- | :--- |
| `position_id` | VARCHAR(50) UNIQUE | `POS_n` ou `BINANCE_<orderId>` |
| `signal` | VARCHAR(10) | `BUY` / `SELL` |
| `entry_price`, `entry_time` | | Entrada |
| `exit_price`, `exit_time`, `exit_reason` | | `NULL` enquanto aberta. `exit_time IS NULL` ⇒ aberta |
| `pnl` | NUMERIC(20,8) | Por unidade do ativo, bruto |
| `pnl_percent` | NUMERIC(10,6) | % |
| `target_percent`, `stop_loss_percent` | NUMERIC(10,6) | Configuração da abertura |

Índices: `idx_trades_symbol`, `idx_trades_entry_time`, `idx_trades_status (exit_time)`.

O upsert atualiza `entry_price`, `exit_*` e `pnl*`. **Não há coluna de quantidade, taxa, ID de ordem nem modo** (simulação ou real), então não dá para distinguir trades reais de simulados nem recuperar a quantidade (AUDITORIA C2).

### 3.6 `execution_log`

Eventos de entrada e saída (só inserção).

| Coluna | Significado |
| :--- | :--- |
| `action` | `ENTRY` ou `EXIT` |
| `price` | Preço do evento |
| `event_time` | Horário do candle ou tick |
| `value` | `ENTRY`: confiança do sinal [0,1] (0 no manual). `EXIT`: P&L por unidade |

Índices: `idx_exec_position`, `idx_exec_time`.

## 4. Escritores e leitores

| Componente | Tabela | Modo | Thread |
| :--- | :--- | :--- | :--- |
| `DatabaseWriter` | `candles`, `ticks` | Assíncrono, lotes de 100, fila de 10k | `DatabaseWriter` |
| `DerivativesSnapshotWriter` | `derivatives_snapshots` | Síncrono, 1 conexão por linha | `DerivativesPoller` |
| `OrderBookSnapshotWriter` | `order_book_snapshots` | Síncrono | `OrderBookPoller` |
| `TradeJournal.recordTrade` | `trades` | Síncrono, dentro do lock do `PositionManager` | Evento (tick, candle, HTTP) |
| `TradeJournal.recordExecutionLog` | `execution_log` | Síncrono | idem |
| `DatabaseCandleReader` | `candles` (leitura, até 5000) | Fallback do aquecimento | `main` |
| `TradeJournal.load*` | `trades` (leitura) | Partida | `main` |

Pool: `db.pool.size` (10), `db.pool.idle.timeout.ms` (5 min), `db.pool.max.lifetime.ms` (30 min), nome `btc-trading-engineBTCPool`.

## 5. Consultas úteis

```sql
-- Duplicatas antes de criar o índice único
SELECT symbol, open_time_ms, COUNT(*) FROM candles GROUP BY 1,2 HAVING COUNT(*) > 1;

-- Remove duplicatas mantendo a linha mais antiga
DELETE FROM candles a USING candles b
 WHERE a.symbol = b.symbol AND a.open_time_ms = b.open_time_ms AND a.id > b.id;

-- Desempenho por motivo de saída
SELECT exit_reason, COUNT(*), ROUND(AVG(pnl_percent), 4) AS avg_pct,
       SUM(CASE WHEN pnl > 0 THEN 1 ELSE 0 END)::float / COUNT(*) AS win_rate
  FROM trades WHERE exit_time IS NOT NULL GROUP BY exit_reason;

-- Imbalance médio do book por minuto
SELECT (time_ms / 60000) * 60000 AS minute_ms,
       AVG(bid_volume / NULLIF(bid_volume + ask_volume, 0)) AS imbalance
  FROM order_book_snapshots WHERE symbol = 'BTCUSDT'
 GROUP BY 1 ORDER BY 1 DESC LIMIT 60;

-- Recalcular volume de negócios grandes com outro limite (ex.: 250 mil USDT)
SELECT (time_ms / 60000) * 60000 AS minute_ms,
       SUM(quantity) FILTER (WHERE aggressor_side = 'BUY'  AND price * quantity >= 250000) AS large_buy,
       SUM(quantity) FILTER (WHERE aggressor_side = 'SELL' AND price * quantity >= 250000) AS large_sell
  FROM ticks WHERE symbol = 'BTCUSDT' AND time_ms > (EXTRACT(EPOCH FROM now()) * 1000 - 86400000)
 GROUP BY 1 ORDER BY 1;

-- Tamanho das tabelas
SELECT relname, pg_size_pretty(pg_total_relation_size(relid))
  FROM pg_catalog.pg_statio_user_tables ORDER BY pg_total_relation_size(relid) DESC;
```
