# High Level Design (HLD) — Horalis (Estado Atual)

Este documento descreve a arquitetura vigente da **Horalis** no `HEAD` do repositório, conferida diretamente no código-fonte, nas migrations, na configuração de contêineres e nas decisões arquiteturais vigentes registradas em [`docs/adrs/`](adrs/README.md).

---

## 1. Objetivo técnico

A Horalis é uma plataforma SaaS multi-tenant para gestão de agendamentos em clínicas médicas e odontológicas, composta por:

- **Painel web da clínica** (renderizado no servidor) para recepção, profissionais e administradores gerenciarem agenda diária, agendamentos, pacientes, anexos de exames/documentos, profissionais e lista de espera;
- **API REST JSON versionada (`/api/v1`)** ([ADR-006](adrs/ADR-006-api-rest-versionada-no-monolito.md)) consumida pelo aplicativo móvel do paciente (autenticação, consulta de horários livres, listagem, criação, reagendamento e cancelamento de consultas);
- **Pipeline assíncrono de lembretes** agendado periodicamente, responsável por notificar pacientes sobre consultas próximas via WhatsApp (canal principal) com fallback automático para SMS.

O aplicativo mobile em si não faz parte deste repositório e atua apenas como cliente externo da API `/api/v1`.

---

## 2. Arquitetura geral

A Horalis segue o estilo de **monólito modular em PHP 8.2 / Laravel 10** ([ADR-001](adrs/ADR-001-monolito-laravel-com-blade.md)), empacotado em imagem Docker única (`horalis-app`, PHP-FPM) que executa três papéis distintos em contêineres separados ([ADR-008](adrs/ADR-008-migracao-para-aws-multi-instancia-e-scheduler-dedicado.md)):

1. **`app` (PHP-FPM):** serve o painel web em Blade e a API `/api/v1` atrás de **Nginx** (`nginx:1.27.5-alpine`, com `gzip` habilitado) e, em produção na AWS, atrás de um Load Balancer com múltiplas instâncias stateless.
2. **`worker`:** executa `php artisan queue:work redis --queue=notificacoes,default --tries=3 --timeout=60` para processar o envio assíncrono de lembretes ([ADR-004](adrs/ADR-004-processamento-assincrono-de-lembretes-com-redis.md)).
3. **`scheduler`:** executa `php artisan schedule:work`, disparando `lembretes:enfileirar` a cada 10 minutos com trava `withoutOverlapping()`.

Os serviços de suporte são:

- **PostgreSQL 16** (Amazon RDS em produção; `postgres:16.15-alpine` no Compose): banco único compartilhado no schema `public` com isolamento lógico por `tenant_id` ([ADR-012](adrs/ADR-012-unificacao-multi-tenant-em-schema-unico-com-tenant-id.md)).
- **Redis 7** (Amazon ElastiCache em produção; `redis:7.2.16-alpine` no Compose): broker de filas (`QUEUE_CONNECTION=redis`), armazenamento de sessões web (`SESSION_DRIVER=redis`, [ADR-010](adrs/ADR-010-externalizacao-de-sessoes-no-redis.md)), cache/locks de deduplicação (`CACHE_DRIVER=redis`) e rate limiting da API.
- **Object Storage S3** (Amazon S3 em produção; `adobe/s3mock:4.7.0` em dev, bucket `horalis-anexos`): armazenamento privado de anexos acessados por URL pré-assinada ([ADR-009](adrs/ADR-009-armazenamento-de-anexos-no-s3-com-url-pre-assinada.md)).
- **Integrações externas:** Meta WhatsApp Cloud API (`graph.facebook.com`) e Twilio SMS API (`api.twilio.com`) atrás da interface `CanalLembrete` para envio de lembretes ([ADR-005](adrs/ADR-005-abstracao-canal-lembrete-e-sms-twilio.md), [ADR-013](adrs/ADR-013-whatsapp-cloud-api-principal-com-fallback-sms.md)), além do **Sentry** (`sentry/sentry-laravel` v4) para rastreamento de erros ([ADR-003](adrs/ADR-003-rastreamento-de-erros-com-sentry.md)).

Diagramas C4 correspondentes ao estado atual estão disponíveis em [`docs/c4/`](c4/): [C1](c4/horalis-c1.puml), [C2](c4/horalis-c2.puml) e [C3](c4/horalis-c3.puml).

---

## 3. Componentes

Dentro do contêiner da aplicação (`app/`), os módulos estão organizados por responsabilidade:

- **Camada HTTP Web (`App\Http\Controllers\*` + `resources/views/`):**
  - `Auth\LoginController`: autenticação por sessão (usuários da tabela `users`).
  - `AgendaController`: visualização da agenda diária por data e profissional, com resumo de contagem por status.
  - `AgendamentoController`: criação de agendamentos pela recepção e atualização de status (`agendado`, `confirmado`, `cancelado`, `faltou`, `realizado`).
  - `PacienteController`: listagem paginada com busca por nome (`ilike`), cadastro com validação de CPF (`App\Rules\Cpf`), ficha do paciente e busca exata por CPF via hash.
  - `AnexoController`: upload (máx. 10 MB, `pdf,jpg,jpeg,png,txt`) e download de anexos via redirecionamento para URL pré-assinada.
  - `ProfissionalController` e `ListaEsperaController`: listagem de profissionais/disponibilidades e fila de espera.
- **Camada HTTP API (`App\Http\Controllers\Api\V1\*` + `App\Http\Resources\AgendamentoResource`):**
  - `AuthController`: emissão de token Sanctum para pacientes (`POST /api/v1/auth/token`).
  - `HorarioController`: consulta de horários livres futuros no fuso horário da clínica.
  - `AgendamentoController`: listagem paginada, criação, reagendamento atômico (`reagendar_de`) com controle de concorrência (`lockForUpdate` + HTTP `409`) e cancelamento.
- **Domínio de Agenda (`App\Agenda\Disponibilidade`):**
  - Serviço compartilhado entre painel web e API v1 para cálculo de slots livres (`horariosLivres`), detecção de conflitos (`conflita`) e verificação de dias bloqueados (`diaBloqueado`, considerando `bloqueios` e `config/feriados.php`).
- **Multi-tenancy (`App\Tenancy\*` + `App\Http\Middleware\IdentificarTenant`):**
  - `IdentificarTenant` resolve o `Tenant` a partir de `$request->user()->tenant_id` e registra em `TenantContext` (singleton por requisição).
  - Trait `BelongsToTenant` registra `TenantScope` (global scope `where tenant_id = ?`) e preenche `tenant_id` automaticamente na criação dos models de clínica.
- **Criptografia (`App\Criptografia\HashCpf`):**
  - Blind index HMAC-SHA256 para busca exata de CPF sem expor o valor cifrado (`encrypted`) em `Paciente` ([ADR-011](adrs/ADR-011-criptografia-em-campo-e-hash-hmac-para-cpf.md)).
- **Anexos (`App\Anexos\ArmazenamentoAnexos`):**
  - Grava arquivos em `tenants/{tenant_id}/agendamentos/{agendamento_id}/{uuid}.{ext}` no disco `s3` e gera `temporaryUrl` com validade de 10 minutos (suportando `AWS_PUBLIC_ENDPOINT` para desenvolvimento local).
- **Eventos e Listeners (`App\Events\AgendamentoStatusAlterado`):**
  - Disparado por `Agendamento::alterarStatus()`. Listeners síncronos registrados em `EventServiceProvider`: `RegistrarMudancaDeStatus` (log estruturado) e `AvisarListaEspera` (marca `avisado_em` e registra log quando um agendamento é cancelado).
- **Lembretes Assíncronos (`App\Console\Commands\EnfileirarLembretes`, `App\Jobs\EnviarLembreteAgendamento`, `App\Lembretes\*`):**
  - `EnfileirarLembretes` percorre cada `Tenant`, calcula a janela `[agora, agora + 24h]` no fuso da clínica (`$tenant->agora()`), deduplica com `Cache::add("lembretes:enfileirado:{$id}", true, 1h)` e despacha `EnviarLembreteAgendamento` na fila `notificacoes`.
  - `FabricaDeCanais` monta `CanalComFallback` com a sequência `['whatsapp', 'sms']` (`WhatsAppCloud` e `SmsTwilio`, encapsulados em `LogCanal` quando o driver configurado for `log`).
- **Comandos auxiliares (`App\Console\Commands\*`):**
  - `RelatorioFaltas` (`relatorios:faltas {clinica} {--mes=}`): relatório CLI de atendimentos vs faltas por profissional.
  - `CriptografarDadosPacientes` (`pacientes:criptografar`): comando idempotente mantido para migração de registros não cifrados.

---

## 4. Fluxo de requisição e fluxos assíncronos

### 4.1. Fluxo de requisição autenticada (Painel Web e API v1)

1. O cliente (navegador da clínica ou app do paciente) envia requisição HTTP/HTTPS ao Load Balancer / Nginx.
2. O Laravel executa os middlewares globais (`TrustProxies` confiando em proxies `*`, `HandleCors`, `TrimStrings`, etc.).
3. **No Painel Web (`routes/web.php`):**
   - `StartSession` carrega a sessão do Redis (`SESSION_DRIVER=redis`, cookie `horalis_session`).
   - `Authenticate` valida o usuário `App\Models\User`.
   - `IdentificarTenant` (`tenant`) carrega `Tenant` via `$request->user()->tenant_id` e popula `TenantContext`.
4. **Na API v1 (`routes/api.php`):**
   - `ThrottleRequests` aplica limite de 60 req/min por `user_id` ou IP (usando Redis).
   - No login (`POST /api/v1/auth/token`), `AuthController` localiza o `Tenant` pelo campo `clinica` (slug), define `TenantContext`, valida credenciais em `Paciente` e emite token Sanctum.
   - Nas rotas protegidas, `auth:sanctum` autentica o `Paciente` via `personal_access_tokens` no PostgreSQL e em seguida `IdentificarTenant` (`tenant`) define `TenantContext` a partir de `$request->user()->tenant_id` ([ADR-007](adrs/ADR-007-autenticacao-api-com-laravel-sanctum.md), [ADR-012](adrs/ADR-012-unificacao-multi-tenant-em-schema-unico-com-tenant-id.md)).
5. O controller consulta/persiste models Eloquent com `TenantScope` ativo; na criação de agendamento pela API (`Api\V1\AgendamentoController::store`), abre transação com `lockForUpdate()` na linha do profissional, valida conflito e janela via `Disponibilidade`, cria o novo agendamento e (se `reagendar_de` estiver presente) cancela o anterior atomicamente.

### 4.2. Fluxo de upload e download de anexos (S3)

1. **Upload (`POST /agendamentos/{id}/anexos`):** `AnexoController::store` valida tamanho/MIME (`pdf,jpg,jpeg,png,txt`, até 10 MB) e delega a `ArmazenamentoAnexos::guardar()`, que envia o objeto ao bucket S3 com `ContentType` e cria o registro em `anexos`.
2. **Download (`GET /anexos/{id}`):** `AnexoController::show` busca o `Anexo` (filtrado por `TenantScope`), gera uma URL pré-assinada válida por 10 minutos via `ArmazenamentoAnexos::urlTemporaria()` e responde com redirect `302` direto para o S3 ([ADR-009](adrs/ADR-009-armazenamento-de-anexos-no-s3-com-url-pre-assinada.md)).

### 4.3. Fluxo assíncrono de lembretes

1. O contêiner `scheduler` dispara `lembretes:enfileirar` a cada 10 minutos (`withoutOverlapping()`).
2. O comando itera os tenants, busca agendamentos `agendado` ou `confirmado` sem `lembrete_enviado_em` nas próximas 24 horas (no timezone do tenant) e cria trava no Redis (`Cache::add`) por 1 hora antes de enfileirar `EnviarLembreteAgendamento` na fila `notificacoes` ([ADR-004](adrs/ADR-004-processamento-assincrono-de-lembretes-com-redis.md)).
3. O contêiner `worker` consome o job (`tries=3`, `timeout=60`, job `timeout=30`, `backoff=[30, 120, 300]`), carrega o agendamento e delega o envio a `CanalComFallback`:
   - Tenta `WhatsAppCloud` (`graph.facebook.com/v18.0/{phone_number_id}/messages`) se `paciente.aceita_whatsapp == true` e houver telefone válido;
   - Em caso de ausência de opt-in ou erro HTTP/timeout, registra `Log::warning` e faz fallback para `SmsTwilio` (`api.twilio.com`);
   - Se ambos falharem, lança `FalhaNoEnvioDoLembrete` para retentativa (ou registro em `failed_jobs` após 3 tentativas).
4. Em caso de sucesso, grava `lembrete_enviado_em = now()` ([ADR-013](adrs/ADR-013-whatsapp-cloud-api-principal-com-fallback-sms.md)).

---

## 5. Modelo de dados

Todas as tabelas residem no schema `public` do PostgreSQL ([ADR-012](adrs/ADR-012-unificacao-multi-tenant-em-schema-unico-com-tenant-id.md)). As tabelas de domínio possuem chave estrangeira `tenant_id -> tenants.id` indexada:

| Tabela | Principais colunas e observações |
|---|---|
| `tenants` | `id`, `nome`, `slug` (unique), `timezone` (default `America/Sao_Paulo`) |
| `users` | `id`, `tenant_id` (index), `name`, `email` (unique), `password` (hashed), `papel` (`admin`, `recepcao`, `profissional`), `remember_token` |
| `profissionais` | `id`, `tenant_id` (index), `nome`, `especialidade`, `registro`, `email`, `ativo` |
| `servicos` | `id`, `tenant_id` (index), `nome`, `duracao_minutos` |
| `disponibilidades` | `id`, `tenant_id` (index), `profissional_id` (cascade), `dia_semana`, `hora_inicio`, `hora_fim` |
| `bloqueios` | `id`, `tenant_id` (index), `profissional_id` (nullable, cascade), `data`, `data_fim` (nullable), `motivo` |
| `pacientes` | `id`, `tenant_id`, `nome`, `cpf` (`text`, **criptografado**), `cpf_hash` (`varchar(64)`, index HMAC-SHA256), `telefone`, `email` (`unique(tenant_id, email)`), `data_nascimento`, `senha` (nullable, hashed), `aceita_whatsapp` (boolean), `remember_token` |
| `agendamentos` | `id`, `tenant_id` (index), `paciente_id`, `profissional_id`, `servico_id`, `inicio`, `fim`, `status` (`agendado`, `confirmado`, `cancelado`, `faltou`, `realizado`), `notas_clinicas` (`text`, **criptografado**), `link_teleconsulta`, `convenio` (index), `lembrete_enviado_em`; index `(profissional_id, inicio)` |
| `anexos` | `id`, `tenant_id` (index), `agendamento_id` (cascade), `caminho` (chave no S3), `nome_original`, `tipo`, `tamanho` |
| `lista_espera` | `id`, `tenant_id`, `paciente_id`, `profissional_id` (nullable), `servico_id` (nullable), `data_desejada`, `observacao`, `avisado_em`; index `(tenant_id, data_desejada)` |
| `personal_access_tokens` | Tabela padrão do Sanctum (`tokenable_type`/`tokenable_id` polimórfico para `Paciente`, `token` SHA-256 unique, `abilities`, `last_used_at`, `expires_at`) |
| `failed_jobs` e `password_resets` | Tabelas de infraestrutura do Laravel (`uuid` unique em `failed_jobs`) |

---

## 6. Interfaces públicas

### 6.1. Rotas Web (`routes/web.php`)

- **Públicas:** `GET /health` (retorna `200 {"status": "ok"}`), `GET /login`, `POST /login` (middleware `guest`), `POST /logout` (middleware `auth`).
- **Autenticadas (`auth`, `tenant`, sessão via cookie):**
  - `GET /` (redireciona para `/agenda`)
  - `GET /agenda` (filtros `data`, `profissional_id`)
  - `GET /agendamentos/novo`, `POST /agendamentos`, `PATCH /agendamentos/{id}/status`
  - `POST /agendamentos/{id}/anexos`, `GET /anexos/{id}`
  - `GET /pacientes`, `GET /pacientes/busca` (por CPF), `GET /pacientes/{id}`, `POST /pacientes`
  - `GET /profissionais`, `GET /lista-espera`

### 6.2. API REST v1 (`routes/api.php`, prefixo `/api/v1`, [ADR-006](adrs/ADR-006-api-rest-versionada-no-monolito.md))

| Método e Rota | Autenticação | Finalidade |
|---|---|---|
| `POST /api/v1/auth/token` | Pública | Autentica paciente (`email`, `senha`, `clinica` slug, `dispositivo`) e retorna token Bearer Sanctum (`201`) ou `422` |
| `GET /api/v1/horarios` | `auth:sanctum` + `tenant` | Lista horários livres futuros (`profissional_id`, `servico_id`, `data >= hoje` no fuso da clínica) |
| `GET /api/v1/agendamentos` | `auth:sanctum` + `tenant` | Lista paginada (`20`/página) dos agendamentos do paciente via `AgendamentoResource` |
| `POST /api/v1/agendamentos` | `auth:sanctum` + `tenant` | Cria agendamento ou reagenda (`reagendar_de`). Retorna `201`, `409` (conflito) ou `422` (fora da disponibilidade) |
| `DELETE /api/v1/agendamentos/{id}` | `auth:sanctum` + `tenant` | Cancela agendamento do paciente autenticado (`204`; `404` se não pertencer ao paciente/tenant) |

### 6.3. Interface CLI (Artisan)

- `php artisan lembretes:enfileirar`: enfileiramento periódico de lembretes (executado pelo `scheduler`).
- `php artisan relatorios:faltas {clinica} {--mes=}`: relatório tabular de taxa de faltas por profissional.
- `php artisan pacientes:criptografar`: rotina idempotente de migração de criptografia de `cpf` e `notas_clinicas`.

---

## 7. Escalabilidade

- **Camada web stateless:** Sessões no Redis ([ADR-010](adrs/ADR-010-externalizacao-de-sessoes-no-redis.md)) e anexos no S3 ([ADR-009](adrs/ADR-009-armazenamento-de-anexos-no-s3-com-url-pre-assinada.md)) permitem escalar horizontalmente os contêineres `app` atrás do Load Balancer ([ADR-008](adrs/ADR-008-migracao-para-aws-multi-instancia-e-scheduler-dedicado.md)), respeitando o `TrustProxies = '*'`.
- **Assincronismo:** O disparo de notificações externas (Meta WhatsApp / Twilio) roda fora do ciclo HTTP e fora do `scheduler`, permitindo aumentar paralelismo via réplicas do `worker` na fila `notificacoes` ([ADR-004](adrs/ADR-004-processamento-assincrono-de-lembretes-com-redis.md)).
- **Banco e busca:** A unificação em schema único ([ADR-012](adrs/ADR-012-unificacao-multi-tenant-em-schema-unico-com-tenant-id.md)) resolveu o gargalo de O(N) em deploys e reduziu metadados/conexões no RDS; contudo, todas as clínicas ainda compartilham uma única instância PostgreSQL e a busca de pacientes por nome é executada diretamente no banco via `ilike`.

---

## 8. Segurança

- **Isolamento multi-tenant lógico:** `IdentificarTenant` + `BelongsToTenant` + `TenantScope` garantem filtragem automática por `tenant_id` nos models Eloquent para painel web e API ([ADR-012](adrs/ADR-012-unificacao-multi-tenant-em-schema-unico-com-tenant-id.md)), cobertos por testes em `IsolamentoEntreClinicasTest`.
- **Proteção de dados sensíveis (LGPD):** `pacientes.cpf` e `agendamentos.notas_clinicas` são cifrados em nível de aplicação com AES-256-CBC (`encrypted` + `APP_KEY`), e a busca por CPF usa HMAC-SHA256 (`HashCpf` + `CPF_HASH_KEY`) segregado do banco ([ADR-011](adrs/ADR-011-criptografia-em-campo-e-hash-hmac-para-cpf.md)). Campos sensíveis permanecem ocultos na serialização (`$hidden` em `Paciente`, `AgendamentoResource` não expõe `notas_clinicas`).
- **Autenticação e controle de acesso:**
  - Equipe da clínica via sessão HTTP-only/SameSite=lax com proteção CSRF (`VerifyCsrfToken`) e senhas com hash (`hashed`).
  - Pacientes via tokens opacos Sanctum revogáveis por dispositivo ([ADR-007](adrs/ADR-007-autenticacao-api-com-laravel-sanctum.md)), com rate limiting de 60 req/min em `/api/*`.
- **Anexos privados:** Bucket S3 fechado a acesso público e download exclusivo por URL pré-assinada de 10 minutos gerada somente após verificação de autenticação e tenant ([ADR-009](adrs/ADR-009-armazenamento-de-anexos-no-s3-com-url-pre-assinada.md)).

---

## 9. Observabilidade

- **Rastreamento de erros:** Sentry (`sentry/sentry-laravel ^4.1`) integrado em `App\Exceptions\Handler`, com `send_default_pii` e `sql_bindings` desabilitados por padrão em `config/sentry.php` ([ADR-003](adrs/ADR-003-rastreamento-de-erros-com-sentry.md)).
- **Logs de aplicação:** `LOG_CHANNEL=stderr` como padrão no `.env.example` para coleta pelos contêineres; inclui registros de mudança de status de agendamento (`RegistrarMudancaDeStatus`), avisos de lista de espera (`AvisarListaEspera`) e falhas parciais de canal (`Log::warning` em `CanalComFallback`).
- **Saúde e falhas assíncronas:** Rota `GET /health` (e healthcheck `/tmp/horalis-pronto` no Compose), além da tabela `failed_jobs` (`database-uuids`) para inspeção e reprocessamento (`queue:retry`) de lembretes que esgotaram tentativas.

---

## 10. Riscos identificados no estado atual

Os riscos abaixo foram verificados diretamente no código vigente (`HEAD`):

1. **Condição de corrida no agendamento pelo painel web:** Enquanto `Api\V1\AgendamentoController::store` usa `DB::transaction` e `Profissional::lockForUpdate()`, o `AgendamentoController::store` do painel Blade apenas checa `$disponibilidade->conflita(...)` antes de `Agendamento::create(...)`, sem transação nem lock — permitindo sobreposição de horários em submissões concorrentes ou conflito simultâneo entre recepção e app.
2. **Ausência de autorização por papel (`papel`) nas rotas do painel web:** `User` define `PAPEL_ADMIN`, `PAPEL_RECEPCAO` e `PAPEL_PROFISSIONAL` (e `ehAdmin()`), mas nenhuma rota ou controller em `routes/web.php` verifica papéis (exceto `auth` + `tenant`). Qualquer usuário autenticado da clínica acessa todas as telas, inclusive notas clínicas e cadastro de pacientes.
3. **Risco de vazamento se `TenantScope` for contornado:** Como o isolamento físico por schema foi removido ([ADR-012](adrs/ADR-012-unificacao-multi-tenant-em-schema-unico-com-tenant-id.md)), qualquer consulta futura usando `DB::table`, SQL cru ou `withoutGlobalScopes()` sem `where('tenant_id', ...)` expõe dados entre clínicas. Além disso, `EnfileirarLembretes` itera todos os tenants sequencialmente fora de `TenantContext` e dispara `EnviarLembreteAgendamento` carregando relações sem escopo HTTP ativo.
4. **Ponto único de falha e acoplamento no Redis:** Filas (`notificacoes`), travas de deduplicação (`Cache::add`), rate limit da API e sessões web (`SESSION_DRIVER=redis`) compartilham o mesmo servidor Redis (`config/database.php` usa `default` DB 0 para filas/sessão e `cache` DB 1, sem `SESSION_CONNECTION` dedicada). Uma reinicialização ou falha do Redis derruba simultaneamente sessões ativas e processamento de filas.
5. **Ausência de notificação real na lista de espera:** O listener `AvisarListaEspera` marca `avisado_em = now()` e grava apenas `Log::info(...)`, sem disparar e-mail, WhatsApp ou SMS para o paciente aguardando vaga.
6. **Dados estáticos de feriados desatualizados e falta de política de rotação de chaves:** `config/feriados.php` contém feriados móveis listados apenas para 2019 e 2020 (`2019-03-05` a `2020-06-11`), tornando a verificação de feriados móveis obsoleta nos anos seguintes. Adicionalmente, não há mecanismo automatizado ou procedimento documentado para rotação de `APP_KEY` (cifra `cpf` e `notas_clinicas`) e `CPF_HASH_KEY` (alterar `CPF_HASH_KEY` invalida todas as buscas por CPF sem reprocessar `cpf_hash`), e o comando `pacientes:criptografar` permanece exposto no código.
7. **Token Sanctum sem expiração configurada e ausência de endpoint de logout/revogação na API:** `config/sanctum.php` define `'expiration' => null` e `routes/api.php` não expõe rota para o paciente revogar tokens ao sair ou trocar de aparelho; além disso, `PacienteController` e API permitem busca por `email`, mas `AuthController` valida login por `email` sem índice/validação adicional caso um paciente seja cadastrado sem e-mail no painel.
8. **Saúde superficial em `/health`:** `GET /health` retorna `{"status": "ok"}` estaticamente sem testar conectividade com PostgreSQL ou Redis.
