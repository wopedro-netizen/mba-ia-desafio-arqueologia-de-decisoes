---
status: Accepted
date: 2020-02-12
supersedes: "[ADR-003](ADR-003-lembretes-sincronos-em-comando-agendado.md)"
relates to: "[ADR-006](ADR-006-interface-para-canais-de-lembrete.md)"
---

# Fila Redis com worker dedicado

## Contexto

O comando síncrono passou a levar 14 minutos e sobrepunha a execução seguinte, duplicando lembretes. A equipe comparou os drivers database, SQS e Redis.

## Opções consideradas

- Database: descartado por polling/locks no PostgreSQL e ambiguidade de schema.
- SQS: descartado porque o sistema ainda não estava na AWS.
- Redis com worker dedicado.

## Decisão

Usar Redis, um worker separado e um job por lembrete na fila `notificacoes`; o comando passa apenas a enfileirar.

## Consequências

### Positivas

- Trabalho assíncrono e comando rápido.
- Escala independente do worker.

### Negativas

- Novo serviço e processo operacional.
- Necessidade de idempotência, retries e observação de jobs falhos.

## Evidências

- Rastro: `contexto/slack/arquitetura.md`, discussão de 2020-02-11 a 2020-02-17.
- Commits: `e4cf1d5` (Redis e worker) e `2fb26b9` (job de lembrete).
- Arquivos atuais: `app/Jobs/EnviarLembreteAgendamento.php`, `config/queue.php`.

