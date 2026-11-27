# Coleção Bruno — DrFinancas

Coleção para testar o chat do n8n manualmente, sem precisar abrir a interface do n8n.

## Como abrir

1. Abra o Bruno.
2. Clique em **Open Collection**.
3. Selecione a pasta `bruno/` deste projeto (a que contém o `bruno.json`).
4. No canto superior direito, selecione o ambiente **local**.

O ambiente `local` define:

```text
baseUrl:   http://localhost:5678
webhookId: a1b18ddb-3a27-4034-b07e-ef3b62ea6f05
```

> Se o workflow for reimportado no n8n, o `webhookId` pode mudar. Nesse caso, abra o nó **Quando chegar mensagem no chat**, copie a URL do chat e atualize o `webhookId` em `bruno/environments/local.bru`.

## Pré-requisitos

- n8n rodando em `http://localhost:5678`.
- Workflow **publicado** (botão **Publish**).
- Credenciais da IA e do Supabase configuradas.
- Ollama/9router no ar (se estiver usando a IA local).

## Ordem dos requests

| # | Request | O que testa |
|---|---|---|
| 01 | Cadastro | Cria a Maria com telefone `99999-9999` |
| 02 | Alterar telefone | Muda o telefone da Maria para `88888-8888` |
| 03 | E-mail inexistente | Tratativa de cliente não encontrado |
| 04 | Fora do escopo | Mensagem de ajuda |
| 05 | E-mail duplicado | Bloqueio de cadastro duplicado |

> Os requests **02** e **05** dependem do **01**. Rode na ordem.

## Timeout

A IA local roda na CPU e pode levar de **30 a 45 segundos** na primeira resposta. Cada request já tem:

```js
req.setTimeout(120000);
```

Se o seu Bruno tiver um timeout global menor, aumente nas configurações do request para **120000 ms**.

## Resultados esperados

- **01:** `✅ Cliente Maria Silva cadastrado com sucesso!`
- **02:** `✅ Cliente Maria Silva atualizado com sucesso! Campos alterados: telefone.`
- **03:** `⚠️ Não encontrei nenhum cliente com o e-mail naoexiste@email.com...`
- **04:** `Não entendi o comando. Posso cadastrar ou alterar clientes...`
- **05:** `⚠️ Já existe um cliente com o e-mail maria@email.com...`

A resposta vem no formato:

```json
{
  "output": "texto da resposta"
}
```

## Rodar pelo terminal (opcional)

Com o Bruno CLI:

```bash
cd bruno
npx -y @usebruno/cli run --env local
```

A coleção foi validada com o CLI 4.4.0:

```text
01-cadastro          200 OK   44540 ms
02-alterar-telefone  200 OK   33332 ms
03-email-inexistente 200 OK   31963 ms
04-fora-do-escopo    200 OK   26938 ms
05-email-duplicado   200 OK    7645 ms

5 requests, 5 passed
```

## Conferir no Supabase

Depois dos testes, a tabela `public.clientes` deve ter:

| nome | telefone | email |
|---|---|---|
| João Pedro | 88888-8888 | joao@email.com |
| Maria Silva | 88888-8888 | maria@email.com |

O request de duplicado **não** cria uma segunda Maria.

### Limpar os dados de teste (opcional)

No SQL Editor do Supabase:

```sql
delete from public.clientes where email in ('joao@email.com', 'maria@email.com');
```

## Segurança

- A coleção não contém chaves de API nem a secret key do Supabase.
- O webhook do chat é público apenas na sua máquina (`localhost`).
- Não commite arquivos de ambiente com segredos.
