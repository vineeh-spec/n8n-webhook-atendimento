# Webhook de atendimento com n8n

Fluxo de webhook no n8n que recebe mensagens simulando o WhatsApp e responde automaticamente. Projeto de portfólio de automação de atendimento.

![Fluxo no n8n](fluxo.png)

## O que o fluxo faz

1. **Webhook** (método POST): recebe a mensagem do cliente, simulando uma mensagem chegando pelo WhatsApp.
2. **Respond to Webhook**: devolve na hora a resposta em texto `Olá, recebi sua mensagem!`.

O fluxo foi publicado no n8n Cloud e testado pela URL de produção, retornando a resposta com status HTTP 200.

## Como testar

Importe o arquivo `workflow.json` no n8n (menu **...** > **Import from File**), publique o fluxo e envie um POST para a URL de produção do Webhook:

```bash
curl -X POST -H "Content-Type: application/json" \
  -d '{"mensagem":"teste"}' \
  https://SEU-n8n/webhook/SEU-CAMINHO
```

Resposta esperada:

```
Olá, recebi sua mensagem!
```

## Próximos passos

Este projeto é a base para um atendimento automatizado com IA: o próximo passo é colocar um agente de IA entre o Webhook e a resposta, para entender a mensagem do cliente e responder de forma personalizada.

## Sobre

Projeto de portfólio criado por Vinicius Nascimento, que está em transição de Atendimento e Operações para Gestão de Agentes de IA.
