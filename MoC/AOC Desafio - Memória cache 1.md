---
criação: 2026-12-02
tags:
  - computação
obsidianUIMode: preview
professor: "[[Francisco Rocha]]"
disciplina: "[[Arquitetura e Organização de Computadores]]"
categoria: atividade-faculdade
---
>[!todo] 1\. Mapeamento Direto:
>- Cache de 1024 ($2^{10}$) linhas, com 1 palavra de 32 bits por linha.
>- Fatore o endereço: `00100010 00010001 00100101 00010001`

Para $2^{10}$ linhas, são necessários $10$ bits para identificar a linha. Como é apenas uma palavra por linha, todo o resto ($22$ bits) do endereço vira tag:

- id da linha: `01 00010001` 
- tag: `001000 10000100 01001001`

---

>[!todo] 2\. Mapeamento Direto:
>- Cache de 1024 ($2^{10}$) linhas, com 4 palavras de 32 bits por linha.
>- Fatore o endereço: `00100010 00010001 00100101 00010001`

Como são 4 palavras por linha, pegam-se mais dois bits para identificar a coluna. Para $2^{10}$ linhas, são necessários $10$ bits para identificar a linha. Todo o resto ($20$ bits) do endereço vira tag:

- coluna: `01` (primeira palavra da linha)
- id da linha: `01 01000100`
- tag: `0010 00100001 00010010`
