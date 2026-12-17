---
status: Accepted
date: 2019-04-02
---

# Monólito Laravel com telas Blade

## Contexto

O MVP deveria entrar em produção em três meses. Rafael e Juliana dominavam PHP/Laravel, e as telas previstas eram formulários e listagens. A ata de kickoff registra uma alternativa em Node.js com SPA React, mas a equipe não tinha experiência nessa combinação e não poderia sustentar dois projetos no prazo.

## Opções consideradas

- Monólito PHP/Laravel com renderização server-side em Blade.
- Backend Node.js e SPA React.

## Decisão

Construir o Horalis como monólito Laravel, com as telas renderizadas no servidor por Blade e sem frontend separado.

## Consequências

### Positivas

- Entrega rápida com a experiência existente da equipe.
- Um único projeto para desenvolver e operar.

### Negativas

- Acoplamento entre painel, API posterior e regras de negócio no mesmo deploy.
- Interatividade do painel limitada ao modelo server-side.

## Evidências

- Rastro: `contexto/atas/2019-04-02-kickoff-tecnico.md`, seção “Stack e forma de construir o sistema”.
- Commits: `c5c258b` (projeto Laravel inicial) e `92b00f0` (remoção do frontend do skeleton para usar Blade).
- Arquivos atuais: `composer.json`, `resources/views/layouts/painel.blade.php`.

