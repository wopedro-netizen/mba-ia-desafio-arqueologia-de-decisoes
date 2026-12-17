---
status: Accepted
date: 2021-02-17
depends on: "[ADR-008](ADR-008-api-rest-versionada-no-monolito.md)"
---

# Autenticação da API com Sanctum

## Contexto

O app precisava revogar credenciais quando um paciente perdesse o aparelho ou fosse bloqueado. JWT exigiria blacklist ou token curto com refresh, recriando estado de sessão.

## Opções consideradas

- JWT via `tymon/jwt-auth`, com blacklist ou refresh.
- Tokens opacos persistidos pelo Laravel Sanctum.

## Decisão

Usar Sanctum, com um token opaco por dispositivo e revogação pela remoção do registro.

## Consequências

### Positivas

- Revogação direta e integração oficial com Laravel.
- Menos dependência de pacote de terceiros.

### Negativas

- Consulta/persistência de tokens no banco.
- Crescimento da tabela de tokens exige expiração e limpeza.

## Evidências

- Rastro: `contexto/slack/arquitetura.md`, mensagens de 2021-02-17 10:20–10:30.
- Commits: `4381c6b` (instala Sanctum) e `e75f608` (login por token).
- Arquivos atuais: `app/Http/Controllers/Api/V1/AuthController.php`, `config/sanctum.php`.

