# ADR-002 — Monólito modular na Conta Digital

**Status.** Aceito.

## Contexto

O app oferece saldo e transferências entre contas do mesmo banco. O núcleo financeiro é mantido por uma equipe pequena e precisa rastrear quem fez cada movimentação.

## Requisitos prioritários

1. **Segurança.** Toda transferência exige sessão autenticada e permissão para movimentar a conta de origem. A confirmação exige um segundo fator.
2. **Consistência forte.** Os dois lançamentos devem ser confirmados juntos, sem saldo negativo. Repetir o mesmo identificador de transferência não pode gerar um segundo débito.
3. **Auditoria.** Toda transferência confirmada deve guardar seu identificador, o responsável, o horário e o resultado em registro com acesso restrito.

**Atributo principal na ISO/IEC 25010.** Segurança.

## Decisão

Manter os módulos de contas, transferências e auditoria na mesma aplicação. Usar uma transação do banco relacional para validar o saldo concorrente, registrar débito e crédito e gravar a auditoria. [Transações no PostgreSQL](https://www.postgresql.org/docs/current/tutorial-transactions.html)

## Consequências

A equipe opera um único deploy e consegue investigar a transferência pelo mesmo identificador. A atualização de um módulo exige republicar a aplicação inteira. O banco concentra as escritas, e disputas sobre a mesma conta podem aumentar o tempo de resposta.

## Crescimento de 10× em um mês

Aumentaria instâncias da aplicação e separaria a carga de relatórios das consultas que precisam de saldo atual. Os saldos usados para autorizar operações continuariam no banco principal. Antes de prometer a capacidade, mediria a espera por bloqueios e limitaria picos de escritas para preservar a consistência.
