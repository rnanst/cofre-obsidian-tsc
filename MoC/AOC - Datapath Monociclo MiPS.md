---
criação: 2026-10-05
tags:
  - computação
obsidianUIMode: preview
professor: "[[Francisco Rocha]]"
disciplina: "[[Arquitetura e Organização de Computadores]]"
---
![[datapath-monociclo-mips.png]]

>[!ia] Texto gerado pelo Claude

## 1. Busca da instrução

- O **[[Program Counter|PC]]** guarda o endereço da instrução que deve ser executada e o envia à **Memória de Instruções**.
- A memória devolve a instrução (32 bits), que é guardada no **RI** (Registrador de Instrução).
- Um **Somador** calcula **PC + 4**, o endereço da próxima instrução sequencial, que é guardada no **PC**.

>[!attention] Atenção
>O **PC (*program counter*)** guarda sempre o endereço da próxima instrução

## 2. Decodificação (divisão do RI)

| Campo      | Destino                                |
| ---------- | -------------------------------------- |
| RI\[31-26] | Unidade de **Controle** (opcode)       |
| RI\[25-21] | Registrador de Leitura 1 (`rs`)        |
| RI\[20-16] | Registrador de Leitura 2 (`rt`)        |
| RI\[15-11] | Registrador de Escrita (`rd`), via Mux |
| RI\[15-0]  | **Extensão de Sinal** (16 → 32 bits)   |
| RI\[5-0]   | **Controle ALU** (campo funct)         |
| RI\[25-0]  | Cálculo do endereço de **Jump**        |

## 3. Banco de Registradores

Lê dois registradores (**Valor Lido 1** e **Valor Lido 2**). A escrita ocorre em **Valor Escrito** quando **RegWrite** está ativo.

## 4. Execução (ALU)

- A entrada 1 da ALU vem sempre do Valor Lido 1.
- A entrada 2 passa por um **Mux controlado por ALUSrc**:
    - 0 → Valor Lido 2 (instruções tipo R)
    - 1 → imediato com sinal estendido (`lw`, `sw`, `addi`)
- O **Controle ALU** recebe **ALUOp0/ALUOp1** (da unidade de Controle) e o **funct** (RI\[5-0]) e gera 4 bits (Bit 0 a 3) que definem a operação (soma, subtração, AND, OR, slt...).
- A ALU produz o **Resultado** e o sinal **Zero** (resultado == 0), usado nos desvios.

## 5. Memória de Dados

- **MemRead** habilita a leitura (`lw`) e **MemWrite** a escrita (`sw`).
- O endereço é o resultado da ALU. O dado a escrever vem do Valor Lido 2.

## 6. Escrita de volta (Write-back)

O **Mux de MemToReg** escolhe o que vai ao registrador:

- 0 → resultado da ALU
- 1 → valor lido da memória

O **Mux de RegDest** escolhe o registrador de destino:

- 0 → RI\[20-16] (`rt`, usado em `lw`/`addi`)
- 1 → RI\[15-11] (`rd`, usado em tipo R)

## 7. Cálculo do próximo PC

Há dois Muxes em sequência:

1. **Branch (beq):** o imediato estendido é deslocado 2 bits à esque`rd`a e somado a PC+4, formando o endereço de desvio. O Mux 1 seleciona esse endereço se **Branch AND Zero** for ve`rd`adeiro; caso contrário, segue PC+4.
2. **Jump (j):** RI\[25-0] vira 28 bits após o deslocamento de 2 à esque`rd`a. Eles são concatenados com **PC+4\[31-28]**, formando o **Endereço de Salto** de 32 bits. Se **Jump** estiver ativo, ele sobrepõe o resultado anterior.

O resultado final volta ao PC.

## Resumo dos sinais de controle

| Sinal              | Função                                       |
| ------------------ | -------------------------------------------- |
| RegDest            | Escolhe `rt` ou `rd` como destino            |
| RegWrite           | Habilita escrita nos registradores           |
| ALUSrc             | Escolhe Valor Lido 2 ou imediato             |
| ALUOp0/1           | Informam o tipo de instrução ao Controle ALU |
| MemRead / MemWrite | Leitura / escrita na memória de dados        |
| MemToReg           | Escolhe ALU ou memória para write-back       |
| Branch             | Habilita desvio condicional                  |
| Jump               | Habilita salto incondicional                 |

>[!vtbm] Ver também
>- [[Datapath instruções R no MIPs]]
>- [[Datapath instruções I no MIPs]]
