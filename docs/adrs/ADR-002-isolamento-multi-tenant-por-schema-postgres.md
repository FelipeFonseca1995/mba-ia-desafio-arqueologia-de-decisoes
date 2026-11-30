# ADR-002: Isolamento multi-tenant por schema PostgreSQL por clínica

- **Status:** Superseded
- **Date:** 2019-04-02
- **Superseded by:** [ADR-012: Unificação multi-tenant em schema único com `tenant_id`](ADR-012-unificacao-multi-tenant-em-schema-unico-com-tenant-id.md)

## Contexto

Na concepção do sistema, a Horalis armazenaria dados pessoais e de saúde de pacientes de múltiplas clínicas no mesmo produto SaaS. Na reunião de kickoff de 2019-04-02, a CEO Helena Duarte trouxe a orientação do advogado da empresa (Dr. Otávio) sobre a LGPD: por se tratarem de dados sensíveis de saúde, os registros de cada clínica deveriam ficar isolados da forma mais forte viável, evitando que um bug ou filtro esquecido numa consulta expusesse pacientes de uma clínica para outra.

O banco escolhido e já configurado no ambiente inicial era o PostgreSQL.

## Opções consideradas

1. **Um schema PostgreSQL por clínica (`clinica_<slug>`):** O schema `public` mantém apenas `tenants` e `users`, enquanto cada clínica recebe seu próprio schema com as tabelas de domínio (`profissionais`, `servicos`, `disponibilidades`, `bloqueios`, `pacientes`, `agendamentos`, `anexos`). Um middleware ajusta o `search_path` da conexão conforme o usuário autenticado.
2. **Banco/schema único com coluna `clinica_id` e filtro nas consultas:** Mais simples de migrar, porém descartada naquele momento pelo risco de vazamento entre clínicas caso qualquer consulta omitisse o filtro pela coluna de clínica.

## Decisão

Adotar isolamento físico por schema no PostgreSQL (`clinica_<slug>`), separando as migrations das tabelas de clínica em `database/migrations/tenant`, aplicando o `search_path` no middleware `DefinirSchemaTenant` e gerenciando criação e migração dos schemas via comandos Artisan (`tenants:criar` e `tenants:migrate`).

## Consequências

### Positivas

- Isolamento forte no nível do banco de dados: uma consulta sem filtro explícito de clínica não acessava dados de outro tenant.
- Atendeu à recomendação jurídica de proteção para o lançamento com as clínicas parceiras.

### Negativas

- Exigiu infraestrutura customizada para provisionar schemas (`tenants:criar`) e aplicar migrations em lote (`tenants:migrate`), além de cuidado contínuo para não colocar migrations de clínica na pasta padrão.
- O tempo de execução do `tenants:migrate` crescia linearmente com o número de clínicas. Em 2022-04-12, com 380 schemas, uma migration levou cerca de 5h30 e causou indisponibilidade generalizada por estado misto entre código novo e schemas ainda não migrados, motivando a substituição deste modelo.

## Evidências

- **Commits:**
  - `3b304c1a01f4dba5675b32b48d00447244bb0ad6` (2019-05-06) — início da estrutura de tenancy e tabela `tenants`.
  - `7a4da6ad5a62eb8a38caf923518d32ca734cfd84` (2019-05-08) — migrations de tenant separadas e `search_path` no middleware `DefinirSchemaTenant`.
  - `797ec444b306458bb6173a1cbd97143ba98c6a5b` (2019-05-10) — comando `tenants:migrate`.
  - `47031f49b5fb8c2cf8b915da8a0f3ad6a994fb21` (2019-05-17) — comando `tenants:criar`.
  - `827b1b71a4f067c7df7db0d2d6683b90d9a07422` (2022-06-28) — remoção do isolamento por schema por clínica.
- **Arquivos:**
  - `app/Http/Middleware/DefinirSchemaTenant.php` (histórico; removido em 2022-06-28)
  - `app/Tenancy/GerenciadorSchemas.php` (histórico; removido em 2022-06-28)
  - `app/Console/Commands/TenantsMigrate.php` (histórico; removido em 2022-06-28)
  - `database/migrations/2019_05_06_140000_create_tenants_table.php`
- **Rastros:**
  - `contexto/atas/2019-04-02-kickoff-tecnico.md` (seção 3).
  - `docs/ARQUITETURA.md` (seção "Banco de dados e clínicas").
  - `docs/postmortems/2022-04-12-deploy-travado.md` (evidência do limite operacional que levou à substituição).
