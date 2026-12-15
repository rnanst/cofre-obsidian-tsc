---
tags:
  - computação/bancosDados
criação: 2026-07-03
obsidianUIMode: preview
---
### Formato básico

```sql
SELECT <lista‐de‐campos>
FROM <lista‐de‐tabelas>
WHERE <lista‐de‐predicados>;
```

- Cláusula `SELECT`: Operação de Projeção da Álgebra. Contém a lista de atributos desejados no resultado da consulta.
- Cláusula `FROM`: Operação de Produto Cartesiano da Álgebra. Contém a lista das relações que serão utilizadas na consulta.
- Cláusula `WHERE`: Operação de Seleção da Álgebra. Contém a lista de comandos condicionais que controlam a seleção.

>[!example] Exemplos
>**Selecionar todos os registros da tabela "Filmes":**
>
>```SQL
>SELECT * FROM "Filmes";
>```
>
>**Mostrar o titulo e o gênero de cada filme:**
>
>```sql
>SELECT titulo, genero FROM Filme;
>```
>
>**Mostrar o título e o gênero do filme “Monty Python”:**
>
>```sql
>SELECT titulo, genero
>FROM Filme
>WHERE filme_id = 2;
>```
>
>Selecionar atributos utilizando a cláusula `WHERE` com campos de caracteres na condição. **Mostrar o título e o gênero dos filmes do gênero “Aventura”:**
>
>```sql
>SELECT titulo, genero
>FROM Filme
>WHERE genero LIKE 'Aventura';
>```

### Cláusula SELECT

- Na cláusula `SELECT` devem ser especificadas as colunas (campos) que deverão aparecer no resultado da consulta.
- Caso se deseje todos os campos da tabela no resultado de uma consulta, então um `*` pode ser utilizado após a palavra-chave SELECT.
- O resultado da execução de uma consulta (*query*) é uma tabela “virtual” (não básica - ou seja, não original no banco de dados).

### Cláusula WHERE

#### Operadores numéricos

| Operador | Significado        |
| :------: | ------------------ |
|   `=`    | Igual              |
|   `<>`   | Diferente          |
|   `<`    | Menor que          |
|   `>`    | Maior que          |
|   `<=`   | Menor ou igual que |
|   `>=`   | Maior ou igual que |

#### Operadores lógicos

| Operador          | Significado                               |
| ----------------- | ----------------------------------------- |
| `AND`             | "e" lógico                                |
| `OR`              | "ou" lógico                               |
| `NOT`             | "não" lógico                              |
| `BETWEEN X AND Y` | Se um valor numérico está entre `X` e `Y` |
| `IS NULL`         | se o valor está vazio                     |

### Cláusula ORDER BY

```SQL
SELECT <nome‐das‐colunas> FROM <tabelas>
WHERE <condições>
ORDER BY <nome‐das‐colunas> [ASC | DESC]
OU:
ORDER BY <número‐das‐colunas> [ASC | DESC]
```

- A informação `<número‐das‐colunas>` se refere à posição relativa das colunas quando for apresentado o resultado da consulta (e não à posição na tabela original) contada da esquerda para a direita.
- O `ASC` e o `DESC` significam respectivamente, ascendente e descendente. A forma ascendente é assumida como *default*.

### Funções Embutidas

#### Buscando Máximos e Mínimos (MAX, MIN)

Mostre a data de nascimento mais nova e a mais antiga entre os
clientes.

```sql
SELECT MAX(datanasc), MIN(datanasc) FROM Cliente;
```

#### Totalizando Colunas (SUM)

Mostre o somatório dos valores dos Filmes do gênero “Terror”.

```sql
SELECT SUM(valor) FROM Filme
WHERE genero LIKE "Terror";
```

#### Calculando Médias (AVG)

Mostre a média dos valores dos Filmes cadastrados.

```sql
SELECT AVG(valor) FROM Filme;
```

#### Contando as Linhas (COUNT)

Mostre quantos filmes existem no catálogo cujo gênero é (1) “Policial”.

```sql
SELECT COUNT(*) FROM Filme
WHERE genero = 1;
```

Mostre quantos gêneros distintos existem no catálogo.

```sql
SELECT COUNT(DISTINCT genero) AS Quantidade
FROM Filme;
```

### Cláusula DISTINCT

A SQL não retira automaticamente tuplas que poderão ser repetidas. Para remover repetições usa-se a cláusula `DISTINCT`.

Por exemplo, a tabela Filme pode possuir vários filmes do mesmo gênero “Aventura”, mais desejamos que “Aventura” apareça apenas uma vez.

>[!example] Exemplo
>Quais os diferentes gêneros de filmes existentes?
>
>```sql
>SELECT genero FROM Filme; // errado!
>SELECT DISTINCT genero FROM Filme; // correto!
>```

### Cláusulas GROUP BY e HAVING

`GROUP BY` agrupa os resultados de uma consulta. O uso correto e mais útil do `GROUP BY` é para realizar cálculos sobre grupos de dados.

>[!example] Exemplo
>**Quantos filmes** cada cliente assistiu?
>
>```sql
>SELECT "cliente", COUNT("filme") AS "total_filmes"
>FROM "Assistidos"
>GROUP BY "cliente";
>```

Já `HAVING` serve para filtrar os resultados de `GROUP BY` e funciona igual à [[#Cláusula WHERE]]:

> [!example] Exemplo
> Imagine que você queira saber quais clientes assistiram a mais de 2 filmes.
>
> ```SQL
> SELECT "cliente", COUNT("filme") AS "total_filmes"
> FROM "Assistidos"
> GROUP BY "cliente"
> HAVING COUNT("filme") > 2;
> ```

### Observação

Embora sejam escritos na ordem, `SELECT`, `FROM`, `WHERE`, os comandos são executados na seguinte ordem:

1. `FROM` + `JOIN`;
2. `WHERE`;
3. `GROUP BY`;
4. `HAVING`;
5. `SELECT`;
6. `DISTINCT`;
7. `ORDER BY`;
8. `LIMIT`;
9. `OFFSET`.
