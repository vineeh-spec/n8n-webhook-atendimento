# Agente de atendimento com IA no n8n

Projeto de portfólio de automação de atendimento: um agente de IA no n8n que recebe mensagens de clientes, responde de forma personalizada, lembra o contexto da conversa e registra cada mensagem em uma planilha.

![Fluxo atual com 8 nós](fluxo-log-sheets.png)

## O que o fluxo faz

O fluxo atual (`workflow-agente-ia.json`) tem 8 nós:

1. **WhatsApp Trigger**: recebe a mensagem do cliente pelo WhatsApp Business Cloud.
2. **AI Agent**: entende a mensagem e gera a resposta, usando o modelo **OpenAI gpt-5-mini**.
3. **Simple Memory**: guarda as últimas 5 trocas de cada conversa, usando o telefone do cliente como sessão (com fallback para o `sessionId` do webhook).
4. **Send message (WhatsApp)**: envia a resposta do agente para o cliente.
5. **Log de mensagens (Google Sheets)**: em um ramo paralelo a partir do WhatsApp Trigger, registra cada mensagem recebida (data/hora, telefone, mensagem e sessionId) sem interferir no agente.
6. **Webhook** e **Respond to Webhook**: continuam no canvas, desconectados, da versão anterior que simulava o WhatsApp por POST.

## Status

- **Versão publicada no n8n Cloud:** a versão com Webhook + Agente de IA + memória, que recebe o POST, processa no agente e devolve a resposta, separando cada cliente pelo `sessionId`.
- **Rascunho (não publicado):** a versão com WhatsApp e log no Google Sheets. Ela será publicada quando as credenciais da Meta (WhatsApp) e do Google forem configuradas, além da planilha e do mapeamento das colunas do log.
- Nenhum segredo ou credencial está salvo nos arquivos deste repositório.

## Arquivos

- `workflow-agente-ia.json`: fluxo atual com agente de IA, memória, WhatsApp e log no Google Sheets.
- `workflow.json`: primeira versão (Webhook respondendo com texto fixo).
- `fluxo-log-sheets.png`: print do fluxo atual com os 8 nós.
- `fluxo-ia-publicado.png` e `fluxo.png`: prints das versões anteriores.

## Como testar

Importe o `workflow-agente-ia.json` no n8n (menu **...** > **Import from File**) e configure suas próprias credenciais (OpenAI, WhatsApp Business Cloud e Google Sheets). Para testar pela entrada de Webhook, envie um POST:

```bash
curl -X POST -H "Content-Type: application/json" \
  -d '{"mensagem":"Olá, quero saber o prazo de entrega","sessionId":"cliente-1"}' \
  https://SEU-n8n/webhook/SEU-CAMINHO
```

## Documentação do projeto

Mais detalhes, prints e histórico estão na página do projeto no Notion: [Projeto 5 no Notion](https://app.notion.com/p/415a58ef667b807aaa72cc7d35cfe92f).

## Sobre

Projeto de portfólio criado por Vinicius Nascimento, que está em transição de Atendimento e Operações para Gestão de Agentes de IA.
