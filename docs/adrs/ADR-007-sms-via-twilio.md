---
status: Accepted
date: 2020-03-10
depends on: "[ADR-006](ADR-006-interface-para-canais-de-lembrete.md)"
amended by: "[ADR-015](ADR-015-whatsapp-principal-com-fallback-sms.md)"
---

# SMS via Twilio

## Contexto

Pacientes não liam os e-mails e uma clínica mediu 22% de faltas. Melhorar texto ou horário do e-mail foi considerado insuficiente; WhatsApp oficial foi considerado burocrático naquele momento.

## Opções consideradas

- Manter e otimizar e-mail.
- WhatsApp.
- SMS por provedor externo, usando Twilio.

## Decisão

Adotar SMS via Twilio como canal de lembrete.

## Consequências

### Positivas

- Canal mais acessível que e-mail naquele contexto.
- API externa simples, com número brasileiro.

### Negativas

- Custo por mensagem e dependência do provedor.
- Falhas e timeouts externos afetam a fila.

## Evidências

- Rastro: `contexto/slack/arquitetura.md`, mensagens de 2020-03-10 a 2020-03-16.
- Commit: `8aad430` (canal SMS/Twilio).
- Arquivo atual: `app/Lembretes/Canais/SmsTwilio.php`.

