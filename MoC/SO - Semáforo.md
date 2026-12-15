---
criação: 2026-05-04
tags:
  - computação
obsidianUIMode: preview
professor: Átila Lopes
disciplina: "[[Sistemas Operacionais]]"
---
- Variável inteira e positiva
- Só pode ser manipulada por duas instruções
	- `DOWN` - decrementa o semáforo; é uma generalização do *sleep*
	- `UP` - incrementa o semáforo; é um generalização do *awake*
- Garante
	- exclusão mútua;
	- sincronização condicional
- Condição de bloqueio:
	- `down` e semáforo = $0$
- Semáforos se classificam em:
	- Binários - só podem 
	- Contadores
## Semáforos binários
- Mapeamento
	- $0$ : ocupado
	- $1+$ : livre
- Protocolo de entrada
	- Executa `DOWN` antes de entrar na região crítica
		- `semaphore == 0` -> processo na RC e de decrementa
		- `semaphore == 1` -> processo fica em estado de espera
- Protocolo de saída
	- Executa a instrução `UP`

## Semáforos contadores

- Neste caso são usados três semáforos:
	- Mutex (binário)
	- vazio (contador): sincronização
	- cheio (contador): sincronização
-  Semáforos vazio e cheio indicam se há posições livres ou ocupados
	- `vazio = 0` -> buffer cheio
	- `cheio = 0` -> buffer vazio

- [[SO Exercício Sincronização]]

