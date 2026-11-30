# ADR-003: Rastreamento de erros e exceções com Sentry

- **Status:** Accepted
- **Date:** 2019-09-10
- **Relates to:** [ADR-001: Monólito Laravel com renderização server-side em Blade](ADR-001-monolito-laravel-com-blade.md)

## Contexto

Após a entrada em produção em julho de 2019 e a configuração inicial de log diário em agosto de 2019 (`abd9fdd7917de0ea5ec16cd823e33fa7578395af`), a aplicação passou a precisar de visibilidade centralizada sobre exceções ocorridas em produção. Em setembro de 2019, foi integrado o SDK oficial `sentry/sentry-laravel` no manipulador global de exceções do Laravel.

**Needs Input:** Os rastros preservados em `contexto/` e `docs/` não registram o contexto de discussão que levou à adoção do Sentry (por exemplo, quais incidentes ou limitações do log em arquivo motivaram a entrada da ferramenta em setembro de 2019).

## Opções consideradas

1. **Sentry (`sentry/sentry-laravel`):** Serviço externo de monitoramento e agrupamento de exceções com breadcrumbs de logs, SQL e filas.
2. **Needs Input:** As fontes não registram se alternativas como Bugsnag, Rollbar, Flare ou consulta direta a logs centralizados foram avaliadas antes da escolha do Sentry.

## Decisão

Integrar o Sentry como plataforma de rastreamento de erros não tratados na aplicação Laravel via `sentry/sentry-laravel`, reportando exceções a partir de `App\Exceptions\Handler` e mantendo a configuração em `config/sentry.php` (posteriormente atualizada para a versão 4 do SDK em 2024).

## Consequências

### Positivas

- Detecção rápida e agrupamento de erros em produção: no incidente de 2022-04-12, o Sentry alertou em dois minutos e agrupou as falhas de coluna inexistente, permitindo diagnóstico imediato; também foi usado como indicador de normalização pós-migração em 2022-06-27.
- Captura unificada de exceções tanto nas requisições HTTP quanto nos jobs em fila (`queue_info` e `queue_job_transactions`).

### Negativas

- Dependência de serviço SaaS externo, com risco de envio acidental de dados sensíveis caso opções como `send_default_pii` ou `sql_bindings` sejam habilitadas indevidamente (hoje mantidas como `false` por padrão em `config/sentry.php`).
- Necessidade de gerenciar alertas para evitar ruído ou atraso de percepção (no postmortem de 2022-04-12 foi preciso criar regra específica para mais de 500 eventos em 5 minutos).

## Evidências

- **Commits:**
  - `2bc64ae064287f55df5d36950b667cfa4c472758` (2019-09-10) — adiciona `sentry/sentry-laravel`, `config/sentry.php` e integração em `app/Exceptions/Handler.php`.
  - `4e03756aaef1151205a80cb854ceeb0b8fbffeeb` (2024-09-24) — atualização para `sentry/sentry-laravel` 4.
- **Arquivos:**
  - `app/Exceptions/Handler.php`
  - `config/sentry.php`
  - `composer.json`
  - `.env.example`
- **Rastros:**
  - `docs/postmortems/2022-04-12-deploy-travado.md` (uso do Sentry na detecção e ação de alerta).
  - `contexto/slack/arquitetura.md` (mensagens de 2022-04-12 e 2022-06-27 confirmando o uso em produção).
