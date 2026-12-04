# Horalis — Arqueologia de Decisões Arquiteturais e Estado Atual

Este repositório reúne a reconstrução das decisões arquiteturais históricas (**ADRs 2019–2025**) e a documentação da arquitetura vigente (**HLD** e **diagramas C4 níveis 1 a 3**) da plataforma **Horalis**, produzidas a partir do código-fonte, do histórico completo do Git (163 commits) e dos rastros preservados em [`contexto/`](contexto/LEIA-ME.md), [`docs/ARQUITETURA.md`](docs/ARQUITETURA.md) e [`docs/postmortems/`](docs/postmortems/2022-04-12-deploy-travado.md).

> O enunciado original do desafio foi preservado no histórico do repositório (commit `683762ff17c93179b597bb06c703a80d82d82d06`, [`README.md` original](https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes/blob/main/README.md)).

---

## Como navegar nesta entrega

Ordem sugerida de leitura:

1. **[`docs/adrs/README.md`](docs/adrs/README.md)** — Porta de entrada das decisões arquiteturais: linha do tempo de 2019 a 2025, grafo Mermaid de relações (`supersedes`, `amends`, `depends on`, `relates to`) e a lista de 7 candidatos avaliados e descartados pela regra dos **3 Es**.
2. **[`docs/adrs/ADR-001` a `ADR-013`](docs/adrs/)** — ADRs individuais em formato MADR, com evidências verificáveis (hashes completos, arquivos e rastros), marcações explícitas de `Needs Input` onde as fontes não respondem o porquê e registro de divergências entre fontes.
3. **[`docs/HLD.md`](docs/HLD.md)** — High Level Design do estado atual (`HEAD`) da Horalis, cobrindo objetivo técnico, arquitetura geral, componentes, fluxos, modelo de dados, interfaces públicas, escalabilidade, segurança, observabilidade e riscos verificados no código, com links para as ADRs vigentes.
4. **[`docs/c4/`](docs/c4/)** — Diagramas C4 em PlantUML alinhados ao HLD atual:
   - [`horalis-c1.puml`](docs/c4/horalis-c1.puml) (Contexto: pessoas e sistemas externos)
   - [`horalis-c2.puml`](docs/c4/horalis-c2.puml) (Containers: `nginx`, `app`, `worker`, `scheduler`, `postgres`, `redis`, `s3` com tecnologia/protocolo em todas as relações)
   - [`horalis-c3.puml`](docs/c4/horalis-c3.puml) (Componentes internos do container `app`)

---

## Ferramentas de IA utilizadas

| Ferramenta | Papel no processo |
|---|---|
| **Antigravity (agente com acesso ao terminal e arquivos locais)** | Execução de leitura completa do repositório, extração do `git log` completo (163 commits) e diffs históricos, cruzamento sistemático entre código e rastros, redação estruturada de rascunhos das ADRs, HLD e diagramas PlantUML, além de execução de scripts de validação (`git cat-file`, `git log`, `plantuml.jar -checkonly` e `git diff`). |
| **Revisão e condução humana (autor da entrega)** | Definição do método de investigação em fases, aplicação da regra dos 3 Es para separar decisões arquiteturais de manutenção/refatoração, revisão linha a linha de cada afirmação contra as fontes originais, identificação de divergências e pontos de `Needs Input`, e validação final dos critérios de aceite. |

---

## Organização do trabalho e ordem de investigação

1. **Clonagem completa e leitura integral dos rastros:** O repositório base foi clonado sem `--depth` para preservar os 163 commits. Em seguida, foram lidos [`contexto/LEIA-ME.md`](contexto/LEIA-ME.md), as atas de 2019 e 2022, o e-mail da DPO, os históricos `#arquitetura` e `#geral`, [`docs/ARQUITETURA.md`](docs/ARQUITETURA.md) e o postmortem de 2022-04-12.
2. **Mapeamento cronológico do histórico Git:** Exportação de todos os commits (`%H | %ai | %an | %s`) e inspeção dos diffs dos marcos estruturais, inclusive decisões sem rastro em `contexto/` (como Sentry, migração AWS/ALB/scheduler, sessões no Redis, remoção do `EmailCanal` e extração de `Disponibilidade`).
3. **Inspeção do `HEAD`:** Leitura direta de `docker-compose.yml`, `composer.json`, `.env.example`, `routes/`, `app/`, `config/` e `database/migrations/` para separar o que permanece ativo do que foi removido ao longo dos 6 anos.
4. **Triagem pela regra dos 3 Es e reconstrução das ADRs:** Separação de candidatos em ADRs reais (13 decisões, garantindo uma decisão por ADR e ciclo de vida com `Accepted` e `Superseded`) versus candidatos descartados (7 itens documentados em `docs/adrs/README.md`).
5. **Elaboração do índice, HLD e C4 + validação automatizada:** Construção do grafo Mermaid sincronizado com os metadados, redação do HLD a partir do `HEAD`, escrita dos `.puml` com C4-PlantUML e checagem por script de todos os hashes, caminhos, restrições de diff e compilação PlantUML.

---

## Prompts utilizados e adaptados

### 1. Prompt de triagem cronológica e verificação de lacunas (`Needs Input` / divergências)

```text
Analise o histórico completo do git (git log com hashes, datas e diffs) junto com os arquivos de contexto/, docs/ARQUITETURA.md e docs/postmortems/.
Para cada mudança candidata a ADR entre 2019 e 2025:
1. Avalie se ela atende à regra dos 3 Es (Estrutural, Evidente, Estável). Se não atender, classifique como candidata descartada e justifique qual E falhou.
2. Liste exatamente os hashes completos, arquivos e rastros que comprovam a mudança.
3. Responda explicitamente: as fontes provam o PORQUÊ e as ALTERNATIVAS consideradas, ou isso está ausente? Se estiver ausente ou parcial, marque literalmente como "Needs Input" em vez de deduzir ou completar com suposições plausíveis.
4. Verifique se há contradições entre atas/postmortems contemporâneos e mensagens posteriores no Slack.
```

### 2. Prompt de reconstrução do HLD e C4 estritamente ancorado no `HEAD`

```text
Leia o estado atual (HEAD) de docker-compose.yml, composer.json, .env.example, routes/, app/, config/ e database/migrations/.
Gere docs/HLD.md e os diagramas docs/c4/horalis-c1.puml, horalis-c2.puml e horalis-c3.puml usando C4-PlantUML.
Regras obrigatórias:
- Não inclua nenhum componente, driver ou tecnologia que já foi removido (ex.: schema por clínica, X-Clinica, disk local anexos, Mailhog, EmailCanal, Scout/Meilisearch, GraphQL, microsserviço).
- Inclua todos os containers presentes no docker-compose.yml atual e informe o protocolo/tecnologia em toda relação do C2.
- Na seção de riscos do HLD, cite apenas problemas verificáveis diretamente no código atual, com nome exato das classes e arquivos.
```

---

## Erros da IA identificados e corrigidos durante a investigação

1. **Atribuir a unificação multi-tenant à economia de RDS com base no Slack `#geral`**
   - **O que a IA sugeriu inicialmente:** Ao resumir o histórico de `#geral`, a saída inicial apontou "redução de custos no RDS" como um dos motivos principais da migração de schema por clínica para `tenant_id` (baseando-se na mensagem de Helena Duarte em `2023-10-17` e na confirmação de Thiago em `contexto/slack/geral.md`).
   - **Evidência que denunciou o erro:** O cruzamento com `contexto/atas/2022-05-20-reuniao-tenancy.md` e `docs/postmortems/2022-04-12-deploy-travado.md` mostrou que a decisão foi motivada pelo incidente de 5h30 no `tenants:migrate` em 380 schemas e pelo estado misto em deploy; a própria ata registra que a economia no RDS foi apenas um *"efeito colateral bem-vindo"* e que Rafael Lima pediu expressamente *"para não vender a mudança internamente como economia, porque o motivo é o deploy"*.
   - **Correção aplicada:** A [ADR-012](docs/adrs/ADR-012-unificacao-multi-tenant-em-schema-unico-com-tenant-id.md) registrou o motivo real (deploy/migrations), manteve a economia apenas como consequência colateral e documentou a contradição na seção **Divergência entre fontes**, justificando a prioridade dada à ata contemporânea.

2. **Preencher lacunas de motivação sem evidência (GraphQL, Sentry, AWS e remoção do `EmailCanal`)**
   - **O que a IA sugeriu inicialmente:** Em uma primeira leitura de `docs/ARQUITETURA.md` (que previa GraphQL e microsserviço em 2020) e dos commits sem rastro no Slack (`2bc64ae0` do Sentry, migração para AWS em 2021 e `5b4aca3d` removendo `EmailCanal.php`), a IA tendeu a inferir justificativas plausíveis (por exemplo, que "GraphQL foi descartado por complexidade de cache" e que "`EmailCanal` foi removido por baixa taxa de abertura já comprovada em 2020").
   - **Evidência que denunciou o erro:** A auditoria dos arquivos em `contexto/` e das mensagens de commit mostrou que nenhum rastro explica por que GraphQL/microsserviço foram abandonados em 2021, por que o Sentry foi escolhido em 2019, por que a AWS foi escolhida em 2021 ou por que `EmailCanal.php` foi removido em dezembro de 2023 (três meses depois da entrada do WhatsApp com fallback SMS).
   - **Correção aplicada:** Todas as hipóteses não comprovadas foram removidas e substituídas pela marcação explícita **`Needs Input`** nas [ADR-003](docs/adrs/ADR-003-rastreamento-de-erros-com-sentry.md), [ADR-006](docs/adrs/ADR-006-api-rest-versionada-no-monolito.md), [ADR-008](docs/adrs/ADR-008-migracao-para-aws-multi-instancia-e-scheduler-dedicado.md), [ADR-009](docs/adrs/ADR-009-armazenamento-de-anexos-no-s3-com-url-pre-assinada.md), [ADR-010](docs/adrs/ADR-010-externalizacao-de-sessoes-no-redis.md), [ADR-011](docs/adrs/ADR-011-criptografia-em-campo-e-hash-hmac-para-cpf.md) e [ADR-013](docs/adrs/ADR-013-whatsapp-cloud-api-principal-com-fallback-sms.md).

3. **Agrupar decisões distintas e incluir experimentos temporários ou refatorações como ADR**
   - **O que a IA sugeriu inicialmente:** Juntar o estilo/versionamento da API (`/api/v1` REST) e a escolha de autenticação (Sanctum vs JWT) em uma única ADR de "API do paciente", além de classificar experimentos temporários e refatorações internas (PoC de duas semanas com Scout + Meilisearch, `Disponibilidade` e `AgendamentoStatusAlterado`) como ADRs independentes.
   - **Evidência que denunciou o erro:** Em `contexto/slack/arquitetura.md` (`2021-02-17`), a discussão de REST `/api/v1` (vs versionamento por header) e a discussão de Sanctum (vs JWT `tymon/jwt-auth`) são decisões independentes com alternativas e commits próprios (`c1f87bc6` vs `4381c6bd`). Já em `contexto/slack/geral.md` (`2023-05-09` a `2023-06-06`), o uso de Scout + Meilisearch foi explicitamente uma PoC temporária de duas semanas revertida antes de virar arquitetura permanente; da mesma forma, `Disponibilidade` (`e3b22522`) e `AgendamentoStatusAlterado` (`8aad4ed1`) falham na regra dos 3 Es como decisões estruturais de arquitetura do sistema.
   - **Correção aplicada:** Separação em duas ADRs distintas ([ADR-006](docs/adrs/ADR-006-api-rest-versionada-no-monolito.md) e [ADR-007](docs/adrs/ADR-007-autenticacao-api-com-laravel-sanctum.md)) e movimentação da PoC de Scout/Meilisearch, de `Disponibilidade` e de `AgendamentoStatusAlterado` para a lista de candidatos descartados em [`docs/adrs/README.md`](docs/adrs/README.md).
