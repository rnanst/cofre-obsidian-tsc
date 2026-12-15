---
tags:
  - computação/aoc
criação: 2026-10-02
obsidianUIMode: preview
professor: "[[Francisco Rocha]]"
disciplina: "[[Arquitetura e Organização de Computadores]]"
---
## ULA de 1 bit incluindo soma e subtração

>[!vtbm] [[Adição e subtração de bits]]

![[ULA-1b.svg]]
## Set On Less Than (slt)

A instrução *set on less than* gera saída $1$ se `rs` < `rt`, e $0$ caso contrário. Assim, todos os bits da saída, com exceção do bit menos significativo, são fixados em zero.

O valor é resultado da subtração de `rt` e `rs` e tomando-se o bit de sinal: se $\text{rs}\ –\ \text{rt} < 0$, então $\text{rs}< \text{rt}$. Assim, a ULA faz uma subtração e retorna apenas o bit de sinal (o resultado da última ULA).

![[ULA-1b-slt.svg]]

## Testando igualdade

A instrução `beq` (*branch on equal*) testa se dois números são iguais e `bne` (*branch on not equal*) se são números diferentes. Uma subtração é realizada entre os dois operandos e testa se o resultado é zero, i.e., $a = b \iff a - b = 0$.

Após a operação `SUB` uma porta `NOR`[^1] recebe todos os bits do resultado para produzir a saída zero da ULA.

[^1]: Se o resultado da diferença contiver algum bit $1$, a operação `OR` resultará verdadeiro. Por isso é preciso acrescentar uma porta `NOT` para que o resultado seja verdadeiro apenas quando todos os bits sejam $0$.

>[!example] Exemplo
>
>```python
>if i = j:
>    h = i + j
>else:
>    h = i-j
>```
>
>Em Assembly MiPS fica:
>
>```assembly
>       bne $s8, $s9, else
>       add $s10, $s8, $s9
>       j exit
>else: sub $10, $8, $9
>exit: nop
>```

- [[Desafio - Compilar para Assembly MiPS - if e else]]

Instruções do tipo “*set on less than*” combinadas com instruções
do tipo “*branch*” permitem criar todas as condições relativas:
- o igual
- o diferente
- o maior
- o maior ou igual
- o menor
- o menor ou igual

