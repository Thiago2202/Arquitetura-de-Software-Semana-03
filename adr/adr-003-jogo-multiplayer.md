# ADR-003 — Cliente-servidor na Arena Online

**Status.** Aceito.

## Contexto

A Arena Online oferece partidas rápidas. Durante o jogo, posições e placar precisam ser coerentes entre os jogadores, mesmo com redes de velocidades diferentes.

## Requisitos prioritários

1. **Baixa latência.** Manter 95% das medições de ida e volta da rede em até 100 ms para jogadores na mesma região em condições normais.
2. **Sincronização.** Distribuir atualizações de estado 20 vezes por segundo. O servidor determina o placar e o resultado das ações de todos os jogadores.
3. **Disponibilidade das salas.** O matchmaking só direciona jogadores para servidores com capacidade. Se a região lotar, mantém a fila e informa a espera.

**Atributo principal na ISO/IEC 25010.** Eficiência de desempenho, com foco no comportamento temporal.

## Decisão

Usar cliente-servidor com uma instância dedicada por partida. O cliente entra na fila por HTTPS e recebe o endereço da sala. Na partida, envia comandos por UDP e recebe atualizações periódicas do estado. O servidor valida as ações e calcula o resultado. [Servidor dedicado e estado autoritativo](https://dev.epicgames.com/documentation/en-us/unreal-engine/setting-up-dedicated-servers-in-unreal-engine)

## Consequências

O estado comum reduz divergências de posição e placar. A equipe precisa operar servidores por região e lidar com perda de pacotes. Se uma instância cair, as outras salas seguem rodando. A partida daquela instância pode ser interrompida.

## Crescimento de 10× em um mês

Aumentaria o número de servidores nas regiões com filas maiores. Manteria o limite de jogadores por sala e acompanharia a latência regional, a lotação e o tempo de espera. Quando a capacidade acabar, a fila evita adicionar jogadores a partidas já lotadas.

[Diagrama C4 da Arena Online](../diagramas/c4-arena-online.png)
