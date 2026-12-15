---
tags:
  - computação/bancosDados
criação: 2026-07-03
obsidianUIMode: preview
---
>[!vtbm] Ver também
>- [[SQL - Comandos DDL#Tipos de dados|Tipos de dados SQL]]
### Inserindo dados na tabela

```sql
INSERT INTO <nome‐da‐tabela> [(<nome‐das‐colunas>)]
VALUES (<valores>);
```

- `<nome‐da‐tabela>` é o nome da tabela para inserção de dados.
- `<nome‐das‐colunas>` é uma lista de colunas (campos) nos quais se pretende inserir valores.
- `<valores>` é uma lista de tuplas a serem inseridas.

### Alterando registros

```sql
UPDATE <nome‐da‐tabela>
SET <nome‐da‐coluna> = <valor>[,
<nome‐da‐coluna> = <valor>, ...]
[WHERE <condição>];
```

- `<nome‐da‐tabela>` nome da tabela para alteração de dados.
- `<nome‐da‐coluna>` coluna (campos) da tabela que recebe o novo valor.
- `<valor>` i-ésimo valor a ser atribuído ao i-ésimo `<nome‐da‐`
`coluna>`.
- `<condição>` predicado para verificação do que alterar.

>[!important] Importante
>Embora a cláusula `WHERE` seja opcional, usar `UPDATE` sem `WHERE` é perigoso pois **irá alterar todos os registros**.

### Excluindo registros

```sql
DELETE FROM <nome‐da‐tabela>
[WHERE <condição>];
```

- `<nome‐da‐tabela>` nome da tabela para alteração de dados.
- `<condição>` predicado para verificação do que alterar.

>[!important] Importante
>Embora a cláusula `WHERE` seja opcional, usar `DELETE` sem `WHERE` é perigoso pois **irá excluir todos os registros**.

