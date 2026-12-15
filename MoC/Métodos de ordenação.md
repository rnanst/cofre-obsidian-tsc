---
criação: 2026-06-08
tags:
  - computação
obsidianUIMode: preview
professor: "[[Francisco Rocha]]"
disciplina: "[[Estruturas de dados]]"
---
## Introdução

Em vários momentos, nos deparamos com a necessidade de consultar dados ordenados. Por exemplo: consultar uma palavra em um dicionário; consultar o nome de uma pessoa em uma lista telefônica…

A ordenação é um das das atividades mais utilizadas na computação.

As ordens mais utilizadas são as numéricas e lexicográficas.

## Definição

**Ordenar** corresponde ao processo de rearranjar um conjunto de objetos em alguma forma de classificação, sendo as formas mais usadas a ordem crescente, não crescente, decrescente e não decrescente.

O objetivo principal da ordenação é facilitar a recuperação posterior de itens do conjunto ordenado.

### Problema

- **Entrada**: $A, n$, onde $a_{1}, a_{2}, a_{3}, \dots a_{n}$ é um vetor de $n$ itens.

<table class="tabelaHTML" style="border-left: none; border-top: none; border-right: none">
	<tr style="border: none">
		<td style="border: none; font-size: 0.8em; color: var(--color-accent-2); text-align: center">1</td>
		<td style="border: none; font-size: 0.8em; color: var(--color-accent-2); text-align: center">2</td>
		<td style="border: none; font-size: 0.8em; color: var(--color-accent-2); text-align: center">3</td>
		<td style="border: none; font-size: 0.8em; color: var(--color-accent-2); text-align: center">4</td>
		<td style="border: none; font-size: 0.8em; color: var(--color-accent-2); text-align: center">5</td>
		<td style="border: none; font-size: 0.8em; color: var(--color-accent-2); text-align: center">6</td>
		<td style="border: none; font-size: 0.8em; color: var(--color-accent-2); text-align: center">7</td>
	<tr>
	<tr>
		<td style="text-align: center">10</td>
		<td style="text-align: center">51</td>
		<td style="text-align: center">2</td>
		<td style="text-align: center">18</td>
		<td style="text-align: center">4</td>
		<td style="text-align: center">31</td>
		<td style="text-align: center">13</td>
	<tr>
</table>

- **Saída**:

## Grupos

- **ordenação interna**: feita na memória principal, não precisa de uma memória secundária para o processo;
- **ordenação externa**: quando os dados não cabem na memória principal e devem ser armazenados em um memória secundária.

>[!info] Diferenças
>No método de ordenação interna, qualquer registro poder ser  acessado diretamente, enquanto no método externo é necessário fazer o acesso em bloco.

Existem vários diversos algoritmos para ordenação interna:
- BlubleSort
- SelectionSort
- InsertionSort
- MergeSort
- QuickSort
- HeapSort
- ShellSort
- CoutingSort
- RadixSort

Na escolha de um algoritmo, observar o tempo gasto durante a sua execução.

Para algoritmos de ordenação interna, as medidas de complexidade relevantes contam o número de comparações entre chaves e o número de movimentações de itens de dados.

Outra medida é quantidade de memória utilizada pelo algoritmo. Os métodos preferidos são aqueles que realizam a permutação dos itens no próprio vetor.

### Ordenação por bolha (*BubbleSort*)

Método simples em termos de implementação e menos eficiente.

**Ideia principal**: percorrer o vetor pelo menos $n - 1$ vez, sendo que a cada passagem fazer flutuar para o início o menor (ou para o final o maior) item da sequência.

Seu uso não é recomendado para vetores muito grandes.

Uma maneira mais eficiente de implementar o `BubbleSort` consiste em parar o processo logo que se detecte que, ao longo, de uma passagem não foram efetuadas trocas de chaves.

```python
a = [10, 51, 2, 18, 4, 31, 13]

for i in range(n - 1):
	for j in range(n - 1):
		if a[j] > a[j + i]:
			tmp = a[j]
			a[j] = a[j+1]
			a[j+1] = tmp
```

### Ordenação por Seleção

```python
for i in range(n-1):
	smaller = i
	for j in range(i+1, n):
		if a[j]< a[smaller]:
			smaller = j
		if smaller < i:
			tmp = a[i]
			
			...
```

### Ordenação por inserção

Os itens são inseridos na lista já dentro de uma ordem.

```python
for i in range(n-1):
	k = a[i]
	j = i - 1
	while j > -1 and a[j] > k:
		a[j + 1] = a[j]
		j = j - 1
	a[j + 1] = k
```


## Ordenação por intercalação

### Paradigma de divisão e conquista

Técnica de projeto de algoritmo que envolve o uso de [[recursividade]].

Qual a ideia? 
- a instância dada do problema é dividida em duas ou mais instâncias menores (dividir)
- cada instância menor é resolvida usando o próprio algoritmo que está sendo definido (conquistar)
- as soluções das instâncias menores são combinadas para produzir uma solução da instância original (combinar)

>[!important] Importante
>O algoritmo que usa essa técnica de projeto só será eficiente se a fase de divisão e a fase de combinação forem suficientemente rápidas.

Alguns algoritmos que usam o método da divisão e conquista:
- **busca binária**: divide a instância em duas menores e resolve uma delas; a fase de combinação é vazia.
- ***merge sort***: divide a instância em duas menores (essa fase é muito rápida) e resolve duas instância menores; a fase de combinação é mais lenta;
- ***quick sort***: a fase de divisão é lenta e produz duas instâncias menores; a fase de combinação é mais rápida.

### MergeSort

```ts
function combine<T>(
	arr: T[],
	left: number,
	mid: number,
	right: number,
): T[] {
	const output: T[] = [];
	const leftHalf: T[] = arr.slice(left, mid + 1);
	const rightHalf: T[] = arr.slice(mid + 1, right + 1);
	let i = 0;
	let j = 0;

	while (i < leftHalf.length && j < rightHalf.length) {
		if (leftHalf[i]! <= rightHalf[j]!) {
			output.push(leftHalf[i]!);
			i++;
		} else {
			output.push(rightHalf[j]!);
			j++;
		}
	}

	while (i < leftHalf.length) {
		output.push(leftHalf[i]!);
		i++;
	}

	while (j < rightHalf.length) {
		output.push(rightHalf[j]!);
		j++;
	}

	return output;
}

function mergeSort<T>(
	arr: T[],
	left: number = 0,
	right: number = arr.length - 1,
) {
	if (left >= right) return arr;

	let mid = Math.trunc((left + right) / 2);
	mergeSort(arr, left, mid);
	mergeSort(arr, mid + 1, right);

	const merged = combine(arr, left, mid, right);

	// Atualizando o array original in-place
	for (let i = 0; i < merged.length; i++) {
		arr[left + i] = merged[i]!;
	}

	return arr;
}
```

### QuickSort

Ordena a partir de um elemento pivô. Elementos menores que o pivô são movidos para a esquerda. Elementos maiores são movidos para a direita.

```py
def partition(array, left, right):
	pivot = array[left]
	pos = right + 1
	i = right
	while i >= left:
		if array[i] >= pivot:
		pos -= 1
		array[i], array[pos] = array[pos], array[i]
	i -= 1
return pos

def quicksort(array, left = 0, right = len(array) - 1):
	i = 0
	if right <= left:
		return
	i = partition(array, left, right)
	quicksort(array, left, i + 1)
	quicksort(array, i + 1, right)
```

Como particionar o vetor:
- Percorrer a lista da direita para a esquerda com um índice `i`;
- De `i` até `pos - 1` irão ficar os menores que o pivô 
- De `pos + 1` até right ficarão os maiores que o pivô

O pivô pode ser escolhido de uma dessas formas:
- primeiro elemento;
- mediana;
- aleatório.

## Ordenação Avançada
- [[Counting Sort]]