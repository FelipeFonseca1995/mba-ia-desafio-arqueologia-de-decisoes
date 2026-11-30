# ADR-008: Migração da VPS única para infraestrutura AWS multi-instância com scheduler dedicado

- **Status:** Accepted
- **Date:** 2021-06-07
- **Relates to:** [ADR-004: Processamento assíncrono de lembretes com filas no Redis e worker dedicado](ADR-004-processamento-assincrono-de-lembretes-com-redis.md)

## Contexto

Desde o MVP de 2019, todo o Horalis rodava em uma única VPS gerenciada manualmente via `scripts/deploy.sh`, cron do host (`scripts/crontab`) e Supervisor, com PostgreSQL e aplicação no mesmo servidor. Com o crescimento da base de clínicas, da carga de agendamentos e a entrada do app mobile em 2021, o time migrou a operação para a AWS em junho de 2021 (encerrando a VPS em 30/06/2021) e passou a operar múltiplas instâncias da aplicação atrás de um balanceador de carga, com banco e cache gerenciados e contêineres separados para `app`, `worker` e `scheduler`.

**Needs Input:** As fontes registram a conclusão da migração no canal `#arquitetura` e os commits de adaptação técnica, mas não registram por que a AWS foi escolhida em detrimento de outros provedores de nuvem ou de escala vertical da VPS, nem detalhes da orquestração usada em produção (ECS, EKS, EC2 com Docker, etc.).

## Opções consideradas

1. **Infraestrutura na AWS com serviços gerenciados e múltiplas instâncias atrás de Load Balancer:** PostgreSQL no Amazon RDS, Redis no Amazon ElastiCache, duas instâncias da aplicação atrás de balanceador (`TrustProxies = '*'`, logs em `stderr`, rota `/health`), contêiner dedicado para o `worker` e contêiner dedicado para o `scheduler` (`php artisan schedule:work`).
2. **Manter operação em VPS única (`scripts/deploy.sh` + cron do host):** Descartada com a remoção dos scripts de VPS (`cad4e262aea79e3908d6ed40c086e6c8707fd116`). **Needs Input:** Outras opções de nuvem ou topologia eventualmente avaliadas antes de junho de 2021 não constam nos rastros preservados.

## Decisão

Migrar o ambiente de produção da VPS única para a AWS utilizando RDS (PostgreSQL), ElastiCache (Redis), balanceador de carga na frente de múltiplas instâncias da aplicação (com `TrustProxies` configurado para confiar em proxies, logs para `stderr` e endpoint `/health`), removendo o deploy artesanal de VPS e executando o agendamento em um contêiner próprio (`scheduler`) com `php artisan schedule:work`.

## Consequências

### Positivas

- Desacoplou banco de dados, cache/filas, scheduler, worker e instâncias web, permitindo escalar a aplicação para múltiplas instâncias atrás de balanceador.
- Eliminou manutenção manual de servidor único (disco cheio por dumps antigos, crontab de host e script SSH artesanal).

### Negativas

- Ao subir a segunda instância da aplicação em agosto de 2021, dependências implícitas de estado local (anexos em disco e sessões em arquivo) quebraram imediatamente, exigindo migração urgente de anexos para o S3 (ADR-009) e sessões para o Redis (ADR-010).
- Aumentou a complexidade de rede, gestão de conexões no RDS (que se tornou preocupação citada na reunião de 2022-05-20) e custo recorrente de infraestrutura em nuvem.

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
