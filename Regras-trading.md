# Regras de Negócio: Posições, Risco e Execução

Regras do `PositionManager` e dos serviços de execução real (`trading/*`). Para o sinal que alimenta estas regras, ver [REGRAS_NEGOCIO_PREDICAO.md](REGRAS_NEGOCIO_PREDICAO.md).

> Várias regras abaixo têm defeitos conhecidos no modo real. Onde isso importa, há referência ao item de [AUDITORIA.md](AUDITORIA.md).

## 1. Modelo de posição (`Position`)

| Campo | Regra |
| :--- | :--- |
| `positionId` | `POS_<n>` com contador crescente; após reinício continua do maior id restaurado. Posições reconciliadas da Binance recebem `BINANCE_<orderId>` |
| `signal` | `BUY` (comprado) ou `SELL` (vendido; em spot real ver C5) |
| `entryPrice` | Fechamento do candle (sinal) ou preço do último tick (manual). Em modo real deveria virar o preço médio executado (hoje é sempre 0, ver C3) |
| `targetPercent` / `stopLossPercent` | Copiados da configuração na abertura |
| `quantity` | Quantidade executada acumulada (0 em simulação) |
| `targetQuantity` | Quantidade enviada na ordem |
| `status` | `OPEN` → `CLOSED` (`STOPPED_OUT` existe no enum mas não é usado) |
| `exitReason` | `TARGET_HIT`, `STOP_LOSS` ou `MANUAL_CLOSE` (ver 6.3) |

**Invariante: no máximo uma posição aberta por processo.**

### 1.1 Preços de alvo e stop

```text
BUY : alvo = entrada × (1 + target%/100)     stop = entrada × (1 − stop%/100)
SELL: alvo = entrada × (1 − target%/100)     stop = entrada × (1 + stop%/100)
alvo atingido: BUY preço ≥ alvo | SELL preço ≤ alvo
stop atingido: BUY preço ≤ stop | SELL preço ≥ stop
```

Padrão: alvo **+2,0%**, stop **−1,5%**. Ambos devem ser positivos. As porcentagens são divididas com 8 casas.

### 1.2 P&L

```text
fechada BUY : exit − entry
fechada SELL: entry − exit
aberta      : current − entry     (sem considerar o lado, ver M11)
P&L%        = P&L / entry × 100
```

O P&L é **por unidade do ativo** (USDT por 1 BTC). Não considera quantidade nem taxas.

## 2. Processamento no fechamento do candle (`processPrediction`)

Ordem exata:

```text
se há posição aberta:
    atualiza preço com o close do candle
    1. alvo atingido?     → fecha TARGET_HIT   e RETORNA (sem nova entrada neste candle)
    2. stop atingido?     → fecha STOP_LOSS    e RETORNA
    3. reversão?          → fecha (motivo SIGNAL_REVERSAL) e CONTINUA
       (BUY aberta + sinal SELL, ou SELL aberta + sinal BUY)

se não há posição e sinal ≠ HOLD:
    a. modo real e reconciliação incompleta → ignora
    b. PortfolioManager.canTrade() == false → ignora (drawdown)
    c. ConnectivityGuard.isHealthy() == false → ignora
    d. prediction.entryAllowed == false → ignora (filtros / VPIN / order book)
    e. abre posição no sentido do sinal ao close do candle
```

Consequências:

- Na reversão, a posição oposta **é aberta no mesmo candle** se as verificações a–d passarem.
- Um sinal HOLD nunca fecha posição. A saída acontece só por alvo, stop, reversão ou ação manual.
- Enquanto o sinal BUY se mantém confirmado e não há posição, cada candle tenta abrir, porque o sinal continua sendo emitido.

## 3. Processamento por tick (`processPriceEvent`)

A cada `aggTrade`, com posição aberta:

```text
atualiza preço com o preço do tick
alvo atingido → fecha TARGET_HIT ao preço do tick
senão stop atingido → fecha STOP_LOSS ao preço do tick
```

- Reversão e entrada **não** acontecem por tick.
- Em simulação, o preço de saída é o do tick que cruzou o nível (com slippage natural), não o preço exato do alvo ou do stop.
- Em modo real, cada tick que cruza o nível dispara a saída a mercado. Se a ordem falhar, o próximo tick tenta de novo (A1).

## 4. Operações manuais (dashboard)

| Ação | Endpoint | Regras |
| :--- | :--- | :--- |
| Compra manual | `POST /api/trades/manual/buy` | Exige tick com preço > 0, nenhuma posição aberta e `canTrade()`. **Não verifica** conectividade, reconciliação nem `entryAllowed` (M6). Abre BUY ao preço do último tick com confiança 0 |
| Fechar posição | `POST /api/trades/manual/close` | Exige posição aberta e tick com preço > 0. Fecha ao preço do tick; em modo real envia ordem a mercado |

Nenhum dos dois exige autenticação (C4).

## 5. Kill switches

### 5.1 Drawdown do portfólio (`PortfolioManager`, só em modo real)

```text
capital inicial = saldo total USDT validado na partida
drawdown%       = (inicial − saldo USDT atual) / inicial × 100
drawdown% ≥ trading.max.drawdown.percent (5)   ⇒ tradingEnabled = false
drawdown% < 80% do máximo (4%) com trading desligado ⇒ tradingEnabled = true
```

- O saldo é atualizado após cada ordem de entrada ou saída executada (`syncPortfolioBalance`).
- Mede **só USDT**: enquanto a posição comprada está aberta, o USDT cai ~50% e o drawdown aparente dispara (M8). Isso não afeta entradas, porque já existe posição aberta, mas o log e o bloqueio refletem uma perda que não aconteceu.
- Em simulação não existe `PortfolioManager`: sem limite de drawdown.

### 5.2 Conectividade (`ConnectivityGuard`)

"Saudável" exige as três condições:

1. Último tick há no máximo `trading.max.data.staleness.seconds` (60 s).
2. Stream de mercado sem status `closed`, `error`, `failed` ou `disconnected`.
3. Em modo real, o User Data Stream também sem esses status.

- Não saudável ⇒ **bloqueia só novas entradas** (sinal e partida). Alvo e stop continuam sendo avaliados por tick, se houver ticks.
- Watchdog a cada 15 s: com posição aberta, loga `ERROR` ("monitoramento pode estar cego"); sem posição, `WARN`.
- Status `connected` restaura o estado. O relógio de staleness só volta com um novo tick.

## 6. Execução real

Ativa com `trading.real.enabled=true`.

### 6.1 Validações na partida (falha ⇒ aplicação não sobe)

| # | Regra |
| :--- | :--- |
| 1 | Chave e segredo da API preenchidos |
| 2 | URL REST sem "testnet" ⇒ `trading.confirm.mainnet=true` obrigatório |
| 3 | `GET /api/v3/account`: USDT encontrado e `free + locked > 0` (senão alerta + aborto) |
| 4 | `GET /api/v3/exchangeInfo`: `minQty > 0` e `stepSize > 0` |
| 5 | Reconciliação com sucesso (senão alerta + aborto) |

### 6.2 Entrada (`executeRealOrder`)

```text
capital = saldo USDT atual × 0,5            (2 casas, arredonda para baixo)
qtd     = capital / preço de entrada        (4 casas, arredonda para baixo)
qtd     = BinanceSymbolValidationService:
            qtd < minQty       ⇒ sobe para minQty
            qtd > maxQty       ⇒ desce para maxQty
            ajusta ao stepSize (piso)
            qtd × preço < minNotional ⇒ sobe até o mínimo (≤ maxQty) e ajusta ao step
            ainda abaixo do mínimo ⇒ rejeita
ordem   = POST /api/v3/order  MARKET, quantity (4 casas), recvWindow 5000,
          newClientOrderId = "btce-<SYMBOL>-<positionId>-entry"
```

- O ajuste pode **aumentar** a quantidade acima dos 50% alocados (M9).
- Validação reprovada ⇒ alerta + fecha a posição local com o preço de entrada (P&L 0; motivo registrado `MANUAL_CLOSE`).
- Resposta de erro ⇒ alerta + fechamento local `ORDER_FAILED`.
- Exceção de rede ⇒ procura a ordem pelo `clientOrderId`. Encontrada, trata como sucesso; senão fechamento local `ERROR`.
- Sucesso ⇒ registra a ordem no `OrderConfirmationManager`, aplica `executedQty`, atualiza o saldo do portfólio.
- `OrderResult.averagePrice` é sempre 0 hoje (C3), então o preço de entrada fica o do candle.

### 6.3 Saída (`closePosition`, modo real com quantidade > 0)

```text
BUY aberta  → SELL MARKET da quantidade
SELL aberta → BUY MARKET da quantidade
(sem newClientOrderId)
sucesso: preço de saída = preço médio (se > 0); atualiza saldo
falha:   posição continua ABERTA localmente + alerta CRITICAL; retorna false
```

Registro do motivo: só `TARGET_HIT` e `STOP_LOSS` são gravados como tais. `SIGNAL_REVERSAL`, `ORDER_FAILED`, `VALIDATION_FAILED`, `ERROR` e o fechamento manual são **todos gravados como `MANUAL_CLOSE`** (M13).

### 6.4 Confirmação de ordens

- `BinanceUserDataStreamClient`: `POST /api/v3/userDataStream` → listenKey; WS em `binance.ws.url + listenKey`; `PUT` do listenKey a cada 20 min; reconexão com backoff até `binance.max.retries` e depois status `failed`.
- Evento `executionReport` → `ExecutionReport` → `OrderConfirmationManager.processExecutionReport`:

| `X` (status) | Ação |
| :--- | :--- |
| `FILLED` | `applyFill(cumQty)`, atualiza preço, persiste |
| `PARTIALLY_FILLED` | idem, loga parcial |
| `CANCELED` / `REJECTED` | alerta + fecha a posição com o preço de entrada |

- **Timeout:** a cada 60 s, ordens registradas há mais de 30 s sem confirmação são **assumidas como `FILLED`** com a quantidade acumulada conhecida.
- Defeito crítico (C1): o `orderId` é lido do campo errado, então nenhuma confirmação casa com a ordem. O timeout então assume `FILLED` com quantidade 0 e **zera `Position.quantity`**. A saída real deixa de ser enviada, e o BTC comprado fica sem gestão.

### 6.5 Reconciliação na partida (`BinanceReconciliationService`)

```text
ordens abertas (GET /api/v3/openOrders) com clientOrderId "btce-*"
nenhuma → sucesso "No open orders"                    ← retorno antecipado (C2)
existe NEW/PARTIALLY_FILLED:
    cancela as demais ordens do bot
    há posição local → ajusta quantity = executedQty e mantém a local
    não há → cria Position "BINANCE_<orderId>" (preço = price da ordem, qty = origQty)
nenhuma ativa e há posição local → busca a ordem de entrada por clientOrderId e recupera qty/preço
```

- Ordens sem o prefixo `btce-` não são tocadas (warning).
- Ordens a mercado executam na hora e não aparecem como abertas, então na prática quase sempre cai no retorno antecipado. A tabela `trades` também não guarda quantidade. Resultado: após reinício, a posição real volta com `quantity = 0`.

## 7. Persistência e restauração

| Evento | Gravação |
| :--- | :--- |
| Abertura | `execution_log` (`ENTRY`, `value` = confiança) + `trades` (upsert) |
| Fill confirmado | `trades` (upsert) |
| Fechamento | `execution_log` (`EXIT`, `value` = P&L por unidade) + `trades` (upsert) |
| Shutdown | Regrava todas as posições fechadas em memória |

Na partida:

- `loadOpenPosition`: a mais recente com `exit_time IS NULL`. Alvo e stop são os **atuais** da configuração.
- `loadClosedPositions(500)`: últimas 500 fechadas, em ordem cronológica.
- A gravação é **síncrona**, dentro do lock do `PositionManager` e na thread do evento.

## 8. Alertas (Discord)

| Situação | Mensagem (resumo) |
| :--- | :--- |
| Saldo USDT inválido na partida | `Startup aborted: could not validate positive USDT balance` |
| Reconciliação falhou | `Startup aborted: Binance reconciliation failed` |
| User Data Stream não conectou | `Failed to connect User Data Stream on startup` |
| Stream de mercado desistiu | `Market data stream reconnection exhausted its retries` |
| User Data Stream desistiu | `User Data Stream reconnection exhausted its retries` |
| Quantidade rejeitada | `Order rejected for position ...: quantity validation failed` |
| Ordem de entrada falhou | `Real order failed for position ...` / `Exception executing real order` |
| Ordem cancelada ou rejeitada | `Order <id> for position <id> failed: <status>` |
| Ordem de saída falhou | `CRITICAL: exit order failed ... position remains OPEN and unmanaged` |

Sem webhook configurado, o alerta só é logado (`ERROR`). O envio é assíncrono, com timeout de 5 s, e a mensagem é truncada em 1980 caracteres.

