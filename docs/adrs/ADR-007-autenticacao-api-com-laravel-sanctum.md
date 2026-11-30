# ADR-007: Autenticação da API do paciente com tokens opacos via Laravel Sanctum

- **Status:** Accepted
- **Date:** 2021-02-17
- **Depends on:** [ADR-006: API REST versionada na URL (`/api/v1`) dentro do monólito](ADR-006-api-rest-versionada-no-monolito.md)

## Contexto

Com a criação da API `/api/v1` para o aplicativo mobile do paciente, tornou-se necessário autenticar pacientes de forma independente da sessão web baseada em cookies usada pela equipe da clínica no painel Blade. Um requisito crítico levantado na discussão técnica de 2021-02-17 era a capacidade de revogar acesso imediatamente caso o paciente perdesse o celular ou fosse bloqueado pela clínica.

## Opções consideradas

1. **Tokens opacos persistidos em banco via Laravel Sanctum (`personal_access_tokens`):** Pacote oficial do ecossistema Laravel; emite um token por dispositivo e permite revogação imediata removendo o registro da tabela.
2. **JWT stateless (`tymon/jwt-auth`) com blacklist em cache ou tokens curtos com refresh:** Inicialmente proposta por familiaridade prévia da desenvolvedora, mas descartada porque exigiría manter estado adicional (blacklist em cache ou fluxo de refresh tokens) para suportar revogação imediata, "reinventando sessão em cima de JWT", além de adicionar dependência de terceiros.

## Decisão

Adotar `laravel/sanctum` para emitir tokens pessoais opacos por dispositivo no endpoint `POST /api/v1/auth/token`, autenticando o model `App\Models\Paciente` (com coluna `senha` adicionada em `pacientes`) e protegendo as rotas `/api/v1/*` com o middleware `auth:sanctum`.

## Consequências

### Positivas

- Revogação simples e imediata de acesso por dispositivo mediante exclusão do registro em `personal_access_tokens`.
- Elimina dependência de biblioteca externa de JWT e integra-se nativamente aos guards e testes do Laravel (`Sanctum::actingAs`).

### Negativas

- Toda requisição autenticada da API exige consulta ao banco de dados para validar o token em `personal_access_tokens` (estado compartilhado no PostgreSQL).
- No modelo multi-tenant original por schema (ADR-002), exigiu que o cliente informasse o cabeçalho `X-Clinica` antes da autenticação para ajustar o `search_path` (contorno removido posteriormente na unificação para schema único, em `9356b121db7b7a40b395f9a8108f1ccced9e6bb0`).
- Durante a unificação de schemas em junho de 2022, os tokens existentes não foram copiados entre schemas, forçando os pacientes a realizarem novo login no app.

## Evidências

- **Commits:**
  - `4381c6bdf5612e4cd1f7d14a301e9133456816bc` (2021-03-02) — instalação de `laravel/sanctum`, `config/sanctum.php` e migration `personal_access_tokens`.
  - `e75f6080ff8b83a1ecdb9754a02260f4eaa3c467` (2021-03-04) — `AuthController`, `HasApiTokens` e coluna `senha` em `pacientes`.
  - `9356b121db7b7a40b395f9a8108f1ccced9e6bb0` (2022-07-12) — remoção do header `X-Clinica`, passando a identificar o tenant pelo dono do token.
- **Arquivos:**
  - `config/sanctum.php`
  - `app/Http/Controllers/Api/V1/AuthController.php`
  - `app/Models/Paciente.php`
  - `routes/api.php`
  - `database/migrations/2019_12_14_000001_create_personal_access_tokens_table.php`
- **Rastros:**
  - `contexto/slack/arquitetura.md` (discussão de 2021-02-17 e 2021-02-18).
