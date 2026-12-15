---
criação: 2026-06-03
tags:
  - computação
obsidianUIMode: preview
professor: "[[Francisco Rocha]]"
disciplina: "[[Estruturas de dados]]"
---
Contexto da busca de dados:
- Pesquisa por uma página da *web*;
- Procura por um número de telefone na agenda;

Aqui trataremos o problema da busca como:
- Dado um conjunto de itens, onde cada um é identificado por um campo chave, o objetivo é localizar no conjunto, o item que corresponde ao valor de um chave de busca específica.

A chave pode ser um dado simples (número), uma palavra ou um dado complexo.

## Tipos de busca

- o conjunto de itens pode ser:
	- um vetor de dados sequenciais;
	- um lista de encadeada;
	- uma árvore.
- um conjunto de itens pode ser armazenado:
	- totalmente na memória (busca interna);
	- totalmente no armazenamento (busca externa)
	- dividida em ambas.
- vários métodos e estruturas de dados podem ser empregados para se fazer uma busca
- a forma de organizar / ordenar dados pode tornar o processo de busca eficiente:
- Tipos de busca:
	- busca linear
	- busca binária
	- árvore de busca binária
	- hash;
	- busca de largura ou profundidade
### Busca Linear

Dado um conjunto de itens `A` de tamanho `n` e um chave `key`, a busca linear compara `key` com cada item de `A` até encontrar um item de dado de valor igual ao valor de `key`.

```rust
fn main() {
    let a: [i64; 8] = [0, 5, 18, 33, 27, 65, 999, 6];
    let key = 18;
    let index = linear_search(&a, key);
    if index > 0 {
        println!("{key} was found at {index} index.")
    } else {
        println!("{key} was not found.")
    }
}

fn linear_search(
	collection: &[i64; 8],
	key: i64
) -> isize {
	for i in 0..collection.len() {
		if collection[i] == key {
			return i as isize;
		}
	}
	return -1;
}
```

>[!tip] Observações
>- Ideal para lista encadeada;
>- Não é interessante para listas grandes, pois pode desperdiçar tempo e faltar espaço.

#### Busca Linear em Vetor Ordenado

Dados um conjunto de itens ordenados `A` de tamanho $n$ e uma
chave de busca `key`, a busca linear em vetor ordenado compara
`key` com cada item de `A` até encontrar um item de dado de valor
igual ao valor de `key` ou encontre um item de valor maior do que
`key`.

```rust
fn sorted_linear_search(
	list: &[i32],
	key: i32
) -> isize {
    for idx in 0..list.len() {
        if list[idx] == key {
            return idx as isize
        }
    }

    return  -1;
}

fn main() {
    let list: [i32; 8] = [5, 7, 9, 16, 78, 81, 99, 108];
    let key = 8;
    let found = sorted_linear_search(&list, key);

    if found > 0 {
        println!("{key} found at {found} position.")
    } else {
        println!("{key} not found.")
    }
}
```

### Busca Binária

Se os dados estiverem ordenados em um arranjo, pode-se tirar
vantagens dessa ordenação para se fazer uma busca binária.

Dados um conjunto de itens ordenados `A` e uma
chave de busca `key`, a busca binária compara a chave `key` com
o item do meio do vetor A.
- Se igual, busca bem-sucedida.
- Se menor, busca-se na metade à esquerda do arranjo.
- Se maior, busca-se na metade à direita do arranjo.

```ts
function binarySearch<T>(
	arr: Array<T>,
	key: T,
	compareFn?: (a: T, b: T) => number,
): number {
	if (!arr.length) {
		return -1;
	}

	if (compareFn === undefined) {
		if (typeof arr[0] === 'string') {
			compareFn = (a: T, b: T) => {
				return a > b ? 1 : a === b ? 0 : -1;
			};
		} else if (typeof arr[0] === 'number') {
			compareFn = (a, b) => 
				(a as number) - (b as number)
		} else {
			throw new Error('You must pass a compareFn');
		}
	}

	let left = 0;
	let right = arr.length - 1;
	let result = -1;

	while (left <= right) {
		let mid = left + (right - left) / 2;
		let compare = compareFn(arr[mid], key);

		if (compare === 0) {
			result = mid;
			if (mid === 0) {
				break;
			}
		} else if (compare < 0) {
			left = mid + 1;
		} else {
			if (mid === 0) {
				break;
			}
			right = mid - 1;
		}
	}

	return result;
}
```
