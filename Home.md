# BTC Trading Engine

Um engine de trading de criptomoedas em tempo real, desenvolvido para executar e gerenciar estratégias de negociação automatizadas com foco em confiabilidade, segurança na execução e precisão no controle de posições e P&L.

## Visão geral

O BTC Trading Engine está sendo desenvolvido como um sistema modular capaz de receber dados de mercado, gerar decisões de trading, enviar ordens, acompanhar suas execuções e manter o estado interno da conta.

O projeto prioriza **correção, segurança e confiabilidade operacional** antes da utilização em trading real.

## Principais funcionalidades

* Processamento de dados de mercado em tempo real
* Geração de sinais de trading
* Gerenciamento de ordens
* Tratamento de `partial fills`
* Rastreamento de fills cumulativos
* Controle de posições e saldos
* Cálculo de P&L
* Integração com a Binance
* Modos Testnet e Live
* Reconexão e recuperação após falhas
* Detecção de ordens órfãs
* Proteção contra abertura duplicada de ordens
* Suporte a múltiplos símbolos

## Arquitetura

O engine é organizado em componentes independentes, responsáveis por diferentes etapas do ciclo de vida de uma operação:

```text id="agc1n2"
Dados de Mercado
       │
       ▼
Estratégia / Sinal
       │
       ▼
Risco e Validação
       │
       ▼
Gerenciamento de Ordens
       │
       ▼
Exchange
       │
       ▼
Execução / Fills
       │
       ▼
Posições e P&L
```

O objetivo é manter desacoplados os componentes de dados de mercado, estratégia, execução e gerenciamento de estado, permitindo que cada parte seja testada de forma independente.

## Segurança e confiabilidade

Como o projeto interage com exchanges de criptomoedas, a segurança da execução é uma das principais prioridades.

O engine deve ser capaz de lidar corretamente com:

* Interrupções de rede
* Desconexões de WebSocket
* Crashes do processo
* Erros da API da exchange
* Execução parcial de ordens
* Eventos duplicados
* Ordens órfãs
* Reconciliação do estado após uma falha

Antes de habilitar o trading em ambiente Live, o sistema deve ser extensivamente validado em ambiente Testnet.

## Desenvolvimento atual

O desenvolvimento atual está concentrado na confiabilidade da camada de execução e na consistência do estado de trading.

Principais áreas:

* Tratamento de `partial fills`
* Segurança durante reconexões
* Validação em Testnet
* Suporte a múltiplos símbolos
* Cálculo preciso de P&L
* Reconciliação de ordens e posições
* Recuperação após crashes

## Documentação

A Wiki será organizada nas seguintes áreas:

* **Arquitetura** — Estrutura do sistema e responsabilidades dos componentes
* **Dados de Mercado** — Fontes e processamento dos dados de mercado
* **Estratégia** — Sinais e lógica de decisão
* **Ordens** — Ciclo de vida e execução das ordens
* **Posições** — Gerenciamento de posições e saldos
* **P&L** — Cálculo de lucro e prejuízo
* **Gerenciamento de Risco** — Regras de segurança para operações
* **Recuperação** — Reconexão e recuperação após falhas
* **Testes** — Testes unitários, integração e validação em Testnet
* **Configuração** — Configuração da aplicação e variáveis de ambiente
* **Desenvolvimento** — Ambiente local e fluxo de contribuição

## Status do projeto

O projeto está atualmente em desenvolvimento ativo.

O trading em ambiente Live somente deve ser habilitado após a validação adequada dos mecanismos de execução, reconciliação, recuperação e gerenciamento de risco.

---

**BTC Trading Engine**

Infraestrutura de trading em tempo real com foco em **correção de execução, confiabilidade e automação controlada**.
