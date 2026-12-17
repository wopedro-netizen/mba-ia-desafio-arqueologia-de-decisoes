# Arqueologia de decisões — Horalis

Este repositório reconstrói as decisões arquiteturais da Horalis entre 2019 e 2025 e documenta a arquitetura existente no HEAD. A investigação usa três tipos de fonte: histórico Git para provar o que mudou e quando, código para confirmar o estado atual e rastros para recuperar o porquê. Quando uma fonte não responde, a documentação usa **Needs Input** em vez de completar a lacuna.

O [enunciado original](https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes/blob/683762ff17c93179b597bb06c703a80d82d82d06/README.md) permanece disponível no commit-base `683762f`.

## Mapa da entrega

| Ordem | Conteúdo | Local |
|---|---|---|
| 1 | Processo de investigação, ferramentas, prompts e validações | Este README |
| 2 | Índice, cronologia, grafo e candidatos descartados | [docs/adrs/README.md](docs/adrs/README.md) |
| 3 | Quinze decisões arquiteturais em ordem cronológica | [docs/adrs/](docs/adrs/) |
| 4 | Arquitetura atual, fluxos, dados, segurança, observabilidade e riscos | [docs/HLD.md](docs/HLD.md) |
| 5 | C4 de contexto, containers e componentes | [C1](docs/c4/horalis-c1.puml), [C2](docs/c4/horalis-c2.puml) e [C3](docs/c4/horalis-c3.puml) |

```text
.
├── README.md
└── docs/
    ├── HLD.md
    ├── adrs/
    │   ├── README.md
    │   └── ADR-001 ... ADR-015
    └── c4/
        ├── horalis-c1.puml
        ├── horalis-c2.puml
        └── horalis-c3.puml
```

Para entender a evolução, comece pelo índice das ADRs. A [ADR-014](docs/adrs/ADR-014-schema-unico-com-tenant-id-e-escopo-global.md) registra a principal substituição de arquitetura e a divergência entre fontes sobre seu motivo. Depois leia o HLD e os diagramas, que mostram somente o sistema atual.

## Ferramentas utilizadas

| Ferramenta | Papel no trabalho |
|---|---|
| **OpenAI Codex** | Investigação assistida, formulação de hipóteses, redação dos documentos e revisão contra os critérios de aceite. |
| **Git** | Leitura cronológica, inspeção de diffs, validação de hashes, caminhos, datas e ancestralidade do repositório-base. |
| **GitHub CLI** | Criação do fork, consulta de entregas públicas e acesso ao repositório de origem. |
| **PlantUML** | Compilação dos três níveis C4 com `-checkonly`. |
| **Podman** | Construção da mesma imagem definida no Dockerfile e execução isolada da suíte PHP. Foi usado apenas como runtime local de validação. |

Entregas públicas do mesmo desafio foram consultadas para contrastar cobertura e organização. Nenhuma afirmação ou decisão foi incorporada sem nova conferência no código, no Git ou nos rastros deste repositório.

## Como a investigação foi organizada

1. **Leitura dos limites das fontes.** `contexto/LEIA-ME.md` definiu que atas, mensagens e e-mails são incompletos e podem refletir memória.
2. **Leitura dos rastros.** Foram examinados `docs/ARQUITETURA.md`, o postmortem, duas atas, o e-mail da DPO e os canais exportados do Slack.
3. **Histórico completo.** O `git log` foi percorrido cronologicamente. Cada candidato relevante foi conferido com `git show` e com os arquivos tocados pelo commit.
4. **Retrato do HEAD.** Rotas, tenancy, models, lembretes, anexos, configurações e infraestrutura foram lidos para separar decisões antigas do estado atual.
5. **Triagem pelos 3 Es.** Um candidato só virou ADR quando era estrutural, evidente nas fontes e estável. PoCs revertidas, upgrades, formatação, funcionalidades e correções pontuais ficaram fora.
6. **ADRs e relações.** As decisões foram escritas individualmente, em ordem de data, com evidências e relações de substituição, emenda, dependência ou associação.
7. **Índice e grafo.** A cronologia e o Mermaid foram cruzados com os metadados das ADRs.
8. **HLD e C4.** Ambos foram derivados do código atual; rastros foram usados apenas quando descrevem infraestrutura externa ao repositório.
9. **Auditoria final.** Hashes, caminhos, links, restrições, diagramas, build e testes foram executados antes da publicação.

## Critérios adotados

- Uma decisão por ADR.
- Data igual à de um commit ou rastro citado; nenhuma data estimada.
- Motivo, opção ou consequência sem fonte recebe **Needs Input**.
- Divergência é registrada, com justificativa para a fonte adotada.
- Riscos identificados durante a análise ficam no HLD, não são reescritos como intenção histórica.
- Documento de 2019 não é tratado como retrato atual quando o HEAD o contradiz.
- Commit isolado não prova automaticamente que houve uma decisão arquitetural.

## Prompts usados

### Identificação das decisões

```text
Percorra o git log em ordem cronológica e proponha candidatos a ADR somente quando a decisão
for estrutural, evidente e estável. Para cada candidato, informe a primeira data sustentada,
os hashes e caminhos que provam a mudança, o rastro que registra o motivo e se a decisão ainda
vale no HEAD. Não complete lacunas: use Needs Input e explique qual informação está ausente.
```

### Redação das ADRs

```text
Escreva uma única decisão no formato MADR, em português, com status e data nos metadados.
Inclua contexto, opções consideradas, decisão, consequências positivas e negativas e evidências.
Use somente motivos e alternativas presentes nas fontes. Registre relações com links e mantenha
supersedes/superseded by e amends/amended by nos dois lados.
```

### Estado atual para HLD e C4

```text
Descreva somente o que existe no HEAD. Confira docker-compose.yml, rotas, middleware, models,
comandos, jobs, canais e integrações. Para o C2, informe a tecnologia ou o protocolo de cada
relação. Qualquer mecanismo removido deve aparecer apenas como histórico, nunca como atual.
```

### Auditoria de evidências

```text
Valide cada hash com git cat-file -e e cada caminho com git log main -- <caminho>. Confira
numeração, ordem de datas, metadados, seções, relações bidirecionais, setas do Mermaid e links.
Relate toda afirmação que pareça plausível, mas não esteja sustentada por uma fonte.
```

## Erros da IA detectados e corrigidos

1. **PostgreSQL e Sentry tratados como ADRs completas.** A ata apenas informa que PostgreSQL já estava configurado, e o commit `2bc64ae` instala Sentry sem preservar motivo ou alternativas. A correção foi colocá-los entre os candidatos descartados, sem fabricar contexto.
2. **Abstração de canal e escolha de SMS agrupadas.** O Slack de 2020-03-10 e os commits `850b301` e `8aad430` evidenciam duas escolhas distintas. Elas foram separadas nas [ADR-006](docs/adrs/ADR-006-interface-para-canais-de-lembrete.md) e [ADR-007](docs/adrs/ADR-007-sms-via-twilio.md).
3. **Arquitetura de 2019 apresentada como atual.** `docs/ARQUITETURA.md` cita GraphQL, SMTP, VPS, schemas e armazenamento local. `routes/api.php`, `config/lembretes.php`, `app/Tenancy/BelongsToTenant.php` e `app/Anexos/ArmazenamentoAnexos.php` provam REST, WhatsApp/SMS, `tenant_id` e S3 no HEAD. HLD e C4 foram corrigidos.
4. **PoC promovida a ADR Rejected.** Scout/Meilisearch foi explicitamente testado por duas semanas e revertido nos commits `a9de541`, `307e564` e `c99efbb`. Por falhar no critério de estabilidade, foi movido para a lista de candidatos que não pediam ADR.
5. **Motivo da unificação atribuído à economia.** Uma mensagem posterior associa a mudança ao custo de RDS, enquanto a ata de 2022-05-20 registra o problema das migrations e diz que economia não foi motivo. A [ADR-014](docs/adrs/ADR-014-schema-unico-com-tenant-id-e-escopo-global.md) preserva a divergência e prioriza a ata contemporânea e detalhada.

## Needs Input ainda existentes

- Alternativas avaliadas para o envio síncrono de lembretes em 2019.
- Motivo, alternativas e participantes da escolha inicial de anexos em disco local.
- Razões para manter a API dentro do monólito e abandonar o GraphQL planejado.
- Motivo, alternativas e decisores da migração da VPS para a AWS.
- Alternativas adicionais consideradas para S3 e sessões no Redis.
- Configuração operacional externa de alertas, dashboards, retenção de logs e proteção de borda.

Essas lacunas estão identificadas nas ADRs ou no HLD; não impedem distinguir fatos comprovados de informações ausentes.

## Executar com Docker

O fluxo original permanece intacto:

```bash
cp .env.example .env
docker compose up -d --build
```

O entrypoint aguarda o PostgreSQL, executa migrations e seed. Depois da inicialização:

- painel: http://localhost:8080;
- usuário: `recepcao@bem-estar.test`;
- senha: `password`.

Para executar a suíte:

```bash
docker compose run --rm app php artisan test
```

Nenhuma adaptação feita para a validação com Podman foi incluída no repositório. `docker-compose.yml`, `docker/Dockerfile`, `.env.example`, código, configurações e testes continuam iguais ao repositório-base.

## Verificações realizadas

- Imagem construída a partir de `docker/Dockerfile`.
- **60 testes e 161 asserções**, sem falhas ou avisos.
- C1, C2 e C3 aprovados por `plantuml.jar -checkonly`.
- 15 ADRs numeradas continuamente e em ordem cronológica.
- 24 hashes e todos os caminhos citados conferidos no histórico.
- Links Markdown locais válidos.
- Relações bidirecionais e grafo Mermaid coerentes.
- Commit-base confirmado como ancestral da entrega.
- Nenhuma alteração fora dos diretórios e arquivo autorizados.
- Nenhuma referência nominal às entregas consultadas.

Comandos principais de auditoria:

```bash
git merge-base --is-ancestor 683762ff17c93179b597bb06c703a80d82d82d06 main
git diff --stat 683762ff17c93179b597bb06c703a80d82d82d06 main -- . ':!docs/adrs' ':!docs/HLD.md' ':!docs/c4' ':!README.md'
java -jar plantuml.jar -checkonly "docs/c4/*.puml"
```

## Restrições preservadas

- Somente `README.md`, `docs/adrs/`, `docs/HLD.md` e `docs/c4/` foram modificados.
- Código, configuração, testes e rastros não foram corrigidos ou refatorados.
- O histórico-base foi mantido, sem rebase, squash ou force push sobre ele.
- Não foram criados PRD, RFC, FDD, LLD, C4 nível 4, guidelines ou mecanismos automáticos de atualização.
- O app móvel permanece tratado somente como cliente externo da API.
