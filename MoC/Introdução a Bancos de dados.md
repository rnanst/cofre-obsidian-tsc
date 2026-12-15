---
criação: 2026-03-10
tags:
  - computação
obsidianUIMode: preview
professor: "[[Francisco Rocha]]"
disciplina: "[[Bancos de Dados (disciplina)]]"
---

Bancos de dados são essenciais em todos os ramos de negócios.
- aplicações tradicionais: dados textuais e/ou números.
- novas aplicações:
	- bd multimidia
 
## SGBD

Ferramenta complexa que objetiva cirar e gerenciar grandes quantidades de dados, de forma eficiente tornando-os persistentes por longo tempo com segurança.

É uma colegçaão de programas que permitem aos usuário definir construir e manipular um BD para o usuo de diversas aplicações.

### Evolução

Incialmente tudo era o caos.

Faz-se os sistemas baseados em sistemas de arquivos.
- duplicação de dados (redundância).
- incoerência de uma memsa informação armazenada (incoerência);
- aumento do grau de complexidade na construção e manutenção das aplicações
- duplicação de taerfas feitas para cada aplicação
- aumento do custo de manutenção

Principais problemas:
- falta de integridade dos dados
- dificuldade no desenvolvimento de novos sistemas
- analista "dono" dos sistemas
- manutenção difícil e cara
- quase não existe segurnaça dos dados

Sistemas de arquivos integrados
- pouca maleabilidade para mudanças
- alterações comprometem vários sistemas
- tornam-se estáticos no tempo
- problemas que surgem que em um sistema podem paralisar um conjunto de procedimentos

Sistemas de bancos de dados:
- vantagens
	- flexibiliza o desenvolvimento de sistemas
	- integra dados a nível empresarial
	- atende às exigências de informações de todas as aplicações
	- transparência dos dados
	- viabiliza a integridade de dados
	- viabiliza a consistêncai dos dados
	- facilita a adoção de segurança
- exige:
	- um SGBD
	- dicionário de dados
- necessita:
	- boa gerência da definição de dados - criação de metadados (administração de dados)
	- boa gerência do projeto de tabelas - criação de dados (administração de banco de dados)

### SGBD (Sistema de gestão de bancos de dados)

É um sistema com finalidade de prover um ambiente que seja adequado e eficiente para criar, armazenar, manipular e recuperar informações de bancos de dados.

Permite a manipulação (inclusão, alteração e exclusão) e a recuperação (consulta) dos dados e do esquema, através de linguagens de alto nível e de mecanismos de controle de acesso.

Permitem integração e compartilhamento:
- integração: eliminação total ou parcial de redundância
- compartilhamento> dados podem ser acessados por diversos usuários de forma concorrente (ao mesmo tempo).