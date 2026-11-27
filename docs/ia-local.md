# IA local gratuita — Ollama + 9router + n8n

Esta é a configuração usada neste ambiente para rodar o chat **sem chave da OpenAI**:

```text
n8n → 9router → proxy local → Ollama → qwen2.5:3b
```

O modelo é gratuito, roda na própria máquina e não depende de cota de nuvem.

---

## 1. Por que esse modelo?

O hardware deste projeto tem **7,6 GB de RAM**, **sem GPU dedicada**, e o Ollama usa a CPU. O modelo escolhido foi:

| Item | Valor |
|---|---|
| Modelo | `qwen2.5:3b` |
| Tamanho | 1,9 GB |
| Contexto | 32K |
| Pontos fortes | JSON/estruturado, português, respostas previsíveis |
| Ponto de atenção | Modelo de 2 anos atrás; em CPU, a primeira resposta demora um pouco |

Alternativas:

- `qwen3.5:2b` (2,7–3,1 GB): mais novo, porém mais pesado e com modo de “pensamento”.
- `llama3.2:3b` (2,0 GB): boa alternativa, com português oficial.
- `qwen3.5:0.8b` (1,2 GB): mais leve, porém menos preciso para extração.

---

## 2. Instalar o modelo

```bash
ollama pull qwen2.5:3b
ollama list
```

O `ollama list` deve mostrar `qwen2.5:3b` com cerca de 1,9 GB.

---

## 3. Expor o Ollama para o container do 9router

O Ollama escuta em `127.0.0.1:11434`, e o 9router roda em Docker. Para o container alcançar o Ollama **sem alterar o serviço do Ollama**, subimos um proxy `socat` na rede do host:

```bash
docker run -d \
  --name drfinancas-ollama-proxy \
  --restart unless-stopped \
  --network host \
  alpine/socat \
  TCP-LISTEN:11435,fork,reuseaddr TCP:127.0.0.1:11434
```

Teste do container do 9router:

```bash
docker exec 9router sh -lc \
  "node -e \"fetch('http://172.17.0.1:11435/v1/models').then(r=>r.text()).then(console.log)\""
```

O resultado deve listar `qwen2.5:3b`.

> `172.17.0.1` é o gateway da rede `bridge` do Docker. Se o Docker for reiniciado e oIP mudar, ajuste a URL do provedor no 9router.

---

## 4. Criar o provedor no 9router

No dashboard do 9router (`http://127.0.0.1:20128/dashboard`):

1. Vá em **Providers → Custom Providers**.
2. Clique em **Add OpenAI Compatible**.
3. Preencha:
   - **Name:** `Ollama Local`
   - **Prefix:** `ollama-local`
   - **Base URL:** `http://172.17.0.1:11435/v1`
   - **API Type:** `Chat`
4. Salve o provedor.
5. Abra o provedor e adicione uma **API Key Connection**:
   - **Name:** `Local`
   - **API Key:** `ollama` (valor fictício; o Ollama local não exige chave)
6. Teste a conexão. O status deve ficar **active**.

### Criar o combo `qwen-local`

O roteador do 9router usa o ID interno do provedor no modelo, não o prefixo amigável. Para não usar um ID gigante no n8n, criamos um **combo** com um nome curto:

- Nome: `qwen-local`
- Modelo: o modelo interno que aparece no provedor, no formato
  `openai-compatible-chat-<id-do-provedor>/qwen2.5:3b`

No dashboard, isso fica em **Combos → Create Combo**. O combo aparece no `/v1/models` como `qwen-local`.

Para conferir:

```bash
curl -s -H "Authorization: Bearer <CHAVE_9ROUTER>" \
  http://127.0.0.1:20128/v1/models | grep qwen-local
```

---

## 5. Chave do 9router para o n8n

Crie uma API key dedicada no dashboard do 9router:

- Nome: `n8n-drfinancas`
- Copie a chave `sk-...`

Ela será usada na credencial do n8n. **Não** coloque essa chave no Git.

---

## 6. Configurar o n8n

O `docker-compose.yml` já tem o mapeamento para o n8n alcançar o host:

```yaml
extra_hosts:
  - "host.docker.internal:host-gateway"
```

Depois de recriar o container (`docker compose up -d n8n`), crie a credencial no n8n:

1. Abra o nó **Modelo OpenAI**.
2. **Credential → Create new credential**.
3. Preencha:
   - **API Key:** a chave `n8n-drfinancas` do 9router.
   - **Base URL:** `http://host.docker.internal:20128/v1`
4. Salve com o nome `9router - qwen-local`.
5. No nó **Modelo OpenAI**, troque o modelo para `qwen-local`.

> O nó continua sendo o **OpenAI Chat Model**; a única diferença é que o “OpenAI” agora é o 9router, que fala o mesmo protocolo.

Teste rápido por dentro do container:

```bash
docker exec -e KEY="<CHAVE_9ROUTER>" drfinancas-n8n node -e \
  "fetch('http://host.docker.internal:20128/v1/models',{headers:{Authorization:'Bearer '+process.env.KEY}}).then(r=>r.json()).then(d=>console.log(d.data.map(x=>x.id).filter(x=>x.includes('qwen'))))"
```

---

## 7. Teste do prompt real

O prompt do fluxo foi testado com o modelo local e devolveu exatamente:

```json
{
  "intent": "cadastrar",
  "nome": "João Silva",
  "email": "joao@email.com",
  "telefone": "99999-9999",
  "alteracoes": {},
  "motivo": null
}
```

Em uma execução manual do n8n, os nós executados foram:

```text
Chat Trigger → Preparar dados → Modelo OpenAI → Entender comando (IA)
→ Ler resposta da IA → Escolher ação → Cadastrar no Supabase
→ Avaliar cadastro → Responder ao usuário
```

A única falha foi no nó do Supabase, porque a credencial ainda não existia. O tratamento de erro devolveu uma mensagem amigável, sem quebrar o fluxo.

---

## 8. Segurança

- O modelo é local; nenhum dado do cliente sai da máquina.
- A chave do 9router fica somente na credencial criptografada do n8n.
- O proxy escuta na rede do host; o firewall do Fedora bloqueia acesso externo por padrão.
- Para desligar o proxy:

  ```bash
  docker rm -f drfinancas-ollama-proxy
  ```

- Para voltar a usar OpenAI: crie uma credencial OpenAI normal, selecione no nó **Modelo OpenAI** e troque o modelo para `gpt-4o-mini` (ou outro).

---

## 9. Limitações

- Na CPU, a primeira resposta pode levar alguns segundos (o modelo é carregado na memória).
- O modelo de 3B é bom para extração simples, mas não espere raciocínio complexo.
- Se a máquina estiver com pouca RAM livre, feche abas do navegador e o VS Code durante os testes.
- Se o Docker reiniciar e o IP `172.17.0.1` mudar, ajuste a Base URL do provedor no 9router.
