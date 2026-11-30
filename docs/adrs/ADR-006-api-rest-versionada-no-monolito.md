# ADR-006: API REST versionada na URL (`/api/v1`) dentro do monólito

- **Status:** Accepted
- **Date:** 2021-02-17
- **Relates to:** [ADR-001: Monólito Laravel com renderização server-side em Blade](ADR-001-monolito-laravel-com-blade.md), [ADR-007: Autenticação da API com tokens opacos via Laravel Sanctum](ADR-007-autenticacao-api-com-laravel-sanctum.md)

## Contexto

Em fevereiro de 2021, a Horalis definiu o escopo do aplicativo mobile do paciente (consultar horários livres, agendar, listar agendamentos e cancelar). Até então, toda a aplicação entregava apenas HTML server-side via Blade. Como aplicativos publicados em lojas (App Store / Google Play) não permitem atualização forçada imediata e pacientes permanecem meses em versões antigas, era necessário expor uma API com contrato estável e versionado.

No documento `docs/ARQUITETURA.md` (julho de 2019), a seção "Próximos passos" havia projetado um app em React Native consumindo uma **API GraphQL** e a separação da agenda em um **microsserviço** em 2020. Contudo, nenhuma dessas duas direções foi seguida quando a API foi construída em 2021.

## Opções consideradas

1. **API REST no mesmo monólito com versão na URL (`/api/v1/...`):** Mantém um único deploy e base de código em `routes/api.php`, permite evoluir contratos sem quebrar clientes antigos (mantendo `v1` viva caso surja `/api/v2`) e facilita visualização em logs e roteamento.
2. **Versionamento por cabeçalho HTTP (Accept/Header customizado):** Levantada como alternativa mais "purista", mas descartada por tornar o roteamento e a inspeção em logs menos evidentes que o prefixo na URL.
3. **API GraphQL e/ou microsserviço separado de agenda (previstos em `docs/ARQUITETURA.md`):** **Needs Input:** Os rastros em `contexto/` de 2021 já partem diretamente da proposta REST no monólito e não registram o porquê de GraphQL e a extração de um microsserviço terem sido abandonados.

## Decisão

Construir a API do aplicativo do paciente dentro do próprio monólito Laravel (`routes/api.php`), seguindo estilo REST JSON (`AgendamentoResource`) com versionamento explícito na URL sob o prefixo `/api/v1`.

## Consequências

### Positivas

- Reaproveitamento imediato dos models, validações, regras de negócio e infraestrutura de deploy do monólito, entrando em produção em cerca de cinco semanas (2021-03-24).
- Estabilidade de contrato preservada ao longo dos anos: em 2023-08-01, o app 3.0 continuava consumindo `/api/v1` sem necessidade de criar `v2`.
- Rastreabilidade imediata de versão em logs de acesso, proxies e rotas.

### Negativas

- Como o painel Blade e a API passaram a coexistir no mesmo monólito, regras de disponibilidade e conflito de horários acabaram duplicadas entre controllers web e da API até serem consolidadas em `App\Agenda\Disponibilidade` em 2025.
- Exige disciplina retrocompatível para evoluir `/api/v1` (como a adição opcional de `convenio` e `reagendar_de`) sem quebrar versões antigas do app.

## Evidências

- **Commits:**
  - `c1f87bc663c37552fe840188153a5a9cd3dc9d40` (2021-03-09) — endpoint `/api/v1/horarios`.
  - `5d1b376bcff091eec242a19917bb923bbaf79abc` (2021-03-11) — endpoints `/api/v1/agendamentos` (GET/POST).
  - `b2673615d8f79e10ff325c6a73d3fc7eaaf36fd3` (2021-03-17) — cancelamento via `DELETE /api/v1/agendamentos/{id}`.
  - `09c6423ee6b32f314f6cbb2fd7a0602098658122` (2024-01-16) — reagendamento retrocompatível via `reagendar_de`.
- **Arquivos:**
  - `routes/api.php`
  - `app/Http/Controllers/Api/V1/HorarioController.php`
  - `app/Http/Controllers/Api/V1/AgendamentoController.php`
  - `app/Http/Resources/AgendamentoResource.php`
- **Rastros:**
  - `contexto/slack/arquitetura.md` (discussão de 2021-02-17, lançamento em 2021-03-24 e registro do app 3.0 em 2023-08-01).
  - `docs/ARQUITETURA.md` (seção "Próximos passos", que previa GraphQL e microsserviço).
