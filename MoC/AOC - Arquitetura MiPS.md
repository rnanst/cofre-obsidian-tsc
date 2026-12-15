---
criação: 2026-08-28
tags:
  - computação/aoc
obsidianUIMode: preview
professor: "[[Francisco Rocha]]"
disciplina: "[[Arquitetura e Organização de Computadores]]"
links:
  - https://asm-editor.specy.app/documentation/mips/all
---
>[!info] Disponível em https://mips.com/

## Registradores

- A CPU MiPS 32 possui **32** registradores de uso geral numerados de **0** a **31**.
- O registrador ***n*** é designad como `$n`.
- Vale conhecer de um registrador:
	- nome;
	- número; e
	- uso

| Registadores  | Número  | Utilidade                                                                                                                                                |
| :-----------: | :-----: | :------------------------------------------------------------------------------------------------------------------------------------------------------- |
|     `$0`      |    0    | Sempre contém o valor 0                                                                                                                                  |
|     `$at`     |    1    | Reservados para uso do montador<br>e do núcleo do SO. Programas não usam.                                                                                |
| `$v0` - `$v1` |  2 - 3  | **Resultados.** avaliação de expressões e retornar valores de funções. <br><br>Não preservados na chamada.                                               |
| `$a0` - `$a3` |  4 - 7  | **Argumentos.** Para passagem dos primeiros quatro argumentos para funções (os demais podem ser passados pela pilha).<br><br>Não preservados na chamada. |
| `$t0` - `$t7` | 8 - 15  | Para dados **temporários**                                                                                                                               |
| `$s0` - `$s7` |  16-23  | **Valores salvos**: para dados temporários que necessitam ser preservados nas chamadas de funções.                                                       |
| `$k0`e `$k1`  | 26 e 27 | reservados para uso do montador<br>e do núcleo do SO. Programas não usam.                                                                                |
|     `$gp`     |   28    | **Ponteiro global**: aponta para o meio de um<br>bloco de memória de 64K, no segmento de dados estáticos.                                                |
|     `$sp`     |   29    | **Ponteiro de pilha**, apontando sempre para a<br>primeira posição livre da pilha.                                                                       |
|     `$fp`     |   30    | **Ponteiro de quadro (frame)**. Pode ser utilizado como registrador $s8.                                                                                 |
|     `$ra`     |   31    | **Retorno**. Armazena o endereço de retorno quando é executada uma chamada para função, ou instrução `jal`.                                              |

## Ordenamento de bytes

Processadores MIPS podem operar no esquema de organização de bits:
- ***big-endian***: IBM 360/370, Motorola 68k, MIPS, Sparc, HP PA

<table class="tabelaHTML" style="border-width: .25em">
	<tr>
		<td style="text-align: center">0</td>
		<td style="text-align: center">1</td>
		<td style="text-align: center">2</td>
		<td style="text-align: center">3</td>
	</tr>
</table>

- ***little-endian***: Intel 80x86, MIPS, DEC Vax, DEC Alpha

<table class="tabelaHTML" style="border-width: .25em">
	<tr>
		<td style="text-align: center">3</td>
		<td style="text-align: center">2</td>
		<td style="text-align: center">1</td>
		<td style="text-align: center">0</td>
	</tr>
</table>

## Modo de endereçamento

- O MIPS é uma arquitetura `load`/`store`, isto é, somente instruções load e store têm acesso à memória. As instruções da ULA operam somente com valores em registradores.
- Para acesso a memória, usa-se um único modo de endereçamento `imediato(registrador)` que utiliza a soma de um inteiro imediato (constante) e o conteúdo de um registrador.

>[!example]  Exemplo
>
>```text
>imediato (registrador)
>8 ($t0)
>└── aponta para 2 palavras após o endereço salvo em $t0
>```

Uma máquina poderá oferecer os seguintes modos de endereçamento para as instruções `load` e `store`:

| Formato do endereço    | Endereço calculado                      |
| ---------------------- | --------------------------------------- |
| registrador            | Conteúdo do registrador                 |
| constante              | Inteiro imediato                        |
| constante(registrador) | Inteiro imediato + Conteúdo do registro |

>[!example] Exemplo
>
>```assembly
>jr $ra
>bne $s3, $s4, Else
>j Exit
>lw $s1, 2($t0)
>sw $s1, 4($t0)
>```

