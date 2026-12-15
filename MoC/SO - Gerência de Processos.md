---
criação: 2026-03-16
tags:
  - computação
obsidianUIMode: preview
professor: Átila Lopes
disciplina: "[[Sistemas Operacionais]]"
---
## Programa x Processo

- Programa
	- uma sequência finita de instruções
	- entidade passiva (não se altera com o tempo)
	- armazenado em disco
- Proceso
	- Abstração de um programa em execução
	- entidade dinâmica (altera seu estado durante a execução)
	- Armazenado na memória principal
	- pode haver mais de um processo instanciado para um programa

## Bloco de controle de processo (PCB)

- estrutura de dados utilizada para gerenciar os processos
	- pilha de dados e instruções
- exclusivo para cada processo
- mantém as informações de um processo:
	- identificação
	- prioridadade
	- estado do processo
	- recursos alocados, etc.

<table>
	<tr><th colspan="2" style="text-align: center">PCB</th></tr>
	<tr>
		<td>Contexto de hardware</td>
		<td>conteúdos dos registradores</td>
	</tr>
	<tr>
		<td rowspan="5" style="vertical-align: middle">Contexto de software</td>
		<td>ponteiros</td>
	</tr>
	<tr><td>nome do processo</td></tr>
	<tr><td>prioridade</td></tr>
	<tr><td>limites de memória</td></tr>
	<tr><td>arquivos abertos</td></tr>
</table>


## Estrutura do processo

- Composto de três elementos básicos:
	- contexto de hardware
		- instruções conforme armazenadas nos registradores da CPU durante a execução
	- contexto de software
		- identificado do processo (PID)
		- identificado do usuário (UID)
		- Prioridade
		- nome do processo
		- privilégios
	- espaço de endereçamento
		- espaço da memória principal onde o PCB é armazenado
		- individual para cada processo
		- proteção de acesso aos demais processos

## Mudança de contexto

- ao interromper um processo, o SO salva o conteúdos dos registrados no CH;
- ao trazer de volta para a execução, carrega de volta do CH pros registradores

![[CompSOMudançaEstado.excalidraw|700]]

## Estados do processo

Representa o comportamento do processo em determinado instante. Pode ser:
- executando;
- pronto;
- bloqueado ou em espera.

O proceso pode assumir qualquer um dos estados durante sua vida.

### Execução

Momento em que o processo está sendo efetivamente executado pelo processador. 

Em sistemas monotarefa só um proceso fica no estado de execução em determinado momento. 

Em sistemas multiprocessador, vários procesos ficam de execução num determinado momento.

### Pronto

Momento em que o processo está pronto para ser executado. Todos os recursos estão disponíveis, exceto o processador. É mantido na **fila de prontos**, esperando ser escalonado.

### Bloqueado ou "em espera"

Momento em que o processo fica impedido de executar por conta de uma operação como entrada e saída, por exemplo. 