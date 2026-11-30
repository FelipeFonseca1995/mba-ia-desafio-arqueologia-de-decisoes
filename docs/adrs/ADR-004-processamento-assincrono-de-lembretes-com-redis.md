# ADR-004: Processamento assíncrono de lembretes com filas no Redis e worker dedicado

- **Status:** Accepted
- **Date:** 2020-02-12
- **Relates to:** [ADR-005: Abstração `CanalLembrete` e adoção de SMS via Twilio](ADR-005-abstracao-canal-lembrete-e-sms-twilio.md), [ADR-010: Externalização de sessões web no Redis](ADR-010-externalizacao-de-sessoes-no-redis.md)

## Contexto

No MVP de 2019, os lembretes de consulta eram enviados de forma síncrona pelo comando `lembretes:enviar`, agendado no cron a cada 10 minutos, abrindo uma conexão SMTP por e-mail. Com o crescimento do número de clínicas e a lentidão do SMTP da VPS no período da tarde, em fevereiro de 2020 o comando passou a levar 14 minutos para rodar. Como o cron disparava uma nova execução a cada 10 minutos, duas execuções se sobrepunham e enviavam os mesmos lembretes duas ou três vezes para os pacientes (reclamação recorrente da Clínica Movimento).

## Opções consideradas

1. **Apenas adicionar `withoutOverlapping()` mantendo envio síncrono:** Impediria execuções simultâneas, mas apenas pularia o ciclo seguinte sem resolver o tempo de execução de 14 minutos, causando atrasos no envio dos lembretes.
2. **Fila com driver `database` do Laravel:** Evitaria subir um novo componente de infraestrutura, mas foi descartada porque o polling e os locks constantes na tabela `jobs` sobrecarregariam o PostgreSQL (que já operava apertado na VPS à tarde) e gerariam ambiguidade sobre em qual schema a tabela deveria residir no modelo multi-tenant da época.
3. **Fila com Amazon SQS:** Considerada boa opção gerenciada, porém descartada porque a Horalis ainda rodava inteiramente em uma VPS e não operava na AWS naquele momento.
4. **Fila no Redis com container `worker` dedicado:** Subir Redis leve na própria infraestrutura e processar um job por agendamento (`EnviarLembreteAgendamento`) na fila `notificacoes`, combinando `withoutOverlapping()` no scheduler e trava idempotente no cache por agendamento.

## Decisão

Desacoplar a seleção do envio: subir Redis e um worker dedicado (`queue:work redis --queue=notificacoes,default`), transformar o comando em `lembretes:enfileirar` (com `withoutOverlapping()` e `Cache::add` por agendamento para evitar enfileiramento duplicado), despachar o job `EnviarLembreteAgendamento` na fila `notificacoes` e registrar falhas na tabela `failed_jobs`.

## Consequências

### Positivas

- O tempo de execução do comando agendado caiu de 14 minutos para cerca de 3 segundos, eliminando sobreposições e envios duplicados.
- Criou infraestrutura de mensageria reutilizável (Redis e worker) e isolamento da fila `notificacoes`, além de permitir reprocessamento de falhas via `queue:retry` (como ocorreu no incidente de 2022-04-12).

### Negativas

- Introduziu dois novos processos/serviços na operação (Redis e container/processo `worker` supervisionado).
- Exigiu calibração posterior entre timeout do job, timeout do worker e `retry_after` do Redis para evitar reenvios em caso de instabilidade de provedores externos (ajustado em 2024-03-12).

## Evidências

- **Commits:**
  - `e4cf1d529e4d30ee85d420fffeab644f8dae13a1` (2020-02-12) — adiciona Redis e worker no `docker-compose.yml` e Supervisor.
  - `2fb26b9ebbc342e65fed1f6393d6ac6b0b666f3d` (2020-02-13) — cria job `EnviarLembreteAgendamento`.
  - `d79772dcc23b7b2158cfb6e051cba7285b812311` (2020-02-17) — substitui `lembretes:enviar` por `lembretes:enfileirar` no `Kernel.php`.
  - `62520257bc81ca9a0e1ce1ebe6a8859f8ea328b5` (2020-02-19) — cria tabela `failed_jobs`.
  - `8142e75d0b2ee1555c2af49408d22b04ab9c85ae` (2020-02-27) — adiciona trava de cache (`Cache::add`) para evitar duplicação na fila.
- **Arquivos:**
  - `app/Console/Commands/EnfileirarLembretes.php`
  - `app/Jobs/EnviarLembreteAgendamento.php`
  - `app/Console/Kernel.php`
  - `config/queue.php`
  - `docker-compose.yml`
- **Rastros:**
  - `contexto/slack/arquitetura.md` (discussão de 2020-02-11 a 2020-02-18).
  - `docs/postmortems/2022-04-12-deploy-travado.md` (reprocessamento de jobs na fila `notificacoes`).
