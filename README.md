# Arquitetura de Software — Semana 03

Formalizei em ADRs as escolhas do [estudo de caso da Semana 02](https://github.com/Thiago2202/Arquitetura-de-Software-Semana-02). Os números são metas propostas para os três sistemas fictícios.

## Requisitos em ordem de prioridade

| Sistema | P1 | P2 | P3 | Característica principal |
| --- | --- | --- | --- | --- |
| Papelaria online | Escalar o catálogo até 10× a carga normal | Manter o checkout disponível em 99,9% do mês | Atualizar a vitrine em até 60 s e validar o estoque na compra | Flexibilidade, com foco em escalabilidade |
| Conta Digital | Exigir autenticação e autorização em toda transferência | Gravar débito e crédito juntos, sem duplicidade | Registrar todas as transferências confirmadas para auditoria | Segurança |
| Arena Online | Manter o tempo de ida e volta da rede em até 100 ms no p95 regional | Sincronizar posições e placar pelo servidor | Admitir jogadores em salas com capacidade | Eficiência de desempenho |

[Modelo de qualidade ISO/IEC 25010:2023](https://www.iso.org/standard/78176.html)

## ADR-001 — Microsserviços na papelaria online

**Contexto.** As promoções concentram tráfego no catálogo e aumentam os pedidos.

**Decisão.** Separar catálogo, estoque, pedidos e pagamentos em microsserviços.

**Status.** Aceito.

**Consequências.** O catálogo aumenta a capacidade de forma independente. A equipe passa a monitorar mais serviços e precisa coordenar reservas e cobranças entre eles. [ADR-001 completo](adr/adr-001-ecommerce.md)

## ADR-002 — Monólito modular na Conta Digital

**Contexto.** Uma equipe pequena precisa proteger o saldo dos clientes e rastrear cada transferência.

**Decisão.** Manter contas, transferências e auditoria em módulos da mesma aplicação, com um banco relacional.

**Status.** Aceito.

**Consequências.** Uma transação grava os lançamentos e a auditoria juntos. Uma mudança de módulo exige publicar a aplicação inteira, e o banco concentra as escritas. [ADR-002 completo](adr/adr-002-app-bancario.md)

## ADR-003 — Cliente-servidor na Arena Online

**Contexto.** Em partidas rápidas, os jogadores precisam reagir com pouco atraso e acompanhar o mesmo placar.

**Decisão.** Usar um servidor dedicado por partida para validar comandos e distribuir o estado do jogo.

**Status.** Aceito.

**Consequências.** Todos os clientes recebem o estado que vale para a partida. A equipe precisa manter capacidade por região e lidar com atrasos e perda de pacotes. [ADR-003 completo](adr/adr-003-jogo-multiplayer.md)

## Arena Online

![Diagrama C4 de contêineres da Arena Online](diagramas/c4-arena-online.png)

[Diagrama editável no draw.io](diagramas/c4-arena-online.drawio) · [Modelo C4](https://c4model.com/diagrams/container)
