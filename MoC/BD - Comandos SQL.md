---
criação: 2026-06-12
tags:
  - computação
obsidianUIMode: preview
professor: "[[Francisco Rocha]]"
disciplina: "[[Bancos de Dados (disciplina)]]"
---
étOs bancos de dado devem ter uma linguagem usada para definir, manipular e recuperar dados chamada SQL (*Structured Query Language*), criada pela IBM.

SQL abrange tanto comandos de definição quanto comandos de manipulação de dados.]

Apresenta algumas extensões e variações nos comandos de um SGBD para outro, porém mantendo um determinado padrão.

Vantagens de uso do SQL:
- independência de fabricante;
- portabilidade entre computadores;
- redução de custos com treinamento;
- inglês estruturado de alto nível;
- consulta interativa;
- múltiplas visões de dados;
- definição dinâmica de dados.

## Linguagens derivadas

![[sql-dml-dql.png]]

É subdivida nas seguintes linguagens:
- **DDL (*Data Definition Language*)**: comandos que permitem a criação e definição das estruturas do BD;
	- criar:  `CREATE`
	- excluir: `DROP`
	- modificar `ALTER`
- **DML (*Data Manipulation Language*)**
	- inserir `INSERT`
	- excluir `DELETE`
	- atualizar `UPDATE`
- **DQL (*Data Query Language*)**
	- consultar `SELECT`
- **DCL (*Data Control Language*)**
	- `GRANT`
	- `REVOKE`
- **TCL (*Transaction Control Language*)**
	- `COMMIT`
	- `ROLLBACK`
	- `SET TRANSACTION`

## Comandos

- `/* comando */`
- `COMMENT` - Inclui no dicionário de dados um comentário relativo a um tabela ou coluna;
- `COMMIT` 
- `ROLLBACK`

## Comandos DDL

![[SQL - Comandos DDL]]

## Comandos DML

![[SQL - Comandos DML]]

## Comandos DQL

![[SQL - Comandos DQL]]