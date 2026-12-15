---
tags:
  - computação/ape
criação: 2025-11-17
obsidianUIMode: preview
---
## Classe `Temperature` — Conversor Termométrico

Implemente uma classe Temperature que represente uma temperatura em graus Celsius.

> [!info] Requisitos
> Construtor recebe um valor em Celsius.
> Atributo privado `_celsius` .
> Métodos:
> - `to_fahrenheit()` → retorna o valor convertido.
> - `to_kelvin()` → retorna o valor convertido.
> - `increase(value)` → aumenta a temperatura.
> - `decrease(value)` → diminui a temperatura.
> Criar um código de teste convertendo várias temperaturas.

## Classe `BankAccount` — Conta Bancária Simplificada

Implemente uma classe que simule uma conta bancária.
> [!info] Requisitos
>- Atributos privados: `_owner` , `_balance` .
>- Construtor recebe o nome do titular e saldo inicial.
>- Métodos:
>	- `deposit(value)`
>	- `withdraw(value)`
>		- só permite saque se houver saldo
>- `get_balance()`
>- Crie um pequeno script que simule operações de depósito e saque.

## Classe Book e Library — Modelando uma Biblioteca
Modele um cenário simples de biblioteca.

> [!info] Requisitos:
> Classe Book com atributos privados: `_title` , `_author` , `_year` .
> Classe Library com:
> - atributo privado `_collection` (lista de livros)
> - métodos:
> 	- `add_book(book)`
> 	- `remove_book(title)`
>  	- `find_by_author(author)` → retorna lista de livros
>Crie um código de teste adicionando e removendo livros.

## Classe Stopwatch — Cronômetro Básico

Implemente uma classe que simule um cronômetro.

**Requisitos:**
- Atributos privados 
	- `_start_time`
	- `_end_time`.
- Métodos:
	- `start()` → registra início
	- `stop()` → registra fim
	- `elapsed()` → retorna tempo decorrido
- Use o módulo time.
Teste criando um cronômetro simples.

## Classe Vector2D — Operações com Vetores
Implemente uma classe para representar vetores no plano.
Requisitos:
- Atributos privados `_x` e `_y` .
- Métodos:
	- `magnitude()` → módulo do vetor
	- `add(v)` → soma vetorial
	- `dot(v)` → produto escalar
- Teste operações entre dois vetores.
## Classe Dice — Simulador de Dado
Implemente uma classe que represente um dado.
Requisitos:
- Atributo privado `_sides` representando o número de lados.
- Método:
	- `roll()` → retorna um número aleatório de 1 a `_sides` .
- Teste simulando 10 jogadas de um dado de 6 lados.

## Classe ShoppingCart — Carrinho de Compras
Crie um modelo simples de carrinho de compras.
Requisitos:
- Atributo privado `_items` (lista de dicionários {name, price} ).
- Métodos:
	- `add_item(name, price)`
	- `total()`
	- `clear()`
- Teste criando um carrinho, adicionando itens e mostrando o total.
## Classe GradeBook — Diário Eletrônico Simplificado
Implemente um diário de notas.
Requisitos:
- Atributo privado `_grades` (dicionário `{aluno: [notas]}` ).
- Métodos:
	- `add_grade(student, grade)`
	- `average(student)`
	- `class_average()`
- Teste calculando médias individuais e geral.

## Classe TimerIterator — Iterador com Intervalos de Tempo
Implemente um iterador que gere timestamps.
Requisitos:
- Construtor recebe:
	- tempo inicial (start)
	- passo em segundos (step)
	- quantidade de valores (count)
- Atributos privados.
	- A cada iteração, retorna start + n*step .
- Teste iterando e imprimindo horários.
## Classe Pixel e Image — Imagem em Grade
Simule uma imagem matricial muito simples.
Requisitos:
- Classe Pixel
	- atributos privados `_r`, `_g`, `_b` (0–255)
	- método `brightness()` → retorna brilho médio
- Classe Image
	- atributo privado `_matrix` (lista de listas de Pixel )
	- métodos:
		- `average_brightness()`
		- `invert_colors()` → cria uma nova imagem invertida
		- `get_pixel(x, y)`
- Teste com uma matriz 3×3 de pixels fictícios.

## Classe FibonacciIterator
Os números de Fibonacci podem ser definidos por:
$$
\begin{align}
F_0 &= 0 \\
F_1 &= 1 \\
F_n &= F_{n-1} + F{n-2} \\
\end{align}
$$
Modele e implemente a classe `FibonacciIterator`:
Requisitos:
a) O construtor deve receber apenas N, um inteiro ≥ 0, indicando quantos termos devem ser gerados.
b) Todos os atributos devem ser privados.
c) A classe deve ser um iterador, produzindo a sequência de Fibonacci.
d) A cada iteração, retorne o próximo termo da sequência.
e) Se o iterador atingir N elementos, deve encerrar.
f) Implemente um código que percorra o iterador e imprima os termos.

## Classe `PrimeNumbers`
Modele uma classe que gere números primos sucessivos.

> [!info] Requisitos:
> - Construtor recebe N ou None.
> 	- Se N for inteiro ≥ 1, a sequência é finita.
> 	- Se N for `None`, a sequência é infinita.
>- Atributos privados.
>- A classe deve ser **iterável** e **iteradora**.
>- A cada passo, retorne o próximo número primo.
>- Implementar método `is_finite()` .
>- Implemente código que imprime os primeiros 20 primos usando iterador finito.

## Classe PolynomialEvaluator
Considere um polinômio da forma:

$$
P(x) = a0 + a1*x + a2*x^2 + ... + an*x^n
$$

Modele a classe PolynomialEvaluator com as seguintes funcionalidades:
Requisitos:
a) O construtor deve receber:
uma lista de coeficientes
um valor x
b) Atributos privados.
c) A classe deve ser iterável; em cada iteração, retorne o valor de um termo (aₖ * xᵏ).
d) Ao final da iteração, forneça também um método evaluate() para retornar o valor total do polinômio.
e) Escreva um código que itera pelos termos e mostre o resultado final.
## Classe DiceRoller
Implemente uma classe que simula uma sequência de lançamentos de um dado de 6 faces.
Requisitos:
a) Construtor recebe:
N → quantidade de lançamentos, inteiro ≥ 1
b) Atributos devem ser privados.
c) A classe deve ser um iterador que, a cada iteração, retorna um valor aleatório entre 1 e 6.
d) Quando os N lançamentos forem retornados, o iterador encerra.
e) Escreva um código que exiba todos os lançamentos e depois calcule a média obtida.
## Classe TemperatureSeries
Uma estação meteorológica registra temperaturas diárias ao longo de várias semanas.
Deseja-se iterar sobre as temperaturas sem permitir acesso direto à lista interna.
Requisitos:
a) Construtor recebe uma lista de temperaturas.
b) Todos os atributos devem ser privados.
c) A classe deve ser iterável; cada iteração retorna a temperatura do próximo dia.
d) Implementar métodos:min_temperature()
max_temperature()
average_temperature()
e) Demonstrar o uso da classe imprimindo as três estatísticas.
## Classe WordCycler
Modele uma classe que recebe uma frase e permite iterar indefinidamente pelas palavras.
Requisitos:
a) Construtor recebe uma string.
b) Atributos privados.
c) A classe deve ser iterável infinita:
Após a última palavra, deve retornar à primeira.
d) Implemente método next_n(n) que retorna uma lista com as próximas n palavras.
e) Demonstre o uso imprimindo as 15 primeiras palavras do ciclo.
## Classe MusicPlaylist
Uma playlist de músicas precisa permitir iteração e controle simples.

> [!info] Requisitos:
> -  Construtor recebe uma lista de músicas (strings).
> - Campos privados.
> - Iterar retorna a próxima música.
> - Após a última música, o iterador deve parar.
> - Criar métodos:
> 	- `add_song(title)`
> 	- `remove_song(title)`
> 	- `reset()` → volta ao início
> - No código de teste, demonstre todas as funcionalidades.


## Classe RandomWalk1D
Um passeio aleatório em 1 dimensão começa em zero. A cada passo anda +1 ou -1.
Requisitos:
a) Construtor recebe N, número de passos.
b) Atributos privados: posição atual e quantidade de passos restantes.
c) Iterar retorna a nova posição.d) Após N passos, o iterador encerra.
e) Escreva um programa que imprime todas as posições e depois exibe a posição final.
## Classe LinearInterpolator

Uma linha entre dois valores A e B pode ser dividida em N partes iguais.
Exemplo: A=0, B=10, N=5 → termos: 0, 2, 4, 6, 8, 10
Requisitos:
a) Construtor recebe A, B e N.
b) Atributos privados.
c) Iterar gera os valores interpolados proporcionalmente.
d) Demonstrar uso com A=3, B=9, N=3.
## Classe RationalSequence

Usando como inspiração o exercício “Cossine”, implemente uma classe que gera uma sequência de números racionais da
forma:
a0/b0, a1/b1, a2/b2, ...
onde cada termo é calculado como:
num = num + den
den = den + 1
Requisitos:
a) Construtor recebe num_inicial e den_inicial .
b) Classe iterável; retorna cada fração como string "a/b" .
c) Implementar método next_fraction() que retorna um novo Rational a cada chamada.
d) Demonstrar uso imprimindo os 10 primeiros termos.