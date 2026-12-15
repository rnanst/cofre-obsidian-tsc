---
tags:
  - computação/aoc
  - geradoPorIA
criação: 2026-11-06
obsidianUIMode: preview
---

> [!ia] Texto gerado pelo OpenCode

## Formato da instrução

As instruções do tipo I têm 32 bits e incluem um campo imediato de 16 bits. O significado dos campos depende da instrução:

| Campo | Bits | Função |
| --- | ---: | --- |
| `op` | 31–26 | Opcode que identifica a operação. |
| `rs` | 25–21 | Registrador de origem ou registrador-base. |
| `rt` | 20–16 | Registrador de destino em `addi` e `lw`; segundo operando em `beq`; dado a armazenar em `sw`. |
| imediato | 15–0 | Constante, deslocamento de memória ou deslocamento de desvio, conforme a instrução. |

Ao contrário das instruções [[Datapath instruções R no MIPs|tipo R]], o formato I não tem campos `rd`, `shamt` e `funct`; o campo de 16 bits ocupa essa parte da instrução.

## Percurso pelo datapath

1. **Busca e decodificação:** o [[Program Counter|PC]] fornece o endereço da instrução. A unidade de controle decodifica o opcode, e os campos `rs` e `rt` selecionam os registradores a ler no banco.
2. **Extensão do imediato:** o valor de 16 bits é estendido para 32 bits. Operações aritméticas, acessos à memória e desvios usam extensão de sinal; instruções lógicas imediatas, como `andi` e `ori`, usam extensão com zeros.
3. **Execução:** o multiplexador `ALUSrc` seleciona o imediato estendido como segunda entrada da [[ULA]] em `addi`, `lw` e `sw`. Em `beq`, seleciona o valor lido de `rt` para comparar os dois registradores por subtração.
4. **Acesso à memória e escrita de volta:** `lw` usa o resultado da ULA como endereço, lê a memória de dados e grava o valor em `rt`. `sw` usa o resultado como endereço e grava na memória o valor lido de `rt`. `addi` grava em `rt` o resultado da ULA; `beq` não grava registradores.
5. **Próximo endereço:** normalmente o próximo endereço é `PC + 4`. Em `beq`, se os registradores forem iguais, o endereço de desvio é `PC + 4 + (imediato estendido << 2)`; caso contrário, a execução segue para `PC + 4`.

## Sinais de controle

Valores típicos no datapath monociclo clássico. `X` indica que o sinal não afeta o resultado daquela instrução.

| Instrução | `RegDst` | `ALUSrc` | `MemtoReg` | `RegWrite` | `MemRead` | `MemWrite` | `Branch` | `ALUOp`          |
| --------- | -------: | -------: | ---------: | ---------: | --------: | ---------: | -------: | ---------------- |
| `addi`    |        0 |        1 |          0 |          1 |         0 |          0 |        0 | `00` (soma)      |
| `lw`      |        0 |        1 |          1 |          1 |         1 |          0 |        0 | `00` (soma)      |
| `sw`      |        X |        1 |          - |          0 |         0 |          1 |        0 | `00` (soma)      |
| `beq`     |        - |        0 |          - |          0 |         0 |          0 |        1 | `01` (subtração) |

Os nomes e codificações dos sinais podem variar entre implementações. 

>[!vtbm] Veja também
>- [[AOC - Datapath Monociclo MiPS]] e
>- [[AOC - Instruções e Aritmética no MiPS]].
