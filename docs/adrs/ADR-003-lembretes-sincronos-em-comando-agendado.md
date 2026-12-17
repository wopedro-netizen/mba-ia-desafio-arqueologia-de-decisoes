---
status: Superseded
date: 2019-06-03
superseded by: "[ADR-005](ADR-005-fila-redis-com-worker-dedicado.md)"
---

# Lembretes síncronos em comando agendado

## Contexto

Com apenas três clínicas, o envio de lembretes podia ocorrer no mesmo processo do comando periódico. O Slack registra que a execução levava cerca de 20 segundos naquele volume.

## Opções consideradas

- Envio síncrono pelo comando agendado.
- **Needs Input:** as fontes não registram outras alternativas avaliadas em 2019.

## Decisão

Executar `lembretes:enviar` a cada dez minutos e enviar os e-mails de forma síncrona.

## Consequências

### Positivas

- Implementação simples, sem infraestrutura de fila.

### Negativas

- O tempo de execução cresceu com a base.
- Execuções sobrepostas passaram a duplicar lembretes.

## Evidências

- Rastro: `contexto/slack/arquitetura.md`, mensagens de 2019-06-03 e 2020-02-11.
- Commit: `2187466` (lembrete por e-mail).
- Histórico do arquivo: `app/Console/Commands/EnfileirarLembretes.php` (sucessor do comando original).

