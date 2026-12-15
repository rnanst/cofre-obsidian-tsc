---
criação: 2026-06-24
tags:
  - computação
obsidianUIMode: preview
professor: Átila Lopes
disciplina: "[[Sistemas Operacionais]]"
---
- Técnica sofisticada que utiliza a memória principal e a secundária como se fosse uma só memória, com maior capacidade de armazenamento.
- Quebra o vínculo do endereço referenciado pelo programa com o endereço físico da MP. Assim, programas e estruturas de dados podem ter endereços associados à memória secundária.
- Carrega apenas "partes" dos processos na MP, o que permite maior número de processos em execução.
- Presente na maioria dos computadores atuais. 
- Algumas funções são implementadas no hardware;
- Num sistema que usa memória virtual, o espaço de endereçamento é chamado de espaço de endereçamento virtual.
	- referencia endereços dentro de um vetor ao invés de o endereço real
	- o EV é mapeado para o endereço físico, que pode ser um endereço real ou na memória *swap*;

### Mapeamento

- mecanismo que permite traduzir o endereço virtual em endereço real.
- Em alguns sistemas é realizado por um hardware MMU (unidade de mapeamento de memória);