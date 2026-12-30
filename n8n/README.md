# n8n + Evolution API — bot de figurinhas no WhatsApp

Stack: n8n 2.42.5, Evolution API v2.3.7, PostgreSQL 17 (pgvector) e Redis 8.

## Como rodar

```bash
cp .env.example .env          # ajuste as chaves
docker compose up -d
docker compose exec n8n n8n import:workflow --separate --input=/workflows
```

1. Abra http://localhost:5678, crie o usuário e **publique** estes workflows (no n8n 2.x "Publish" substitui o "Activate"):
   `Workflow - Send Text`, `Workflow - Conversor de Sticker`, `IA - interpretar o sticker` e `Workflow - Receive msg`.
2. Crie a credencial do Google Gemini e selecione-a nos nós de IA (resposta a texto e descrição de sticker). A conversão de foto em figurinha não depende dela.
3. No Evolution (http://localhost:8080/manager) crie a instância, leia o QR code e configure o webhook:
   URL `http://n8n:5678/webhook/wpp`, evento `MESSAGES_UPSERT`, com **Webhook Base64** ligado.

A chave do Evolution não fica nos workflows: o n8n recebe `AUTHENTICATION_API_KEY` do `.env` como `EVOLUTION_API_KEY` e os nós HTTP usam `{{ $env.EVOLUTION_API_KEY }}`.

## Simular sem WhatsApp

`samples/mensagem-imagem.json` é uma mensagem de foto fictícia no formato do webhook do Evolution:

```bash
curl -X POST http://localhost:5678/webhook/wpp \
  -H 'content-type: application/json' --data-binary @samples/mensagem-imagem.json
```

## Fluxos

- Foto recebida → `Conversor de Sticker` redimensiona, recorta em 512×512 e devolve como figurinha (`/message/sendSticker`).
- Figurinha recebida → `IA - interpretar o sticker` descreve a imagem com o Gemini.
- Texto recebido → `Send Text` responde com o Gemini.
