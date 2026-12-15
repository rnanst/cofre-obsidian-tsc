---
tags:
  - computação/progweb
criação: 2026-11-19
obsidianUIMode: preview
---
>[!ia] Gerado pelo Opencode usando GPT6-Luna

Este guia explica a parte de backend do Problema 03 e como começar a implementá-la neste repositório. O Figma já está feito e outra pessoa ficará responsável pelo frontend; seu foco é implementar os endpoints, a integração com a PokéAPI e a persistência da equipe. O objetivo não é decorar código: é entender o caminho dos dados, as responsabilidades de cada arquivo e como justificar as decisões na apresentação.

## O que é o backend neste trabalho

Backend é o código que roda no servidor. Ele recebe uma requisição HTTP do frontend, valida o que chegou, consulta a PokéAPI ou o SQLite, prepara uma resposta e a devolve em JSON. Neste trabalho, o backend não é um servidor Express separado: são Route Handlers do Next.js dentro de `src/app/api/`.

O fluxo esperado é:

```mermaid
flowchart LR
N("Navegador / frontend") --> A("`/app/api`")
A --> P(PokeAPI)
A --> S(SQlite)
P --> R(Resposta JSON) --> N
S --> R
```

O frontend nunca deve acessar `https://pokeapi.co` nem abrir o banco SQLite diretamente. Toda regra, consulta externa e operação de banco deve ficar no servidor. Também não use Server Actions: o trabalho exige que as chamadas HTTP e os endpoints fiquem explícitos.

## Integração com quem fará o frontend

Você não precisa implementar as telas nem reproduzir o Figma. Mas o backend precisa oferecer contratos claros para a outra pessoa integrar a interface. Combine com ela, antes ou durante a implementação, o formato exato dos JSONs, os nomes de campos, os parâmetros de busca e o formato dos erros. O frontend deve chamar apenas `/api/...`; seus endpoints são a fronteira entre as duas partes.

Compartilhe exemplos de requisição e resposta, incluindo erros e status, e avise quando um endpoint estiver pronto para teste. Se o frontend espera `imageUrl` e o backend devolve `image_url`, por exemplo, uma das partes precisará adaptar o contrato. Escolham um padrão e registrem-no no README para evitar incompatibilidades.

O Figma define a aparência, não substitui as regras do enunciado. Confira com a pessoa responsável pelo frontend que as telas cobrem a listagem paginada, o filtro por tipo, o detalhe com evolução e o gerenciamento da equipe; você deve garantir que os endpoints forneçam os dados necessários a essas telas.

### Tipos já alinhados com o frontend

O contrato TypeScript compartilhado até agora é:

```ts
interface PokemonSummary {
  id: number;
  name: string;
  type: string;
}

interface PokemonListResponse {
  page: number;
  totalPages: number;
  results: PokemonSummary[];
}

interface PokemonDetails {
  id: number;
  name: string;
  types: string[];
  stats: {
    height: number;
    weight: number;
    hp: number;
    attack: number;
    defense: number;
    speed: number;
  };
  evolutionChain: number[];
}

interface Team {
  id: number;
  pokemons: number[];
  name: string;
  createdAt: string;
}
```

Use esses nomes e tipos como contrato combinado com o colega, mas confirmem alguns pontos antes de fechar as rotas: o enunciado exige que a listagem seja enriquecida com imagem e tipos, enquanto `PokemonSummary` tem apenas um `type` e não tem campo de imagem; também exige a cadeia evolutiva como nomes, enquanto `PokemonDetails.evolutionChain` contém números. É possível manter os tipos atuais e acrescentar campos necessários, ou mudar os tipos em conjunto. Não deixe que o contrato omita requisitos avaliados.

Há uma diferença mais importante na equipe: o enunciado persiste cada membro com ID local, `pokemon_id`, nome, imagem, apelido e data de inclusão. O tipo `Team` parece representar uma equipe inteira, mas não traz os IDs locais de cada membro nem apelidos/imagens, necessários para `PATCH /api/team/[id]` e `DELETE /api/team/[id]`. Além disso, confirme se `Team.name` é o nome da equipe ou o nome de um Pokémon. Uma possibilidade é o backend manter a tabela e as rotas de membros exigidas e devolver uma resposta agregada `Team` para a interface, incluindo os dados por membro necessários para editar/remover. Definam juntos o formato do `GET /api/team` e do `POST /api/team` antes da integração.

## Situação atual do repositório

O projeto usa Next.js `16.4.6`, React `19.3.0`, TypeScript estrito e a pasta `src/app`. O `next.config.ts` ativa `cacheComponents`. Portanto, crie os endpoints em `src/app/api/.../route.ts`, e consulte a documentação local de Next.js 16 antes de depender de exemplos antigos encontrados na internet.

No momento em que este guia foi escrito, `package.json` ainda não lista `better-sqlite3` e `src/app/page.tsx` ainda é a página inicial de exemplo do Next.js. O README descreve funcionalidades e decisões previstas, não prova que elas já estejam implementadas. Antes de codificar, alinhe com a equipe quais arquivos cada pessoa fará e mantenha o README sincronizado com o que realmente funcionar.

## Vocabulário mínimo

- **Endpoint**: endereço HTTP que oferece uma operação, por exemplo `GET /api/pokemon`.
- **Método HTTP**: intenção da requisição. `GET` consulta, `POST` cria, `PATCH` altera parcialmente e `DELETE` remove.
- **Parâmetro de rota**: parte variável do caminho, como `[id]` em `/api/team/[id]`.
- **Query parameter**: opção depois de `?`, como `?page=2&type=fire`.
- **Body**: dados enviados normalmente por `POST` ou `PATCH`, em JSON.
- **Status HTTP**: número que informa o resultado, como `200`, `400` ou `404`.
- **`async` / `await`**: permite esperar operações lentas, como chamadas HTTP, sem bloquear a aplicação inteira.
- **JSON**: formato de texto usado para transportar objetos e listas entre frontend e backend.

## Endpoints que você precisa entregar

| Método | Endpoint | O que faz | Sucesso |
|---|---|---|---|
| `GET` | `/api/pokemon?page=1&type=fire` | Lista até 20 Pokémon; `type` é opcional | `200` |
| `GET` | `/api/pokemon/[idOrName]` | Busca um Pokémon por número ou nome e inclui dados da evolução | `200` |
| `GET` | `/api/types` | Lista os tipos disponíveis | `200` |
| `GET` | `/api/team` | Lista a equipe local | `200` |
| `POST` | `/api/team` | Adiciona um Pokémon à equipe | `201` |
| `PATCH` | `/api/team/[id]` | Altera somente o apelido do registro local | `200` |
| `DELETE` | `/api/team/[id]` | Remove um registro pelo ID local | `204` |

No Next.js, cada pasta representa um trecho da URL e o arquivo se chama `route.ts`. Uma organização possível:

```text
src/app/api/pokemon/route.ts
src/app/api/pokemon/[idOrName]/route.ts
src/app/api/types/route.ts
src/app/api/team/route.ts
src/app/api/team/[id]/route.ts
src/lib/pokeapi.ts
src/lib/db.ts
```

`route.ts` exporta uma função nomeada para cada método. Por exemplo, `export async function GET(request: Request)`. Em Next.js 16, parâmetros dinâmicos são assíncronos: dentro do handler de `/api/team/[id]`, leia `const { id } = await params`. Os Route Handlers usam `Request` e `Response` da Web; `Response.json(dados, { status: 200 })` cria uma resposta JSON.

## Como desenhar a comunicação

As respostas de Pokémon devem seguir os tipos combinados com o frontend, respeitando também os campos exigidos no enunciado. Por exemplo, a estrutura básica da listagem é:

```json
{
  "page": 1,
  "totalPages": 66,
  "results": [{ "id": 1, "name": "bulbasaur", "type": "grass" }]
}
```

É um formato próprio da aplicação; não devolva a resposta enorme da PokéAPI inteira. Definam também como representar o total de páginas quando a PokéAPI não fornece esse número diretamente para o filtro por tipo. Para a equipe, mantenha os nomes de campos técnicos em inglês como o enunciado exige. No banco, cada membro continua tendo `id`, `pokemon_id`, `name`, `image_url`, `nickname` e `created_at`, mesmo que a resposta HTTP use outro formato.

Para erros, use sempre o mesmo formato, em português:

```json
{ "error": "A página deve ser um número inteiro positivo." }
```

Status mínimos: `200` consulta; `201` criação; `204` remoção sem corpo; `400` parâmetro, JSON ou campo inválido; `404` recurso inexistente; `409` duplicidade ou equipe cheia; `502` falha ao falar com a PokéAPI; `500` falha inesperada no servidor. Um erro de validação não deve virar `500`. Não envie stack trace ou detalhes internos ao navegador.

## Conversar com a PokéAPI

A base é `https://pokeapi.co/api/v2`. Faça essas chamadas somente em funções do servidor, como `src/lib/pokeapi.ts`. O `fetch` é assíncrono e é preciso conferir `response.ok`: `fetch` não lança erro automaticamente para status HTTP `404` ou `500`.

```ts
const response = await fetch("https://pokeapi.co/api/v2/pokemon/1");

if (!response.ok) {
  // Decida se é um Pokémon inexistente (404) ou falha da API (502).
}

const data: unknown = await response.json();
```

Usar `unknown` é mais seguro do que `any`: os dados externos não são confiáveis só porque a PokéAPI costuma responder corretamente. No código real, defina tipos para os campos usados e valide/converta os dados antes de devolvê-los. Use `try/catch` para falhas de rede e JSON malformado.

### Listagem e filtro

Sem filtro, a PokéAPI retorna nomes e URLs em `/pokemon?offset=...&limit=20`. Para página `page`, o `offset` é `(page - 1) * 20`. Valide que `page` seja inteiro positivo e não permita que uma resposta da aplicação tenha mais de 20 Pokémon.

Para enriquecer os itens, extraia o número da URL de cada resultado e consulte os detalhes de cada Pokémon. Esses detalhes fornecem número, imagem e tipos. Faça no máximo 20 consultas complementares por página, concorrentemente:

```ts
const enriched = await Promise.all(
  entries.map(async (entry) => {
    // Busca os detalhes de um Pokémon e seleciona apenas os campos usados.
  }),
);
```

`Promise.all` inicia as promessas em conjunto e espera todas terminarem. Se uma falhar, a operação inteira falha; trate essa falha e responda `502`, em vez de fingir que a listagem foi completa.

Para filtrar por tipo, consulte `/type/{type}`. Esse recurso contém Pokémon associados ao tipo. Faça paginação sobre a lista retornada por esse tipo e depois enriqueça somente os até 20 Pokémon daquela página. O parâmetro deve ser validado; escolha e documente se um nome de tipo desconhecido será tratado como `400` (entrada inválida) ou `404` (recurso inexistente), sem confundir uma queda da API com tipo inexistente.

### Tipos

O endpoint da aplicação `/api/types` consulta a coleção `/type` da PokéAPI e transforma a resposta para retornar apenas a lista necessária, por exemplo `{ "results": [{ "name": "fire" }] }`. Não precisa guardar os tipos no SQLite.

### Detalhe e cadeia evolutiva

Para `/api/pokemon/[idOrName]`, consulte o Pokémon. A resposta tem a URL da espécie; consulte essa espécie para obter a URL da cadeia evolutiva; em seguida, consulte a cadeia. O detalhe próprio da aplicação combina os campos de Pokémon necessários para a tela — por exemplo, número, nome, imagem, altura, peso, tipos e atributos — com uma lista simples de nomes da cadeia evolutiva.

A cadeia evolutiva da PokéAPI é uma estrutura recursiva e pode ter ramificações. Percorra a estrutura em profundidade, adicionando o nome da espécie atual e depois os nomes dos estágios seguintes. A lista resultante deve manter a ordem evolutiva. Use os nomes para criar links navegáveis no frontend. Um identificador ou nome de Pokémon que não exista deve resultar em `404`.

### Cache da PokéAPI

A especificação recomenda cache porque a PokéAPI pede que recursos sejam armazenados em cache. O projeto usa Next.js 16 com `cacheComponents: true`; nessa configuração, não copie às cegas exemplos antigos de cache. O modelo atual documenta `use cache` e `cacheLife` em uma função auxiliar, ou outras opções compatíveis com a configuração instalada. Mantenha o cache apenas para dados externos relativamente estáveis, não para respostas da equipe local. Leia `node_modules/next/dist/docs/01-app/01-getting-started/08-caching.md` e `.../15-route-handlers.md` se houver dúvida.

## SQLite e equipe

SQLite é um banco de dados armazenado em arquivo. `better-sqlite3` é a biblioteca exigida para acessá-lo; por ter API síncrona e extensão nativa, a rota que usa o banco precisa rodar no runtime Node.js, não no Edge. Nas rotas de equipe, declare `export const runtime = "nodejs"`. O pacote ainda precisa ser adicionado ao projeto, caso a equipe não o tenha instalado.

O arquivo do banco descrito no README é `data/pokedex.db`. A função de inicialização deve criar a pasta `data` se necessário, abrir ou criar o banco, criar a tabela e inserir os registros de demonstração apenas quando o banco for inicializado pela primeira vez. Os seeds devem ser definidos em um lugar só, ter de 3 a 10 Pokémon válidos, e demonstrar apelido preenchido e vazio. `created_at` é gerado pelo backend.

Armazene apenas os dados da equipe do usuário, não cópias completas da PokéAPI. Para este problema, a tabela `team` pode seguir os campos do enunciado:

```sql
create table if not exists Teams (
  id integer primary key autoincrement,
  pokemon_id integer not null unique,
  name text not null,
  image_url text not null,
  nickname text,
  created_at text not null default current_timestamp
);
```

`id` identifica o registro local; `pokemon_id` identifica o Pokémon na PokéAPI. Não os confunda. O `UNIQUE` em `pokemon_id` impede duplicar o mesmo Pokémon mesmo que a aplicação tenha uma falha de validação. Para adicionar à equipe, o frontend deve enviar somente o identificador do Pokémon; o backend deve consultar a PokéAPI e obter `name` e `image_url`, sem confiar nesses campos se vierem do navegador.

Use sempre prepared statements, como `db.prepare("SELECT ... WHERE id = ?").get(id)`. O `?` é preenchido com um valor separado do SQL. Nunca monte SQL concatenando entrada do usuário, por exemplo `"SELECT ... " + id`. Isso evita injeção de SQL.

Configure o arquivo em modo journal padrão `DELETE`. Não execute `PRAGMA journal_mode = WAL`. Coloque `data/pokedex.db` no `.gitignore`. Apagar o arquivo e reiniciar deve recriar tabelas e seeds, restaurando o estado inicial.

### Regras da equipe

- `GET /api/team`: lista os registros salvos no SQLite.
- `POST /api/team`: valida o ID recebido, confirma na PokéAPI que o Pokémon existe, rejeita duplicatas e rejeita a inclusão do sétimo membro com `409`; a criação retorna `201`.
- `PATCH /api/team/[id]`: recebe e altera apenas `nickname`. Aceite texto opcional de até 30 caracteres; decida que `null` ou string vazia limpa o apelido e documente esse contrato. Rejeite outros campos e valores inválidos com `400`.
- `DELETE /api/team/[id]`: usa o ID local; retorna `204` sem corpo quando remove. ID inválido é `400`; ID válido sem registro correspondente é `404`.

Faça a checagem de limite e a inserção de forma segura. `better-sqlite3` permite agrupar as duas operações numa transação. Trate também a restrição `UNIQUE` como duplicidade (`409`), pois uma verificação prévia sozinha pode não bastar.

## Validação e tratamento de erros

Valide cada dado vindo de query string, rota ou body: existe? tem o tipo esperado? está dentro do limite? Um JSON enviado pelo navegador é entrada externa, mesmo que o frontend seja da mesma equipe. Por exemplo, no `PATCH`, verifique que o body é um objeto com `nickname` e que não contém campos não editáveis.

Organize o tratamento por tipo de falha:

1. Entrada inválida → `400`.
2. Pokémon ou registro local inexistente → `404`.
3. Duplicado ou equipe já com seis membros → `409`.
4. PokéAPI indisponível ou respondeu algo inválido → `502`.
5. Falha inesperada de programação ou banco → `500`.

Um padrão útil é ter uma função pequena que constrói erros padronizados, por exemplo `Response.json({ error: message }, { status })`. Não engula erros silenciosamente: registre o erro no terminal para depuração, mas devolva uma mensagem segura e em português para o frontend.

## Como testar sem depender da interface

Suba o servidor com `npm run dev` e teste os endpoints pelo navegador, `curl` ou uma extensão de cliente HTTP. Exemplos:

```bash
curl "http://localhost:3000/api/pokemon?page=1"
curl "http://localhost:3000/api/pokemon?page=1&type=fire"
curl "http://localhost:3000/api/pokemon/pikachu"
curl "http://localhost:3000/api/types"
curl "http://localhost:3000/api/team"
curl -X POST "http://localhost:3000/api/team" \
  -H "Content-Type: application/json" \
  -d '{"pokemonId":25}'
```

Teste também entradas ruins: página `0`, página com texto, tipo inexistente, ID de Pokémon inválido, apelido com mais de 30 caracteres, Pokémon repetido, sete membros e ID local que não existe. Confira tanto o JSON quanto o status HTTP. Reinicie o servidor para verificar que os seeds não se duplicam; apague o arquivo do banco somente quando quiser testar a inicialização do zero.

## Ordem sugerida para implementar

1. Instale `better-sqlite3` e seus tipos TypeScript se necessários; verifique que `tsconfig.json` mantém `"strict": true` e adicione o arquivo do banco ao `.gitignore`.
2. Faça `src/lib/db.ts`: caminho do arquivo, criação automática, tabela, seeds, prepared statements e funções simples para consultar/inserir/atualizar/remover.
3. Faça e teste `GET` e `POST /api/team`; depois adicione `PATCH` e `DELETE`.
4. Faça um helper para a PokéAPI e implemente `/api/types`, listagem paginada e filtro.
5. Implemente detalhe e cadeia evolutiva.
6. Teste os endpoints sem depender das telas, cobrindo statuses, erros, cache e TypeScript. Rode `npm run build` e `npm run lint`.
7. Compartilhe os contratos com a pessoa do frontend, teste a integração e documente no README os endpoints, parâmetros, tabela, caminho e seeds reais.

## O que você precisa conseguir explicar

Na apresentação, esteja preparado para mostrar uma requisição HTTP do frontend ao endpoint, explicar como `GET` difere de `POST`, onde os parâmetros são validados, como `await fetch` espera a PokéAPI, por que a listagem usa `Promise.all`, como um prepared statement protege o SQL, por que `id` local é diferente de `pokemon_id`, como o backend devolve `400`/`404`/`409`/`502`, e como o arquivo SQLite é recriado com os dados iniciais.

Uma regra prática: se o dado veio do navegador ou da PokéAPI, valide-o; se é uma chamada à PokéAPI ou ao banco, mantenha-a no servidor; se é uma resposta ao frontend, retorne somente os campos necessários e um status coerente.
