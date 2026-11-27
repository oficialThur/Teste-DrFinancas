# Guia de entrega — Chat com IA + Supabase no n8n

Este guia leva você do zero até o fluxo funcionando e pronto para entregar.
A ideia é simples: **o n8n é a recepção, a IA é o cérebro e o Supabase é o arquivo de clientes**.

> Tempo estimado: 20 a 30 minutos.
> Você vai precisar de: Docker, uma conta gratuita no Supabase e uma chave de API de IA (OpenAI ou compatível).

---

## 1. Entender a solução em 1 minuto

Imagine uma recepcionista:

1. O cliente manda uma mensagem no chat.
2. A recepcionista (n8n) entrega a mensagem para alguém que entende português (a IA).
3. A IA devolve um bilhete organizado, dizendo: **"isso é um cadastro"** ou **"isso é uma alteração"**, com os dados separados.
4. A recepcionista abre o arquivo de clientes (Supabase) e faz a ação certa.
5. No final, ela responde ao cliente: "Pronto, seu cadastro foi feito".

O "bilhete organizado" é um **JSON**: um formato de texto com campos e valores, tipo uma ficha preenchida.

```text
Mensagem: "Cadastrar João, e-mail joao@email.com"
        ↓
IA devolve: { "intent": "cadastrar", "nome": "João", "email": "joao@email.com" }
        ↓
n8n decide: é cadastro → INSERT no Supabase
        ↓
Chat responde: "Cliente João cadastrado com sucesso!"
```

---

## 2. Criar o projeto no Supabase

1. Acesse <https://supabase.com> e faça login.
2. Clique em **New project**.
3. Escolha um nome (ex.: `drfinancas-teste`), defina a senha do banco e escolha a região mais próxima.
4. Aguarde a criação do projeto (leva alguns minutos).

**O que conferir:** o painel do projeto deve abrir com o menu lateral (Table Editor, SQL Editor etc.).

> Guarde a senha do banco em um lugar seguro. Ela não será usada pelo n8n neste fluxo, mas é importante para administrar o projeto.

---

## 3. Criar a tabela `clientes`

1. No menu lateral do Supabase, abra **SQL Editor**.
2. Clique em **New query**.
3. Abra o arquivo `db/schema.sql` deste repositório, copie o conteúdo inteiro e cole no editor.
4. Clique em **Run** (ou pressione `Ctrl + Enter`).

O comando cria a tabela com estes campos:

| Campo | Para que serve |
|---|---|
| `id` | Número gerado automaticamente. |
| `nome` | Nome do cliente. |
| `telefone` | Telefone do cliente. |
| `email` | E-mail do cliente. É a "chave" usada nas alterações. |
| `criado_em` / `atualizado_em` | Datas de apoio, para auditoria. |

**O que conferir:** abra **Table Editor** no menu lateral e veja se a tabela `clientes` aparece.

> A tabela tem `unique(email)`: o banco não deixa cadastrar o mesmo e-mail duas vezes.
> O RLS está ligado e sem policies: somente a chave secreta do Supabase consegue acessar. É essa chave que o n8n vai usar.

---

## 4. Pegar as informações de conexão

No painel do Supabase:

1. Clique na engrenagem (**Project Settings**).
2. Abra **API Keys** (ou **API**).
3. Copie o **Project URL**. Ele se parece com `https://abcdefgh.supabase.co`.
4. Crie/copie uma **Secret key** (pode aparecer como **service_role** em "Legacy API keys").

> **Muito importante:** use a chave **secreta** (`service_role` / `secret`), não a chave `anon`.
> A chave secreta ignora o RLS e é a única que funciona neste fluxo. Ela é um segredo: não cole no código, não suba para o Git e não mostre em vídeo.

Você vai usar esses dois valores no n8n:

- **Project URL:** no nó **Preparar dados** e na credencial do Supabase.
- **Secret key:** somente na credencial do Supabase.

---

## 5. Subir o n8n com Docker

Na raiz do projeto, rode:

```bash
docker compose up -d
```

Para acompanhar os logs:

```bash
docker compose logs -f n8n
```

Depois abra <http://localhost:5678> no navegador.

Na primeira vez, o n8n pede para criar uma conta de administrador. Preencha com um e-mail e uma senha **locais** (não precisa ser um e-mail real).

**O que conferir:** você deve ver o painel de workflows do n8n.

> Se o comando `docker` pedir permissão, adicione seu usuário ao grupo `docker` (`sudo usermod -aG docker $USER`), saia e entre na sessão novamente. Ou use `sudo docker compose up -d`.

---

## 6. Importar o fluxo

Você tem duas opções.

### Opção A — Pela interface (mais fácil)

1. No n8n, clique em **Create Workflow** (ou no menu de três pontos).
2. Escolha **Import from File**.
3. Selecione `workflows/drfinancas-chat.json`.

### Opção B — Pelo terminal

```bash
docker compose exec n8n n8n import:workflow --input=/files/workflows/drfinancas-chat.json
```

Depois atualize a página de workflows no navegador.

**O que conferir:** o fluxo deve abrir com 12 nós de trabalho e 3 post-its explicativos.
Os nós de IA e do Supabase vão mostrar um aviso vermelho de "credencial faltando". **Isso é normal**: vamos resolver no próximo passo.

---

## 7. Configurar as credenciais

As chaves não ficam dentro do fluxo. Elas ficam no **gerenciador de credenciais** do n8n, que guarda tudo criptografado.

### 7.1 Credencial da IA

1. Clique no nó **Modelo OpenAI**.
2. Em **Credential to connect with**, escolha **Create new credential**.
3. Cole sua API key no campo **API Key**.
4. Clique em **Save**.

> Se o modelo `gpt-4o-mini` não estiver disponível na sua conta, troque por outro modelo de chat no nó **Modelo OpenAI** (ex.: `gpt-4.1-mini`, `gpt-5-mini`).

Se estiver usando outro provedor compatível com OpenAI (Groq, OpenRouter, Ollama etc.):

- Troque o **Base URL** na credencial para o endereço do provedor.
- No nó **Modelo OpenAI**, troque o modelo (ex.: `llama-3.3-70b-versatile`, `openrouter/...`).
- O restante do fluxo continua igual.

> **Sem chave OpenAI?** Dá para usar um modelo local gratuito com **Ollama + 9router**.
> O passo a passo completo está em [`docs/ia-local.md`](ia-local.md).
> Nesse caso, a credencial do n8n continua sendo do tipo OpenAI, mas aponta para o 9router, e o modelo usado é `qwen-local`.

### 7.2 Credencial do Supabase

1. Clique no nó **Cadastrar no Supabase**.
2. Em **Authentication**, escolha **Predefined Credential Type**.
3. Em **Credential Type**, escolha **Supabase API**.
4. Clique em **Create new credential** e preencha:
   - **Host:** o Project URL do Supabase, **sem** `/rest/v1` no final.
   - **Secret Key:** a chave secreta que você copiou.
5. Salve.
6. Abra o nó **Alterar no Supabase** e selecione **a mesma credencial** que você acabou de criar.

**O que conferir:** os três nós (modelo, cadastro e alteração) não devem mais mostrar o aviso vermelho de credencial.

---

## 8. Apontar o fluxo para o seu Supabase

O fluxo precisa saber qual é o endereço do seu projeto.

1. Abra o nó **Preparar dados**.
2. No campo `supabaseUrl`, troque `https://SEU-PROJETO.supabase.co` pelo seu **Project URL**.
3. Não coloque barra no final e não inclua `/rest/v1` (o fluxo adiciona isso sozinho).
4. Feche o nó. O n8n salva automaticamente.

---

## 9. Publicar e testar

1. Clique em **Publish** (n8n 2.x) ou ative a chave **Active** (versões antigas).
2. Abra o nó **Quando chegar mensagem no chat**.
3. Clique em **Chat** (ou copie a URL do chat mostrada no nó) e abra a conversa.

Envie os três comandos do README:

```text
Cadastrar cliente João Silva, e-mail joao@email.com, telefone 99999-9999.
```

```text
Atualizar o telefone do cliente joao@email.com para 88888-8888.
```

```text
Mude o nome de joao@email.com para João Pedro.
```

**O que conferir:**

- O chat deve responder com uma mensagem de sucesso.
- No Supabase, abra **Table Editor → clientes**: o cliente deve aparecer com os dados atualizados.

> Quer testar por fora do chat, tipo Postman? A coleção `bruno/` tem os requests prontos (cadastro, alteração, e-mail inexistente, fora do escopo e duplicado). Abra a pasta no Bruno e selecione o ambiente `local`.

> Se o botão **Publish** reclamar de credencial faltando, volte ao passo 7. O n8n 2.x só publica depois que todas as credenciais obrigatórias estão configuradas.

---

## 10. Testar os casos de erro (faz parte da avaliação)

Envie estas mensagens e confira as respostas:

| Mensagem | Resposta esperada |
|---|---|
| `Atualizar o telefone de naoexiste@email.com para 77777-7777.` | "Não encontrei nenhum cliente com esse e-mail..." |
| Cadastrar um e-mail que já existe | "Já existe um cliente com esse e-mail..." |
| `Cadastrar cliente sem e-mail` | "Para cadastrar, preciso do e-mail..." |
| `Qual é a previsão do tempo?` | Mensagem de ajuda, explicando o que o chat faz |
| `Mude o nome de joao@email.com para ...` sem dizer o novo nome | "Não encontrei o que deve ser alterado..." |

**O que conferir:** nenhuma dessas mensagens deve quebrar o fluxo com uma tela de erro vermelha. Todas devem voltar como uma resposta amigável no chat.

---

## 11. Exportar o fluxo para a entrega

1. No n8n, abra o menu do workflow (três pontos no canto superior).
2. Escolha **Download** ou **Export** (o nome pode variar um pouco).
3. Salve o arquivo como `workflows/drfinancas-chat.json`, substituindo o arquivo atual.

O n8n exporta o desenho do fluxo e as **referências** das credenciais, mas **não exporta as chaves**. Ainda assim, confira o arquivo antes de entregar: ele não deve conter nenhum segredo.

---

## 12. Preencher as informações de conexão

Abra `docs/entrega.md` e preencha:

- nome do projeto Supabase;
- Project URL;
- região;
- versão do n8n;
- testes realizados.

Não cole a chave secreta nem a API key nesse arquivo. A entrega pede as **informações de conexão**, não os segredos.

---

## 13. Checklist final

- [ ] Projeto criado no Supabase.
- [ ] Tabela `clientes` criada (SQL Editor).
- [ ] n8n rodando em `http://localhost:5678`.
- [ ] Fluxo importado.
- [ ] Credencial OpenAI configurada.
- [ ] Credencial Supabase configurada nos dois nós HTTP.
- [ ] URL do Supabase preenchida no nó **Preparar dados**.
- [ ] Workflow publicado/ativo.
- [ ] Cadastro funcionando.
- [ ] Alteração de telefone funcionando.
- [ ] Alteração de nome funcionando.
- [ ] E-mail não encontrado retorna mensagem amigável.
- [ ] E-mail duplicado retorna mensagem amigável.
- [ ] Comando fora do escopo retorna ajuda.
- [ ] Fluxo exportado em `workflows/drfinancas-chat.json`.
- [ ] `docs/entrega.md` preenchido.
- [ ] Nenhum segredo no Git (`git status` e revisão do diff).

---

## 14. Se algo der errado

| Sintoma | Causa provável | O que fazer |
|---|---|---|
| `Missing required credential: openAiApi` ao publicar | A credencial da IA não foi selecionada no nó | Abra o nó **Modelo OpenAI**, crie/selecione a credencial e salve. |
| `401` ou `403` vindo do Supabase | Chave `anon` em vez da chave secreta, ou RLS bloqueando | Use a **Secret key** (`service_role`) na credencial **Supabase API**. |
| `404` ou `PGRST205` | URL errada ou tabela não existe | Confira o Project URL (sem `/rest/v1`) e rode o `db/schema.sql` novamente. |
| `409` / `23505` ao cadastrar | E-mail já cadastrado | É o comportamento esperado. Use uma alteração ou outro e-mail. |
| A IA responde texto em vez de JSON | Modelo confuso ou resposta com markdown | O nó **Ler resposta da IA** limpa cercas de código e tenta ler o JSON. Se persistir, use um modelo melhor ou ajuste o prompt. |
| O chat não responde nada | Workflow não publicado, ou o último nó não gera o campo `output` | Publique o workflow e confira o nó **Responder ao usuário**. |
| `ECONNREFUSED` no n8n | Container parado ou porta ocupada | Rode `docker compose ps` e `docker compose logs n8n`. |
| Porta 5678 já está em uso | Outro serviço usando a porta | Troque para `"5679:5678"` no `docker-compose.yml` e acesse `http://localhost:5679`. |
| Erro de permissão no Docker | Usuário fora do grupo `docker` | `sudo usermod -aG docker $USER`, saia e entre de novo. |
| Volume com erro no Fedora | SELinux | O `docker-compose.yml` já usa `:z` no mount. Se necessário, importe o fluxo pela interface. |
| OpenAI `429` | Limite de uso/cota | Aguarde um pouco ou troque de modelo/provedor. |

---

## 15. Como o fluxo funciona por dentro

| Nó | O que faz |
|---|---|
| **Quando chegar mensagem no chat** | Recebe a mensagem digitada e abre uma sessão de chat. |
| **Preparar dados** | Guarda a mensagem e a URL do Supabase em campos organizados. |
| **Entender comando (IA)** | Envia a mensagem para o modelo com um prompt que pede um JSON de intenção + dados. |
| **Modelo OpenAI** | É o "cérebro" conectado ao nó de IA. |
| **Ler resposta da IA** | Limpa a resposta, lê o JSON, valida os campos e padroniza a intenção. |
| **Escolher ação** | Separa o fluxo em três caminhos: cadastrar, alterar ou ajuda. |
| **Cadastrar no Supabase** | Faz um `POST` na API REST, criando o cliente. |
| **Alterar no Supabase** | Faz um `PATCH` filtrando pelo e-mail, atualizando o cliente. |
| **Avaliar cadastro** | Confere a resposta do banco: sucesso, e-mail duplicado, erro de chave etc. |
| **Avaliar alteração** | Confere se o cliente existia e se a atualização funcionou. |
| **Mensagem de ajuda** | Monta uma resposta amigável quando a intenção não foi entendida. |
| **Responder ao usuário** | Entrega o texto final no campo `output`, que o chat mostra na tela. |

---

## 16. Por que essas escolhas?

- **Chat Trigger:** é o gatilho nativo de chat do n8n e já entrega a mensagem no campo `chatInput`.
- **IA devolvendo JSON:** dá previsibilidade. Em vez de "adivinhar" o que a IA quis dizer, o fluxo lê campos fixos (`intent`, `nome`, `email`).
- **Nó de código para validar:** a IA pode variar o formato, colocar markdown ou esquecer um campo. O código limpa, valida e só deixa passar o que está completo.
- **Switch para separar:** deixa o desenho do fluxo legível e mostra claramente os três caminhos.
- **API REST do Supabase (HTTP Request):** evita expor a senha do banco e usa a credencial oficial do Supabase no n8n. Também deixa o fluxo mais fácil de auditar.
- **Tratamento de erro:** e-mail duplicado, cliente inexistente e falha de conexão viram mensagens amigáveis, não telas de erro.
- **RLS + chave secreta:** o banco fica protegido; somente o n8n (com a chave secreta) consegue gravar.

---

## 17. Próximos passos (opcional, para impressionar)

Se quiser ir além do desafio:

- Adicionar **histórico de conversa** com um nó de memória.
- Criar um **Get Row** antes da alteração para confirmar o cliente.
- Adicionar um campo `observacoes` ou `status` na tabela.
- Criar uma **policy** de leitura para um painel futuro.
- Colocar o n8n em uma VPS com HTTPS e autenticação no chat.
- Trocar o `HTTP Request` pelo nó **Postgres** do n8n, usando a connection string do Supabase.

Mas atenção: para a entrega, o que vale é o básico bem feito, testado e explicado.
