# ADR-005: Abstração `CanalLembrete` e adoção de SMS via Twilio

- **Status:** Accepted
- **Date:** 2020-03-10
- **Amended by:** [ADR-014: WhatsApp Cloud API direta como canal principal com fallback para SMS](ADR-014-whatsapp-cloud-api-principal-com-fallback-sms.md)
- **Relates to:** [ADR-004: Processamento assíncrono de lembretes com filas no Redis e worker dedicado](ADR-004-processamento-assincrono-de-lembretes-com-redis.md)

## Contexto

Em março de 2020, o feedback de seis clínicas (incluindo a Odonto Vila Mariana, onde as faltas subiram para 22% em fevereiro) mostrou que os pacientes não abriam os e-mails de lembrete. As clínicas passaram a pedir envio por SMS ou WhatsApp. Naquele momento, a integração oficial com WhatsApp foi considerada burocrática pelo time, enquanto o SMS permitia entrega rápida. Ao mesmo tempo, já havia a expectativa de suportar WhatsApp no futuro sem reescrever o job de lembretes.

## Opções consideradas

1. **Manter apenas e-mail melhorando texto e horários (ex.: 24h e 2h antes):** Sugerida inicialmente, mas descartada porque o problema era o canal (pacientes simplesmente não abriam e-mail).
2. **WhatsApp oficial já em março de 2020:** Descartada por ser burocrática para aprovação/integração naquele momento e não resolver com rapidez o aumento de faltas.
3. **Acoplar Twilio diretamente em `EnviarLembreteAgendamento`:** Mais rápido no curto prazo, mas dificultaria a troca ou adição de novos canais (como WhatsApp) depois.
4. **Interface `CanalLembrete` + implementação SMS via provedor externo (Twilio), com configuração global em `.env`:** Desacopla o job do provedor de entrega, transforma o envio de e-mail em uma implementação da interface (`EmailCanal`) e ativa SMS via Twilio.

**Needs Input:** As fontes explicam a escolha do Twilio pela simplicidade da API e disponibilidade de número brasileiro ("não vou inventar nada"), mas não registram se outros provedores de SMS concorrentes (ex.: Zenvia, TotalVoice, SNS) foram comparados.

## Decisão

Introduzir a interface `App\Lembretes\CanalLembrete` e mover o envio para implementações intercambiáveis resolvidas via container/configuração global (`.env`), adotando o provedor externo Twilio (`SmsTwilio`) como canal de SMS para reduzir as faltas e preparando o sistema para futura inclusão de WhatsApp.

## Consequências

### Positivas

- Desacoplou `EnviarLembreteAgendamento` dos detalhes HTTP/SDK de cada provedor, viabilizando em 2023 a entrada do WhatsApp e da cadeia de fallback (`CanalComFallback`) quase sem alterar o job.
- Permitiu uso de driver `log` em desenvolvimento local (`LogCanal`) sem disparar mensagens reais.

### Negativas

- Introduziu custo variável por mensagem de SMS enviada e dependência de provedor externo de telefonia (com necessidade posterior de normalização de DDD/E.164 e tratamento de timeouts da Twilio).
- A decisão inicial de configuração única global no `.env` ("um canal pra todo mundo") não permitiu seleção por clínica, sendo posteriormente estendida em 2023 com opt-in por paciente e fallback.

## Evidências

- **Commits:**
  - `850b301b9730bc3157ab30506e9cbb5809d42bc2` (2020-03-10) — cria interface `CanalLembrete`, refatora `EnviarLembreteAgendamento` e move e-mail para `EmailCanal`.
  - `8aad430050f5c92105c156df9f0f32b597241d66` (2020-03-12) — cria `SmsTwilio` e `config/lembretes.php`.
  - `ecca671ee90ae556433cf8878f91fc705bf215a5` (2020-03-16) — configuração dos canais via `.env`.
- **Arquivos:**
  - `app/Lembretes/CanalLembrete.php`
  - `app/Lembretes/Canais/SmsTwilio.php`
  - `app/Jobs/EnviarLembreteAgendamento.php`
  - `config/lembretes.php`
- **Rastros:**
  - `contexto/slack/arquitetura.md` (discussão de 2020-03-10 a 2020-03-16 e comentário retrospectivo em 2023-09-12).
