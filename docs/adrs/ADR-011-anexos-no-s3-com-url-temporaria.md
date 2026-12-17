---
status: Accepted
date: 2021-08-10
supersedes: "[ADR-004](ADR-004-anexos-no-disco-local.md)"
depends on: "[ADR-010](ADR-010-migracao-da-vps-para-aws.md)"
---

# Anexos no S3 com URL temporária

## Contexto

Ao ativar uma segunda instância, uploads gravados em disco local retornavam 404 quando o download atingia a outra instância.

## Opções consideradas

- Retornar a uma instância (paliativo aplicado).
- S3 privado com URL pré-assinada.
- **Needs Input:** outras formas de armazenamento compartilhado não aparecem nas fontes.

## Decisão

Armazenar anexos em bucket S3 privado, com criptografia e acesso mínimo pela aplicação, entregando downloads por URL temporária.

## Consequências

### Positivas

- Arquivos disponíveis para todas as instâncias.
- Bucket permanece sem acesso público.

### Negativas

- Dependência de armazenamento externo e credenciais IAM.
- Migração dos arquivos existentes e expiração das URLs.

## Evidências

- Rastro: `contexto/slack/arquitetura.md`, mensagens de 2021-08-10 a 2021-08-19.
- Commit: `72295a3` (disco S3 e serviço local).
- Arquivos atuais: `app/Anexos/ArmazenamentoAnexos.php`, `config/filesystems.php`.

