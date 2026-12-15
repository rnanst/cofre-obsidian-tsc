---
criação: 2026-07-01
tags:
  - computação
  - geradoPorIA
obsidianUIMode: preview
categoria: referência
links:
  - "[[Métodos de ordenação]]"
referência:
---
%% >[!ia] Texto gerado pelo Antigravity CLI %%

O **Counting Sort** é um [[Métodos de ordenação|método de ordenação]] linear que não utiliza comparações entre chaves para ordenar um vetor. Diferente de algoritmos baseados em comparação, como o Quick Sort ou Merge Sort, o Counting Sort aproveita o conhecimento sobre a faixa de valores do vetor de entrada para ordenar os elementos contando suas ocorrências. Esse método é classificado como um algoritmo de ordenação estável (preserva a ordem relativa de elementos com chaves iguais) que requer [[Estruturas de dados|estruturas de dados]] auxiliares como vetores.

## Funcionamento do algoritmo

O algoritmo opera contando a quantidade de vezes que cada elemento aparece no conjunto de dados e usa essas frequências acumuladas para mapear diretamente cada elemento à sua posição ordenada no vetor de saída.

Abaixo é descrito o passo a passo detalhado do funcionamento do algoritmo:

1. **Determinação do intervalo**: Identifica-se o valor máximo ($max$) e, opcionalmente, o valor mínimo ($min$) no vetor de entrada para determinar a amplitude dos dados ($k = max - min + 1$).
2. **Inicialização do vetor de contagem**: Cria-se um vetor auxiliar chamado `count` com tamanho igual ao intervalo ($k$), inicializado inteiramente com zeros.
3. **Registro das frequências**: Percorre-se o vetor de entrada e, para cada elemento $x$ encontrado, incrementa-se o contador na posição correspondente do vetor `count` (usando o índice $x - min$).
4. **Acumulação dos valores**: Modifica-se o vetor `count` de modo que cada índice armazene a soma dele mesmo com o valor do índice anterior ($count[i] = count[i] + count[i-1]$). Com isso, cada posição do vetor de contagem passa a indicar o número de elementos menores ou iguais à chave correspondente.
5. **Construção do vetor ordenado**: Cria-se um vetor de saída do mesmo tamanho do vetor de entrada. Percorre-se o vetor de entrada de trás para frente (da direita para a esquerda) a fim de garantir a estabilidade do algoritmo. Para cada elemento $x$:
   - Consulta-se a posição acumulada dele no vetor de contagem: $pos = count[x - min] - 1$.
   - Insere-se o elemento no vetor de saída nessa posição: $saida[pos] = x$.
   - Decrementa-se o valor no vetor de contagem: $count[x - min] = count[x - min] - 1$.
6. **Atualização do vetor original**: Copiam-se os elementos do vetor de saída de volta para o vetor original.

## Limitações do método

Embora eficiente sob certas circunstâncias, o Counting Sort apresenta as seguintes desvantagens e limitações:

- **Dependência da amplitude dos valores ($k$)**: A eficiência espacial e temporal do algoritmo está diretamente atrelada ao tamanho do intervalo de valores possíveis. Se a amplitude for muito maior do que o número de elementos a ordenar ($k \gg n$), o consumo de memória será excessivo e a complexidade de tempo se degradará. Por exemplo, ordenar uma lista de 5 elementos contendo `[1, 5, 2, 8, 1000000]` exigirá alocação de um vetor auxiliar com 1 milhão de posições.
- **Tipos de dados restritos**: Tradicionalmente, o Counting Sort funciona apenas com números inteiros (ou dados mapeáveis a índices discretos de um vetor). Ele não pode ser aplicado diretamente a números de ponto flutuante de precisão arbitrária ou strings complexas sem sofrer modificações substanciais.
- **Não é um algoritmo in-place**: Exige memória adicional proporcional ao tamanho do vetor de entrada e à faixa de chaves, requerendo $O(n + k)$ de espaço adicional.

## Casos de uso ideais

O Counting Sort é altamente indicado nas seguintes situações:

- **Chaves com pequeno intervalo numérico**: Quando o intervalo de valores possíveis ($k$) é menor ou aproximadamente igual ao número de elementos ($n$), ou seja, $k = O(n)$.
- **Sub-rotina de ordenação**: Ele é muito utilizado como a etapa de ordenação estável interna do algoritmo [[Radix Sort]].
- **Ordenação estável exigida**: Situações em que é crucial preservar a ordem original de elementos que possuam chaves idênticas.

## Implementações em TypeScript

Abaixo constam dois exemplos de implementação do Counting Sort em TypeScript.

### Versão para inteiros não negativos (0 a max)

Esta versão simplificada assume que o vetor contém apenas inteiros positivos ou zero.

```typescript
function countingSort(arr: number[]): number[] {
  if (arr.length === 0) return arr;

  // Encontra o valor máximo no array
  let max = arr[0];
  for (let i = 1; i < arr.length; i++) {
    if (arr[i] > max) {
      max = arr[i];
    }
  }

  // Inicializa os arrays auxiliares
  const count = new Array(max + 1).fill(0);
  const output = new Array(arr.length);

  // Armazena a frequência de cada número
  for (let i = 0; i < arr.length; i++) {
    count[arr[i]]++;
  }

  // Acumula os valores de contagem
  for (let i = 1; i <= max; i++) {
    count[i] += count[i - 1];
  }

  // Constrói o array ordenado de forma estável
  for (let i = arr.length - 1; i >= 0; i--) {
    output[count[arr[i]] - 1] = arr[i];
    count[arr[i]]--;
  }

  return output;
}
```

### Versão robusta para inteiros positivos e negativos

Esta versão calcula o valor mínimo para dar suporte a números negativos e otimizar o uso do espaço de memória no vetor de contagem.

```typescript
function countingSortGeral(arr: number[]): number[] {
  if (arr.length === 0) return arr;

  // Encontra os limites mínimo e máximo do array
  let min = arr[0];
  let max = arr[0];
  for (let i = 1; i < arr.length; i++) {
    if (arr[i] > max) max = arr[i];
    if (arr[i] < min) min = arr[i];
  }

  const range = max - min + 1;
  const count = new Array(range).fill(0);
  const output = new Array(arr.length);

  // Registra as ocorrências considerando o deslocamento (min)
  for (let i = 0; i < arr.length; i++) {
    count[arr[i] - min]++;
  }

  // Acumula as contagens
  for (let i = 1; i < range; i++) {
    count[i] += count[i - 1];
  }

  // Constrói o array ordenado de forma estável
  for (let i = arr.length - 1; i >= 0; i--) {
    output[count[arr[i] - min] - 1] = arr[i];
    count[arr[i] - min]--;
  }

  return output;
}
```
