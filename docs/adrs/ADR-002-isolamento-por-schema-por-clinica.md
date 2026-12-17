---
status: Superseded
date: 2019-04-02
superseded by: "[ADR-014](ADR-014-schema-unico-com-tenant-id-e-escopo-global.md)"
---

# Isolamento por schema por clínica

## Contexto

O advogado da empresa recomendou isolamento forte por causa dos dados sensíveis. Um filtro de clínica esquecido numa tabela compartilhada poderia expor pacientes de outra clínica.

## Opções consideradas

- Um schema PostgreSQL por clínica.
- Schema único com uma coluna de clínica e filtros nas consultas.

## Decisão

Criar um schema `clinica_<slug>` por clínica e selecionar o `search_path` a partir do usuário autenticado.

## Consequências

### Positivas

- Uma consulta sem filtro não atravessava schemas.
- Separação física lógica dos dados de cada clínica.

### Negativas

- Migrations e provisionamento precisavam ser repetidos para todos os schemas.
- O tempo de deploy cresceu com o número de clínicas.

## Evidências

- Rastro: `contexto/atas/2019-04-02-kickoff-tecnico.md`, seção “Dados das clínicas e LGPD”.
- Commits: `3b304c1` (início do tenancy) e `7a4da6a` (schemas e `search_path`).
- Histórico do arquivo: `database/migrations/2019_05_06_140000_create_tenants_table.php`.

