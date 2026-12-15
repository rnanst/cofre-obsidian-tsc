---
criação: 2026-05-26
tags:
  - computação
obsidianUIMode: preview
professor: "[[Francisco Rocha]]"
disciplina: "[[Bancos de Dados (disciplina)]]"
---
![[DR.drawio.svg]]
## Mermaid

```mermaid
erDiagram
	Professor }|--|| Atuacao : ""
	Projeto }|--|| Atuacao : ""
	Professor {
		int codigo PK
		string nome
	}
	Atuacao {
		int cod_prof PK, FK
		int cod_proj PK, FK
		string funcao
	}
	Projeto {
		int cod PK
		string titulo
	}
```

## PlantUML

```plantuml
@startuml
hide circle
skinparam classAttributeIconSize 0

entity "Professor" as Professor {
  * codigo : int <>
  --
  nome : string
}

entity "Projeto" as Projeto {
  * cod : int <>
  --
  titulo : string
}

entity "Atuacao" as Atuacao {
  * cod_prof : int <>
  * cod_proj : int <>
  --
  funcao : string
}

'Relacionamentos (N:1 de Professor/Projeto para Atuacao)
Professor ||--|{ Atuacao
Projeto   ||--|{ Atuacao
@enduml
```
