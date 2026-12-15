---
criação: 2026-05-25
tags:
  - computação
obsidianUIMode: preview
professor: Átila Lopes
disciplina: "[[Sistemas Operacionais]]"
---
Primordialmente, a memória principal era vista como um recurso caro e escasso. A preocupação dos desenvolvedores era que os programas:
- ocupassem pouca memória;
- otimizar os recursos computacionais.

A gestão de memória pelo SO envolve:
- transferir os programas da memória secundária para a principal;
- Manter o maior número de processos residentes (na memória principal);
	- maximizar o compartilhamento do processador e demais recursos.
	- mesmo sem espaço livre, o SO usa mecanismos para executar novos processos (*swap*)
	- gerenciar a execução de programas maiores do que a memória física disponível (*overlay* e memória virtual)
- Políticas de alocação
- garantir a segurança de endereços

## Políticas de Alocação
### Alocação contígua simples

- Implementação nos primeiros SOs (monotarefa)
- Divide a memória principal em duas áreas:
	- SO
	- programas do usuário
- Preocupação dos programadores:
	- tamanho dos programas
- Acesso total sobre a MP
- Mecanismo de proteção (área destinada ao SO)
	- um registrador delimita as áreas (SO e usuário)
	- Em todas as referências a um endereço de memória, o registrador é consultado;
	- Caso não esteja dentro dos limites permitidos, uma mensagem de erro é gerada.
#### Overlay
- técnica desenvolvida para melhorar utilização da área da memória destinada ao usuário
- Divide o programa em módulos que são executados de forma independente;
- O módulo principal deve estar na memória durante toda a execução
- O alto grau de transferência entre e memória e armazenamento afeta o desempenho 

### Alocação Particionada

Além da divisão SO x espaço do usuário, essa nova política foi responsável por possibilitar o processamento multitarefa.

#### Alocação particionada estática

- Implementada nos primeiros sistemas multitarefas:
- a memória é dividida em blocos de tamanho fixo;
- O tamanho das partições era estabelecido na inicialização do sistema em função dos programas que eram executados.
- Para alterar o tamanho da partição, o sistema deveria ser reinicializado.

#### Alocação particionada dinâmica

- Desenvolvida para solucionar problema de fragmentação causado na APE;
- Cada programa utiliza um espaço necessário e suficiente, tornando essa área sua partição.
- Apesar de resolver o problema da fragmentação interna, outro problema surgirá:
	- o espaço deixado pelos programa finalizados serão variáveis, depende do tamanho de cada programa;
	- esse tipo de problema é chamado de fragmentação externa.
- Soluções da fragmentação externa:
	- unir as áreas adjacentes dos programas alocados
- Desvantagens na realocação dinâmica:
	- Complexidade do algoritmo
	- consumo dos recursos

## Estratégias de alocação de processos

- Escolher uma área llivre para alocar o processo;
- tentar evitar ou diminuir o problema de fragmentação externa;
- Utiliza…

### *Best-fit*

- Escolhe a melhor partição, ou seja, a que deixar o menor fragmento;

