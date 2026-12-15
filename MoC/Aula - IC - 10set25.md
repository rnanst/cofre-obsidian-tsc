---
criação: 2025-09-10
tags:
  - computação
obsidianUIMode:
professor: "[[Francisco Rocha]]"
disciplina: Introdução à Computação
---
### Complemento de dois

- se o `msb` é `0`, é positivo;
- se o `msb` é `1` , é negativo;

Em 4 bits:

``````col
```col-md
flex-grow=1
===
0000: 1
0001: 2
0010: 3
0011: 4
0100: 5
0101: 6
0110: 7
0111: 8
```

```col-md
flex-grow=1
===
1000: -8
1001: -7
1010: -6
1011: -5
1100: -4
1101: -3
1110: -2
1111: -1
```
``````

Para encontrar o valor decimal:
- inverte o sinal do `msb` e soma todos bits:
$$
\begin{array}{l}
1011 \\
-(2^3) + 2^1 + 2^0 =\\
-8 + 2 + 1 =\\
-5
\end
{array}
$$

- inverte os bits e soma 1:
$$
\begin{array}{l}
0110 \rightarrow 6 \\
1001 + 0001 \\
1010 \rightarrow -6
\end
{array}
$$
## Número reais

- um número real é definido em três partes: sinal, parte inteira e parte fracionária
- no computador, a estratégia será baseada no *ponto flutuante*;
- o valor binário do ponto flutuante é definido pela seguinte fórmula
$$
sinal * mantissa * base^{exp}
$$
- esse formato permite variar a quantidade necessária para representar a parte inteira e fracionária;

> [!example] Exemplo
> a) 1234,768
>	$1.2345678 * 10^3$
>    $1.2345678e3$
> 
> b) 0,00012345
>    $1.2345 * 10^{-4}$
>    $1.2345e-4$

