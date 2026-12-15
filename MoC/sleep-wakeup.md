---
criação: 2026-04-29
tags:
  - computação
obsidianUIMode:
professor:
disciplina:
---
Primitivas que bloqueiam os processos concorrentes.
<table style="width: 100%">
<tr>
<td>
<code>
void produtor(){
	int item;
	while() {
		produz_item(&item)
	}
}
</code>
</td><td>
Texto da Coluna 2
</td></tr></table>

| Processo | Instrução              |  n  | cont | bloqueado |
| :------: | ---------------------- | :-: | :--: | :-------: |
|    C     | `if cont === 0`        |  3  |  0   |           |
|    C     | `sleep`                |  3  |  0   |     C     |
|    P     | `produz_item(&item)`   |  3  |  0   |     C     |
|    P     | `if cont === n`        |  3  |  0   |     C     |
|    P     | `insere(&fila.item)`   |  3  |  0   |     C     |
|    P     | `cont = cont + 1`      |  3  |  1   |     C     |
|    P     | `if cont === 1`        |  3  |  1   |     C     |
|    P     | `wakeup(C)`            |  3  |  1   |           |
|    C     | `if cont === 0`        |  3  |  1   |           |
|    C     | `item = remove(&fila)` |  3  |  1   |           |
|    C     | `cont = cont - 1`      |  3  |  0   |           |
|    P     | `produz_item(&item)`   |  3  |  0   |           |
|    P     | `if cont == n`         |  3  |  0   |           |
|    P     | `insere(&fila.item)`   |  3  |  0   |           |
|    P     | `cont = cont + 1`      |  3  |  1   |           |
|    C     | `if cont == n - 1`     |  3  |  1   |           |
|    C     | `consome_item(item)`   |  3  |  1   |           |
|    C     | `if cont === 0`        |  3  |  1   |           |
|    C     | `item = remove(&fila)` |  3  |  1   |           |
|    C     | `cont = cont - 1`      |  3  |  0   |           |
|    P     | `if cont === 1`        |  3  |  0   |           |
|    P     | `wakeup(C)`            |  3  |  0   |           |
|    P     | `produz_item(&item)`   |  3  |  0   |           |
|    P     | `if cont === n`        |  3  |  0   |           |
|    P     | `insere(&fila.item)`   |  3  |  0   |           |
|    P     | `cont = cont + 1`      |  3  |  1   |           |
|    C     | `if cont == n - 1`     |  3  |  1   |           |
|    C     | `wakeup(P)`            |  3  |  1   |           |
|    C     | `consome_item(item)`   |  3  |  1   |           |
|    C     | `if cont === 0`        |  3  |  1   |           |
|    P     | `if cont === 1`        |  3  |  1   |           |
|    P     | `wakeup(C)`            |  3  |  1   |           |
|    P     | `produz_item(&item)`   |  3  |  1   |           |
|    P     | `if cont === n`        |  3  |  1   |           |
|    P     | `insere(&fila.item)`   |  3  |  1   |           |
|    P     | `cont = cont + 1`      |  3  |  1   |           |
|    P     | `if cont === 1`        |  3  |  1   |           |
|    C     | `item = remove(&fila)` |  3  |  1   |           |
|    C     | `cont = cont - 1`      |  3  |  0   |           |
|    P     | `produz_item(&item)`   |  3  |  0   |           |
|    P     | `if cont === n`        |  3  |  0   |           |
|    P     | `insere(&fila.item)`   |  3  |  0   |           |
|    P     | `cont = cont + 1`      |  3  |  1   |           |
|    P     | `if cont === 1`        |  3  |  1   |           |
|    P     | `wakeup(C)`            |  3  |  1   |           |
|    P     | `produz_item(&item)`   |  3  |  0   |           |
|    P     | `if cont === n`        |  3  |  0   |           |
|    P     | `insere(&fila.item)`   |  3  |  0   |           |
|    P     | `cont = cont + 1`      |  3  |  1   |           |
|    P     | `if cont === 1`        |  3  |  1   |           |
|    P     | `wakeup(C)`            |  3  |  0   |           |
