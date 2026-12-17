---
status: Accepted
date: 2022-05-04
---

# Criptografia de campos sensíveis

## Contexto

Antes de unificar os dados das clínicas, a DPO exigiu proteção em nível de campo. Criptografia de disco não protege contra consultas da aplicação. CPF criptografado também não é pesquisável diretamente.

## Opções consideradas

- Somente criptografia em repouso do banco: insuficiente.
- Cast `encrypted` para CPF/notas e HMAC separado para busca de CPF.

## Decisão

Criptografar `cpf` e `notas_clinicas` na aplicação e manter `cpf_hash` com HMAC-SHA256 e chave externa ao banco.

## Consequências

### Positivas

- Dados não ficam legíveis em consulta direta ao banco.
- Busca exata por CPF continua possível sem descriptografar todas as linhas.

### Negativas

- Gestão crítica de chaves; perda impede recuperação dos dados.
- Busca limitada ao hash normalizado e necessidade de converter registros existentes.

## Evidências

- Rastro: `contexto/emails/2022-05-03-dpo-criptografia.md`, aceite de Rafael em 2022-05-04.
- Commits: `1be1d22` (criptografia) e `98ff77d` (busca por hash).
- Arquivos atuais: `app/Models/Paciente.php`, `app/Criptografia/HashCpf.php`.

