---
criação: 2026-10-02
tags:
  - computação/introduçãoComputação
  - geradoPorIA
obsidianUIMode: preview
disciplina: Introdução à Computação
categoria: referência
links:
  - "[[Aula - IC - 24set]]"
referência:
---
> [!ia] Texto gerado pelo OpenCode

As operações aritméticas básicas com bits — adição e subtração — seguem as mesmas ideias do algoritmo tradicional usado em [[Bases numéricas|bases numéricas]], mas simplificadas, pois só existem dois dígitos (`0` e `1`). O conteúdo foi visto na disciplina de Introdução à Computação, na [[Aula - IC - 24set]].

## Adição de bits

Cada coluna da soma é calculada como "vai um" (*vai-um* ou *carry*): o bit resultante fica na coluna atual e a sobra vai para a coluna seguinte. Os casos possíveis são:

$$
\begin{align}
0 + 0 &= 0 \\
0 + 1 &= 1 \\
1 + 0 &= 1 \\
1 + 1 &= 10 \\
1 + 1 + 1 &= 11
\end{align}
$$

O circuito que soma dois bits é o **meio somador** (*half adder*), cuja tabela-verdade é:

| A   | B   | Soma (S) | Carry (C) |
| --- | --- | -------- | --------- |
| 0   | 0   | 0        | 0         |
| 0   | 1   | 1        | 0         |
| 1   | 0   | 1        | 0         |
| 1   | 1   | 0        | 1         |

O somador completo (*full adder*) acrescenta uma entrada para o carry vindo da coluna anterior, permitindo somar palavras com vários bits. Ambos são montados a partir de [[Portas lógicas]] (S = XOR, C = AND no caso do meio somador), como estudado em [[Combinações de portas lógicas]].

> [!example] Exemplo
> ```
>   carry:  1110
>           0101   (5)
>         + 0011   (3)
>         -------
>           1000   (8)
> ```

Se o resultado exceder a largura da palavra (por exemplo, somar dois números de 8 bits cujo resultado precisa de 9 bits), ocorre *overflow* e o carry descartado indica que o resultado está incorreto.

## Subtração de bits

Na subtração binária, cada coluna segue a lógica "pedir emprestado" (*borrow*): como a base é 2, quando o minuendo é `0` e o subtraendo é `1`, empresta-se `1` da coluna imediatamente à esquerda, que passa a valer `10₂` (= 2) na posição atual; então `2 − 1 = 1`, e a coluna de origem é decrementada em 1. Os casos são:

$$
\begin{align}
0 - 0 &= 0 \\
1 - 0 &= 1 \\
1 - 1 &= 0 \\
0 - 1 &= 1 \quad \text{(pede emprestado)}
\end{align}
$$

O circuito do **meio subtrator** (*half subtractor*) tem esta tabela-verdade:

| A   | B   | Diferença (D) | Borrow |
| --- | --- | ------------- | ------ |
| 0   | 0   | 0             | 0      |
| 0   | 1   | 1             | 1      |
| 1   | 0   | 1             | 0      |
| 1   | 1   | 0             | 0      |

> [!example] Exemplo
> ```
>           1011   (11)
>         - 0101   (5)
>         -------
>           0110   (6)
> ```

> [!example] Exemplo com borrow
> ```
>           1000   (8)
>         - 0011   (3)
>         -------
>           0101   (5)
> ```

Na prática, a ULA dos computadores quase nunca implementa um circuito subtrator dedicado: a subtração é feita somando-se o **complemento de dois** do subtraendo, ou seja, $A - B = A + (\neg B + 1)$. Assim, todo o hardware de soma serve também para subtrair. Para mais detalhes sobre complemento de dois, ver [[Armazenamento de números inteiros no computador]].

![[Circuito Somador]]