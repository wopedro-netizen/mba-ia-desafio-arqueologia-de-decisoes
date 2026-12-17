---
status: Accepted
date: 2021-08-10
depends on: "[ADR-010](ADR-010-migracao-da-vps-para-aws.md)"
---

# Sessões no Redis

## Contexto

Com duas instâncias, sessões em arquivo ficavam apenas no servidor que atendeu a autenticação; ao trocar de instância, o usuário era deslogado.

## Opções consideradas

- Manter uma instância (paliativo).
- Redis já disponível no ElastiCache.
- **Needs Input:** outras alternativas não foram registradas.

## Decisão

Persistir as sessões do painel no Redis compartilhado.

## Consequências

### Positivas

- Sessões acessíveis a todas as instâncias.
- Reutilização do Redis existente.

### Negativas

- Login depende da disponibilidade do Redis.
- Sessões competem por recursos com filas/cache quando compartilham infraestrutura.

## Evidências

- Rastro: `contexto/slack/arquitetura.md`, mensagens de 2021-08-10 e 2021-08-18.
- Commit: `4e96d46` (sessões no Redis).
- Arquivo atual: `config/session.php`.

