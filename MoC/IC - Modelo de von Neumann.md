---
tags:
  - computação
criação: 2025-09-02
obsidianUIMode:
tipoNota: literatura
disciplina: Introdução à Computação
---
No modelo da [[Máquina de Turing|Máquina Universal de Turing]] os dados seriam armazenados na memória e o programa fora dela. Por volta de 1944-1945, **John von Neumann** propôs que os programas também deveriam ser armazenados na memória docomputador, visto que o programa sem si, também seria um dado.

O arquitetura proposta por von Neumann dividem o *hardware* em quatro subsistemas:
- **unidade de lógica e aritmética (ULA)** - reponsável pelos cálculos matemáticos (logica e aritmética) necessários ao processamento dos dados;
- **unidade de controle (UC)** - coordena as operações de memória, a ULA e o subsistema de entrada/saída;
- **memória** - armazenamento dos dados;
- **dispositivos de entrada e saída (i/o)**;

![Diagrama da Arquitetura](https://upload.wikimedia.org/wikipedia/commons/5/50/Arquitecturaneumann.jpg)

>[!tldr] Observação
>Atualmente, tanto a ULA quanto a UC fazem parte do que chamamos de CPU (unidade central de processamento).

Outra característica desse modelo é a execução sequencial de um número finito de instruções. A unidade de controle busca uma instrução na memória, decodifica-a e então a executa, uma após a outra.