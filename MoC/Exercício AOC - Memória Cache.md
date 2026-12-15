---
criação: 2026-11-27
tags:
  - computação
obsidianUIMode: preview
professor: "[[Francisco Rocha]]"
disciplina: "[[Arquitetura e Organização de Computadores]]"
categoria: atividade-faculdade
---
>[!todo] Questão 1
>Considerando um espaço de endereçamento de 1 Giga. Como ficaria a divisão de bits do barramento de endereços para uma cache de 2048 posições (linhas) que trabalha com blocos de 8 palavras?

$$
\begin{align}
\text{1 Giga} &= 2^{30}\\
\log_{2}{2048} &= 11\\
\log_{2}{8} &= 3
\end{align}
$$

- São necessários 11 bits para definir o id da linha.
- São necessários 3 bits para definir a palavra dentro da linha.
- Como o espaço de endereçamento é de 1 Giga, então são 30 bits a palavra.

|   Tag   |  Linha  | Palavra |
| :-----: | :-----: | :-----: |
| 16 bits | 11 bits | 3 bits  |

---

>[!todo] Questão 2
>(POSCOMP 2011 - 30) Um sistema de computador possui um mapa de memória de 4 Gbytes, usando endereçamento a byte e uma memória cache com organização de mapeamento direto. A cache tem capacidade de armazenar até 1.024 palavras de 32 bits provenientes do mapa de memória. Assuma que a cache sempre é escrita de forma atômica com quatro bytes vindos de um endereço de memória alinhado em uma fronteira de palavra de 32 bits, e que ela usa 1 bit de validade por linha de cache. Neste caso, as dimensões do rótulo (tag) da cache, do índice e o tamanho da cache são, respectivamente:
>
>a) 12 bits, 18 bits e 54.272 bits
>
>b) 14 bits, 18 bits e 56.320 bits
>
>c) 20 bits, 10 bits e 54.272 bits
>
>d) 20 bits, 12 bits e 54.272 bits
>
>e) 22 bits, 10 bits e 56.320 bits

- 4 GB
- 32 bits
- 1024 palavras -> $2^{10}$
- $2^{4} = 16$ -> 16 palavras por linha?

| Id | Tag | Palavra |
| :---: | :---: | :---: |
| 10 bits | 18 bits  | 4 bits |

- não há essa alternativa.
- logo, vou presumir que "escrita de forma atômica", quer dizer "uma palavra por linha":

| Id | Tag |
| :---: | :---: |
| 10 bits | 22 bits  |

Resposta: E.

>[!ia] Resposta do Claude:
>**Resolução**
>
>- Mapa de 4 GB com endereçamento a byte: $2^{32}$ bytes, então o endereço tem **32 bits**.
>- Cada palavra tem 4 bytes (32 bits), então o offset de byte dentro da palavra usa **2 bits**.
>- A cache guarda 1024 palavras, com uma palavra por linha: $1024 = 2^{10}\text{ linhas}$, então o **índice tem 10 bits**.
>- Tag = 32 − 10 − 2 = **20 bits**
>- Tamanho por linha = 32 bits de dados + 20 bits de tag + 1 bit de validade = 53 bits.
>- Tamanho total = 1.024 × 53 = **54.272 bits**.
>
>Resultado: 20 bits, 10 bits e 54.272 bits, que é a **alternativa C**, não a E.
