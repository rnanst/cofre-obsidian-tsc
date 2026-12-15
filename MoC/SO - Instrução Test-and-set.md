---
criação: 2026-04-27
tags:
  - computação
obsidianUIMode:
professor: Átila Lopes
disciplina: "[[Sistemas Operacionais]]"
---
- instrução de máquina presente em alguns processadores
- utiliza uma variável global
	- operações:
		- leitura
		- gravação
		- alteração
	- acessível a todos os processos concorrentes ao mesmo recurso;
	- assume valor lógico

| Valor   | Significado                                                                             |
| ------- | --------------------------------------------------------------------------------------- |
| `true`  | Indica aos processos concorrentes que o recurso está sendo utilizado por outro processo |
| `false` | Indica aos processos concorrentes que o recursoe está disponível para uso               |

```
TestAndSet(X, Y)

- copia Y para X;
- atribui true para Y;
```

**Vantagens**:
- simples
- Usada em arquiteturas com múltiplos processadores

**Desvantagem**:
- *starvation*
	- 
- espera ocupada:
	- desperdiça o tempo do processador;
