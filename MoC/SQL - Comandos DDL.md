---
tags:
  - computação/bancosDados
criação: 2026-07-03
obsidianUIMode:
---
### Criando tabelas

```SQL
CREATE TABLE <nome-da-tabela> (
	<descricao-da-coluna>
	<descricao-restricoes>
	<descricao-chaves>
)
```

- `<nome‐da‐tabela>` é o nome da tabela a ser criada.
- `<descrição‐das‐colunas>` é uma lista de colunas (campos) e seus respectivos tipos de dados, tamanhos e outras restrições.
- `<descrição‐das‐restrições>` é a lista de regras relacionadas a cada coluna.
- `<descrição‐das‐chaves>` é a lista de colunas que são tratadas como chave primária e chave estrangeira.

### Tipos de dados

Alguns tipos de dados campos (ou domínio de atributo):
- `char(n)` – string com tamanho fixo n.
- `varchar(n)` – string com tamanho variável, no máximo até n.
- `int`  – valor inteiro.
- `smallint` – valor inteiro pequeno.
- `numeric(p,d)` – número de ponto flutuante com precisão de `p`
dígitos, com `d` dígitos a direita.
- `real`, `double precision` – número real e ponto flutuante com
precisão da máquina.
- `float(n)` – Ponto flutuante com n dígitos de precisão.