---
criação: 2026-11-17
tags:
  - computação/aoc
obsidianUIMode: preview
professor: "[[Francisco Rocha]]"
disciplina: "[[Arquitetura e Organização de Computadores]]"
categoria: aula
---
## Hierarquia de memória

A hierarquia de memória organiza os diferentes tipos de memória de um computador em **níveis**, equilibrando três características que não podem ser todas maximizadas ao mesmo tempo: **velocidade**, **capacidade** e **custo**.

| Nível                    | Tecnologia | Velocidade | Capacidade | Custo por bit |
| ------------------------ | ---------- | ---------- | ---------- | ------------- |
| Registradores            |            | Altíssima  | bytes      | Altíssimo     |
| Cache (L1, L2, L3)       | SRAM       | Muito alta | KB a MB    | Alto          |
| Memória principal        | DRAM       | Média      | GB         | Médio         |
| Armazenamento secundário | SSD / HD   | Baixa      | GB a TB    | Baixo         |

Quanto mais perto do processador, **mais rápida, menor e mais cara** é a memória. Quanto mais longe, o inverso.

## Diferenças entre memórias

- **SRAM**
	- valor armazenado em um par de portas inversoras (flip-flops)
	- mais rápida porem usa mais espaço físico que a DRAM
- **DRAM**
	- valor armazenado como carga de um capacitor (*refresh*)
	- menor porém mais lenta do que SRAM (fator de 5 a 10)

## Princípio básico da execução de programa

- Objetivos do sistema:
	- ***custo médio***: custo do nível de memória mais barato (disco);
	- ***velocidade do sistema***: velocidade do nível mais rápido (cache)

- Apesar dos avanços da memória, ainda demorava muito para os dados irem da memória principal para o processador.

>[!tip] Observações importantes
>- Quando um programa é executado, a maioria dos acessos é feito a um pequeno número de posições de memória
>- 90% do tempo de execução de um programa são gastos com apenas 10% do código


### Princípio da Localidade

- Princípio que justifica o uso da hierarquia de memória. Um programa acessa uma porção relativamente pequena do espaço endereçável em um instante qualquer.

- **Localidade temporal**
	- na execução de um programa, se um item é referenciado, ele tende a ser referenciado, ele tende a ser referenciado novamente.
	- Exemplo: *loops*, instruções e dados

![[Pasted image 20261201140813.png]]

- **Localidade espacial**
	- Na execução de um programa, se um item é referenciado, itens cujos endereços são próximos a esse tendem a ser referenciados também.
	- Exemplo: acesso a dados de um *array*.

## Memória cache

Devido a lentidão da memória comparado à CPU, o princípio da localidade foi explorado pra melhorar o desempenho, através da memória cache:
- pequena mas muito rápida
- colocada entre a CPU e a memória principal.

![[memoria-cache-1.excalidraw#^as-image,padding=16|600]]

### Níveis

- Nível 1 (L1): no próprio chip do processador.
- Nível 2 (L2): chip separado, acoplada ao processador.
- Nível 3 (L3): chip na placa-mãe.

![[memoria-cache-2.excalidraw#^as-image,padding=16|600]]

### Localização

- A cache é colocada mais próxima (dentro) da CPU do que a MP, o que evita atrasos de comunicação em um barramento compartilhado.

### Utilização

- Sempre que a CPU precisa buscar uma nova instrução ou dado, ela acessa a memória cache.
- Se a instrução ou dado estiver na cache, chama-se de acerto ou *cache hit*
- Se a instrução ou dado não estiver na cache chama-se de falta ou *cache miss*.
- O grupo de instruções a que a instrução pertence é transferida da MP para a cache, considerando o princípio da localidade espacial.
- Em qualquer instante, um subconjunto dos blocos da memória principal reside na cache.

### Funcionamento

![[memoria-cache-3.excalidraw|700]]

- Área de memória rápida e com informações dinâmicas.
- Mudança constante de dados
- Como possui tamanho menor fica com apenas parte dos dados do nível mais abaixo.
	- Como saber que o dado procurado está na cache?
	- Se estiver, como encontrá-lo?
- A CPU não sabe onde, na memória física, está o dado. Ela apenas gera endereços e a hierarquia de memória se encarrega de acessar a informação endereçada.
- Então, como pesquisar um dado na cache?
	- Fazer cache com todos endereços não faz sentido
		- ela não teria sentido de existir
		- custo por *byte*
	- Efetuar varredura sequencial na cache leva muito tempo.
- Uma solução: Fazer mapeamento de endereços.
	- Objetivo: Relacionar informações (dados ou instruções) da memória principal com posições da cache.
	- Formas de mapeamento de memória cache:
		- Direto
		- Associativo
		- Conjunto associativo (ou Associativo por conjunto)

```mermaid
%%{init: {"flowchart": {"curve": "stepAfter"}}}%%
flowchart
	A([Início]) --> B[Recebe endereço da CPU]
	B --> C{O bloco está na memória cache?}
	C -- Sim --> D[Obtém o conteúdo da palavra no endereço RA e entrega para CPU]
	C -- Não --> E[Efetua acesso à memória principal para obter bloco que contém RA] 
	E --> F(Aloca linha de cache)
	F --> G(Carrega o bloco da memória principal na linha de cache)
	G --> H[Entrega a palavara em RA para a CPU]
	D --> I([Fim])
	H --> I
	style A fill: green
	style C fill: orange
	style I fill: #ba2012
```

## Mapeamento da memória

### Mapeamento direto

- Forma mais simples, uma posição na cache depende do endereço da palavra na MP.
- Políticas:
	- **Mapeamento de endereços** entre cache e memória.
		- Cada palavra da MP tem uma posição fixa na cache.
		- Um bloco de palavras é mapeado para mesma linha de cache.
	- **Escrita**: como fazer a consistência de dados entre cache e memória.
		- cada bloco é armazenado na linha de cache onde está mapeado.
	- **Substituição**: qual bloco descartar da cache?
		- se a linha de cache mapeada estiver ocupada, ela é reescrita pelo bloco chamado.
- Exemplo:
	- Uma cache de 4 linhas, 1 palavra por posição
	- MP de 32 endereços, com palavras de 8 bits dividida em 8 blocos de 4 palavras.
	- O barramento de endereço da MP possui 8 bits.
	- Cada linha de cache pode ser endereçada com 2 bits (4 linhas).
	- Neste mapeamento será usado os 2 bits menos significativos do barramento de endereço para identificar a linha da cache.

| Linha   |  BitV  |    Tag    | Palavra (Dados/instruções) |
| :-----: | :----: | :-------: | -------------------------- |
|   `00`  |   `0`  |           |                            |
|   `01`  |   `0`  |           |                            |
|   `10`  |   `1`  |   `00100` |                            |
|   `11`  |   `1`  |           |                            |

- **Bit de validade (BitV)**: indica se a posição da cache está ocupada ou contém lixo.
- **Tag (rótulo)**: para cada posição da cache, identifica qual das palavras está na cache.
- **Palavra**: o conteúdo armazenado transferido da memória principal para a cache.

#### Algoritmo

**1. Calcular o mod do endereço**  
`posição = endereço mod nº de posições da cache`.  
Se o número de posições for potência de 2, isso equivale a pegar os **bits menos significativos** do endereço (o "índice"). Por exemplo, com 8 posições, os 3 últimos bits do endereço dão a posição.

**2. Verificar o bit de validade**

- **Válido (1):** a posição já tem um dado carregado, então passa para a verificação da TAG.
- **Inválido (0):** a posição está vazia (ex.: cache recém-iniciada). Ocorre **cache miss** e vai para o passo 4.

**3. Comparar a TAG**  
A TAG guarda os **bits mais significativos** do endereço, ou seja, a parte que não foi usada como índice. Ela identifica *qual* endereço da memória está ocupando aquela posição.

- **TAG diferente:** a posição guarda o dado de outro endereço. **Cache miss**, vai para o passo 4.
- **TAG igual:** é o dado procurado. **Cache hit**, lê a posição e vai direto para o passo 7.

**4. Buscar o dado no nível inferior**  
Em caso de miss, o dado é buscado no próximo nível da hierarquia (outra cache ou a memória principal).

**5. Colocar na posição**  
O dado buscado é gravado na posição da cache, substituindo o que estava lá. Atualiza-se também a TAG e o bit de validade passa a 1.

**6. Efetuar a leitura**  
Agora o dado está na cache e é entregue ao processador.

**7. Fim**

#### Exemplo rápido

Cache com 8 posições (3 bits de índice) e endereço `10110` (22):

- Índice = 3 bits menos significativos = `110` (posição 6)
- TAG = bits restantes = `10`
- Se a posição 6 for válida e tiver TAG `10` → **hit**. Caso contrário → **miss**, busca na memória e grava lá com TAG `10`.

#### Mais de uma palavra por linha

![[memoria-cache-4.excalidraw|700]]

#### Vantagens e desvantagens

| Vantagens                                         | Desvantagens                                                                         |
| ------------------------------------------------- | ------------------------------------------------------------------------------------ |
| Hardware barato                                   | Pode ter mau aproveitamento das posições da cache (dependendo dos endereços gerados) |
| Procura simples (posição fixa)                    | Usa parte da cache para controle                                                     |
| Não existe escolha da vítima (é dada pelo módulo) |                                                                                      |
| Simplicidade / Velocidade.                        |                                                                                      |

>[!tldr] Desafio
>[[AOC Desafio - Memória cache 1]]

### Mapeamento associativo

- Não determina um local fixo na cache, o endereço da memória principal é mapeado para qualquer posição da cache.
	- a *tag* não fica na cache e sim em memória associativa.
	- pode ter *bit* de validade ou usar *tag* com valor inválido para determinar se a posição tem uma informação válida.
- Consequências: Necessita fazer procura de dado e política de substituição

#### Funcionamento com 1 palavra por linha
![[memoria-cache-5.excalidraw|700]]

#### Funcionamento com mais de uma palavra por linha

![[memoria-cache-6.excalidraw|700]]

#### Políticas de substituição

- **Randômica**: 
	- Escolhe aleatoriamente a posição a substituir.
	- Simples, mas sujeito a aumentar o número de cache miss.
- **Contador**: 
	- Um contador baseado em algum clock aponta para a próxima posição a ser substituída.
	- Simples, mas igual à política randômica, está sujeita a aumentar o número de *cache miss*.
- **LFU (*Least Frequent Used*)**: 
	- Posição da cache usada menos frequentemente é substituída.
	- Escolha necessita de mecanismo de contagem para cada acesso.
- **LRU (*Least Recent Used*)**: 
	- Posição da cache que deixou de ser usada a mais tempo será substituída.
	- A escolha necessita de variável de tempo a cada acesso e comparação.

#### Resumo

```mermaid
%%{init: {"flowchart": {"curve": "stepBefore"}}}%%
flowchart
	endr([Endereço])
	tag(Tag)
	palv(Palavra)
	cache{Cache}
	vetor(Vetor de Tags)
	full{Cache cheia?}
	subs(Políticas de substituição)
	apensa(Apensa na cache)
	mp[(Memória Principal)]
	ins(Insere bloco na cache)
	fim([Retorna palavra])
	
	endr --> tag
	endr --> palv
	tag -- busca no --> vetor
	palv --> cache
	vetor --> cache
	cache -- Encontrado --> fim
	cache -- Não encontrado --> full
	full -- Não --> apensa
	full -- Sim --> subs
	apensa --> mp
	subs --> mp
	mp --> ins --> fim
	
	click subs "[[#Políticas de substituição]]"
```
