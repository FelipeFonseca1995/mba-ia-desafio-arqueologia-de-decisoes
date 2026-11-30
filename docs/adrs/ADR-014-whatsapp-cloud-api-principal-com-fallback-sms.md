# ADR-014: WhatsApp Cloud API direta como canal principal com fallback para SMS

- **Status:** Accepted
- **Date:** 2023-09-12
- **Amends:** [ADR-005: Abstração `CanalLembrete` e adoção de SMS via Twilio](ADR-005-abstracao-canal-lembrete-e-sms-twilio.md)

## Contexto

Embora o SMS (ADR-005) tenha mitigado o problema do e-mail em 2020, o custo unitário do SMS era elevado e pacientes liam muito menos SMS do que WhatsApp (no piloto de julho e agosto de 2023 com 40 clínicas, o WhatsApp reduziu a taxa de faltas de 18% para 11%). Em setembro de 2023, o time decidiu promover o WhatsApp a canal principal de lembretes em todas as clínicas, mantendo o SMS como fallback automático e respeitando o opt-in do paciente (`aceita_whatsapp`).

Meses depois, em 2023-12-05 (`5b4aca3d6165cd03e1c2420f945091cd2bd2686f`), o arquivo `EmailCanal.php` foi excluído do repositório.

## Opções consideradas

1. **Manter apenas SMS (Twilio):** Descartada pelo custo por mensagem e pelo menor engajamento dos pacientes (18% de faltas vs 11% no piloto com WhatsApp).
2. **WhatsApp via BSP (Business Solution Provider) intermediário:** Descartada por dois motivos registrados no Slack: os BSPs avaliados cobravam taxa adicional por mensagem além da tarifa da Meta e adicionariam mais um intermediário externo armazenando dados de pacientes.
3. **Integração direta na WhatsApp Cloud API da Meta + `CanalComFallback` para SMS:** Aproveita a abstração `CanalLembrete` (ADR-005) adicionando `aceita(Paciente)`, `WhatsAppCloud`, `FabricaDeCanais` e o decorator/cadeia `CanalComFallback` (`['whatsapp', 'sms']`), exigindo opt-in explícito (`aceita_whatsapp`) e caindo para SMS em caso de ausência de opt-in ou falha de envio.

## Decisão

Adotar integração direta com a **WhatsApp Cloud API** da Meta (`graph.facebook.com`, com template aprovado `lembrete_consulta`) como canal principal de lembretes com **fallback automático para SMS (Twilio)** via `CanalComFallback` e `FabricaDeCanais`, controlado pelo campo booleano `pacientes.aceita_whatsapp` (cadastrável no painel).

**Needs Input:** As fontes em `contexto/` registram a entrada do WhatsApp com fallback para SMS em setembro de 2023, mas não documentam o motivo da remoção posterior de `app/Lembretes/Canais/EmailCanal.php` no commit `5b4aca3d6165cd03e1c2420f945091cd2bd2686f` (2023-12-05), nem se o canal de e-mail ainda era usado por alguma clínica antes da exclusão.

## Consequências

### Positivas

- Redução expressiva das faltas observada no piloto (de 18% para 11% em 40 clínicas) e menor custo marginal por lembrete em relação ao SMS puro.
- Menor superfície de exposição de dados pessoais a terceiros ao evitar BSPs intermediários.
- Reaproveitou a interface `CanalLembrete` de 2020 sem reescrever o fluxo principal de enfileiramento e job (`EnviarLembreteAgendamento`).

### Negativas

- Dependência de aprovação de templates no gerenciador da Meta e gestão de opt-in (`aceita_whatsapp`), sendo que o aceite no app do paciente não entrou junto no lançamento de setembro de 2023 (ficou apenas no painel web naquele momento).
- Se ambos os canais falharem (ou o paciente não tiver telefone válido), `CanalComFallback` lança `FalhaNoEnvioDoLembrete`, devolvendo o job para retentativa no worker.

## Evidências

- **Commits:**
  - `174d1ba2171ab50deb1b0486cb7c47b5e2623919` (2023-09-05) — implementa `WhatsAppCloud` e configuração em `config/lembretes.php`.
  - `e1dc55ffc4ed867224f84cf2c1d29d423871706f` (2023-09-06) — adiciona coluna e opt-in `aceita_whatsapp` no paciente.
  - `16d93d2f5ca9cd398f70e06a17c8811a35c29fab` (2023-09-12) — `CanalComFallback`, `FabricaDeCanais` e cadeia `['whatsapp', 'sms']`.
  - `0e38e8f2ddfe90b42f1230dd6fed3175a4699a93` (2023-09-19) — testes de fallback (`CanalComFallbackTest`).
  - `5b4aca3d6165cd03e1c2420f945091cd2bd2686f` (2023-12-05) — remove `app/Lembretes/Canais/EmailCanal.php`.
- **Arquivos:**
  - `app/Lembretes/Canais/WhatsAppCloud.php`
  - `app/Lembretes/CanalComFallback.php`
  - `app/Lembretes/FabricaDeCanais.php`
  - `app/Lembretes/CanalLembrete.php`
  - `config/lembretes.php`
  - `database/migrations/2023_09_06_104000_add_aceita_whatsapp_to_pacientes_table.php`
- **Rastros:**
  - `contexto/slack/geral.md` (mensagens de 2023-09-12 e 2023-09-13).
