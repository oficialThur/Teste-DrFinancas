# Entrega — Informações de Conexão

> Preenchido com os dados do ambiente de teste.
> **Nunca** cole neste arquivo a chave secreta, a senha do banco ou a API key da IA.
> Elas ficam somente nas credenciais do n8n.

---

## 1. Banco de dados (Supabase)

| Item | Valor |
|---|---|
| Provedor | Supabase (PostgreSQL) |
| Nome do projeto | `drfinancas-teste` |
| Project URL | `https://tanckaofecaoavzzcnnf.supabase.co` |
| Região | Américas (`us-west-2`) |
| Tabela usada | `public.clientes` |
| Chave usada pelo n8n | Secret key (credencial **Supabase account**, tipo `Supabase API`) |
| RLS | Ligado. Sem policies: somente a chave secreta acessa. |

### Como a conexão é feita

O fluxo usa a **API REST automática do Supabase** (PostgREST), não uma conexão direta no banco:

- Cadastro: `POST {PROJECT_URL}/rest/v1/clientes`
- Alteração: `PATCH {PROJECT_URL}/rest/v1/clientes?email=eq.{email}`

No n8n, a credencial **Supabase API** guarda o `Project URL` e a `Secret Key`. Ela injeta automaticamente os headers `apikey` e `Authorization`.

---

## 2. Fluxo no n8n

| Item | Valor |
|---|---|
| Arquivo do fluxo | `workflows/drfinancas-chat.json` |
| ID do workflow no n8n | `wbXURnqpL9e7v9Bq` |
| Estado | **Publicado** (`activeVersionId`: `edf4d4d8-257e-4d09-acc0-10da292c8488`) |
| Versão do n8n usada | 2.49.8 (Docker) |
| URL local do n8n | `http://localhost:5678` |
| Como subir | `docker compose up -d` |
| Como importar (UI) | Menu do workflow → **Import from File** → escolher o `.json` |
| Como importar (terminal) | `docker compose exec n8n n8n import:workflow --input=/files/workflows/drfinancas-chat.json` |
| Trigger | **Chat Trigger** (`Quando chegar mensagem no chat`) |
| Como publicar | Botão **Publish** (n8n 2.x) ou chave **Active** (versões antigas) |
| Coleção de testes manuais | `bruno/` (abra no Bruno e selecione o ambiente `local`) |

### Credenciais necessárias

| Credencial | Nome no n8n | Tipo | Onde é usada |
|---|---|---|---|
| IA local via 9router | `9router - qwen-local` | `OpenAI` (`openAiApi`) | Nó **Modelo OpenAI** — Base URL `http://host.docker.internal:20128/v1`, modelo `qwen-local` |
| Supabase | `Supabase account` | `Supabase API` (`supabaseApi`) | Nós **Cadastrar no Supabase** e **Alterar no Supabase** |

> Neste ambiente, a IA é local: 9router → Ollama → `qwen2.5:3b`.
> Veja `docs/ia-local.md` para reproduzir.
>
> Se usar outro provedor compatível com OpenAI (OpenAI, Groq, OpenRouter etc.),
> troque o **Base URL** dentro da credencial OpenAI e o **modelo** no nó.

---

## 3. Testes realizados

Executados em **27/11/2026**, com o fluxo publicado e a IA local `qwen2.5:3b` (Ollama via 9router).

| # | Comando enviado no chat | Resultado obtido | OK? |
|---|---|---|---|
| 1 | `Cadastrar cliente João Silva, e-mail joao@email.com, telefone 99999-9999.` | `✅ Cliente João Silva cadastrado com sucesso!` | [x] |
| 2 | `Atualizar o telefone do cliente joao@email.com para 88888-8888.` | `✅ Cliente João Silva atualizado com sucesso! Campos alterados: telefone.` | [x] |
| 3 | `Mude o nome de joao@email.com para João Pedro.` | `✅ Cliente João Pedro atualizado com sucesso! Campos alterados: nome.` | [x] |
| 4 | `Atualizar o telefone do cliente naoexiste@email.com para 77777-7777.` | `⚠️ Não encontrei nenhum cliente com o e-mail naoexiste@email.com...` | [x] |
| 5 | Cadastrar o mesmo e-mail duas vezes | `⚠️ Já existe um cliente com o e-mail joao@email.com...` | [x] |
| 6 | `Qual é a previsão do tempo para amanhã?` | `Não entendi o comando. Posso cadastrar ou alterar clientes...` | [x] |

### Resultado final no banco

Consulta feita pelo MCP do Supabase:

| id | nome | telefone | email | criado_em | atualizado_em |
|---|---|---|---|---|---|
| 1 | João Pedro | 88888-8888 | joao@email.com | 2026-11-27 16:41:29.45373+00 | 2026-11-27 16:42:30.327165+00 |
| 3 | Maria Silva | 88888-8888 | maria@email.com | 2026-11-27 16:54:25.117976+00 | 2026-11-27 16:54:58.886042+00 |

- `atualizado_em` ficou maior que `criado_em` nos dois clientes: o trigger da tabela funcionou. ✅
- Total de clientes: **2** (João Pedro e Maria Silva). O cadastro duplicado foi bloqueado pela constraint `unique(email)`. ✅
- A coleção `bruno/` foi validada com o Bruno CLI 4.4.0: **5/5 requests passaram**. A Maria foi criada e atualizada por ela.
- O `id` 3 aparece porque a tentativa de cadastro duplicado consumiu o `id` 2 na sequence do Postgres, mesmo sem inserir a linha. Isso é normal.

---

## 4. Observações da entrega

- O arquivo `workflows/drfinancas-chat.json` é a versão **portátil** (modelo `gpt-4o-mini`, sem credenciais), pronta para importar em outra instância. No n8n deste ambiente, o modelo foi alterado para `qwen-local` e as credenciais foram vinculadas; o workflow publicado é a versão validada pelos testes.
- O fluxo não guarda segredos no JSON exportado; as credenciais são configuradas no n8n.
- A URL do projeto Supabase fica no nó **Preparar dados** (campo `supabaseUrl`), sem `/rest/v1` no final.
- O e-mail é normalizado para minúsculas antes de ir para o banco.
- A tabela tem `unique(email)`, então o próprio banco impede cadastro duplicado.
- O README pede apenas `id`, `nome`, `telefone` e `email`; `criado_em` e `atualizado_em` foram adicionados como apoio.
- A IA local roda na CPU; a primeira resposta após o modelo ficar ocioso pode demorar mais (recarga na memória).
- O fluxo está publicado no n8n e o Chat Trigger está público em `http://localhost:5678`.
