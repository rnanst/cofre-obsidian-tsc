---
criação: 2025-09-19
tags:
  - computação
obsidianUIMode: preview
professor: "[[Francisco Rocha]]"
disciplina: Introdução à Computação
---
São operações que aplicam a operação básica sobre os bits de um padrão.

Pode ser efetuadas no nível de bits no nível de padrões.

## NOT
A operação `NOT` inverte o valor do bit de entrada

```text
NOT(0) -> 1
NOT(1) -> 0
```

![Símbolo da porta lógica NOT|300](https://embarcados.com.br/wp-content/uploads/2023/03/image-37-edited.png.webp)

**Expressão lógica-matemática**:
$$
S = \bar{A}
$$

## AND
A operação `AND` resultado em um bit de valor 1 somente se os dois bits de valor 1 somente se os dois bits de entrada da operação forem 1.

| 1ª Entrada | 2ª Entrada |  Saída  |
|:----------:|:----------:|:-------:|
|     A      |     B      | A and B |
|     0      |     0      |    0    |
|     0      |     1      |    0    |
|     1      |     0      |    0    |
|     1      |     1      |    1    |

![Símbolo da porta lógica AND|300](https://embarcados.com.br/wp-content/uploads/2023/03/image-38-edited.png.webp)

**Expressão matemática:**
$$
S=A.B
$$

## OR
A operação `OR` resultado em um bit de valor 1 sempre que pelo menos um dos bits do operador for 1.

| 1ª Entrada | 2ª Entrada | Saída  |
| :--------: | :--------: | :----: |
|     A      |     B      | A or B |
|     0      |     0      |   0    |
|     0      |     1      |   1    |
|     1      |     0      |   1    |
|     1      |     1      |   1    |

![Símbolo da porta lógica OR|300](https://embarcados.com.br/wp-content/uploads/2023/03/image-31.png.webp)

**Expressão lógica-matemática**:
$$
S = A+B
$$

## XOR
A operação `XOR` (ou exclusivo) para duas entradas, resulta 1 se os bits de entrada forem diferentes.

>[!tip] Dica
>- Se o número de 1's for ímpar o resultado é 1;
>- Se o número de 1's for par o resultado é 0;

| 1ª Entrada | 2ª Entrada |  Saída  |
| :--------: | :--------: | :-----: |
|     A      |     B      | A xor B |
|     0      |     0      |    0    |
|     0      |     1      |    1    |
|     1      |     0      |    1    |
|     1      |     1      |    0    |

![Símbolo da porta lógica XOR|300](https://embarcados.com.br/wp-content/uploads/2023/03/image-46-edited.png.webp)

**Expressão lógica-matemática**:
$$
S = A \bigoplus  B
$$

## NOR
A operação `NOR` é a junção de `NOT` e `OR`

| 1ª Entrada | 2ª Entrada | Saída  |
| :--------: | :--------: | :----: |
|     A      |     B      | A or B |
|     0      |     0      |   1    |
|     0      |     1      |   0    |
|     1      |     0      |   0    |
|     1      |     1      |   0    |

![Símbolo da porta lógica NOR|300](https://embarcados.com.br/wp-content/uploads/2023/03/image-40-edited.png.webp)

## NAND
A operação `NAND` é a junção de `NOT` e `AND`

| 1ª Entrada | 2ª Entrada | Saída  |
| :--------: | :--------: | :----: |
|     A      |     B      | A or B |
|     0      |     0      |   1    |
|     0      |     1      |   1    |
|     1      |     0      |   1    |
|     1      |     1      |   0    |

![Símbolo da porta lógica NAND|300](https://embarcados.com.br/wp-content/uploads/2023/03/image-40-edited.png.webp)
## Resumo Tabela-Verdade

| Entrada | Entrada | AND | OR  | XOR | NOR | NAND |
| :-----: | :-----: | :-: | :-: | :-: | :-: | :--: |
|  **0**  |  **0**  |  0  |  0  |  0  |  1  |  1   |
|  **1**  |  **0**  |  0  |  1  |  1  |  0  |  1   |
|  **0**  |  **1**  |  0  |  1  |  1  |  0  |  1   |
|  **1**  |  **1**  |  1  |  1  |  0  |  0  |  0   |
## Combinando portas
![[Combinações de portas lógicas]]