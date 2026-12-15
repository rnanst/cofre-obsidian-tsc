---
criação: 2026-03-11
tags:
  - computação
obsidianUIMode: preview
professor: "[[Francisco Rocha]]"
disciplina: "[[Estrutura de Dados]]"
---
## Lista

Uma lista sequencial estática:
- ocupa espaço contíguo de memória
- permite acesso aleatório aos itens
- é dimensionado com número máximo de itens

Um estrutura sequencial dinâmica:
- ocupa um espaço contíguo de memória
- (de)crescem à medida que itens são inseridos ou removidos
- exemplo: `list` do Python.

## Lista encadeada simples

Uma estrutura ligada (ou encadeada) dinâmica:
- não ocupa um espaço contíguo na memóriacho
- (de)crescem à medida que itens são inseridos ou removidos
 
>[!important]
>Não são predefinidos nas linguagens de programação

- é um estrutura dinâmica e linear:
	- **linear** porque existe uma relação de ordem entre os itens;
	- **dinâmica** porque…

A unidade básica de uma lista ligada é o nó (ou *item*, ou *elemento*) e possui basicamente dois campos:
- **informação** (ou **item de dado**)  (`info`)
- **link** para o próximo item (`prox`)

A cabeça da lista também é uma estrutura com campos:
- os links para o primeiro (`prim`) e para o último item (`ult`);
- um campo para a quantidade de nós (`tam`) contidos na lista

```ts
class Elemento<T> {
	valor: T;
	prox: Elemento<T> | null;

	constructor(valor: T) {
		this.valor = valor;
		this.prox = null;
	}
}

export class ListaEncadeada<T> {
	primeiro: Elemento<T> | null;
	ultimo: Elemento<T> | null;
	tamanho: number;

	constructor(item?: T) {
		this.primeiro = null;
		this.ultimo = null;
		this.tamanho = 0;

		if (Array.isArray(item)) {
			item.forEach(i => this.adicionar(i));
		}
		if (item !== undefined) {
			this.adicionar(item);
		}
	}

	*[Symbol.iterator](): Generator<T> {
		let itemAtual = this.primeiro;
		while (itemAtual) {
			yield itemAtual.valor;
			itemAtual = itemAtual.prox;
		}
	}

	toString() {
		let string = '';
		let indiceAtual = 0;
		let itemAtual = this.primeiro;

		while (indiceAtual < this.tamanho) {
			string += `${itemAtual?.valor} `;
			itemAtual = itemAtual!.prox;
			indiceAtual++;
		}

		return `[ ${string}]`;
	}

	get length() {
		return this.tamanho;
	}

	adicionar(item: T) {
		const novoItem = new Elemento(item);

		if (this.tamanho === 0) {
			this.primeiro = novoItem;
			this.ultimo = novoItem;
		} else {
			this.ultimo!.prox = novoItem;
			this.ultimo = novoItem;
		}

		this.tamanho++;
	}

	inserir(item: T, indice: number) {
		indice = Math.trunc(indice);

		if (indice < 0 || indice >= this.tamanho) {
			throw new Error('Indice fora do intervalo');
		}

		if (indice === this.tamanho) {
			this.adicionar(item);
			return;
		}

		const novoItem = new Elemento(item);
		let itemAtual = this.primeiro;
		let itemAnterior;
		let indiceAtual = 0;

		do {
			if (indice === indiceAtual) {
				if (indice === 0) {
					novoItem.prox = this.primeiro;
					this.primeiro = novoItem;
				} else {
					itemAnterior!.prox = novoItem;
					novoItem.prox = itemAtual;
				}
				break;
			} else {
				itemAnterior = itemAtual;
				itemAtual = itemAtual!.prox;
				indiceAtual++;
			}
		} while (itemAtual);

		this.tamanho++;
	}

	remover(indice: number) {
		indice = Math.trunc(indice);

		if (this.tamanho === 0) {
			throw new Error('Impossível remover. A lista está vazia.');
		}

		if (indice < 0 || indice >= this.tamanho) {
			throw new Error('Indice fora do intervalo');
		}

		let itemAtual = this.primeiro;
		let itemAnterior: Elemento<T> | null = null;
		let itemPosterior: Elemento<T> | null = this.primeiro!.prox;
		let indiceAtual = 0;

		while (itemAtual) {
			if (indice === indiceAtual) {
				if (indiceAtual === 0) {
					this.primeiro = itemPosterior;
				} else {
					itemAnterior!.prox = itemPosterior;
				}

				if (indiceAtual === this.tamanho - 1) {
					this.ultimo = itemAnterior;
				}

				break;
			} else {
				indiceAtual++;
				itemAnterior = itemAtual;
				itemAtual = itemAtual.prox;
				itemPosterior = itemAtual!.prox;
			}
		}

		this.tamanho--;
	}

	buscar(criterio: T) {
		let indice = 0;
		let itemAtual = this.primeiro;

		while (itemAtual) {
			if (itemAtual.valor === criterio) {
				return indice;
			} else {
				itemAtual = itemAtual.prox;
				indice++;
			}
		}

		return -1;
	}

	atualizar(valor: T, indice: number) {
		if (this.tamanho === 0) return;

		indice = Math.trunc(indice);

		if (indice < 0 || indice >= this.tamanho) {
			throw new Error('Indice fora do intervalo');
		}

		let indiceAtual = 0;
		let itemAtual = this.primeiro;
		let itemAnterior: Elemento<T> | null = null;

		const novoItem = new Elemento(valor);

		while (indiceAtual < this.tamanho) {
			if (indiceAtual === indice) {
				if (indiceAtual === 0) {
					novoItem.prox = this.primeiro!.prox;
					this.primeiro = novoItem;
				} else if (indiceAtual === this.tamanho - 1) {
					itemAnterior!.prox = novoItem;
					this.ultimo = novoItem;
				} else {
					novoItem.prox = itemAtual!.prox;
					itemAnterior!.prox = novoItem;
				}
				return;
			} else {
				itemAnterior = itemAtual;
				itemAtual = itemAtual!.prox;
				indiceAtual++;
			}
		}
	}

	obter(indice: number) {
		indice = Math.trunc(indice);

		let indiceAtual = 0;
		let itemAtual = this.primeiro;

		while (indiceAtual < this.tamanho) {
			if (indice === indiceAtual) {
				return itemAtual!.valor;
			} else {
				indiceAtual++;
				itemAtual = itemAtual!.prox;
			}
		}

		return undefined;
	}
}

```

## Lista duplamente encadeada

Lista encadeadas simples trazem o problema de que não é possível percorrê-la no sentido fim -> início, sempre do início pro fim.

Tampouco é possível inserir um novo nó em uma determinada posição sem ter um ponteiro temporário para o item na posição anterior.

