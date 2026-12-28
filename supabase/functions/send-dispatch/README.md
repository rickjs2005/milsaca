# send-dispatch

Worker que processa `message_dispatches` pendentes — chamado pelo banco (via `net.http_post` em `process_pending_dispatches`).

## Configuração e desenvolvimento

A integração admite providers para WhatsApp e e-mail. Configure apenas um ambiente de teste autorizado com credenciais próprias, usando o gerenciador de secrets. Não publique valores reais, destinatários, estado operacional do ambiente nem comandos de ativação de produção.

Para validar, use fixtures e destinatários de teste sob sua autorização. Confirme a autenticação das chamadas entre banco e worker antes de qualquer entrega. Os procedimentos operacionais de ativação e monitoramento devem ser mantidos pelos responsáveis em documentação restrita.

## Secrets reconhecidos

| Secret | Obrigatório | Uso |
| --- | --- | --- |
| `SEND_DISPATCH_SECRET` | sim | bearer que o banco envia (casa com `dispatch_worker_secret`) |
| `WHATSAPP_PROVIDER_TOKEN` | p/ WhatsApp | token da Meta Cloud API |
| `WHATSAPP_PHONE_ID` | p/ WhatsApp | Phone Number ID da Meta |
| `WHATSAPP_API_VERSION` | não | default `v21.0` |
| `RESEND_API_KEY` | p/ email | chave da Resend |
| `RESEND_FROM` | p/ email | remetente de domínio verificado |
| `SENTRY_DSN` | não | erros reais de envio vão pro Sentry |

## Contrato HTTP

`POST /` com:

- `Authorization: Bearer <SEND_DISPATCH_SECRET>`
- `Content-Type: application/json`
- Body: `{ "dispatch_id": "<uuid>" }`

Resposta:
- `200` + `{ok:true}` → enviado, `message_dispatches.status='sent'`
- `502` + `{ok:false,error}` → falha permanente, status='failed'
- `401` → secret errado
- `404` → dispatch não encontrado

## Autenticação

A comunicação entre componentes deve validar o segredo de serviço no handler, sem expor valores no cliente. Revise o contrato no código e teste os casos autorizados e rejeitados em um ambiente isolado antes de publicar alterações.
