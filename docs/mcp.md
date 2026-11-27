# MCPs do projeto — Supabase e n8n

Este documento explica os dois MCPs que foram adicionados ao OpenCode neste projeto:

- **Supabase** — para o agente consultar o banco, as tabelas e os dados.
- **n8n** — para o agente inspecionar, editar e executar o fluxo.

O arquivo de configuração é o `opencode.json` na raiz do projeto.

> **O que é MCP, em uma frase:** é uma "tomada" que permite ao agente conversar com uma ferramenta externa usando ferramentas prontas, em vez de ficar só no chute.

---

## 1. O que já está configurado

```json
{
  "mcp": {
    "servers": {
      "supabase": {
        "type": "remote",
        "url": "https://mcp.supabase.com/mcp?read_only=true"
      },
      "n8n": {
        "type": "remote",
        "url": "http://localhost:5678/mcp-server/http"
      }
    }
  }
}
```

O `opencode mcp list` mostra o estado atual:

| Servidor | Estado | O que falta |
|---|---|---|
| `supabase` | `needs authentication` | Fazer login pelo `/mcps`. |
| `n8n` | `failed: ECONNREFUSED` | Subir o n8n e habilitar o MCP nas configurações. |

Isso é esperado: o n8n ainda não está rodando e o Supabase ainda não foi autenticado.

---

## 2. Supabase MCP

### 2.1 Fazer login

No OpenCode:

1. Digite `/mcps`.
2. Selecione **supabase**.
3. Escolha **Authenticate** (ou equivalente).
4. O navegador abre. Faça login no Supabase e escolha a organização que contém o projeto.
5. Volte ao OpenCode e confirme que o status mudou para `connected`.

> O Supabase usa OAuth: você **não precisa** criar um Personal Access Token nem colar chave no `opencode.json`.

### 2.2 Por que está em modo somente leitura

A URL tem `?read_only=true`. Isso significa:

- O agente pode **listar tabelas**, **ler o schema** e **rodar SELECTs**.
- O agente **não pode** criar tabela, alterar dados ou apagar nada.

Para a maior parte do auxílio (conferir se o cliente entrou, ver o schema, investigar um erro), isso basta e é mais seguro.

Se você quiser que o agente também possa aplicar o `db/schema.sql` ou corrigir dados, remova o `?read_only=true` da URL e faça login de novo. Só faça isso se estiver confortável com o agente tendo permissão de escrita.

### 2.3 Limitar ao projeto (recomendado depois de criar o Supabase)

Hoje o MCP não está preso a um projeto: ele pode enxergar os projetos da organização que você escolher no login.

Depois de criar o projeto `drfinancas`, pegue o **Reference ID** em:

**Project Settings → General → Reference ID**

E troque a URL por:

```text
https://mcp.supabase.com/mcp?read_only=true&project_ref=SEU_REF_AQUI
```

Assim o agente só enxerga esse projeto. É a recomendação de segurança do próprio Supabase.

### 2.4 O que o agente consegue fazer

Com o Supabase MCP conectado, você pode pedir coisas como:

- "Liste as tabelas do projeto."
- "Mostre o schema da tabela `clientes`."
- "Quantos clientes existem com e-mail terminando em `@email.com`?"
- "O cliente `joao@email.com` ficou com qual telefone depois do teste?"
- "Rode um SELECT para conferir se o UPDATE funcionou."

---

## 3. n8n MCP

O n8n tem um MCP **nativo** (a partir da versão 2.18.4; o nosso `docker-compose.yml` usa a 2.49.8). Ele não é um pacote separado: é o próprio n8n que expõe o endpoint `/mcp-server/http`.

### 3.1 Pré-requisitos

1. Subir o n8n:

   ```bash
   docker compose up -d
   ```

2. Abrir <http://localhost:5678> e criar a conta de administrador (se ainda não criou).
3. O `docker-compose.yml` já sobe com `N8N_MCP_MANAGED_BY_ENV=true` e `N8N_MCP_ACCESS_ENABLED=true`, então o MCP já vem ligado. Em **Settings → Instance-level MCP**, confira a **Server URL**:
   `http://localhost:5678/mcp-server/http`.

> Use **`localhost`**, não `127.0.0.1`. O n8n anuncia o recurso protegido como `http://localhost:5678/mcp-server/http`, e o OAuth do OpenCode valida o host. Com `127.0.0.1`, aparece o erro *"Protected resource ... does not cover ..."*.
>
> Os controles do MCP ficam somente leitura no painel porque são gerenciados pelas variáveis de ambiente. Para desligar, remova as duas variáveis do compose.
>
> O n8n precisa estar rodando para o OpenCode conseguir conectar. Enquanto ele estiver parado, o status vai continuar `ECONNREFUSED`.

### 3.2 Fazer login

No OpenCode:

1. Digite `/mcps`.
2. Selecione **n8n**.
3. Escolha **Authenticate**.
4. O navegador abre na tela de autorização do n8n. Aprove o acesso.
5. Confirme que o status virou `connected`.

> Se aparecer "You do not have sufficient permissions to authorize this request", o **Enable MCP access** ainda não foi ligado no n8n, ou sua conta não é owner/admin da instância.

### 3.3 Expor o fluxo para o agente

O MCP do n8n não dá acesso total a todos os workflows por padrão. Ele consegue **pesquisar** todos, mas para **ler, editar ou executar** um workflow específico, você precisa habilitá-lo:

**Opção A — pelo editor:**

1. Abra o workflow **DrFinancas | Chat de Clientes com IA e Supabase**.
2. Clique no menu `...` no canto superior direito.
3. Vá em **Settings**.
4. Ligue **Available in MCP**.

**Opção B — pela lista:**

1. Vá em **Workflows**.
2. Abra o menu do card do workflow.
3. Escolha **Enable MCP access**.

Depois disso, o agente consegue:

- procurar o workflow;
- ler os nós e conexões;
- editar o fluxo;
- executar a versão publicada (ou a versão manual, se pedir);
- criar e editar workflows e data tables.

### 3.4 O que pedir ao agente

Com o n8n MCP conectado, você pode pedir:

- "Liste os workflows disponíveis no MCP."
- "Abra o workflow DrFinancas e me mostre os nós."
- "Rode o workflow com a mensagem ... e me diga o que aconteceu."
- "Valide se o nó de Switch está com as três saídas conectadas."
- "Crie uma cópia do workflow para testar uma alteração."

> Para executar de verdade, as credenciais da OpenAI e do Supabase precisam estar configuradas no n8n. O MCP não substitui as credenciais do fluxo.

---

## 4. Segurança

- **Supabase:** está em `read_only=true`. Para escrever, remova o parâmetro conscientemente.
- **n8n:** o acesso é por OAuth e respeita as permissões do seu usuário. Só os workflows marcados como **Available in MCP** ficam acessíveis para leitura/edição/execução.
- **Segredos:** nenhum token está no `opencode.json`. O OAuth guarda as credenciais fora do projeto. Se um dia usar API key, use `{env:NOME_DA_VARIAVEL}` em vez de colar o valor.
- **Produção:** não aponte o MCP para uma instância de produção sem necessidade. Para este teste, o n8n é local.

---

## 5. Comandos úteis

```bash
# Ver o estado dos servidores
opencode mcp list

# Ver o que está configurado no projeto
cat opencode.json
```

No OpenCode:

```text
/mcps
```

Use `/mcps` para conectar, autenticar, desconectar ou ver os detalhes de cada servidor.

---

## 6. Se algo der errado

| Sintoma | Causa provável | O que fazer |
|---|---|---|
| `supabase needs authentication` | Login OAuth pendente | `/mcps` → supabase → Authenticate. |
| `n8n failed: ECONNREFUSED` | n8n parado | `docker compose up -d` e confira `docker compose ps`. |
| `n8n` conecta mas não lista workflows | Workflow não exposto | Marque o workflow como **Available in MCP** nas configurações dele. |
| `404` no endpoint do n8n | URL errada | Use exatamente `http://localhost:5678/mcp-server/http`. |
| "Insufficient permissions" no OAuth do n8n | MCP desligado ou usuário sem permissão | Confira `N8N_MCP_ACCESS_ENABLED=true` no compose e use uma conta owner/admin. |
| Supabase mostra projetos demais | MCP sem `project_ref` | Adicione `&project_ref=SEU_REF` na URL. |
| Erro de escrita no Supabase | `read_only=true` | É o comportamento esperado. Remova o parâmetro se quiser escrita. |

---

## 7. Próximo passo

1. Fazer o login do **Supabase** pelo `/mcps`.
2. Subir o n8n com `docker compose up -d`.
3. Criar a conta de administrador e ligar o **Instance-level MCP**.
4. Fazer o login do **n8n** pelo `/mcps`.
5. Expor o workflow para o MCP.

Depois disso, o agente passa a ter "olhos" no banco e no fluxo — e o auxílio fica muito mais direto.
