---
tags:
  - computação/introduçãoComputação
criação: 2025-09-17
obsidianUIMode: preview
disciplina: Introdução à Computação
---
Um texto em qualquer idioma é uma sequência de símbolos:
- 26 símbolos para letras maiúsculas
- 26 símbolos para letras minúsculas
- 10 símbolos para numerais
- símbolos para pontuação

Cada símbolo é representado por um padrão binário. Por exemplo, a palavara `TEXTO`:

T - `01000011`
E - `01001110`
X - `01001100`
T - `01001100`
O - `01000000`

Então, a palavra `TEXTO` estaria armazenada como

```
0100001101001110010011000100110001000000
```

Quantos bits serão necessários para representar os símbolos utilizados em um idioma?

$$
\ulcorner \log_{b}X \urcorner
$$
$$
\begin{align}
\ulcorner \log_{2}70\urcorner = \ulcorner 4.7\urcorner = 5
\end{align}
$$
## Principais Codificações
### ASCII
Criada pela ANSI

### *Extended* ASCII

>[!vtbm] Ver também
>- [[Tabela ASCII Extendida]]

### Unicode

