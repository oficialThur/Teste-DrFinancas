# Teste Prático - Estágio: Chat Automatizado com IA e Supabase via n8n

## Objetivo

Criar um fluxo no n8n que implemente um sistema de chat com IA, permitindo interações via Webhook com um usuário humano, onde o sistema será capaz de cadastrar e alterar dados de clientes em uma base Supabase a partir das mensagens.

## Contexto do Desafio

Sua tarefa é simular um assistente automatizado (tipo chatbot) que entenda comandos do usuário (por exemplo: *"Cadastrar cliente João com e-mail joao@email.com e telefone 99999-9999"*) e realize ações de inserção ou atualização no banco de dados.

O banco de dados (Supabase) terá uma tabela chamada `clientes`, com os campos:

- `id` (autogerado)
- `nome`
- `telefone`
- `email`

## Tarefa do Candidato

1. Criar um fluxo no n8n que:
   - Receba mensagens de texto usando a ferramenta **"When chat message"**.
   - Envie a mensagem do usuário para um modelo de IA (pode ser OpenAI, Claude, Mistral, etc.) com um prompt claro pedindo que ele extraia a intenção (cadastrar ou alterar) e os dados do cliente.
   - Analise a resposta da IA e identifique se é um comando de cadastro ou alteração:
     - Se for **cadastro**, insere os dados na tabela `clientes` do Supabase.
     - Se for **alteração**, atualiza os dados com base no e-mail informado como chave.
2. Retorne uma resposta ao usuário via chat, confirmando a ação realizada (ex: *"Cliente João foi cadastrado com sucesso"*).

## Requisitos Técnicos

- Utilizar n8n como ferramenta.
- Realizar chamada a uma API de IA para interpretar comandos em linguagem natural.
- Conectar-se a uma instância do Supabase (via HTTP Request ou PostgreSQL node) para executar `INSERT` e `UPDATE`.
- Utilizar nodes de controle de fluxo para diferenciar as intenções.
- Utilizar expressões e manipulação de JSON no n8n.

## Exemplos de Comandos que o Chat Deve Entender

- "Cadastrar cliente João Silva, e-mail joao@email.com, telefone 99999-9999."
- "Atualizar o telefone do cliente joao@email.com para 88888-8888."
- "Mude o nome de joao@email.com para João Pedro."

## O que Será Avaliado

- Compreensão da lógica de automação.
- Capacidade de usar IA para interpretação de linguagem natural.
- Organização e clareza do fluxo no n8n.
- Uso correto das integrações com Supabase.
- Robustez e tratativas básicas de erro (ex: e-mail não encontrado).

## Entregáveis

- Exportação do fluxo n8n (`.json`).
- Informações de conexão da base de dados.
