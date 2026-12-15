---
tags:
  - computação/aoc
  - geradoPorIA
criação: 2026-11-06
obsidianUIMode: preview
---

> [!ia] Texto gerado pelo OpenCode

## Formato da instrução

Uma instrução do tipo R opera principalmente sobre valores armazenados em registradores. No [[MIPS]], ela possui 32 bits, divididos em campos:

| Campo   |  Bits | Função                                                                                  |
| ------- | ----: | --------------------------------------------------------------------------------------- |
| `op`    | 31–26 | Identifica o formato; para instruções R comuns, vale `000000`.                          |
| `rs`    | 25–21 | Primeiro registrador de origem.                                                         |
| `rt`    | 20–16 | Segundo registrador de origem.                                                          |
| `rd`    | 15–11 | Registrador de destino.                                                                 |
| `shamt` |  10–6 | Quantidade de deslocamento; normalmente zero em operações aritméticas e lógicas comuns. |
| `funct` |   5–0 | Especifica a operação executada pela ULA.                                               |

Por exemplo, `add $t0, $t1, $t2` calcula `$t1 + $t2` e grava o resultado em `$t0`: `rs` corresponde a `$t1`, `rt` a `$t2` e `rd` a `$t0`.

## Percurso pelo datapath

1. **Busca:** o [[Program Counter|PC]] fornece o endereço à memória de instruções, que entrega a instrução. Em paralelo, o circuito calcula `PC + 4`.
2. **Decodificação e leitura:** a unidade de controle reconhece o opcode `000000`. Os campos `rs` e `rt` selecionam os dois registradores lidos no banco de registradores; o campo `rd` identifica o registrador que receberá o resultado.
3. **Execução:** os valores lidos seguem para as entradas da [[ULA]]. Como a instrução usa dois registradores, o multiplexador da segunda entrada seleciona `rt`, não um imediato. O controle da ULA combina `ALUOp` com `funct` para determinar a operação, como soma, subtração, AND, OR ou comparação `slt`.
4. **Escrita de volta:** o resultado da ULA é selecionado pelo multiplexador de write-back e escrito em `rd`. A memória de dados não é lida nem escrita.
5. **Próxima instrução:** para uma instrução R comum, não há desvio; o próximo endereço é `PC + 4`.

## Sinais de controle

No datapath monociclo usual, as instruções R comuns usam estes sinais:

| Sinal | Valor | Efeito |
| --- | --- | --- |
| `RegDst` | 1 | Seleciona `rd` como registrador de destino. |
| `ALUSrc` | 0 | Seleciona o valor lido de `rt` como segunda entrada da ULA. |
| `MemtoReg` | 0 | Seleciona o resultado da ULA para escrita no banco de registradores. |
| `RegWrite` | 1 | Habilita a escrita do resultado em `rd`. |
| `MemRead` | 0 | Não lê a memória de dados. |
| `MemWrite` | 0 | Não escreve na memória de dados. |
| `Branch` / `Jump` | 0 / 0 | Não altera o fluxo sequencial do programa. |
| `ALUOp` | `10` | Indica que a operação da ULA deve ser determinada pelo campo `funct`. |

Os valores exatos de codificação do sinal `ALUOp` podem variar conforme a implementação do controle; `10` é a convenção do datapath monociclo clássico. Veja também [[AOC - Datapath Monociclo MiPS]] e [[AOC - Instruções na ULA MiPS]].
