# ADR-012: Unificação multi-tenant em schema único (`public`) com `tenant_id` e escopo global

- **Status:** Accepted
- **Date:** 2022-05-20
- **Supersedes:** [ADR-002: Isolamento multi-tenant por schema PostgreSQL por clínica](ADR-002-isolamento-multi-tenant-por-schema-postgres.md)
- **Depends on:** [ADR-011: Criptografia em nível de campo de CPF e notas clínicas com busca via HMAC-SHA256](ADR-011-criptografia-em-campo-e-hash-hmac-para-cpf.md)

## Contexto

Em 2022-04-12, o deploy da release 2.14 (`convenio` em `agendamentos`) expôs a limitação estrutural do modelo de um schema PostgreSQL por clínica (ADR-002): o comando `tenants:migrate` precisou percorrer 380 schemas sequencialmente, levando cerca de 5h30 e deixando todas as clínicas sujeitas a erros 500 enquanto código novo convivia com schemas ainda não migrados (causando 112 chamados de suporte e atraso/perda de lembretes). Com previsão comercial de superar 600 clínicas até o fim de 2023, o modelo tornou-se operacionalmente inviável.

Seguindo a ação definida no postmortem, o time técnico reuniu-se em 2022-05-20, após validar os requisitos da DPO (ADR-011), para escolher o novo modelo de multi-tenancy.

## Opções consideradas

1. **Manter um schema por clínica com `tenants:migrate` paralelo:** Protótipo com 8 workers reduziu o tempo de 5h30 para ~50 minutos. **Descartada** porque não elimina a natureza do problema (tempo continua crescendo com o número de clínicas, janela de estado misto persiste e paralelismo de DDL/índices em tabelas grandes ameaça derrubar o RDS em horário de uso).
2. **Um banco de dados por clínica:** **Descartada** por agravar o custo de migração (380 bancos separados em vez de schemas) e inviabilizar o gerenciamento e limite de conexões no RDS.
3. **Schema único com Row Level Security (RLS) do PostgreSQL:** **Descartada** porque exigiria setar e limpar variável de sessão por requisição/transação em pool de conexões reaproveitadas (com risco de vazamento entre requisições e jobs se não limpa) e porque ninguém do time dominava RLS para operá-lo com segurança em produção.
4. **Schema único (`public`) com coluna `tenant_id` e escopo global na aplicação:** Todas as tabelas de clínica recebem `tenant_id`, uma trait (`BelongsToTenant`) aplica `TenantScope` e preenche `tenant_id` na criação, `IdentificarTenant` define `TenantContext` a partir do usuário autenticado (painel ou token Sanctum) e as migrations voltam a rodar uma única vez com `php artisan migrate`.

## Decisão

Substituir o isolamento por schema pelo modelo de schema único (`public`) compartilhado com discriminador `tenant_id`, implementado via `TenantContext`, `TenantScope`, trait `BelongsToTenant` nos models de domínio e middleware `IdentificarTenant`. Condicionar a execução à conclusão prévia da criptografia de CPF e notas clínicas (ADR-011), executar a migração de dados dos schemas para `public` em janela de manutenção (2022-06-25) e remover `DefinirSchemaTenant`, `GerenciadorSchemas`, `tenants:migrate`, `tenants:criar` e a coluna `tenants.schema`, além de unificar a identificação na API pelo dono do token (`auth:sanctum` -> `tenant`), eliminando o cabeçalho `X-Clinica`.

## Consequências

### Positivas

- Migrations passaram a executar uma única vez para todas as clínicas via `php artisan migrate`, eliminando o estado misto prolongado em deploys.
- Eliminou o cabeçalho manual `X-Clinica` nas rotas autenticadas da API (`/api/v1`), reduzindo risco de divergência entre token e cabeçalho.
- Como efeito colateral observado posteriormente, reduziu o volume de metadados e conexões, permitindo redução de custo no RDS.

### Negativas

- Desapareceu o isolamento físico por schema no PostgreSQL: consultas diretas via `DB::table`, SQL cru ou `withoutGlobalScopes()` podem vazar dados entre clínicas se não filtrarem `tenant_id` explicitamente (mitigado por suíte de testes de isolamento em `IsolamentoEntreClinicasTest` e revisão de código).
- Jobs e comandos Artisan (como `EnfileirarLembretes`, `EnviarLembreteAgendamento` e `RelatorioFaltas`) que operam fora de uma requisição HTTP precisam filtrar explicitamente por `tenant_id` ou carregar relações com segurança, pois `TenantContext` não está ativo neles.
- A cópia de schemas em junho de 2022 não migrou `personal_access_tokens`, exigindo novo login dos pacientes no app.

## Divergência entre fontes

No canal `#geral` (`contexto/slack/geral.md`), em **2023-10-17**, a CEO Helena Duarte afirma: *"a unificação do banco foi pra economizar no RDS"*, e Thiago Fonseca confirma que *"a conta caiu bastante depois disso"*. Contudo, a **ata oficial da reunião de decisão em 2022-05-20** (`contexto/atas/2022-05-20-reuniao-tenancy.md`) e o **postmortem de 2022-04-14** (`docs/postmortems/2022-04-12-deploy-travado.md`) registram explicitamente que a mudança foi motivada pelo tempo crescente de migrations (5h30 em 380 schemas) e pelo estado misto durante o deploy; na ata de 2022-05-20 consta inclusive a ressalva de que a economia no RDS foi citada apenas como *"Efeito colateral bem-vindo"* e que *"Não foi motivo da escolha; Rafael pediu para não vender a mudança internamente como economia, porque o motivo é o deploy"*.

**Fonte adotada:** A ata de 2022-05-20 e o postmortem de 2022-04-14, por serem registros contemporâneos e formais da decisão técnica, em consonância com o alerta em `contexto/LEIA-ME.md` de que mensagens posteriores no Slack refletem memória informal.

## Evidências

- **Commits:**
  - `396964c118618412a1348f5e32f91c7936a3d59d` (2022-06-07) — `BelongsToTenant`, `TenantContext` e `TenantScope`.
  - `e75b0d0be105ca7bb80710b31dff58e9f4a14d43` (2022-06-08) — middleware `IdentificarTenant`.
  - `08fab1a32bdad056719035be7f9ff32346cc3092` (2022-06-09) — move migrations de clínica para `database/migrations/` e adiciona `tenant_id`.
  - `f60eb60863b5805ba133ad1a2eb58d95ac4f8961` (2022-06-14) — comando `tenancy:unificar-schemas`.
  - `f61f6057e15d1fc064616766bfdc744c7a7e3e86` (2022-06-21) — testes de isolamento em `IsolamentoEntreClinicasTest`.
  - `827b1b71a4f067c7df7db0d2d6683b90d9a07422` (2022-06-28) — remoção de `DefinirSchemaTenant`, `GerenciadorSchemas`, `TenantsMigrate`, `CriarTenant` e `tenants.schema`.
  - `9356b121db7b7a40b395f9a8108f1ccced9e6bb0` (2022-07-12) — remoção de `IdentificarTenantPorCabecalho` na API, passando a identificar tenant pelo dono do token.
- **Arquivos:**
  - `app/Tenancy/BelongsToTenant.php`
  - `app/Tenancy/TenantContext.php`
  - `app/Tenancy/TenantScope.php`
  - `app/Http/Middleware/IdentificarTenant.php`
  - `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`
  - `database/migrations/2022_06_28_113000_remove_schema_from_tenants_table.php`
  - `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`
- **Rastros:**
  - `docs/postmortems/2022-04-12-deploy-travado.md`
  - `contexto/atas/2022-05-20-reuniao-tenancy.md`
  - `contexto/slack/arquitetura.md` (mensagem de 2022-06-27)
  - `contexto/slack/geral.md` (mensagem divergente de 2023-10-17)
