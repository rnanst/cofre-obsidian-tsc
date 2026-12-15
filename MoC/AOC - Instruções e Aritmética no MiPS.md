---
tags:
  - computação/aoc
criação: 2026-09-30
obsidianUIMode: preview
professor: "[[Francisco Rocha]]"
disciplina: "[[Arquitetura e Organização de Computadores]]"
---
A linguagem de máquina é mais primitiva que as linguagens de alto nível, sem controle de fluxo sofisticado.

Objetivos do Modelo de programação: MIPS-ISA

Objetivos de projeto MIPS:
- maximizar o desempenho;
- minimizar o custo; e
- reduzir o tempo de projeto.

## 1º Princípio: simplicidade favorece regularidade

- Todas as operações têm no máximo três operandos:

```text
destino, origem, origem
```

>[!example] Exemplo
>- em Python: `a = b + c`
>- no MiPS: `add $s0, $s1, $s2`

>[!example] Exemplo
>- em Python: `a = b + c + d`
>- no MiPS:
>
>```assembly
>add $t0, $s1, $s2
>add $s0, $t0, $s3
>```

## 2. Menor significa mais rápido

- Os operadores das instruções aritméticas devem ser registradores
- O compilador associa variáveis a registradores.
- Como são poucos registradores, os programas que usam mais variáveis que tem a disposição a memória principal

![[Pasted image 20260903144342.png]]

### Organização da memória

- A memória é vista como um grande array unidimensional, com endereços sequenciais.
- Um endereço de memória é um índice no array e referencia um byte na memória.
- Bytes são práticos, porém a maioria dos dados são representados por palavras.
- No MIPS 32 uma palavra tem 32 bits.
- Se temos também um barramento de endereço de 32 bits:
	- $2^{32}$ bytes com endereços de byte de $0$ a $2^{32} - 1$
		Ou
	- $2^{32}$ palavras com endereços de byte de $\text{0, 4, 8, 12, 16, 20, 24, 28, ...,} 2^{32} - 4$

### Instruções `load` e `store`

São instruções de acesso a memória:

>[!example] Exemplo:
>- no Python: `a[12] = h + a[18]`
>- no MiPS:
>
>```assembly
>lw $t0, 48($s3)
>add $t0, $s2, $t0
>sw $t0, 72($s3)
>```

- `lw`*(Load word)*: tem o destino no registrador
- `sw` *(Store word)*: tem o destino na memória principal

>[!hint] Importante
>- Operandos aritméticos são registradores, não memória!

## 3. Agilize os casos mais comuns

Nos PCs os dados são armazenados na RAM.

Mas para realizar a soma `a = a + 4`ou `$s3 = $s3 + 4`, usa-se:

```assembly
lw $t0, Const4($s1)
add $s3, $s3, $t0
```

Em algumas arquiteturas, mais da metade das operações são com constantes (no MiPS são chamadas de imediatos). Constantes não residem na memória. Assim, se deve **agilizar** para somar constante (imediato), trazendo-se direto na instrução. Por isso, ao invés de `$s3 = $s3 + 4`, faz-se `addi $s3, $s3, 4`.

### 4. Um bom projeto exige bons compromissos

No hardware de computador os números (dados) e as instruções são  uma série de sinais eletrônicos (alto e baixo).

Formatos (ou tipos) das instruções:
- Tipo R (ou formato R), de registradores
- Tipo I (ou formato I), de imediato
- Tipo J (ou formato J), de salto

<table>
	<tr>
		<th>Instrução / tamanho</th>
		<td>6 bits</td>
		<td>5 bits</td>
		<td>5 bits</td>
		<td>5 bits</td>
		<td>5 bits</td>
		<td>6 bits</td>
	</tr>
	<tr>
		<th>Formato R</th>
		<td>OP</td>
		<td>RS</td>
		<td>RT</td>
		<td>RD</td>
		<td>SHIFT</td>
		<td>FUNCT</td>
	</tr>
	<tr>
		<th>Formato I</th>
		<td>OP</td>
		<td>RS</td>
		<td>RT</td>
		<td colspan="3">Endereço / Valor imediato</td>
	</tr>
	<tr>
		<th>Formato J</th>
		<td>OP</td>
		<td colspan="5">Endereço / Registrador alvo do salto</td>
	</tr>
</table>

Algumas instruções:

| Instrução | Formato |    OP    | RS  | RT  | RD  |   SH    |   FUN    |  ADDR   |
| :-------: | :-----: | :------: | :-: | :-: | :-: | :-----: | :------: | :-----: |
|   `add`   |    R    | `000000` | reg | reg | reg | `00000` | `100000` |    -    |
|   `sub`   |    R    | `000000` | reg | reg | reg | `00000` | `100010` |    -    |
|  `addi`   |    I    | `001000` | reg | reg |  -  |    -    |    -     |  const  |
|   `lw`    |    I    | `100011` | reg | reg |  -  |    -    |    -     | address |
|   `sw`    |    I    | `101011` | reg | reg |  -  |    -    |    -     | address |

### Conversão para Linguagem de Máquina

#### Formato R (Registradores)

![[Código de máquina formato R.excalidraw|700]]

#### Formato I (Imediato)

![[Código de máquina formato I.excalidraw|700]]

- [[Desafio - Compilar para assembly MiPS]]



