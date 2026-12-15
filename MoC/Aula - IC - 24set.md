---
criação: 2025-09-24
tags:
  - computação
obsidianUIMode: 
professor: 
disciplina: 
---
- Limpeza de bit
	- aplicação da máscara `00000111` com operação `AND`
- Marcador bits
	- aplicação da máscara `11100000` com `OR`
$$
\begin{array}{x, y}
\text{Entrada 1} &10100110 \\
\text{Entrada 2} &11111000 \\ \\
\hline \\
\text{resultado} &1010000
\end{array}
$$
- inverter bits específicos
	- aplicar máscara com `XOR`
$$
\begin{align}
          &10100110 \\
\bigoplus &11111000 \\ \\
\hline \\
          &01011110
\end{align}
$$
## Operações de deslocamento
### Deslocamento simples
Modificam bits em um padrão binário, modificando suas posições para a direita ou para a esquerda e acrescenta `0`na extremidade "perdida".

```
para direita:  00001100  (12)
antes desloc.: 00011000  (24)
para esquerda: 00110000  (48)
```

- Deslocar bits para a esquerda = multiplicar por 2;
- Deslocar bits para a direita = dividir por 2;

### Deslocamento circular
O bit removido vai para a ponta "perdida":

```
original:   10011000
1º d.c.dir: 01001100
2º d.c.dir: 00100110
```

## Adição
No caso dos binários temos cinco possibilidades:

$$
\begin{align}
0 + 0 &= 0 \\
0 + 1 &= 1 \\
0 + 1 &= 1 \\
1 + 0 &= 1 \\
1 + 1 &= 10 \\
1 + 1 + 1 &= 11
\end{align}
$$

|  A  |  B  |  S  |  C  |
|:---:|:---:|:---:|:---:|
|  0  |  0  |  0  |  0  |
|  0  |  1  |  1  |  0  |
|  1  |  0  |  1  |  0  |
|  1  |  1  |  0  |  1  |
