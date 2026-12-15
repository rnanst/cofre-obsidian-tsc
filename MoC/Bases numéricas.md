---
criação: 2025-08-23
categoria: referência
tags:
  - computação/introduçãoComputação
links:
  - https://pessoal.dainf.ct.utfpr.edu.br/linhares/prof/aulas/common/bases.htm
obsidianUIMode: preview
---
## Introdução

Podemos considerar, a fim de simplificação, que base numérica é um conjunto de símbolos (ou algarismos) com o qual podemos representar uma certa quantidade ou número.

No dia a dia costuma-se utilizar a base dez, ou base decimal, que como o próprio nome já diz é composta por 10 algarismos diferentes:  0, 1, 2, 3, 4, 5, 6, 7, 8 e 9.  Dessa forma, uma sequência de contagem para a base decimal pode ser expressa através da seguinte sequência de números:

```
0     1     2     3     4     5     6     7     8     9
```

Dado que o algarismo ‘9’ é o algarismo de maior valor numérico disponível nessa base, para poder representar um número maior do que 9 é necessário adicionar mais um dígito ao número original, sendo que esse dígito deve ter um peso igual ao peso do número representado até então mais um. Para o caso da base decimal, se o último número representado foi 9 então o peso do próximo dígito é 9 + 1 = 10, o que leva a:

```
10     11     12     13     …     97     98     99
```

As possibilidades esgotaram-se novamente, e todos os dígitos do número já apresentam o algarismo de maior valor numérico. Mais uma vez, deve ser adicionado um dígito extra ao número, sendo o seu peso igual a 99 + 1 = 100  e gerando então:

```
100    101    …
```

A sequência se repete indefinidamente, gerando o padrão de representação dos números na base decimal. Sabendo-se que o peso de cada novo dígito à esquerda é igual ao valor do número já representado mais um, obtém-se a Tabela 1; para a base decimal deduzimos então que o peso de um dígito qualquer _N_, sendo _N_ a posição do dígito da direita para a esquerda iniciando pelo dígito zero, é igual a 10_N_ ou, de forma mais genérica, _baseN._

  Tabela 1 – Relação entre a posição de um dígito e seu peso na base decimal

<table class="tabelaHTML">
	<tr>
		<th>Dígito</th>
		<td>4</td>
		<td>3</td>
		<td>2</td>
		<td>1</td>
		<td>0</td>
	</tr>
	<tr>
		<th>Peso</th>
		<td>10000 = 10<sup>4</sup></td>
		<td>10000 = 10<sup>3</sup></td>
		<td>10000 = 10<sup>2</sup></td>
		<td>10000 = 10<sup>1</sup></td>
		<td>10000 = 10<sup>0</sup></td>
	</tr>
</table>

Com base nesta dedução, pode-se exprimir números em qualquer outra base numérica e obter a sua correspondência para um número em base decimal (que é o que faz mais sentido, em se tratando de seres humanos). Por exemplo, um número na base cinco possui dígitos que podem assumir o valor de qualquer um destes algarismos:


```
0   1   2   3   4
```


Assim, uma sequência de contagem na base cinco seria representada da seguinte forma:


```
0   1   2    3     4     10    11    12    13    14    20

…

42     43     44     100
```


Percebe-se que, ao atingir-se o algarismo de maior valor no primeiro dígito (no caso, o algarismo ‘4’), é necessário adicionar-se um dígito extra à esquerda do número; isso faz com que a contagem passe do número 45 para o número 105, e do número 445 para o número 1005 (note que o índice subscrito refere-se à base do número; para números na base decimal esse índice pode ser omitido).

## Conversão entre bases numéricas

Para encontrar a correspondência entre um número de base cinco e um número na base decimal, basta computarmos o somatório dos pesos de cada um dos algarismos em relação à base 10. Por exemplo, para o número 34<sub>5</sub> :

| Dígito 1 | Dígito 2 |                           |
| :------: | :------: | ------------------------- |
|   $3$    |   $4$    | $=3 * 5^1 + 4 * 5^0 = 19$ |

- o valor 19 obtido está na base decimal porque o produto de 3 x 51 só resulta em 15 na base decimal; conversão semelhante poderia ser feita para outras bases, desde que as operações de multiplicação e soma fossem efetuadas adequadamente.

Perceba que, se atribuíssemos uma sequência numérica a um conjunto qualquer (por exemplo, uma senha progressiva a pessoas esperando em uma fila), o elemento que recebesse o número 345, caso a numeração fosse em base cinco, seria o mesmo elemento que receberia o número 19 caso a numeração fosse em base decimal. As duas quantias tem um “valor sequencial” semelhante, embora escritas em bases numéricas distintas.

A conversão de um número de base decimal para outro em uma base qualquer pode ser feita utilizando uma operação de divisão inteira com resto. Para um número qualquer _N_ na base decimal temos:

$$
N = A_n \cdot B^n + ... A_3 \cdot B^3 + A_2 \cdot B^2 + A_1 \cdot B^1 + A_0 \cdot B^0
$$

onde _A0…n_  representam os algarismos do número na base para a qual se deseja converter o número (note-se que aqui o número subscrito representa efetivamente um índice) e _B_ representa essa base. Se dividirmos toda a expressão pelo valor da _B_, temos:

$$
\frac{N}{B} = A_n B^{n-1} + \ldots + A_2 B^{1} + A_1 B^{0} + A_0 B^{-1}
$$

onde $A_0 \cdot B^{-1}$ representa a parte não inteira da divisão (já que _B_ é inteiro e maior do que 1 e $A_{0…n}$  também são inteiros e menores do que _B_); se for multiplicada por _B_, esta parte torna-se o resto da divisão inteira, ou seja:

$$
resto = A_0 \cdot B^{-1} \cdot B = A_0
$$
o que significa que o algarismo menos significativo do número na “base-alvo” é o resto da divisão inteira. Os outros algarismos podem ser obtidos da mesma forma, através de divisões sucessivas do quociente até que este resulte em zero.

Exemplo: para converter o número 87 decimal para a base cinco, fazemos:

|Passo|Operação|Quociente|Resto|
|---|---|---|---|
|1|87/5|17|2 = A0|
|2|17/5|3|2 = A1|
|3|3/5|0|3 = A2|

O número resultante é $A_2A_1A_0 = 3225$

## Bases numéricas em informática

O projeto de sistemas digitais envolve tipicamente o uso de circuitos integrados formados por componentes semicondutores, os quais são polarizados de forma a se comportar como “chaves digitais”. Estas chaves podem assumir tipicamente dois valores: “aberto”, permitindo a passagem de corrente elétrica, e “fechado”, impedindo a sua passagem.

Para se representar ou armazenar dados em forma digital, é necessário que estes sejam exprimíveis em função do estado “aberto” ou “fechado” de um determinado número de chaves digitais. Fazendo a correspondência entre estes estados e os algarimos 0 e 1 (0 para “chave aberta” e 1 para “chave fechada”, por exemplo – a correspondência pode ser inversa, o que é uma questão de convenção), pode-se exprimir o estado de um conjunto de chaves digitais na forma de um número de base dois, ou um _número binário_.

Por exemplo, em uma memória semicondutora podemos agrupar grupos de oito “chaves”, como na Figura 1, e formar com esse grupo um número binário de oito dígitos; cada dígito de um número binário é chamado de _bit_, e um conjunto de oito bits é chamado de um _byte_. No exemplo, o conjunto de oito chaves representa o número 100100102, que é equivalente ao número 146 na base decimal.

![Figura 1 – Bits e bytes em uma memória semicondutora](https://pessoal.dainf.ct.utfpr.edu.br/linhares/prof/aulas/common/bases_files/image006.gif)

Para um número binário qualquer de N dígitos, o menor valor representável é 0 e o maior valor representável é igual a $2N – 1$ (considerando que todos os bits têm pesos positivos; a representação de números negativos é uma exceção e será considerada a seguir). Assim, um número de um byte (ou oito bits) pode assumir qualquer valor entre 0 e 28 – 1, ou seja, entre 0 e 255. Esse é o motivo pelo qual um dado de um tipo básico não sinalizado de um byte de tamanho (por exemplo, o tipo _unsigned char_ da linguagem C) pode assumir valores somente entre 0 e 255, já que valores maiores que esses exigiriam mais do que oito bits para ser representados.

A representação de números sinalizados é feita considerando-se que o último bit do número (o bit mais significativo, ou de maior peso absoluto) possui um peso negativo; ou seja, para o número 100101112 sinalizado de um byte (ou seja, bit 7 com peso -128) o valor decimal é obtido da seguinte maneira:

```
100101112  =  1 x  -27 + 0 x 26 + 0 x 25 + 1 x 24  + 0 x 23 + 1 x 22 + 1 x 21 + 1 x 20 = -128 + 16 + 4 + 2 + 1 = -105
```

Para um número sinalizado de um byte de tamanho, a faixa de valores representável vai de 100000002 = -128 (somente o bit com peso negativo ligado) até 011111112 = 127 (somente o bit com peso negativo desligado). Esse é o motivo pelo qual um dado de um tipo básico sinalizado de um byte de tamanho (por exemplo, o tipo _char_ da linguagem C) pode assumir valores somente entre -128 e 127.

De forma a poder representar um dado digital mais facilmente, sem precisar recorrer à grande quantidade de bits normalmente requerida por uma representação binária, são também muito utilizadas as bases _octal_ e _hexadecimal_ (base dezesseis). A facilidade reside no fato destas bases serem potências de dois, e assim cada conjunto de três bits de um número binário pode ser convertido para um dígito na base octal, assim como cada conjunto de quatro bits de um número binário pode ser convertido para um dígito na base hexadecimal.

Das duas, a base hexadecimal é a mais usada porque permite que um byte seja representado por dois dígitos (cada dígito hexadecimal ou quatro dígitos binários formam um _nibble_). No entanto, a base hexadecimal exige dezesseis algarismos diferentes para a representação dos números, o que levou à escolha do seguinte conjunto:

```
0   1   2   3   4   5   6   7   8   9   A   B   C   D   E   F
```

Assim, o número `2BD16` é equivalente a:

<table class="tabelaHTML">
	<tr>
		<th>Dígito 2</th>
		<th>Dígito 1</th>
		<th>Dígito 0</th>
	</tr>
	<tr>
		<td>2</td>
		<td>B</td>
		<td>D</td>
		<td>= 2 * 16<sup>2</sup> + B (11) * 16<sup>1</sup> + D (13) * 16<sup>0</sup> = <b>701</b></td>
	</tr>
</table>

- os valores de B e D devem ser convertidos para os seus equivalentes em decimal, ou seja, 11 e 13.

Um número binário qualquer, por exemplo $1001001010101110_2$, pode ser facilmente convertido para a base hexadecimal dividindo-se este número em dois nibbles e depois convertendo cada nibble para um dígito hexadecimal. Assim:

<table class="tabelaHTML">
	<tr>
		<th>Binário</th>
		<td>1001</td>
		<td>0010</td>
		<td>1010</td>
		<td>1110</td>
	</tr>
	<tr>
		<th>Hexadecimal</th>
		<td>9</td>
		<td>2</td>
		<td>A (10)</td>
		<td>E (14)</td>
	</tr>
</table>

obtém-se o número $92AE$ como equivalente ao número $10010010_2$.