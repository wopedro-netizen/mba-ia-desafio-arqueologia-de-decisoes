# Registro de decisões arquiteturais

As ADRs abaixo reconstroem decisões históricas; `Needs Input` marca o que as fontes não permitem afirmar.

## Linha do tempo

| ADR | Decisão | Status | Data |
|---|---|---|---|
| [001](ADR-001-monolito-laravel-com-blade.md) | Monólito Laravel com Blade | Accepted | 2019-04-02 |
| [002](ADR-002-isolamento-por-schema-por-clinica.md) | Isolamento por schema por clínica | Superseded | 2019-04-02 |
| [003](ADR-003-lembretes-sincronos-em-comando-agendado.md) | Lembretes síncronos | Superseded | 2019-06-03 |
| [004](ADR-004-anexos-no-disco-local.md) | Anexos no disco local | Superseded | 2019-06-07 |
| [005](ADR-005-fila-redis-com-worker-dedicado.md) | Fila Redis e worker | Accepted | 2020-02-12 |
| [006](ADR-006-interface-para-canais-de-lembrete.md) | Interface para canais | Accepted | 2020-03-10 |
| [007](ADR-007-sms-via-twilio.md) | SMS via Twilio | Accepted | 2020-03-10 |
| [008](ADR-008-api-rest-versionada-no-monolito.md) | API REST versionada | Accepted | 2021-02-17 |
| [009](ADR-009-autenticacao-da-api-com-sanctum.md) | Autenticação com Sanctum | Accepted | 2021-02-17 |
| [010](ADR-010-migracao-da-vps-para-aws.md) | Migração para AWS | Accepted | 2021-06-07 |
| [011](ADR-011-anexos-no-s3-com-url-temporaria.md) | Anexos no S3 | Accepted | 2021-08-10 |
| [012](ADR-012-sessoes-no-redis.md) | Sessões no Redis | Accepted | 2021-08-10 |
| [013](ADR-013-criptografia-de-campos-sensiveis.md) | Criptografia de campos | Accepted | 2022-05-04 |
| [014](ADR-014-schema-unico-com-tenant-id-e-escopo-global.md) | Schema único com tenant_id | Accepted | 2022-05-20 |
| [015](ADR-015-whatsapp-principal-com-fallback-sms.md) | WhatsApp com fallback SMS | Accepted | 2023-09-12 |

## Relações

```mermaid
flowchart LR
  A002[ADR-002] -->|superseded by| A014[ADR-014]
  A013[ADR-013] -->|required by| A014
  A003[ADR-003] -->|superseded by| A005[ADR-005]
  A005 ---|relates to| A006[ADR-006]
  A006 -->|required by| A007[ADR-007]
  A004[ADR-004] -->|superseded by| A011[ADR-011]
  A008[ADR-008] -->|required by| A009[ADR-009]
  A010[ADR-010] -->|required by| A011
  A010 -->|required by| A012[ADR-012]
  A006 -->|required by / amended by| A015[ADR-015]
  A007 -->|amended by| A015
```

## Candidatos avaliados e descartados

- **PostgreSQL como banco** — citado na ata `contexto/atas/2019-04-02-kickoff-tecnico.md`, mas sem alternativas ou decisão recuperada; é estrutural e estável, porém não é **evidente** como decisão comparada nas fontes (3 Es).
- **Atualizações Laravel/PHP** — por exemplo `40d1dc9`; são evidentes e duradouras, mas manutenção de versão, não escolha **estrutural** do sistema.
- **Troca de php-cs-fixer por Pint** — `d179407`; estável e evidente, mas ferramenta de estilo sem efeito **estrutural**.
- **Campo convênio** — `bc6e413`; funcionalidade evidente e persistente, mas não **estrutural**; o incidente associado informou outra ADR.
- **Correções de fuso horário** — `81c9949`; correção importante, porém não decisão **estrutural** nem escolha entre alternativas arquiteturais.
- **Relatório de faltas** — `da7e7f6`; funcionalidade de negócio, não **estrutural**.
- **Sentry** — `2bc64ae`; ferramenta estrutural e estável, mas as fontes não tornam a decisão/alternativas **evidentes**; não foi criada ADR apenas a partir do commit.
- **Prova com Scout e Meilisearch** — `a08461f`, `8629f57` e reversão `c99efbb`; foi deliberadamente um teste de duas semanas e revertido, portanto não foi **estável**. O resultado da experiência não transforma a PoC em decisão arquitetural vigente ou duradoura.

