---
criação: 2025-08-29
tags:
  - computação
obsidianUIMode:
professor: "[[Francisco Rocha]]"
disciplina: Introdução à Computação
---
- Representação e armazenamento de dados
	- distinção entre dados e informação:
		- *dados* =valores básicos; podem ser desestruturados e carecer de contexto;
		- *informação* = são dados já organizados e processados;
	- para ser armazenado no computador, o dado precisa ser convertido papra uma representação em padrão binário;

## Números inteiros

- Um número é convertido para a base binária para ser armazenado na memória do computador
- sem sinal (*unsigned*)
	- números naturais
	- A maioria dos computadores define uma constante para o **maior número inteiro sem sinal**: $2^n -1$ , sendo $n$ o tamanho da palavra de computador.
		- P.ex.:  na arquitetura de 64 bits, esse número seria $2^{64} - 1$ 
		- se passar desse tamanho haverá erro (*overflow*).

- com sinal
	- negativos e positivos

| Sistema             | Forma como trata negativo                                                                    |
| ------------------- | -------------------------------------------------------------------------------------------- |
| Sinal e magnitude   | O bit mais signficativo determina o sinal (`0` para positivo e `1` para negativo).           |
| Complemento de dois | O bit mais significativo representa o sinal, mas ele também faz parte da formação do número. |

