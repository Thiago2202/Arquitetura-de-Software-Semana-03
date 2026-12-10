# ADR-001 — Microsserviços na papelaria online

**Status.** Aceito.

## Contexto

A papelaria recebe muito mais acessos à vitrine durante promoções do que pedidos no caixa. No estudo, a carga normal é de 100 consultas por segundo ao catálogo.

## Requisitos prioritários

1. **Escalabilidade elástica.** Sustentar até 1.000 consultas por segundo no catálogo com 95% das respostas em até 300 ms.
2. **Disponibilidade.** Manter o checkout disponível em 99,9% do mês. Uma falha nas atualizações da vitrine deve deixar o checkout operacional.
3. **Consistência.** Aceitar até 60 s de atraso na vitrine. A reserva da última unidade deve ser atômica, mesmo com compras simultâneas.

**Atributo principal na ISO/IEC 25010.** Flexibilidade, com foco em escalabilidade.

## Decisão

Separar catálogo, estoque, pedidos e pagamentos. O catálogo pode usar cache para as consultas de vitrine. No checkout, pedidos consulta e reserva no serviço de estoque. O serviço de pagamentos deduplica as tentativas pelo identificador da cobrança. O pedido só é confirmado após a reserva e o pagamento.

## Consequências

É possível reforçar e publicar o catálogo de forma independente durante a campanha, concentrando o gasto onde chega a maior parte dos acessos. Em troca, a equipe assume mais monitoramento e falhas de rede entre serviços. Se o resultado da cobrança for incerto, o pedido fica pendente até a conciliação. Se a cobrança for recusada, a reserva é liberada.

## Crescimento de 10× em um mês

Aumentaria as réplicas do catálogo e aqueceria o cache antes da campanha. Acompanharia a latência do catálogo, a fila de pagamentos e o tempo de reserva. Se o estoque ou o provedor de pagamentos saturar, limitaria temporariamente novas confirmações e manteria as já recebidas em processamento.
