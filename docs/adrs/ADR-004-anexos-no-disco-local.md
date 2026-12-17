---
status: Superseded
date: 2019-06-07
superseded by: "[ADR-011](ADR-011-anexos-no-s3-com-url-temporaria.md)"
---

# Anexos no disco local

## Contexto

Na arquitetura inicial, produção rodava em uma única VPS. Os anexos eram entregues pelo Laravel após autenticação.

## Opções consideradas

- Disco local da VPS.
- **Needs Input:** motivo, alternativas e participantes da escolha não aparecem nas fontes.

## Decisão

Guardar anexos em `storage/app/anexos`, separados por agendamento, e servir o download por rota autenticada.

## Consequências

### Positivas

- Sem serviço de armazenamento adicional no MVP.
- Controle de acesso centralizado na aplicação.

### Negativas

- Arquivos presos à instância que recebeu o upload.
- Incompatível com múltiplas instâncias sem compartilhamento de disco.

## Evidências

- Rastro: `docs/ARQUITETURA.md`, seção “Anexos”.
- Commit: `33e9bfb` (upload de anexos).
- Arquivo atual sucessor: `app/Anexos/ArmazenamentoAnexos.php`.

