---
tags:
  - computação/estruturaDeDados
criação: 2026-05-13
obsidianUIMode: preview
---
A importância de estruturas lineares (vetores, listas, pilhas, filas, heap e deques) é inegável, mas não servem para representar dados de forma hierárquica, por exemplo:

- diretórios criados em um computador;
- sumário de livros;
- pertinência entre objetos;
- estrutura entre objetos
- estrutura hierárquica de uma empresa;
- sistemas de respostas a questão sim/não: árvore de decisão;
- relacionamento entre tableas de BD (grupos, subgrupos, produtos);
- expressões aritméticas, mas rodoviários, etc.

Na árvore, as relações lógicas entre os dados representam dependência de hierarquia ou composição entre nós. 

## Conceito

**Árvore** é uma estrutura de dados adequada para representar hierarquias. A forma mais comum de definição é usando [[recursividade]].

1. Uma estrutura  vazia é uma árvore vazia;
2. Se $t_1 \dots t_k$ são árvores disjuntas, então a estrutura cuja raiz que tem como filhas as raízes das árvores $t_1 \dots t_k$ também é uma árvore
3. Somente estruturas geradas pelas regras 1 e 2 são árvores

## Terminologias


## Árvore binária

![[Árvore Binária]]

