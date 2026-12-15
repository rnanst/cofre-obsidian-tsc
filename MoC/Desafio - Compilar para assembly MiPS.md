---
tags:
  - computação/aoc
criação: 2026-09-30
obsidianUIMode: preview
---
> [!todo] Desafio
> Se o registrador `$t1` tem o endereço base do vetor `a` e se os registradores `$s2` e `$s3` correspondem, respectivamente, as variáveis `i` e `j`. Compile as seguintes instruções para o assembly MIPS e para linguagem de máquina:
>
> ```python
> a[2] = a[2] + i;
> a[3] = a[3] -j;
> ```

- $t1 (9) <= a
- $s2 (18) <= i
- $s3 (19) <= j

```assembly
lw $t0, 8($t1)
add $t0, $t0, $s2
sw 8($t1), $t0
lw $t0, 12($t1)
sub $t0, $t0, $s3
sw 12($t1), $t0
```

$$
\begin{align}
100011 01001 01000 00000 001000 \\
000000 01000 10010 01000 100000 \\
101011 01001 01000 00000 001000 \\
100011 01001 01000 00000 001100 \\
000000 01000 10011 01000 100010 \\
101011 01001 01000 00000 001100 \\
\end{align}
$$

