# Documento de Requisitos de Software

## Plataforma Omnichannel B2B — Varejo / E-commerce

**Versão:** 1.0  
**MVP:** Aplicativo Mobile (para o Comerciante)  
**Data:** Junho de 2026

---

## Sumário

1. [Visão Geral do Produto](#1-vis%C3%A3o-geral-do-produto)
2. [Requisitos Funcionais](#2-requisitos-funcionais-rf)
3. [Requisitos Não Funcionais](#3-requisitos-n%C3%A3o-funcionais-rnf)
4. [Casos de Uso Principais](#4-casos-de-uso-principais)
5. [Restrições e Premissas Técnicas](#5-restri%C3%A7%C3%B5es-e-premissas-t%C3%A9cnicas)
6. [Roadmap Pós-MVP](#6-roadmap-p%C3%B3s-mvp-canais-futuros)

---

## 1. Visão Geral do Produto

### 1.1 Objetivo

Desenvolver uma plataforma **B2B omnichannel** voltada para comerciantes do varejo/e-commerce. A solução centraliza, em um único app mobile, o atendimento ao cliente originado em múltiplos canais externos (WhatsApp, Instagram Direct e E-mail), além de oferecer gestão de pedidos, catálogo e estoque. Recursos de **Inteligência Artificial** complementam a plataforma com identificação de padrões de consumo e preferências dos clientes finais.

> **Importante:** O cliente final não interage com esta plataforma. Ele continua usando o canal de sua preferência (WhatsApp, Instagram, e-mail). É o **comerciante** quem acessa o app para centralizar e responder todas essas demandas.

### 1.2 Premissas do MVP

- Usuário da plataforma: **comerciante** (lojista, atendente, gestor)
- Canal de acesso ao sistema: **app mobile** (iOS e Android)
- Canais de origem das mensagens suportados no MVP: **WhatsApp, Instagram Direct e E-mail**
- Arquitetura desenhada para adição de novos canais sem refatoração estrutural
- Funcionalidades de IA presentes desde o MVP como módulo de insights

### 1.3 Personas Principais

|Persona|Descrição|
|---|---|
|**Atendente**|Usuário operacional que responde mensagens, gerencia tickets e consulta histórico do cliente|
|**Gestor de Loja**|Supervisiona atendimentos, analisa relatórios e insights de IA, gerencia catálogo e estoque|
|**Administrador**|Configura a conta da empresa, integra canais e gerencia usuários da plataforma|

## 2. Requisitos Funcionais (RF)

### 2.1 Autenticação e Gestão de Usuários

|ID|Requisito|
|---|---|
|RF-01|O sistema deve permitir login via e-mail/senha com suporte a autenticação biométrica (digital e Face ID)|
|RF-02|O sistema deve suportar múltiplos perfis de acesso: Administrador, Gestor e Atendente|
|RF-03|O Administrador deve poder convidar, ativar e desativar usuários da plataforma|
|RF-04|O sistema deve registrar log de ações por usuário para fins de auditoria|
|RF-05|O sistema deve suportar recuperação de senha via e-mail|

### 2.2 Caixa de Entrada Unificada (Inbox Omnichannel)

|ID|Requisito|
|---|---|
|RF-06|O app deve exibir uma caixa de entrada única consolidando mensagens de WhatsApp, Instagram Direct e E-mail|
|RF-07|O sistema deve identificar e agrupar conversas por cliente, mesmo que originem de canais diferentes|
|RF-08|O atendente deve poder filtrar e ordenar conversas por canal, status (aberto, pendente, resolvido) e atendente responsável|
|RF-09|O sistema deve indicar visualmente o canal de origem de cada conversa (ícone do canal)|
|RF-10|O atendente deve poder responder mensagens diretamente pelo app, e a resposta deve ser enviada no canal de origem do cliente|
|RF-11|O sistema deve suportar envio de texto, imagens e arquivos nas respostas, respeitando as limitações de cada canal|
|RF-12|O sistema deve suportar atribuição de conversas a atendentes específicos ou a filas de atendimento|
|RF-13|O sistema deve exibir o histórico completo de interações com o cliente, consolidado por todos os canais|

### 2.3 Integrações com Canais

|ID|Requisito|
|---|---|
|RF-14|O sistema deve integrar com a **API oficial do WhatsApp Business** para recepção e envio de mensagens|
|RF-15|O sistema deve integrar com a **API do Instagram Graph** para recepção e envio de mensagens via Direct|
|RF-16|O sistema deve integrar com contas de **e-mail via IMAP/SMTP** para recepção e envio de e-mails|
|RF-17|O Administrador deve poder conectar, reconectar e desconectar cada canal pela área de configurações|
|RF-18|O sistema deve notificar o Administrador em caso de falha ou expiração de credencial de algum canal|

### 2.4 Gestão de Pedidos

| ID    | Requisito                                                                                                                                 |
| ----- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| RF-19 | O app deve listar pedidos com filtros por status, data, canal de origem e cliente                                                         |
| RF-20 | O atendente deve visualizar o detalhe do pedido diretamente na tela da conversa com o cliente                                             |
| RF-21 | O Gestor deve poder atualizar o status de pedidos manualmente (ex.: separando, enviado, entregue)                                         |
| RF-22 | O sistema deve registrar o histórico de alterações de status de cada pedido com usuário e timestamp                                       |
| RF-23 | O sistema deve suportar integração com plataformas de e-commerce externas (ex.: Shopify, VTEX, WooCommerce) para sincronização de pedidos |

### 2.5 Gestão de Catálogo

|ID|Requisito|
|---|---|
|RF-24|O Gestor deve poder cadastrar, editar e remover produtos no catálogo|
|RF-25|Cada produto deve conter: nome, descrição, fotos, preço, categoria e variantes (cor, tamanho, etc.)|
|RF-26|O sistema deve suportar importação de catálogo via arquivo CSV/XLSX|
|RF-27|O atendente deve poder compartilhar produtos do catálogo diretamente em uma conversa com o cliente|

### 2.6 Gestão de Estoque

|ID|Requisito|
|---|---|
|RF-28|O sistema deve exibir quantidade disponível em estoque por produto e variante|
|RF-29|O Gestor deve poder ajustar o estoque manualmente com registro de motivo|
|RF-30|O sistema deve alertar o Gestor quando o estoque de um produto atingir o nível mínimo configurado|
|RF-31|O sistema deve suportar sincronização de estoque com plataformas externas de e-commerce|

### 2.7 Inteligência Artificial — Insights

| ID    | Requisito                                                                                                                                               |
| ----- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| RF-32 | O sistema deve identificar automaticamente padrões de consumo por cliente (produtos mais consultados, frequência de compra, ticket médio)               |
| RF-33 | O sistema deve gerar sugestões de produtos relevantes para cada cliente com base em seu histórico de interações e compras                               |
| RF-34 | O sistema deve detectar e classificar o sentimento das conversas (positivo, neutro, negativo) para priorização de atendimento                           |
| RF-35 | O sistema deve identificar tópicos recorrentes nas conversas (ex.: reclamações de entrega, dúvidas sobre troca) e apresentá-los em painel de tendências |
| RF-36 | O Gestor deve ter acesso a um painel de insights com métricas consolidadas de comportamento dos clientes                                                |

### 2.8 Relatórios e Métricas

|ID|Requisito|
|---|---|
|RF-37|O sistema deve exibir métricas de atendimento: volume de mensagens, tempo médio de resposta e taxa de resolução|
|RF-38|O Gestor deve poder filtrar relatórios por período, canal e atendente|
|RF-39|O sistema deve permitir exportação de relatórios em CSV ou PDF|

---

## 3. Requisitos Não Funcionais (RNF)

### 3.1 Desempenho

|ID|Requisito|
|---|---|
|RNF-01|O app deve carregar a caixa de entrada em menos de **2 segundos** em conexão 4G|
|RNF-02|Novas mensagens recebidas devem aparecer na inbox em no máximo **5 segundos** após o recebimento|
|RNF-03|O tempo de resposta das APIs internas deve ser inferior a **500ms** em 95% das requisições|

### 3.2 Segurança

|ID|Requisito|
|---|---|
|RNF-04|Todos os dados em trânsito devem usar **TLS 1.2+**|
|RNF-05|Credenciais de integração com canais externos devem ser armazenadas **criptografadas** (ex.: AES-256)|
|RNF-06|O sistema deve estar em conformidade com a **LGPD**, garantindo o direito de exclusão de dados de clientes finais|
|RNF-07|Sessões inativas por mais de **30 minutos** devem ser encerradas automaticamente|
|RNF-08|O app deve implementar proteção contra engenharia reversa e detecção de jailbreak/root|
|RNF-09|O acesso a funcionalidades deve ser controlado por **RBAC** (Role-Based Access Control)|

### 3.3 Usabilidade

|ID|Requisito|
|---|---|
|RNF-10|O app deve seguir as diretrizes de acessibilidade **WCAG 2.1 nível AA**|
|RNF-11|O app deve suportar modo escuro e claro|
|RNF-12|A interface deve ser responsiva para telas de **4,7" a 6,9"**|

### 3.4 Disponibilidade e Confiabilidade

|ID|Requisito|
|---|---|
|RNF-13|O sistema deve ter disponibilidade mínima de **99,5% (SLA)**|
|RNF-14|O sistema deve implementar estratégia de **retry e fallback** em integrações com canais externos|
|RNF-15|O app deve exibir mensagens de erro claras quando um canal estiver indisponível, sem comprometer os demais|

### 3.5 Escalabilidade e Manutenibilidade

|ID|Requisito|
|---|---|
|RNF-16|A arquitetura backend deve ser baseada em **microsserviços**, com um serviço de conector independente por canal|
|RNF-17|A adição de um novo canal deve ser possível sem alteração nos serviços core da plataforma|
|RNF-18|O app deve suportar **feature flags** para liberação controlada de funcionalidades|
|RNF-19|O sistema deve ter cobertura mínima de **80% de testes automatizados**|

---

## 4. Casos de Uso Principais

### UC-01 — Atender Mensagem de Cliente

**Ator:** Atendente  
**Pré-condição:** Atendente autenticado; canal de origem conectado pelo Administrador

|Passo|Ator|Ação|
|---|---|---|
|1|Sistema|Recebe mensagem via WhatsApp, Instagram Direct ou E-mail|
|2|Sistema|Exibe a mensagem na inbox unificada com indicação do canal de origem|
|3|Atendente|Abre a conversa e visualiza histórico completo do cliente|
|4|Atendente|Consulta pedidos ou catálogo vinculados ao cliente, se necessário|
|5|Atendente|Digita e envia a resposta pelo app|
|6|Sistema|Entrega a resposta no canal de origem do cliente|
|7|Sistema|Registra a interação no histórico unificado do cliente|

**Fluxo Alternativo:** Atendente não consegue resolver → Reatribui a conversa a outro atendente ou escala para o Gestor.

---

### UC-02 — Conectar Novo Canal

**Ator:** Administrador  
**Pré-condição:** Conta da empresa ativa na plataforma

|Passo|Ator|Ação|
|---|---|---|
|1|Administrador|Acessa "Configurações > Canais" no app|
|2|Sistema|Lista canais disponíveis com status de conexão|
|3|Administrador|Seleciona o canal desejado (ex.: WhatsApp)|
|4|Sistema|Exibe instruções e solicita credenciais de autenticação (token, webhook, etc.)|
|5|Administrador|Fornece as credenciais|
|6|Sistema|Valida a conexão e ativa o canal|
|7|Sistema|Mensagens do canal passam a aparecer na inbox unificada|

**Fluxo Alternativo:** Credenciais inválidas → Sistema exibe erro detalhado e orienta o Administrador.

---

### UC-03 — Consultar Insights de IA

**Ator:** Gestor de Loja  
**Pré-condição:** Dados suficientes de interações e compras acumulados

|Passo|Ator|Ação|
|---|---|---|
|1|Gestor|Acessa o painel de Insights no app|
|2|Sistema|Exibe métricas consolidadas: padrões de consumo, sentimento das conversas e tópicos recorrentes|
|3|Gestor|Filtra insights por período ou canal|
|4|Sistema|Atualiza visualizações com os dados filtrados|
|5|Gestor|Consulta lista de clientes com maior potencial de recompra (sugestão da IA)|
|6|Gestor|(Opcional) Exporta relatório em CSV ou PDF|

---

### UC-04 — Gerenciar Estoque

**Ator:** Gestor de Loja  
**Pré-condição:** Catálogo de produtos cadastrado

|Passo|Ator|Ação|
|---|---|---|
|1|Gestor|Acessa "Estoque" no app|
|2|Sistema|Lista produtos com quantidade atual e alertas de nível mínimo|
|3|Gestor|Seleciona produto para ajuste|
|4|Gestor|Informa nova quantidade e motivo do ajuste|
|5|Sistema|Atualiza o estoque e registra o histórico da alteração|

**Fluxo Alternativo:** Estoque atinge nível mínimo → Sistema envia notificação push ao Gestor automaticamente.

---

## 5. Restrições e Premissas Técnicas

- **Plataformas mobile:** iOS 15+ e Android 10+
- **Framework sugerido:** React Native ou Flutter (cross-platform)
- **Autenticação:** OAuth 2.0 + OpenID Connect; RBAC para controle de permissões
- **Mensageria em tempo real:** WebSockets ou Server-Sent Events para atualização da inbox
- **Integrações de canal:** WhatsApp Business API (Meta), Instagram Graph API (Meta), IMAP/SMTP
- **IA/ML:** Modelos de NLP para análise de sentimento e classificação de tópicos; motor de recomendação para sugestão de produtos
- **APIs internas:** REST com padrão OpenAPI 3.0
- **Notificações push:** Firebase Cloud Messaging (FCM)
- **Armazenamento:** Banco relacional para dados transacionais; banco vetorial ou similar para dados de IA

---

## 6. Roadmap Pós-MVP (Canais Futuros)

|Fase|Entrega|Descrição|
|---|---|---|
|**v2.0**|Canal: Telegram|Integração com Telegram Bot API|
|**v2.1**|Canal: Chat próprio (widget web)|Widget embarcável no e-commerce do comerciante|
|**v2.2**|Automações|Respostas automáticas e fluxos de bot configuráveis por canal|
|**v3.0**|IA Generativa|Sugestão de rascunhos de resposta ao atendente com base no histórico e contexto da conversa|
|**v3.1**|Versão Web (dashboard)|Painel web completo para gestão em desktop, complementar ao app mobile|