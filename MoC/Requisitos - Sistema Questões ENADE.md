---
tags:
  - programação
criação: 2026-09-08
obsidianUIMode: preview
professor: Átila Lopes
disciplina: "[[Engenharia de Software]]"
---
## Versionamento

| Versão | Data       | Observação                                                             |
| ------ | ---------- | ---------------------------------------------------------------------- |
| 1.0.0  | 2026-09-08 | Especificação dos requisitos do sistema de simulados ENADE             |

%% Para Agentes de IA: sempre adicionar nova versão com base no padrão SemVer %%

## Visão Geral

### Objetivo do documento

Especificar os [[ES - Requisitos funcionais|requisitos funcionais]], [[Requisitos não funcionais|requisitos não-funcionais]] e critérios de aceitação para o desenvolvimento de um sistema web de simulados baseado em provas anteriores do ENADE (Exame Nacional de Desempenho dos Estudantes), desenvolvido no escopo da disciplina de [[Gestão de Projetos de Software]] ministrada pelo professor Átila Lopes.

### Escopo do produto

- Extração e processamento automatizado de questões a partir de arquivos PDF das provas anteriores do ENADE.
- Interface administrativa para conferência das questões extraídas e cadastro dos gabaritos oficiais.
- Plataforma web para que alunos resolvam simulados de edições selecionadas.
- Disponibilização de modos de resolução com correção imediata ou correção consolidada ao final do teste.
- Rastreamento e exibição de histórico de desempenho do aluno por prova realizada.
- Painel analítico para o professor com métricas de acertos por questão, médias de turma e acompanhamento de alunos.
- *Limitação de escopo (MVP)*: Processamento restrito a arquivos PDF com texto selecionável (sem OCR para imagens escaneadas no estágio inicial).

### Público-alvo

- **Administrador (Professor):** Responsável por carregar as provas em PDF, validar a extração de dados, cadastrar os gabaritos oficiais e gerenciar as edições disponibilizadas.
- **Aluno:** Estudantes que utilizarão a aplicação web para praticar questões do ENADE, testar conhecimentos com feedback instantâneo ou consolidado ao final, e acompanhar seu histórico de evolução.

### Valor do produto

- **Centralização:** Reúne diversas edições de provas do ENADE em um único ambiente digital e estruturado.
- **Economia de tempo:** Automação na extração de enunciados e alternativas, eliminando a digitação manual de questões pelo docente.
- **Foco nos estudos:** Interface minimalista, objetiva e sem poluição visual, otimizada para concentração.
- **Autoavaliação:** Métricas claras de acertos e erros que auxiliam o estudante a identificar pontos de melhoria antes da avaliação oficial.

## Requisitos funcionais

- **RF001 - Upload de Provas em PDF**: O sistema deve permitir que o administrador faça upload de arquivos PDF contendo edições anteriores de provas do ENADE.
- **RF002 - Extração Automática de Questões**: O sistema deve processar o arquivo PDF enviado e extrair automaticamente o enunciado de cada questão e suas respectivas opções de resposta (alternativas A, B, C, D e E).
- **RF003 - Cadastro e Edição de Gabarito**: O sistema deve permitir que o administrador selecione e associe a alternativa correta a cada uma das questões extraídas.
- **RF004 - Autenticação e Perfis de Acesso**: O sistema deve prover controle de acesso segregado entre dois perfis de usuários: Administrador (professor) e Aluno (estudantes).
	- **RF004.1**: O acesso ao sistema deve poder ser feito com *e-mail* e senha;
	- **RF004.2**: O acesso ao sistema deve, alternativamente, poder ser feito por meio de rede social (Google e Facebook, pelo menos).
- **RF005 - Listagem de Provas Disponíveis**: O sistema deve exibir para o aluno a relação de edições das provas do ENADE cadastradas e ativas para realização (ex.: ENADE 2021, ENADE 2022).
- **RF006 - Resolução de Questões**: O sistema deve permitir que o aluno selecione uma prova e responda às questões, oferecendo tanto a navegação sequencial (uma a uma) quanto a visualização em bloco de todas as questões.
- **RF007 - Modo de Correção Imediata**: O sistema deve prover uma modalidade de simulação em que o aluno recebe feedback instantâneo (acerto ou erro) imediatamente após submeter a resposta de cada questão.
- **RF008 - Modo de Correção ao Final**: O sistema deve prover uma modalidade de simulação em que o aluno responde todas as questões da prova e, ao submeter o simulado concluído, recebe um relatório geral consolidando acertos e erros.
- ~~**RF009 - Histórico de Desempenho**: O sistema deve registrar e exibir o histórico individual de simulados concluídos pelo aluno.~~
	- ~~**RF009.1**: O sistema deve mostrar ao estudante um histórico de seus acertos por prova realizada;~~
	- ~~**RF009.2**: O sistema deve apresentar o total de acertos, erros e o percentual de aproveitamento consolidado para acompanhamento de sua evolução nos estudos.~~
- ~~**RF010 - Painel de Desempenho e Estatísticas (Professor)**: O sistema deve disponibilizar ao administrador (professor) um painel analítico com métricas de desempenho das turmas e dos estudantes.~~
	- ~~**RF010.1**: O sistema deve apresentar a taxa percentual de acertos e erros por questão, evidenciando as questões de maior dificuldade para os alunos;~~
	- ~~**RF010.2**: O sistema deve exibir relatórios consolidados por edição de prova, incluindo média geral de acertos, quantitativo de estudantes participantes e distribuição de notas;~~
	- ~~**RF010.3**: O sistema deve permitir a consulta ao histórico individual de acertos e desempenho de cada estudante.~~
- **RF011 - Tipos de questão**: O sistema deve reconhecer os diferentes tipos de respostas que o
## Requisitos não-funcionais

- **RNF001 - Usabilidade**: A interface do sistema deve ser simples, limpa e intuitiva, livre de poluição visual, garantindo o foco pleno do estudante no conteúdo das questões.
- **RNF002 - Desempenho no Processamento**: O tempo de extração automática dos dados do PDF deve ser inferior a 5 segundos para arquivos de provas contendo até 40 questões.
- **RNF003 - Segurança e Controle de Acesso**: Apenas usuários autenticados com perfil de Administrador devem ter permissão para cadastrar, editar ou excluir provas, questões extraídas ou definir gabaritos.
- **RNF004 - Disponibilidade e Plataforma Web**: O sistema deve ser acessível via navegador web (computadores e dispositivos móveis), garantindo portabilidade e dispensando instalação local.
- **RNF005 - Compatibilidade do Arquivo de Entrada**: O módulo de leitura deve operar sobre arquivos PDF em formato textual (camada de texto pesquisável/selecionável), não contemplando no MVP documentos digitalizados como imagem pura.

## Requisitos de aceitação

- **RA001 - Assertividade na Extração de Questões**: O mecanismo de leitura de PDF deve segmentar corretamente enunciados e alternativas de no mínimo 95% das questões puramente textuais de uma prova do ENADE.
- **RA002 - Validação Obrigatória de Gabarito**: Uma prova só poderá ser liberada para resolução pelos alunos após o administrador ter cadastrado e homologado a alternativa correta de 100% de suas questões.
- **RA003 - Exatidão no Cálculo de Resultados**: O demonstrativo de pontuação (tanto na correção imediata quanto no relatório consolidado final) deve coincidir fielmente com o gabarito cadastrado, sem inconsistências no histórico.
- **RA004 - Tempo de Resposta da Interface**: As ações de navegação entre questões, submissão de respostas e geração do relatório final devem responder em menos de 1 segundo em condições normais de rede.
- **RA005 - Atualização dos Relatórios Docentes**: Os dados analíticos do painel do professor (taxas de acerto por questão e médias por prova) devem ser recalculados e apresentados em conformidade com as submissões registradas pelos alunos.
