---
status: Accepted
date: 2021-02-17
---

# API REST versionada no monólito

## Contexto

O app do paciente precisava consultar horários e agendamentos. O documento de 2019 previa GraphQL, mas o Slack registra a decisão posterior por REST versionada. **Needs Input:** as fontes preservadas não registram a comparação que levou ao abandono de GraphQL nem por que a API permaneceu no monólito.

## Opções consideradas

- GraphQL, apenas como intenção no documento antigo.
- REST com versão na URL.

## Decisão

Expor uma API REST em `/api/v1` dentro da aplicação Laravel existente.

## Consequências

### Positivas

- Contrato explícito e possibilidade de evolução por versão.
- Reutilização do domínio e deploy existentes.

### Negativas

- API e painel compartilham ciclo de deploy e capacidade.
- Manutenção simultânea de contratos versionados no mesmo código.

## Evidências

- Rastro: `contexto/slack/arquitetura.md`, mensagens de 2021-02-17 e 2021-03-24.
- Commit: `c1f87bc` (endpoint de horários livres na API).
- Arquivo atual: `routes/api.php`.

