---
criação: 2026-03-09
tags:
  - computação
obsidianUIMode:
professor: "[[Francisco Rocha]]"
disciplina: "[[Estrutura de Dados]]"
---
Lista é um estrutura de dados formada por um conjutno de elementos que preservam a relação de ordem linear entre eles.
- cada elemento pode ser chamado de *item*, *elemento*, *nó* ou *nodo*.
- cada item pode conter um dado de tipo primitivo ou composto
	- o tipo de dados é o mesmo para todos os itens
- Os itens podem estar fisicamente em ordem (sequencial) ou não na memória
	- lista linear sequencial ou contígua - em ordem
	- lista encadeada - não em ordem
## Operações
- criação
- destruição
- inserção de nó
- remoção de nó
- acesso a um nó da lista (pelo valor e posição)
- alteraçaõ de um nó
- combinação
- divisão
- ordenação
- cópia

## Tipos
De acordo com as operações que podem ser realizadas
- listas
- pilhas
- filas
- deques
### Pilha
- lista linear na qual as inserções e remoções de item ocorrem apenas em uma extremidade chamada *topo*.
- LiFo (*last in first out*) - o último que entra é o primeiro que sai

![](https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Fthumbs.dreamstime.com%2Fb%2Fpilha-de-pratos-77402707.jpg&f=1&nofb=1&ipt=2e4474037f17c7bc301427ef08a6b89898632f382933dc80e7bb7ecf5cfb134c)

### Fila
- lista linear na qual as inserções ocorrem no final e as remoções no início;
- FiFo (*first in first out*) - o primeiro que entra é o primeiro a sair;

![](http://c.files.bbci.co.uk/14DA0/production/_99380458_gettyimages-504930980.jpg)

### Deque (fila de duas pontas)

- lista linear na qual os itens podem inseridos ou removidos nas duas extremidades
- *Double ended-queue* (fila de duas pontas)

### Lista linear sequencial

Além de os itens estarem em uma sequência lógica, estão também armazenados fisicamente em sequência.

Os itens são acomodados em um vetor (*array*):
- alocação estática (tempo de compilação)
- armazenamento contíguo ou sequencial

Quando usar?
- quando se tem em mente um tamanho pré-definido, que não vá precisar redimensionar em tempo de execução.

```python
class Lista:
	def __init__(self):
		self.itens = [] # vetor de elementos
		self.n = 0      # número de itens
		
	def __len__(self):
		return self.n
	
	def insert_item(self, index = self.n, datum)
		self.itens.insert(index, datum)
		self.n += 1
		
	def remove_item(self, index = self.n)
		if index > self.n:
			thrown IndexError()
		if index == self.n
			self.n -= 1
			
		selected_item = self.itens[index]
		for x in range(index, n):
			self.itens[x] = self[x+1]
		self.n -= 1
		return selected_item
		
	def remove_item_by_value(self, value):
		# implementar
	
	def update_itens(self, index, datum):
		if index > self.n:
			throw IndexError()
			
		if self.n == index or self.n = 0
			self.itens[index] = datum
		else:
			for x in range(index, n):
				self.itens[x+1] = self.itens[x]
			self.itens[index] = datum
```

