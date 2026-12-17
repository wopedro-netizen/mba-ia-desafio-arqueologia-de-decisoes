# High Level Design — Horalis no HEAD

## 1. Objetivo técnico

O Horalis oferece agenda multi-tenant para clínicas, painel web para a equipe, API para o app do paciente, anexos clínicos e lembretes assíncronos. Este HLD descreve somente o estado observado no HEAD; intenções antigas e provas revertidas não são tratadas como arquitetura atual.

## 2. Arquitetura geral

É um monólito PHP 8.2/Laravel 10 com painel Blade ([ADR-001](adrs/ADR-001-monolito-laravel-com-blade.md)). Nginx encaminha requisições ao PHP-FPM. A mesma imagem e base de código executam três processos: aplicação web/API, worker de filas e scheduler.

PostgreSQL persiste dados num schema compartilhado, Redis sustenta fila, cache, locks e sessões, e S3 guarda anexos. Em desenvolvimento esses papéis aparecem em `docker-compose.yml`; os rastros descrevem produção na AWS com balanceamento, RDS, ElastiCache e S3 ([ADR-010](adrs/ADR-010-migracao-da-vps-para-aws.md)).

### Containers atuais

| Container | Tecnologia | Responsabilidade |
|---|---|---|
| `nginx` | Nginx 1.27 | Arquivos públicos, gzip e encaminhamento FastCGI |
| `app` | PHP 8.2-FPM, Laravel 10 | Painel Blade, API v1 e `/health` |
| `worker` | Laravel `queue:work` | Filas `notificacoes` e `default` |
| `scheduler` | Laravel `schedule:work` | Dispara `lembretes:enfileirar` a cada dez minutos |
| `postgres` | PostgreSQL 16 | Dados, tokens Sanctum e jobs falhos |
| `redis` | Redis 7.2 | Filas/locks no DB 0; cache/sessões no DB 1 |
| `s3` | Amazon S3; S3Mock em desenvolvimento | Objetos privados e URLs temporárias |

## 3. Componentes

- **Painel:** controllers web e views Blade para login, agenda, pacientes, profissionais, anexos e lista de espera.
- **API v1:** controllers e resource em `app/Http/Controllers/Api/V1` e `app/Http/Resources`, sob `/api/v1` ([ADR-008](adrs/ADR-008-api-rest-versionada-no-monolito.md)).
- **Autenticação:** sessão Redis no painel e tokens opacos Sanctum na API ([ADR-009](adrs/ADR-009-autenticacao-da-api-com-sanctum.md)).
- **Tenancy:** `IdentificarTenant`, `TenantContext`, `TenantScope` e `BelongsToTenant` resolvem e filtram `tenant_id` ([ADR-014](adrs/ADR-014-schema-unico-com-tenant-id-e-escopo-global.md)).
- **Agenda:** `app/Agenda/Disponibilidade.php` centraliza horários livres, conflitos, bloqueios e feriados.
- **Anexos:** `ArmazenamentoAnexos` grava no disco S3 e cria URL temporária de dez minutos ([ADR-011](adrs/ADR-011-anexos-no-s3-com-url-temporaria.md)).
- **Lembretes:** comando enfileirador, job, fábrica e cadeia de canais. O job usa três tentativas, timeout de 30 segundos e backoff de 30/120/300 segundos ([ADR-005](adrs/ADR-005-fila-redis-com-worker-dedicado.md), [ADR-015](adrs/ADR-015-whatsapp-principal-com-fallback-sms.md)).
- **Eventos:** `AgendamentoStatusAlterado` aciona logging de mudança e atualização da lista de espera.
- **Observabilidade:** logs Laravel, rota `/health`, jobs falhos e SDK Sentry.

## 4. Fluxos de requisição

### 4.1 Painel web

Navegador → Nginx → rotas web → sessão Redis → middleware `auth` e `tenant` → controller → serviço/model Eloquent → PostgreSQL → view Blade. O escopo global limita modelos da clínica ao tenant corrente.

### 4.2 API do paciente

O login recebe `clinica`, `email`, `senha` e nome opcional do dispositivo; resolve a clínica pelo slug e emite token Sanctum. Nas demais rotas: app → Nginx → `/api/v1` → `auth:sanctum` → middleware `tenant` → controller/resource → PostgreSQL → JSON.

A marcação/reagendamento usa transação e `lockForUpdate` no profissional, valida disponibilidade e retorna 409 para conflito ou 422 para horário inválido.

### 4.3 Lembretes

Scheduler → `lembretes:enfileirar` → percorre tenants no fuso da clínica → seleciona consultas nas próximas 24 horas → `Cache::add` deduplica por uma hora → Redis. O worker carrega o agendamento, ignora cancelados/já enviados, tenta WhatsApp quando autorizado e usa SMS como fallback; após sucesso grava `lembrete_enviado_em`.

### 4.4 Anexos

Painel → controller → `ArmazenamentoAnexos` → objeto privado no S3 e metadados no PostgreSQL. No download, a aplicação autoriza o acesso e redireciona para uma URL pré-assinada válida por dez minutos.

## 5. Modelo de dados

`tenants` identifica clínicas e `users` autentica a equipe. Entidades operacionais com `tenant_id`: pacientes, profissionais, serviços, disponibilidades, bloqueios, agendamentos, anexos e lista de espera.

Agendamento liga paciente, profissional e serviço e guarda início, fim, status, teleconsulta, convênio e notas. CPF e notas clínicas usam casts criptografados; `cpf_hash` permite busca exata por HMAC ([ADR-013](adrs/ADR-013-criptografia-de-campos-sensiveis.md)). `personal_access_tokens` armazena tokens Sanctum e `failed_jobs` registra falhas definitivas de fila.

## 6. Interfaces públicas

### Painel e operação

- `/login`, `/logout`, `/agenda`, agendamentos, pacientes, profissionais, anexos e lista de espera.
- `GET /health` retorna o estado básico da aplicação.

### API v1

- Pública: `POST /api/v1/auth/token`.
- Autenticadas: `GET /api/v1/horarios`, `GET|POST /api/v1/agendamentos` e `DELETE /api/v1/agendamentos/{id}`.
- Reagendamento usa o campo opcional `reagendar_de` no `POST /api/v1/agendamentos`.

### Integrações de saída

- Meta Graph API para WhatsApp.
- API Twilio para SMS.
- API S3 para anexos.
- Sentry para exceções e telemetria configurada.

## 7. Escalabilidade

Sessões no Redis ([ADR-012](adrs/ADR-012-sessoes-no-redis.md)) e anexos no S3 removem estado local do `app`, permitindo múltiplas instâncias. Workers escalam pelo backlog e scheduler permanece coordenado por `withoutOverlapping`. PostgreSQL é compartilhado por todos os tenants e permanece limite de conexões, índices e consultas. O monólito escala aplicação e API como uma unidade.

## 8. Segurança

- Painel com sessão, CSRF, cookies HTTP-only e `SameSite=lax`; `secure` depende do ambiente.
- API com token opaco revogável.
- Isolamento por middleware e escopo global de tenant.
- CPF e notas cifrados; HMAC de CPF usa chave fora do banco.
- Bucket privado e URLs temporárias para anexos.
- Credenciais e chaves vêm do ambiente; Sentry desabilita PII por padrão.

## 9. Observabilidade

Existem logs de aplicação e mudanças de status, `/health`, registro de jobs falhos e Sentry. O repositório não define dashboards, SLOs, métricas de negócio nem todos os alertas. **Needs Input:** confirmar configuração operacional externa, retenção de logs e procedimentos de resposta.

## 10. Riscos

- SQL cru ou remoção de escopo pode romper o isolamento entre clínicas.
- Perda ou rotação incorreta das chaves de criptografia/HMAC afeta leitura e busca.
- Redis concentra filas, locks, cache e sessões; pressão ou indisponibilidade amplia impacto.
- Meta, Twilio, S3 e Sentry são dependências externas.
- O monólito compartilha deploy e capacidade entre painel e API.
- A API herda o rate limiter padrão do Laravel; **Needs Input:** confirmar limites e proteção adicionais no balanceador/WAF.
- A observabilidade operacional não está integralmente versionada.

## 11. Mecanismos que não fazem parte do estado atual

Não existem hoje: GraphQL, SPA separada, lembretes por e-mail/SMTP, VPS única, schema por clínica, anexos ou sessões em disco local e Meilisearch. Eles aparecem apenas em documentação histórica, versões substituídas ou prova revertida.
