---
tags:
  - computação/introduçãoComputação
obsidianUIMode: preview
disciplina: Introdução à Computação
criação: 2025-09-23
---
Para o computador, existem dois tipos de números inteiros: os sem sinal (*unsigned*), que correspondem aos números naturais e os sinalizados (*signed*). Essa distinção é essencial, tanto que em linguagens de baixo nível, como Rust isso se reflete nos [[Tipos Numéricos em Rust|tipos numéricos usados]].

## Inteiros sem sinal (naturais)

Nesse caso, basta a simples conversão de [[bases numéricas]] e utilizarem-se zeros à esquerda para completar a [[Palavra de computador|palavra]].

| Decimal | Representação em 8 bits |
|:-------:|:-----------------------:|
|   25    |       `00011001`        |
|   140   |       `01001100`        |
|   255   |       `11111111`        |

O **maior número inteiro sem sinal** que pode ser representado em uma palavra de n bits é $2^n -1$.
- P.ex.:  na arquitetura de 64 bits, esse número seria $2^{64} - 1 = 18.446.744.073.709.551.615$ (dezoito quintilhões)
- se passar desse tamanho haverá erro (*overflow*).

## Inteiros com sinal
Na matemática, usa-se o sinal $+$ ou $-$ para designar se um número é maior ou menor que $0$, respectivamente.

No computador, porém, a simples conversão de bases não seria suficiente para guardar tal informação. Para isso é necessária uma certa sistema abstração. Entre os principais estão: *sinal magnitude* e *complemento de dois*.

### Sinal magnitude
Em sinal magnitude, o bit mais significativo é utilizado para armazenar o sinal: `0` para positivo e `1` para negativo .

Por exemplo, num sistema de 4 bits, ficaria asism:

| 4 Bits | Inteiro decimal |
|:------:|:---------------:|
| `0111` |       +7        |
| `0110` |       +6        |
| `0101` |       +5        |
| `0100` |       +4        |
| `0011` |       +3        |
| `0010` |       +2        |
| `0001` |       +1        |
| `0000` |       +0        |
| `1111` |       -0        |
| `1110` |       -1        |
| `1101` |       -2        |
| `1100` |       -3        |
| `1011` |       -4        |
| `1010` |       -5        |
| `1001` |       -6        |
| `1000` |       -7        |

Numa arquitetura de $n$ bits, o intervalo vai de $-(2^{n-1} - 1)$ a $+(2^{n-1} - 1)$. Assim, na arquitetura de 4 bits do exemplo acima:
$$
\begin{align}
2^{4-1} &- 1  \\
2^3 &-1 \\
8 &- 1 \\
&7 \\
\end{align}
$$
### Complemento de dois

Em complemento de dois, numa representação de 4 bits, temos:
- O intervalo é de `0000` a `1111`
- De 0000 até `0111` para positivos e
- De 1000 até `1111` para negativos

| 4 Bits | Inteiro decimal | 4 bits | Inteiro decimal |
|:------:|:---------------:|:------:|:---------------:|
| `0000` |        0        | `1111` |       -8        |
| `0001` |       +1        | `1110` |       -7        |
| `0010` |       +2        | `1101` |       -6        |
| `0011` |       +3        | `1100` |       -5        |
| `0100` |       +4        | `1011` |       -4        |
| `0101` |       +5        | `1010` |       -3        |
| `0110` |       +6        | `1001` |       -2        |
| `0111` |       +7        | `1000` |       -1        |
Para converter um número binário em complemento dois é preciso inverter todos os bits que representam o número binário e somar 1 aos bits invertidos.

> [!example] Exemplo
> Para representar $-5$ em 4 bits com complemento de dois:
> $$
> \begin{align}
> 5_{10} = 0101_{2}
> \end{align}
> $$
> $$
> \begin{align}
> 1010 \\
> +   1 \\
> \hline \\
> 1011
> \end{align}
> $$
>
>Assim, em complemento de dois e 4 bits, $-5$ dá $1011$

Para converter um número binário em complemento de dois para decimal:
- Se o número for positivo ($MSB = 0$), basta converter o número para decimal;

> [!example] Exemplo
> Número `0110`:
> <table class="tabelaHTML">
> 	<tr>
> 		<td><pre>0</pre></td>
> 		<td><pre>1</pre></td>
> 		<td><pre>1</pre></td>
> 		<td><pre>0</pre></td>
> 	</tr>
> 	<tr>
> 		<td></td>
> 		<td><pre>2<sup>2</sup></pre></td>
> 		<td><pre>2<sup>1</sup></pre></td>
> 		<td></td>
> 	</tr>
> 	<tr>
> 		<td></td>
> 		<td><pre>4</pre></td>
> 		<td><pre>2</pre></td>
> 		<td></td>
> 		<td><pre>6</pre></td>
> 	</tr>
> </table>

- Se o número for negativo ($MSB = 1$):
   	- inverte o sinal do MSB; e
   	- soma o restante.

> [!example] Exemplo
> Número `1110`:
> <table class="tabelaHTML">
> 	<tr>
> 		<td><pre>1</pre></td>
> 		<td><pre>0</pre></td>
> 		<td><pre>1</pre></td>
> 		<td><pre>1</pre></td>
> 	</tr>
> 	<tr>
> 		<td><pre>-(2<sup>3</sup>)</pre></td>
> 		<td></td>
> 		<td><pre>2<sup>1</sup></pre></td>
> 		<td><pre>2<sup>0</sup></pre></td>
> 	</tr>
> 	<tr>
> 		<td><pre>-8</pre></td>
> 		<td></td>
> 		<td><pre>2</pre></td>
> 		<td><pre>1</pre></td>
> 		<td><pre>-5</pre></td>
> 	</tr>
> </table>

