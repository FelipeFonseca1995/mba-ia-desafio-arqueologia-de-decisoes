# Registro de Decisões Arquiteturais (ADRs) — Horalis

Este índice reúne as decisões arquiteturais reconstruídas da Horalis (2019–2025) a partir do código-fonte, do histórico completo do Git e dos rastros preservados em [`docs/ARQUITETURA.md`](../ARQUITETURA.md), [`docs/postmortems/`](../postmortems/2022-04-12-deploy-travado.md) e [`contexto/`](../../contexto/LEIA-ME.md).

Pontos em que as fontes não explicam o motivo ou as alternativas avaliadas estão marcados como **`Needs Input`** nas respectivas ADRs.

---

## Linha do tempo

| Número | Título | Status | Data | Relações |
|---|---|---|---|---|
| 001 | [Monólito Laravel com renderização server-side em Blade](ADR-001-monolito-laravel-com-blade.md) | Accepted | 2019-04-01 | relates to ADR-006 |
| 002 | [Isolamento multi-tenant por schema PostgreSQL por clínica](ADR-002-isolamento-multi-tenant-por-schema-postgres.md) | Superseded | 2019-04-02 | superseded by ADR-012 |
| 003 | [Rastreamento de erros e exceções com Sentry](ADR-003-rastreamento-de-erros-com-sentry.md) | Accepted | 2019-09-10 | relates to ADR-001 |
| 004 | [Processamento assíncrono de lembretes com filas no Redis e worker dedicado](ADR-004-processamento-assincrono-de-lembretes-com-redis.md) | Accepted | 2020-02-12 | relates to ADR-005, ADR-010 |
| 005 | [Abstração `CanalLembrete` e adoção de SMS via Twilio](ADR-005-abstracao-canal-lembrete-e-sms-twilio.md) | Accepted | 2020-03-10 | amended by ADR-013; relates to ADR-004 |
| 006 | [API REST versionada na URL (`/api/v1`) dentro do monólito](ADR-006-api-rest-versionada-no-monolito.md) | Accepted | 2021-02-17 | relates to ADR-001, ADR-007 |
| 007 | [Autenticação da API do paciente com tokens opacos via Laravel Sanctum](ADR-007-autenticacao-api-com-laravel-sanctum.md) | Accepted | 2021-02-17 | depends on ADR-006 |
| 008 | [Migração da VPS única para infraestrutura AWS multi-instância com scheduler dedicado](ADR-008-migracao-para-aws-multi-instancia-e-scheduler-dedicado.md) | Accepted | 2021-06-07 | relates to ADR-004 |
| 009 | [Armazenamento de anexos no Amazon S3 com URLs pré-assinadas temporárias](ADR-009-armazenamento-de-anexos-no-s3-com-url-pre-assinada.md) | Accepted | 2021-08-10 | depends on ADR-008 |
| 010 | [Externalização de sessões web no Redis](ADR-010-externalizacao-de-sessoes-no-redis.md) | Accepted | 2021-08-17 | depends on ADR-008; relates to ADR-004 |
| 011 | [Criptografia em nível de campo de CPF e notas clínicas com busca via HMAC-SHA256](ADR-011-criptografia-em-campo-e-hash-hmac-para-cpf.md) | Accepted | 2022-05-04 | relates to ADR-012 |
| 012 | [Unificação multi-tenant em schema único (`public`) com `tenant_id` e escopo global](ADR-012-unificacao-multi-tenant-em-schema-unico-com-tenant-id.md) | Accepted | 2022-05-20 | supersedes ADR-002; depends on ADR-011 |
| 013 | [WhatsApp Cloud API direta como canal principal com fallback para SMS](ADR-013-whatsapp-cloud-api-principal-com-fallback-sms.md) | Accepted | 2023-09-12 | amends ADR-005 |

---

## Grafo de relações entre ADRs

```mermaid
flowchart TD
    ADR001["ADR-001: Monólito Laravel com Blade"]
    ADR002["ADR-002: Multi-tenancy por schema (Superseded)"]
    ADR003["ADR-003: Rastreamento de erros com Sentry"]
    ADR004["ADR-004: Filas de lembretes no Redis + worker"]
    ADR005["ADR-005: Interface CanalLembrete + SMS Twilio"]
    ADR006["ADR-006: API REST /api/v1 no monólito"]
    ADR007["ADR-007: Autenticação API com Laravel Sanctum"]
    ADR008["ADR-008: Infraestrutura AWS multi-instância + scheduler"]
    ADR009["ADR-009: Anexos no S3 com URL pré-assinada"]
    ADR010["ADR-010: Sessões web no Redis"]
    ADR011["ADR-011: Criptografia em campo + HMAC-SHA256"]
    ADR012["ADR-012: Multi-tenancy schema único com tenant_id"]
    ADR013["ADR-013: WhatsApp Cloud API + fallback SMS"]

    ADR003 -->|relates to| ADR001
    ADR006 -->|relates to| ADR001
    ADR007 -->|depends on| ADR006
    ADR005 -->|relates to| ADR004
    ADR008 -->|relates to| ADR004
    ADR010 -->|relates to| ADR004
    ADR009 -->|depends on| ADR008
    ADR010 -->|depends on| ADR008
    ADR012 -->|supersedes| ADR002
    ADR012 -->|depends on| ADR011
    ADR013 -->|amends| ADR005
```

---

## Candidatos avaliados que não pediam ADR (Regra dos 3 Es)

Pela regra dos **3 Es** — uma decisão arquitetural precisa ser **Estrutural**, **Evidente** e **Estável** —, os itens abaixo foram investigados nas fontes e descartados como matéria de ADR:

1. **Troca do formatador `php-cs-fixer` pelo `laravel/pint`**
   - **Evidências:** Commits `d747518f64ea8561ed60ff491b6b532fa7481a47` (2019-04-25), `d1794073071cb7cb398a449f7e4a3a5e6151d563` (2023-01-10) e `97ab0bf1e98e3c4afc095bd5b347f9744e8947cf` (2023-01-10); mensagens em `contexto/slack/geral.md` (2023-01-10).
   - **Justificativa (3 Es):** Não é **estrutural** nem **estável** como decisão arquitetural. Trata-se de padronização de estilo de código (ferramenta de desenvolvimento), sem efeito sobre fronteiras de componentes, persistência, comunicação ou comportamento em produção, e facilmente substituível.

2. **Upgrades rotineiros de versão do Laravel, PHP, PostgreSQL, Redis e imagens Docker**
   - **Evidências:** Commits `5f57d55eba6cef474fddde79203bc89281db14dc` (Laravel 6 / PHP 7.4), `2069974c6e9fbb0afcfdd17583dc4f9e6cd222eb` (Laravel 8 / PHP 8.0), `9cae2ef4e8387d16f0e50feafec4517f8c7656e8` (Laravel 9 / PHP 8.1), `40d1dc920a67d06ba275319ba5a08b52ea31e078` (Laravel 10 / PHP 8.2), `ea995858705bf0b1cfc7c617988c58c2a5428a2d` (Postgres 13), `3962b4f174e66b138730d1f7d7b30678bf3555c3` (Redis 7 / Postgres 15), `c83bd4a26be20914901eaecb83e8a2abd747c4ee` (Postgres 16) e `989d7ccb94f1387756a408cabbe15e375c6a987f` (tags fixas no Compose).
   - **Justificativa (3 Es):** Não é **estrutural** — embora seja evidente no histórico, consiste em manutenção contínua dentro da mesma stack já escolhida, sem mudança de estilo arquitetural nem escolha entre tecnologias concorrentes.

3. **Ajuste de timeout, tentativas e backoff do job `EnviarLembreteAgendamento`**
   - **Evidências:** Commit `83763e2beb4958222488dd3b5d155b52557f7e02` (2024-03-12) e discussão em `contexto/slack/arquitetura.md` (2024-03-12).
   - **Justificativa (3 Es):** Não é **estrutural** nem **estável** como decisão arquitetural. Foi um ajuste operacional de parâmetros (`$timeout = 30`, `$tries = 3`, `$backoff = [30, 120, 300]`) dentro da arquitetura de filas já estabelecida pela [ADR-004](ADR-004-processamento-assincrono-de-lembretes-com-redis.md).

4. **Extração da lógica de disponibilidade para o serviço `App\Agenda\Disponibilidade`**
   - **Evidências:** Commits `e3b22522a2d372e212768e44a73b79c11eb419ce` (2025-01-21), `a09664adfd87a37aa3a48698bb234e40134a7632` (2025-01-23) e `8cd4f7d229c8e4a459e66ae8e84114a991e2b167` (2025-02-18).
   - **Justificativa (3 Es):** Não é **estrutural** em nível de arquitetura do sistema (e não há evidência de avaliação entre alternativas arquiteturais em 2025). Trata-se de uma refatoração interna de código no monólito para eliminar duplicação entre controllers web e da API, sem alterar limites de deploy, persistência ou contratos públicos.

5. **Adição de funcionalidades e campos de domínio localizados (teleconsulta, convênio, lista de espera, relatório de faltas e feriados)**
   - **Evidências:** Commits `20ed8e755a7c95ced375583fc48299c1fa43817d` (feriados), `e28ebbc665b65eb0f4cfe5e8f29e5e7072f618d7` (teleconsulta), `bc6e413514fbe570e658e48d6b2295613e058b49` (convênio), `7af58abf012b8f26dfcfed9a7c6414b28f8928ed` (lista de espera) e `da7e7f6b427953a6e06ebde96380d3af810e8373` (comando `relatorios:faltas`).
   - **Justificativa (3 Es):** Não são **estruturais** — são entregas funcionais incrementais (novas colunas, tabelas, telas Blade e comandos CLI) implementadas inteiramente dentro dos padrões já definidos no monólito.

6. **Evento interno `AgendamentoStatusAlterado` e listeners síncronos no Laravel**
   - **Evidências:** Commits `8aad4ed19f20dd9810bcc786988511cd9442b0ff` (2022-10-04), `9c5c3ab1cb193d5c8adb19698500904d81600284` (2022-10-06) e `3f249420ac7606110f1b7816dbcbea99f174ee0b` (2023-11-14).
   - **Justificativa (3 Es):** Embora seja um mecanismo de desacoplamento interno reutilizado entre log de auditoria e aviso da lista de espera, não atende com clareza aos critérios **estrutural** e **estável** de uma ADR de arquitetura de sistema — executa de forma síncrona no mesmo processo HTTP, sem nova fronteira de mensageria ou persistência, e é reversível localmente.

7. **Experimento temporário (PoC) de busca textual com Laravel Scout e Meilisearch**
   - **Evidências:** Commits `a08461fc0cb50af41cc54b34c174871369376799` (2023-05-16), `0494bd3dd45e5b63bbc1907479ce7c6f4a39c626` (2023-05-16) e `8629f57bfac93805951caaa655e00a959f5058b8` (2023-05-18), integralmente revertidos pelos commits `a9de541185860b5e164fdb14b2c329185673d6e7`, `307e5646c83b09b9c5473f5ad69b03268945080b` e `c99efbbac1a1724a64b197d73d141070b8cf849b` (2023-06-06); histórico em `contexto/slack/geral.md` (2023-05-09 a 2023-06-07).
   - **Justificativa (3 Es):** Falha no critério **estável** (e não consolidou mudança **estrutural** permanente). Tratou-se de uma prova de conceito combinada para durar duas semanas, revertida integralmente antes de virar arquitetura de produção porque o ganho para o volume atual (~30 mil pacientes na maior clínica) não justificava manter mais um serviço stateful. O sistema permaneceu com a busca `ilike` diretamente no PostgreSQL.
