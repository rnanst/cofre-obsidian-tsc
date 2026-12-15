---
tags:
  - computação/gti
  - geradoPorIA
criação: 2026-10-23
obsidianUIMode: preview
disciplina: "[[Gestão em Tecnologia da Informação]]"
professor: "[[Rodrigo Baluz]]"
---
> [!ia] Texto gerado pelo Flint

## Estudo de Caso: Processo de Solicitação e Atendimento de Suporte de TI em uma Universidade

Caso fictício inspirado na rotina de instituições de ensino superior.

## 1. Contextualização

A Universidade Alfa possui laboratórios de informática, salas de aula equipadas com projetores, sistemas acadêmicos e uma infraestrutura de rede utilizada diariamente por professores, estudantes e técnicos administrativos.

Atualmente, as solicitações de suporte de Tecnologia da Informação são realizadas por e-mail, telefone ou presencialmente. Essa diversidade de canais tem provocado dificuldades no acompanhamento das demandas, perda de informações, atrasos nos atendimentos e falta de critérios claros para definir prioridades.

Para melhorar a gestão dos serviços de TI, a universidade decidiu formalizar o processo de solicitação e atendimento de suporte técnico.

A equipe de gestão identificou a necessidade de estabelecer um fluxo padronizado, desde o registro da solicitação até a resolução do problema e o encerramento do atendimento.

A direção da universidade contratou uma equipe de consultoria para realizar a modelagem do processo atual proposto, utilizando a notação BPMN, com o objetivo de documentar as atividades, os responsáveis pelas etapas e as possíveis decisões ao longo do fluxo.

## 2. Descrição do processo de negócio

O processo começa quando um usuário da universidade identifica um problema relacionado à infraestrutura ou aos serviços de TI.

O usuário registra uma solicitação no portal de atendimento, informando seus dados, o local onde ocorre o problema, uma descrição da situação e o impacto percebido. Caso existam, também podem ser anexados arquivos ou imagens que ajudem a compreender o problema.

Após o registro, a equipe de suporte recebe a solicitação e verifica se as informações fornecidas são suficientes para iniciar o atendimento.

Se as informações estiverem incompletas, a equipe solicita complementação ao usuário. O processo fica aguardando até que as informações necessárias sejam enviadas. Caso o usuário não complemente a solicitação no prazo estabelecido de três dias úteis, o


atendimento é encerrado por falta de informações. Se o usuário responder dentro do prazo, a equipe realiza novamente a verificação.

Quando a solicitação apresenta informações suficientes, a equipe classifica o tipo de problema, identifica seu nível de prioridade e encaminha a demanda para o atendimento adequado.

A classificação considera a natureza da solicitação, como problemas de hardware, software, rede ou sistemas institucionais. A prioridade é definida de acordo com o impacto do problema nas atividades acadêmicas e administrativas.

Em seguida, a equipe verifica se o problema pode ser resolvido remotamente.

Quando a resolução remota é possível, o técnico realiza o atendimento e registra as ações executadas. Caso contrário, o atendimento é encaminhado para intervenção presencial, que poderá envolver o deslocamento de um técnico até o local, a análise do equipamento ou da infraestrutura e a execução dos procedimentos necessários.

Após a tentativa de resolução, o técnico registra o resultado do atendimento.

Se o problema não for resolvido, a solicitação é encaminhada para um nível especializado de suporte, que realiza uma nova análise e executa as ações necessárias. Após essa intervenção, o resultado também é registrado.

Quando o problema é considerado resolvido, o usuário é comunicado e recebe uma solicitação de confirmação. Se confirmar que o serviço foi restabelecido, o atendimento é encerrado e o registro é atualizado.

Caso o usuário informe que o problema persiste, a solicitação retorna para a equipe responsável, que deverá reavaliar o caso e realizar novas ações de atendimento.

Para fins deste estudo de caso, considere que o processo termina quando o atendimento é encerrado, seja por falta de informações ou após a confirmação da resolução pelo usuário.

## 3. Regras de negócio

Os acadêmicos deverão considerar as seguintes regras ao construir a modelagem.

| Código | Regra |
| --- | --- |
|   | Toda solicitação deve possuir identificação do usuário, local, descrição do |
| RN01 |   |
| problema e indicação do impacto. |   |
|   | Solicitações com informações incompletas devem retornar ao usuário para |
| RN02 |   |
| complementação. |   |
|   | O usuário dispõe de três dias úteis para complementar as informações |
| RN03 |   |
| solicitadas. |   |
|   | A equipe de suporte deve classificar a natureza e a prioridade da solicitação |
| RN04 |   |
|   | antes de encaminhá-la para atendimento. |


| RN05 | A possibilidade de resolução remota deve ser verificada antes de encaminhar a solicitação para atendimento presencial. |
| --- | --- |
| RN06 | Problemas não resolvidos no atendimento inicial devem ser encaminhados ao suporte especializado. |
| RN07 | A comunicação ao usuário e o registro do resultado devem ocorrer antes da conclusão do atendimento. |
| RN08 | Se o usuário informar que o problema persiste, a solicitação deve retornar para reavaliação. |

## 4. Desafio proposto aos acadêmicos

Cada dupla deverá analisar o estudo de caso e elaborar um diagrama BPMN que represente o processo de solicitação e atendimento de suporte de TI da Universidade Alfa.

A modelagem deverá representar o fluxo completo, incluindo as atividades principais, os responsáveis por cada etapa, as decisões e os caminhos alternativos descritos no caso.

- [[Resposta - Estudo de caso - atividade BPMN.pdf]]