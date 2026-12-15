---
criação: 2026-05-04
tags:
  - computação
obsidianUIMode:
professor:
disciplina:
---
![[Pasted image 20260511152704.png]]

| Processo | Instrução     | Vazio | Cheio  | Mutex | Espera |
| :------: | ------------- | :---: | :----: | :---: | :----: |
|    C     | repeat        |   2   |   0    |   1   |        |
|    C     | down(cheio)   |   2   | 0 (-1) |   1   |   C    |
|    P     | repeat        |   2   |   0    |   1   |   C    |
|    P     | produz_dado   |   2   |   0    |   1   |   C    |
|    P     | down(vazio)   |   1   |   0    |   1   |   C    |
|    P     | down(mutex)   |   1   |   0    |   0   |   C    |
|    P     | gravar_buffer |   1   |   0    |   0   |   C    |
|    P     | up(mutex)     |   1   |   0    |   1   |   C    |
|    P     | up(cheio)     |   1   |   1    |   1   |   C    |
|    P     | until(false)  |   1   |   1    |   1   |   C    |
|    C     | down(mutex)   |   1   |   1    |   0   |        |
|    C     | le_buffer     |   1   |   1    |   0   |        |
