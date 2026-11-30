# ADR-009: Armazenamento de anexos no Amazon S3 com URLs pré-assinadas temporárias

- **Status:** Accepted
- **Date:** 2021-08-10
- **Depends on:** [ADR-008: Migração da VPS única para infraestrutura AWS multi-instância](ADR-008-migracao-para-aws-multi-instancia-e-scheduler-dedicado.md)

## Contexto

No MVP de 2019, os exames e documentos anexados aos agendamentos eram gravados no disco local da aplicação (`storage/app/anexos`, disco `anexos`), com download intermediado pelo Laravel (`GET /anexos/{id}`). Quando a segunda instância da aplicação foi colocada atrás do balanceador de carga em 2021-08-09, uploads gravados no disco local de uma instância passaram a retornar `404` quando o download caía na outra instância (relatado pela Clínica Movimento em 2021-08-10).

## Opções consideradas

1. **Amazon S3 com bucket privado e download por URL pré-assinada (`temporaryUrl`):** Armazena objetos centralizadamente no S3, mantém o bucket bloqueado contra acesso público, gera URLs temporárias válidas por 10 minutos após autenticação e autoriza o acesso no controller (`ArmazenamentoAnexos`). Em desenvolvimento local, utiliza emulador S3 compatível no Docker Compose.
2. **Manter armazenamento em disco local com apenas uma instância:** Adotado apenas como contenção temporária em 2021-08-10 enquanto a migração para S3 era implementada, por impedir escala horizontal.
3. **Needs Input:** As fontes não registram se alternativas como sistema de arquivos compartilhado em rede (ex.: Amazon EFS) foram avaliadas antes da escolha pelo S3.

## Decisão

Migrar o armazenamento de anexos para o Amazon S3 (`league/flysystem-aws-s3-v3`, disco `s3`), com bucket privado, criptografia no bucket, role restrita a `put`/`get`, migração dos ~41 mil arquivos existentes via comando `anexos:migrar-para-s3` (posteriormente removido após conclusão) e entrega ao navegador via redirecionamento para URL pré-assinada com validade de 10 minutos (`ArmazenamentoAnexos::VALIDADE_MINUTOS`).

## Consequências

### Positivas

- Eliminou o estado de arquivos no disco dos contêineres `app`, permitindo múltiplas instâncias atrás do load balancer.
- Tirou o tráfego binário de download do PHP-FPM/Laravel, delegando o streaming diretamente ao S3 sem expor o bucket publicamente.

### Negativas

- Introduziu dependência de serviço S3 local no ambiente de desenvolvimento (`adobe/s3mock` no `docker-compose.yml`, com `AWS_ENDPOINT` interno e `AWS_PUBLIC_ENDPOINT` para assinatura de URL acessível pelo navegador).
- Exigiu janela de migração dos ~41 mil arquivos legados antes de reativar a segunda instância e remover o disco local `anexos`.

## Evidências

- **Commits:**
  - `72295a38d27795c98bbb8ef6b4d4945ca217c90e` (2021-08-10) — adiciona driver S3 e serviço S3 local no `docker-compose.yml`.
  - `1eec607b7224b31120340e53d9a06d750b6213fa` (2021-08-11) — implementa `ArmazenamentoAnexos` e redirecionamento para `temporaryUrl`.
  - `220dd2ef651ee0203c975ffa143af1b53adb5748` (2021-08-12) — cria comando `anexos:migrar-para-s3`.
  - `d7a7363703c26481dc6652e7f883da19e99aa850` (2022-08-09) — remove o comando temporário `MigrarAnexosParaS3` e o disco `anexos`.
- **Arquivos:**
  - `app/Anexos/ArmazenamentoAnexos.php`
  - `app/Http/Controllers/AnexoController.php`
  - `config/filesystems.php`
  - `docker-compose.yml`
- **Rastros:**
  - `contexto/slack/arquitetura.md` (discussão e execução entre 2021-08-10 e 2021-08-19).
