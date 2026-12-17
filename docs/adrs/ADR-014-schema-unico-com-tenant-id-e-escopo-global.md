---
status: Accepted
date: 2022-05-20
supersedes: "[ADR-002](ADR-002-isolamento-por-schema-por-clinica.md)"
depends on: "[ADR-013](ADR-013-criptografia-de-campos-sensiveis.md)"
---

# Schema único com tenant_id e escopo global

## Contexto

Uma migration em 380 schemas levou 5h30 e deixou versões de schema misturadas. A ata define como motivo a previsibilidade dos deploys; uma mensagem posterior atribuiu a mudança à economia de RDS, mas a própria ata diz que economia foi efeito colateral, não motivo. Adotamos a ata por ser contemporânea, detalhada e aprovada pelos participantes.

## Opções consideradas

- Schemas por clínica com migrations paralelas.
- Um banco por clínica.
- Schema único com Row Level Security.
- Schema único com `tenant_id` e escopo global na aplicação.

## Decisão

Unificar tabelas no schema público, adicionar `tenant_id`, aplicar escopo global via `BelongsToTenant` e identificar o tenant por middleware/token.

## Consequências

### Positivas

- Uma migration por alteração, sem estado diferente entre clínicas.
- Menos conexões e metadados no PostgreSQL.

### Negativas

- SQL cru ou remoção do escopo pode vazar dados entre clínicas.
- Separação física foi perdida; testes de isolamento se tornaram essenciais.

## Evidências

- Rastros: `docs/postmortems/2022-04-12-deploy-travado.md`, `contexto/atas/2022-05-20-reuniao-tenancy.md` e divergência em `contexto/slack/geral.md` (2023-10-17).
- Commits: `396964c` (escopo global), `08fab1a` (`tenant_id`) e `827b1b7` (remove schemas).
- Arquivos atuais: `app/Tenancy/BelongsToTenant.php`, `app/Http/Middleware/IdentificarTenant.php`.

