---
status: Accepted
date: 2021-06-07
---

# Migração da VPS para AWS

## Contexto

Em junho de 2021, o Slack registra a migração concluída da VPS para AWS, com aplicação, worker, RDS e ElastiCache. **Needs Input:** não sobreviveram o motivo, alternativas, critérios de escolha ou decisores dessa migração.

## Opções consideradas

- Manter a VPS.
- AWS com serviços gerenciados.
- **Needs Input:** outras alternativas não estão registradas.

## Decisão

Executar aplicação e worker na AWS, usando RDS para PostgreSQL e ElastiCache para Redis; desligar a VPS.

## Consequências

### Positivas

- Banco e Redis gerenciados.
- Base para múltiplas instâncias atrás de balanceador.

### Negativas

- Maior dependência da AWS e custo operacional de nuvem.
- Arquivos e sessões locais deixaram de funcionar com escala horizontal.

## Evidências

- Rastro: `contexto/slack/arquitetura.md`, mensagens de 2021-06-07.
- Commit: `cad4e26` (remoção do script de deploy da VPS).
- Arquivo atual relacionado ao ambiente: `docker-compose.yml`.

