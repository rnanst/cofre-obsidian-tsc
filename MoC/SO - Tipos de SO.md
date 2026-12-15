---
criação: 2026-03-09
tags:
  - computação
obsidianUIMode: preview
professor: Átila Lopes
disciplina: "[[Sistemas Operacionais]]"
---
- monoprogramáveis ou monotarefa
- multiprogramáveis ou multitarefa
- com multiplos processadores

![[Tipos de SO.excalidraw|700]]
## Monotarefa
- primeiros SO
- aloca todos os recursos para o único programa em execução
- desvantagens
	- monousuário
	- sem compartilhamento de recursos
	- memória subutilizada 
	- processador ocioso
	- vulnerabilidade

## Multitarefa

- Capaz de executar mais de um processo ao mesmo tempo.
- Os programas compartilham os recursos do computador.
- Gerenciamento mais complexo.
- menor vulnerabilidade do sistema
- Classificação:
	- sistemas batch (processamento em lote)
	- sistemas de tempo compartilhado
	- sistemas de tempo real

### Sistemas batch

- processamento em lote;
- programas eram executados sequencialmente, um por vez, sem interação do usuário.
- ao pé da letra, continua sendo monotarefa.

### Tempo compartilhado

- divide o tempo do processador entre os processos 
	- *quantum* - o tamanho da fatia de tempo
- permite a  execução de vários programas "ao mesmo tempo"
- interativo 
- baixo tempo de resposta
- redução de custo
- alto grau de compartilhamento dos recursos da máquina

## Sistemas com múltiplos processadores


