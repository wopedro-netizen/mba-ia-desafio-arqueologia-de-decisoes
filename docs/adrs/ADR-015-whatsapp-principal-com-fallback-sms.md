---
status: Accepted
date: 2023-09-12
depends on: "[ADR-006](ADR-006-interface-para-canais-de-lembrete.md)"
amends:
  - "[ADR-006](ADR-006-interface-para-canais-de-lembrete.md)"
  - "[ADR-007](ADR-007-sms-via-twilio.md)"
---

# WhatsApp principal com fallback SMS

## Contexto

Um piloto em 40 clínicas reduziu faltas de 18% para 11%. SMS era mais caro e menos lido. Dois BSPs foram considerados, mas adicionavam custo por mensagem e outro intermediário com dados de pacientes.

## Opções consideradas

- Manter somente SMS.
- WhatsApp via BSP.
- WhatsApp Cloud API direto, com SMS como fallback e opt-in.

## Decisão

Usar WhatsApp Cloud API como canal principal para pacientes com aceite; em falha ou sem aceite, usar SMS.

## Consequências

### Positivas

- Melhor resultado no piloto e menor dependência de intermediário.
- Fallback preserva entrega quando WhatsApp não se aplica.

### Negativas

- Integração e templates dependem da Meta.
- Consentimento precisa ser registrado; dois provedores continuam operacionais.

## Evidências

- Rastro: `contexto/slack/geral.md`, mensagens de 2023-09-12.
- Commits: `174d1ba` (Cloud API), `e1dc55f` (opt-in) e `16d93d2` (fallback).
- Arquivos atuais: `app/Lembretes/Canais/WhatsAppCloud.php`, `app/Lembretes/CanalComFallback.php`.

