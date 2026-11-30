# ADR-010: Externalização de sessões web no Redis

- **Status:** Accepted
- **Date:** 2021-08-17
- **Depends on:** [ADR-008: Migração da VPS única para infraestrutura AWS multi-instância](ADR-008-migracao-para-aws-multi-instancia-e-scheduler-dedicado.md)
- **Relates to:** [ADR-004: Processamento assíncrono de lembretes com filas no Redis e worker dedicado](ADR-004-processamento-assincrono-de-lembretes-com-redis.md)

## Contexto

Até agosto de 2021, as sessões de login do painel web ficavam armazenadas no sistema de arquivos local (`SESSION_DRIVER=file`, em `storage/framework/sessions`). Quando a segunda instância da aplicação foi ligada atrás do load balancer em 2021-08-09, usuários passaram a ser deslogados aleatoriamente sempre que uma requisição era roteada para a outra instância.

Como o ambiente já possuía Redis gerenciado no ElastiCache (introduzido originalmente para filas em 2020 e migrado para AWS em 2021), o time decidiu mover o armazenamento de sessões para o Redis junto com a migração de anexos.

## Opções consideradas

1. **Sessões no Redis (`SESSION_DRIVER=redis`):** Reutiliza o ElastiCache já provisionado em produção, sem alterar infraestrutura nem schema de banco, tornando as instâncias web stateless.
2. **Needs Input:** As fontes registram apenas o diagnóstico do problema e a decisão imediata por `SESSION_DRIVER=redis`; não há registro de avaliação de alternativas como *sticky sessions* no load balancer, driver `database` ou driver `cookie`.

## Decisão

Alterar o driver padrão de sessão e cache da aplicação para Redis (`SESSION_DRIVER=redis`, `CACHE_DRIVER=redis`), compartilhando o estado de sessão entre todas as instâncias web atrás do balanceador de carga.

## Consequências

### Positivas

- Tornou os contêineres `app` completamente stateless no que diz respeito à autenticação web, permitindo escalar horizontalmente atrás do load balancer sem perda de sessão.
- Reaproveitou infraestrutura já existente (ElastiCache em produção e serviço `redis` no Compose) com mudança mínima de configuração.

### Negativas

- Aumentou a criticidade do Redis: uma indisponibilidade ou reinicialização sem persistência do Redis derruba todas as sessões ativas do painel web, além de afetar filas e travas de cache.
- **Needs Input:** Não há registro nas fontes sobre isolamento de chaves ou bancos lógicos separados entre sessão, cache e filas no Redis em produção (em `config/database.php`, `default` usa DB 0 e `cache` usa DB 1, enquanto `config/session.php` usa `SESSION_CONNECTION=null`).

## Evidências

- **Commits:**
  - `4e96d46f731cf5273a2774d0e6f9f52b987d6af6` (2021-08-17) — altera `SESSION_DRIVER` e `CACHE_DRIVER` para `redis` em `config/session.php`, `config/cache.php` e `.env.example`.
- **Arquivos:**
  - `config/session.php`
  - `config/cache.php`
  - `config/database.php`
  - `.env.example`
- **Rastros:**
  - `contexto/slack/arquitetura.md` (mensagens de 2021-08-10 e 2021-08-18).
