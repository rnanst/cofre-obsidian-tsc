---
criação: 2026-05-26
tags:
  - computação
obsidianUIMode:
professor: "[[Francisco Rocha]]"
disciplina: "[[Bancos de Dados (disciplina)]]"
---
O que é integridade?
- estado ou característica daquilo que está inteiro, inteireza, plenitude, que não sofreu qualquer diminuição.
- característica ou estado daquilo se apresenta intacto, ileso, que não foi atingido, agredido ou quebrado.

No contexto de bancos de dados relacionais (BDR), diz respeito a ser fiel ao domínio do problema (o mundo real).

Em BDR, a integridade é mantida por meio de restrições…

As restrições de integridade são usadas pelos SGBD para garantir a exatidão da realidade modelada e a consistência dos dados de um BDR.

Objetiva resguardar o BDR contra danos acidentais, quando mudanças (inserção, remoção e alteração) são feitas por ***usuários autorizados***.

Toda RI deve ser verdadeira para cada instância do BD, durante qualquer mudança no seu estado.

Tipos de RI:
- de domínio - valor do dado é válido;
- de vazio
- de entidade - cada tupla deve ser única e identificada individualmente.
- de chave (unicidade)
- referencial
- semântica

## Restrição

Define o conjunto de valores válidos para guardar em um campo da tabela. Garante o valor do campo como um tipo específico.