# ADR-001: Monólito Laravel com renderização server-side em Blade

- **Status:** Accepted
- **Date:** 2019-04-01
- **Relates to:** [ADR-006: API REST versionada no monólito para o app do paciente](ADR-006-api-rest-versionada-no-monolito.md)

## Contexto

Em abril de 2019, a Horalis iniciou a construção de um MVP com prazo inegociável de três meses para entrar em produção em julho com três clínicas parceiras (Clínica Movimento, Odonto Vila Mariana e Clínica Integrar), conforme registrado na ata de kickoff técnico. O escopo inicial do painel da recepção e dos profissionais consistia principalmente em formulários e listagens (agenda, bloqueios, cadastro de pacientes, marcação/cancelamento e relatórios simples), sem exigência de interface altamente dinâmica no navegador nem de app mobile na primeira entrega.

A equipe técnica inicial era composta por apenas duas pessoas (Rafael Lima e Juliana Prado), ambas com domínio de PHP e Laravel.

## Opções consideradas

1. **Monólito em PHP com Laravel e renderização server-side em Blade (sem front-end separado):** Aproveita a experiência da dupla, elimina a necessidade de manter dois projetos distintos (back-end + front-end) e evita pipeline de build de JavaScript para telas baseadas em formulários e tabelas.
2. **Back-end em Node.js com SPA em React:** Permitiria separar API e interface rica no cliente desde o início, mas exigiria curva de aprendizado de uma stack que ninguém do time dominava na prática e duplicaria o esforço de desenvolvimento dentro de um prazo fixo de três meses.

## Decisão

Adotar um monólito em PHP com Laravel e views renderizadas no servidor em Blade, removendo do esqueleto inicial os ativos de front-end (Vue, Sass, Laravel Mix e `package.json`) e utilizando apenas CSS estático simples (`public/css/painel.css`).

## Consequências

### Positivas

- Entrega do MVP no prazo contratual de três meses (em produção em 2019-07-01).
- Baixa complexidade operacional e de desenvolvimento para uma equipe enxuta, com modelo de implantação único e sem etapa de build de front-end.
- Base única de código que permitiu, posteriormente, evoluir de Laravel 5.8 até Laravel 10 e PHP 8.2 preservando o painel em Blade em funcionamento.

### Negativas

- Maior acoplamento entre camada de apresentação web e regras de aplicação nos controllers Blade, exigindo refatoração posterior para compartilhar lógica de domínio com a API (como na extração de `App\Agenda\Disponibilidade` em 2025).
- Quando surgiu o aplicativo mobile para pacientes em 2021, foi necessário expor endpoints REST dedicados em `routes/api.php` dentro do mesmo monólito.

## Evidências

- **Commits:**
  - `c5c258bd3a316b8e48b29a39dea2534a5dbe3a39` (2019-04-01) — projeto inicial em Laravel 5.8.
  - `92b00f0e34422d1bbdec3530c7f7677bfaa929cc` (2019-04-01) — remoção de `package.json`, `webpack.mix.js` e ativos Vue/Sass para seguir apenas com Blade puro.
  - `5a498bb8a93614db298546dc8c2f09429c493f38` (2019-04-04) — layout base do painel em Blade.
- **Arquivos:**
  - `resources/views/layouts/painel.blade.php`
  - `public/css/painel.css`
  - `routes/web.php`
  - `composer.json`
- **Rastros:**
  - `contexto/atas/2019-04-02-kickoff-tecnico.md` (seções 1 e 2).
  - `docs/ARQUITETURA.md` (seção "Visão geral").
