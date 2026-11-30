# ADR-013: Busca textual de pacientes com Laravel Scout e Meilisearch

- **Status:** Rejected
- **Date:** 2023-06-06
- **Relates to:** [ADR-001: Monólito Laravel com renderização server-side em Blade](ADR-001-monolito-laravel-com-blade.md)

## Contexto

Em maio de 2023, clínicas maiores relataram dificuldade na busca de pacientes pelo painel quando a recepção digitava nomes sem acento ou com pequenos erros de digitação (por exemplo, "Joao Sauza" em vez de "João Souza"), uma vez que a listagem usava apenas `ilike '%...%'` diretamente no PostgreSQL. Em 2023-05-09, Marcos Teixeira e Thiago Fonseca propuseram um teste (PoC) de duas semanas com Laravel Scout + Meilisearch para avaliar se a melhoria de busca justificava o novo componente.

## Opções consideradas

1. **Laravel Scout com Meilisearch como serviço externo de indexação:** Tolerância a erros de digitação e acentuação, com sincronização via trait `Searchable` no model `Paciente` (filtrando por `tenant_id`), container `meilisearch` no ambiente e reindexação via Artisan.
2. **Manter a busca existente no PostgreSQL (`ilike`) com possibilidade de evolução futura no próprio banco:** Sem custo operacional adicional, mantendo todos os dados de pacientes apenas no RDS já existente.

## Decisão

**Rejeitar** a adoção definitiva de Laravel Scout + Meilisearch após o período de teste de duas semanas e reverter integralmente a PoC da branch `main` em 2023-06-06, mantendo a busca por nome no PostgreSQL (`PacienteController::index`).

## Consequências

### Positivas

- Evitou manter mais um serviço stateful em produção (índice separado, reindexação após falhas/reinicializações, backup, monitoramento e alertas).
- Durante o próprio teste em 2023-05-24, o Meilisearch reiniciou de madrugada e perdeu atualizações do índice da clínica Serra Azul (pacientes novos deixaram de aparecer até reindexação manual); a reversão eliminou esse vetor de inconsistência.
- Manteve a arquitetura enxuta, considerando que a maior clínica tinha cerca de 30 mil pacientes e a busca no banco atendia o volume atual.

### Negativas

- A busca por nome no painel continua sensível a acentuação e erros de digitação (`ilike`), dependendo de eventual evolução futura no próprio PostgreSQL (como `unaccent`/trigramas) caso volte a ser prioridade.

## Evidências

- **Commits:**
  - `a08461fc0cb50af41cc54b34c174871369376799` (2023-05-16) — PoC do `laravel/scout` no model `Paciente` e `config/scout.php`.
  - `0494bd3dd45e5b63bbc1907479ce7c6f4a39c626` (2023-05-16) — adiciona serviço `meilisearch` no `docker-compose.yml`.
  - `8629f57bfac93805951caaa655e00a959f5058b8` (2023-05-18) — ativa `Paciente::search(...)` no `PacienteController`.
  - `a9de541185860b5e164fdb14b2c329185673d6e7` (2023-06-06) — `Revert "feat: indexa pacientes no meilisearch"`.
  - `307e5646c83b09b9c5473f5ad69b03268945080b` (2023-06-06) — `Revert "chore: meilisearch no compose"`.
  - `c99efbbac1a1724a64b197d73d141070b8cf849b` (2023-06-06) — `Revert "feat: busca de pacientes com scout (poc)"`.
- **Arquivos:**
  - `app/Http/Controllers/PacienteController.php`
  - `app/Models/Paciente.php`
  - `composer.json`
  - `docker-compose.yml`
- **Rastros:**
  - `contexto/slack/geral.md` (mensagens de 2023-05-09, 2023-05-18, 2023-05-24, 2023-06-06 e 2023-06-07).
