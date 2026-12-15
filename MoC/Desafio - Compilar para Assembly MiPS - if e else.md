---
tags:
  - computação/aoc
criação: 2026-10-06
obsidianUIMode: preview
---
> [!todo] Desafio
> Compilar para Assembly MIPS:
>
> ```javascript
> if (i === 10) {
> 	j++
> } else {
> 	j--
> }
> ```

Vamos presumir que:
- `i` => `$s0`
- `j` => `$s1`
- endereço base = $0$

**Resposta**:

```assembly
	  addi $t0, $0, 10
	  bne $s0, $t0, Else
	  addi $s1, $s1, 1
	  j exit
Else: addi $s1, $s1, -1
Exit: 
```

**Código de máquina:**

$$
\begin{align*}
001000\ 00000\ 01000\ 00000\ 00000\ 001010\\
000101\ 01000\ 10000\ 00000\ 00000\ 000010\\
001000\ 10001\ 10001\ 00000\ 00000\ 000001\\
000010\ 00000\ 00000\ 00000\ 00000\ 000101\\
001000\ 10001\ 10001\ 11111\ 11111\ 111111
\end{align*}
$$
