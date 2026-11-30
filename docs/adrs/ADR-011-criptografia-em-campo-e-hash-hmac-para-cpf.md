# ADR-011: Criptografia em nível de campo de CPF e notas clínicas com busca via HMAC-SHA256

- **Status:** Accepted
- **Date:** 2022-05-04
- **Relates to:** [ADR-012: Unificação multi-tenant em schema único com `tenant_id`](ADR-012-unificacao-multi-tenant-em-schema-unico-com-tenant-id.md)

## Contexto

Após o incidente de deploy de 2022-04-12, a equipe consultou a Encarregada de Dados externa (DPO Paula Mendes) sobre a possibilidade de abandonar a separação física em schemas por clínica e unificar os dados de todas as clínicas nas mesmas tabelas. Em e-mail de 2022-05-03, a DPO informou que a LGPD não proíbe a unificação, mas que ela remove a camada de proteção estrutural dos schemas separados, exigindo salvaguardas adicionais antes que qualquer unificação fosse executada.

Especificamente, a recepção das clínicas busca pacientes por CPF com frequência, e o CPF e as `notas_clinicas` precisavam permanecer ilegíveis em caso de acesso direto ao banco ou de consulta mal escrita.

## Opções consideradas

1. **Confiar apenas na criptografia em repouso do Amazon RDS:** Descartada explicitamente pela DPO porque a criptografia de disco/backup protege contra roubo físico de mídia ou snapshot, mas não protege contra consultas sem filtro adequado nem contra leitura direta de tabelas em texto claro.
2. **Criptografia em campo pela aplicação (`encrypted`) + índice cego com HMAC-SHA256 (`cpf_hash`) implantados antes da unificação:** Criptografa `cpf` (paciente) e `notas_clinicas` (agendamento) via cast `encrypted` do Laravel (AES-256-CBC usando `APP_KEY`), e mantém coluna `cpf_hash` calculada com HMAC-SHA256 usando chave secreta separada (`CPF_HASH_KEY`) para viabilizar busca exata sem expor o CPF.
3. **Unificar primeiro e criptografar depois (ou fazer tudo junto):** Expressamente desaconselhada pela DPO pelo risco de exposição durante a transição.

## Decisão

Implementar criptografia em nível de campo com o cast `encrypted` do Laravel em `Paciente::$casts['cpf']` (alterando a coluna `cpf` de `varchar(14)` para `text`) e `Agendamento::$casts['notas_clinicas']`, adicionar a coluna indexada `cpf_hash` (SHA-256 HMAC via `App\Criptografia\HashCpf` com chave dedicada `CPF_HASH_KEY`) para busca exata por CPF e unicidade por tenant, e converter os dados legados via comando `pacientes:criptografar` antes da unificação multi-tenant.

## Consequências

### Positivas

- Dados sensíveis (`cpf` e `notas_clinicas`) passam a ser armazenados cifrados no banco, reduzindo impacto de vazamento por acesso direto a tabelas ou consultas indevidas.
- Manteve a busca exata por CPF funcionando normalmente na recepção e na detecção de duplicidade no cadastro.
- Cumpriu a pré-condição formal da DPO para viabilizar a unificação de schemas (ADR-012) e atualização do RIPD.

### Negativas

- Impede buscas parciais/aproximadas (`LIKE`) ou ordenação no banco por CPF e notas clínicas.
- Introduz dependência crítica da custódia de `APP_KEY` e `CPF_HASH_KEY` fora do banco: a perda inviabiliza leitura/busca, e o comando `pacientes:criptografar` permaneceu no código-base mesmo após a conversão inicial.
- **Needs Input:** As fontes não registram políticas ou procedimentos para rotação periódica de `APP_KEY` e `CPF_HASH_KEY` nem uso de KMS em produção.

## Evidências

- **Commits:**
  - `1be1d2263713a962e87f4fadc2d13e584cc94b6c` (2022-05-10) — casts `encrypted` em `cpf` e `notas_clinicas` e alteração da coluna `cpf` para `text`.
  - `98ff77d5258c648f8b977eb64405bfd9fa09739f` (2022-05-12) — `HashCpf`, coluna `cpf_hash` e busca por CPF via hash.
  - `1896d92d18c9b63f4c8b6fec23fa66b33cc26f59` (2022-05-17) — comando `pacientes:criptografar`.
  - `0b019dedcf2340e775915175c5a0a1acc6f916c3` (2022-05-24) — testes de criptografia e busca por CPF.
- **Arquivos:**
  - `app/Criptografia/HashCpf.php`
  - `app/Models/Paciente.php`
  - `app/Models/Agendamento.php`
  - `app/Console/Commands/CriptografarDadosPacientes.php`
  - `database/migrations/2022_05_10_142000_altera_cpf_para_text_em_pacientes.php`
  - `database/migrations/2022_05_12_110000_add_cpf_hash_to_pacientes_table.php`
- **Rastros:**
  - `contexto/emails/2022-05-03-dpo-criptografia.md` (orientação da DPO em 2022-05-03 e aceite de Rafael em 2022-05-04).
  - `contexto/atas/2022-05-20-reuniao-tenancy.md` (seção "Condição para a migração").
