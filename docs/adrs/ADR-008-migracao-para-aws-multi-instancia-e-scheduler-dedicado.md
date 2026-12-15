# ADR-008: Migração da VPS única para infraestrutura AWS multi-instância com scheduler dedicado

- **Status:** Accepted
- **Date:** 2021-06-07
- **Relates to:** [ADR-004: Processamento assíncrono de lembretes com filas no Redis e worker dedicado](ADR-004-processamento-assincrono-de-lembretes-com-redis.md)

## Contexto

Desde o MVP de 2019, todo o Horalis rodava em uma única VPS com `scripts/deploy.sh`, cron do host (`scripts/crontab`) e Supervisor, com PostgreSQL e aplicação no mesmo servidor (`docs/ARQUITETURA.md`). Em 2021-06-07, Rafael Lima registrou no canal `#arquitetura` que a migração da VPS para a AWS (RDS, ElastiCache, aplicação e worker) havia sido concluída na sexta-feira anterior e que a VPS seria desligada em 30/06/2021, acompanhada de commits de adaptação para balanceador de carga (`TrustProxies`, `LOG_CHANNEL=stderr`, `/health`), remoção dos scripts de VPS e contêiner dedicado para o `scheduler`.

**Needs Input:** As fontes não registram o motivo que levou à migração da VPS para a AWS — o único rastro em `contexto/slack/arquitetura.md` (2021-06-07) apenas comunica que a migração terminou, sem informar a motivação. Também não há registro sobre por que a AWS foi escolhida em detrimento de outros provedores de nuvem ou de manter a VPS, nem sobre a orquestração usada em produção (ECS, EKS, EC2 com Docker, etc.).

## Opções consideradas

1. **Infraestrutura na AWS com serviços gerenciados e múltiplas instâncias atrás de Load Balancer:** PostgreSQL no Amazon RDS, Redis no Amazon ElastiCache, duas instâncias da aplicação atrás de balanceador (`TrustProxies = '*'`, logs em `stderr`, rota `/health`), contêiner dedicado para o `worker` e contêiner dedicado para o `scheduler` (`php artisan schedule:work`).
2. **Manter operação em VPS única (`scripts/deploy.sh` + cron do host):** Descartada com a remoção dos scripts de VPS (`cad4e262aea79e3908d6ed40c086e6c8707fd116`). **Needs Input:** Outras opções de nuvem ou topologia eventualmente avaliadas antes de junho de 2021 não constam nos rastros preservados.

## Decisão

Migrar o ambiente de produção da VPS única para a AWS utilizando RDS (PostgreSQL), ElastiCache (Redis), balanceador de carga na frente de múltiplas instâncias da aplicação (com `TrustProxies` configurado para confiar em proxies, logs para `stderr` e endpoint `/health`), removendo o deploy artesanal de VPS e executando o agendamento em um contêiner próprio (`scheduler`) com `php artisan schedule:work`.

## Consequências

### Positivas

- Desacoplou banco de dados (RDS), cache/filas (ElastiCache), `scheduler`, `worker` e instâncias web, permitindo executar múltiplas instâncias da aplicação atrás de um balanceador de carga (confirmado em `2021-08-10` e no postmortem de `2022-04-12`).
- Removeu os scripts locais de operação em VPS (`scripts/deploy.sh`, `scripts/crontab` e `scripts/supervisor/horalis-worker.conf`) em favor do agendamento em contêiner dedicado (`scheduler`) e verificação de saúde via `/health`.

### Negativas

- Ao subir a segunda instância da aplicação em agosto de 2021, dependências implícitas de estado local (anexos em disco e sessões em arquivo) quebraram imediatamente, exigindo migração urgente de anexos para o S3 ([ADR-009](ADR-009-armazenamento-de-anexos-no-s3-com-url-pre-assinada.md)) e sessões para o Redis ([ADR-010](ADR-010-externalizacao-de-sessoes-no-redis.md)).
- O limite de conexões do RDS passou a ser uma preocupação operacional explícita (citada na ata `contexto/atas/2022-05-20-reuniao-tenancy.md`).
- **Needs Input:** Outras consequências operacionais ou financeiras da migração para a AWS não estão registradas nas fontes.

## Evidências

- **Commits:**
  - `69b2887b6af87ae28086a233c1d35914f7a477fa` (2021-05-11) — `TrustProxies = '*'` e `LOG_CHANNEL=stderr` para rodar atrás do load balancer.
  - `cad4e262aea79e3908d6ed40c086e6c8707fd116` (2021-06-08) — remoção de `scripts/deploy.sh`, `scripts/crontab` e `scripts/supervisor/horalis-worker.conf`.
  - `d93c79ba68e899bda630e253308c6f2448b2a726` (2021-06-15) — serviço `scheduler` em contêiner próprio no `docker-compose.yml`.
  - `3f8c39d61acd6ac387c10c0d28264dcbf4065c29` (2021-06-22) — rota `GET /health` para verificação do balanceador.
- **Arquivos:**
  - `docker-compose.yml`
  - `app/Http/Middleware/TrustProxies.php`
  - `routes/web.php`
  - `.env.example`
- **Rastros:**
  - `contexto/slack/arquitetura.md` (mensagens de 2021-06-07 e 2021-08-10).
  - `docs/postmortems/2022-04-12-deploy-travado.md` (seção "Contexto da infraestrutura").
