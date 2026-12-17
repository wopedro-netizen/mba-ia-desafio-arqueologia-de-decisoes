---
status: Accepted
date: 2020-03-10
relates to: "[ADR-005](ADR-005-fila-redis-com-worker-dedicado.md)"
amended by: "[ADR-015](ADR-015-whatsapp-principal-com-fallback-sms.md)"
---

# Interface para canais de lembrete

## Contexto

Ao introduzir SMS, a equipe sabia que WhatsApp poderia ser adotado depois. Chamar o Twilio diretamente no job acoplaria orquestração e provedor.

## Opções consideradas

- Chamada direta ao provedor pelo job.
- Interface `CanalLembrete`, com implementações substituíveis.

## Decisão

Definir `CanalLembrete::enviar(...)` e selecionar a implementação por configuração.

## Consequências

### Positivas

- Inclusão posterior de canais sem alterar o job.
- Testes isolados das integrações.

### Negativas

- Mais abstrações e configuração para um fluxo inicialmente simples.

## Evidências

- Rastro: `contexto/slack/arquitetura.md`, mensagens de 2020-03-10 10:24–10:30.
- Commit: `850b301` (interface de canal).
- Arquivos atuais: `app/Lembretes/CanalLembrete.php`, `app/Lembretes/FabricaDeCanais.php`.

