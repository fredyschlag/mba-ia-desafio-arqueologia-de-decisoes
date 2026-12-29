# Decisões arquiteturais da Horalis

Esta é a porta de entrada das ADRs da Horalis, reconstruídas a partir do código, do histórico do git e dos rastros (`contexto/`, `docs/ARQUITETURA.md` e `docs/postmortems/`). Cada ADR cita os commits, os arquivos e os rastros em que se apoia. O que as fontes não respondem aparece marcado como **Needs Input**.

O material de trabalho que originou estas ADRs, com janelas de datas, avaliação pelos 3 Es, lacunas, divergências e riscos para o HLD, está em [mapeamento.md](mapeamento.md).

## ADRs

| Nº | Título | Status | Data |
|----|--------|--------|------|
| [ADR-001](ADR-001-monolito-laravel-com-blade.md) | Monólito Laravel com telas renderizadas em Blade | Accepted | 2019-04-01 |
| [ADR-002](ADR-002-postgresql-como-banco-de-dados.md) | PostgreSQL como banco de dados | Accepted | 2019-04-01 |
| [ADR-003](ADR-003-schema-postgres-por-clinica.md) | Isolamento dos dados de cada clínica em um schema Postgres próprio | Superseded | 2019-04-02 |
| [ADR-004](ADR-004-hospedagem-em-vps-unica.md) | Produção em uma única VPS, com deploy por script | Superseded | 2019-04-02 |
| [ADR-005](ADR-005-sentry-para-captura-de-erros.md) | Sentry para captura de erros | Accepted | 2019-09-10 |
| [ADR-006](ADR-006-fila-redis-para-envio-de-lembretes.md) | Envio de lembretes por fila Redis com worker dedicado | Accepted | 2020-02-12 |
| [ADR-007](ADR-007-lembretes-por-sms-com-twilio.md) | Lembretes por SMS via Twilio, atrás da interface CanalLembrete | Accepted | 2020-03-10 |
| [ADR-008](ADR-008-api-rest-versionada-na-url.md) | API REST no monólito, versionada na URL (/api/v1) | Accepted | 2021-02-17 |
| [ADR-009](ADR-009-autenticacao-da-api-com-sanctum.md) | Autenticação do app do paciente com Laravel Sanctum | Accepted | 2021-02-17 |
| [ADR-010](ADR-010-migracao-da-producao-para-aws.md) | Migração da produção da VPS para a AWS | Accepted | 2021-06-07 |
| [ADR-011](ADR-011-anexos-no-s3-com-url-temporaria.md) | Anexos no S3 com download por URL temporária | Accepted | 2021-08-10 |
| [ADR-012](ADR-012-sessoes-no-redis.md) | Sessões web no Redis | Accepted | 2021-08-10 |
| [ADR-013](ADR-013-criptografia-de-campos-sensiveis.md) | Criptografia de CPF e notas clínicas na aplicação, com hash do CPF para busca | Accepted | 2022-05-04 |
| [ADR-014](ADR-014-schema-unico-com-tenant-id.md) | Schema único com tenant_id e escopo global na aplicação | Accepted | 2022-05-20 |
| [ADR-015](ADR-015-whatsapp-como-canal-principal-de-lembretes.md) | WhatsApp pela Cloud API como canal principal dos lembretes, com fallback para SMS | Accepted | 2023-09-12 |

## Linha do tempo

### 2019

- 2019-04-01: [ADR-001](ADR-001-monolito-laravel-com-blade.md), monólito Laravel com Blade
- 2019-04-01: [ADR-002](ADR-002-postgresql-como-banco-de-dados.md), PostgreSQL
- 2019-04-02: [ADR-003](ADR-003-schema-postgres-por-clinica.md), um schema por clínica (substituída em 2022 pela ADR-014)
- 2019-04-02: [ADR-004](ADR-004-hospedagem-em-vps-unica.md), VPS única (substituída em 2021 pela ADR-010)
- 2019-09-10: [ADR-005](ADR-005-sentry-para-captura-de-erros.md), Sentry

### 2020

- 2020-02-12: [ADR-006](ADR-006-fila-redis-para-envio-de-lembretes.md), fila Redis e worker para os lembretes
- 2020-03-10: [ADR-007](ADR-007-lembretes-por-sms-com-twilio.md), SMS via Twilio e a interface `CanalLembrete` (emendada em 2023 pela ADR-015)

### 2021

- 2021-02-17: [ADR-008](ADR-008-api-rest-versionada-na-url.md), API REST `/api/v1`
- 2021-02-17: [ADR-009](ADR-009-autenticacao-da-api-com-sanctum.md), Sanctum
- 2021-06-07: [ADR-010](ADR-010-migracao-da-producao-para-aws.md), produção na AWS
- 2021-08-10: [ADR-011](ADR-011-anexos-no-s3-com-url-temporaria.md), anexos no S3
- 2021-08-10: [ADR-012](ADR-012-sessoes-no-redis.md), sessões no Redis

### 2022

- 2022-05-04: [ADR-013](ADR-013-criptografia-de-campos-sensiveis.md), criptografia de CPF e notas clínicas
- 2022-05-20: [ADR-014](ADR-014-schema-unico-com-tenant-id.md), schema único com `tenant_id`

### 2023

- 2023-09-12: [ADR-015](ADR-015-whatsapp-como-canal-principal-de-lembretes.md), WhatsApp como canal principal

### 2024 e 2025

- Nenhuma decisão arquitetural nova. Os commits do período são correções, upgrades, refatorações internas e ajustes de configuração, avaliados na seção de candidatos que não viraram ADR.

## Relações

Cada seta corresponde a uma relação declarada nos metadados das ADRs. Para os pares supersedes/superseded by e amends/amended by, o diagrama mostra só o sentido supersedes e amends.

```mermaid
flowchart LR
    A001["ADR-001 Monólito Laravel + Blade"]
    A002["ADR-002 PostgreSQL"]
    A003["ADR-003 Schema por clínica"]
    A004["ADR-004 VPS única"]
    A005["ADR-005 Sentry"]
    A006["ADR-006 Fila Redis + worker"]
    A007["ADR-007 SMS via Twilio"]
    A008["ADR-008 API REST /api/v1"]
    A009["ADR-009 Sanctum"]
    A010["ADR-010 Produção na AWS"]
    A011["ADR-011 Anexos no S3"]
    A012["ADR-012 Sessões no Redis"]
    A013["ADR-013 Criptografia de campos"]
    A014["ADR-014 Schema único com tenant_id"]
    A015["ADR-015 WhatsApp + fallback SMS"]

    A014 -->|supersedes| A003
    A010 -->|supersedes| A004
    A015 -->|amends| A007
    A003 -->|depends on| A002
    A007 -->|depends on| A006
    A012 -->|depends on| A006
    A014 -->|depends on| A013
    A008 -->|relates to| A001
    A009 -->|relates to| A008
    A009 -->|relates to| A003
    A010 -->|relates to| A006
    A011 -->|relates to| A012
    A011 -->|relates to| A010
    A012 -->|relates to| A010
    A014 -->|relates to| A009
```

A ADR-005 (Sentry) não tem relação com outras ADRs.

## Candidatos avaliados que não viraram ADR

Regra dos 3 Es: para virar ADR, uma decisão precisa ser **estrutural** (muda a forma do sistema, seus limites, contratos ou componentes), **evidente** (há prova no código ou no histórico) e **estável** (valeu por um período relevante, e não como teste ou paliativo). Os casos abaixo falham em pelo menos um dos critérios ou caem numa das categorias que o curso diz que não pedem ADR. Nenhum deles virou ADR, em nenhum status.

| # | Caso | Categoria | Evidência | Justificativa pelos 3 Es |
|---|------|-----------|-----------|--------------------------|
| D01 | Lembretes enviados de forma síncrona pelo comando no cron, via SMTP do provedor | decisão temporária | `2187466` 2019-06-04; ata 2019-04-02 (Juliana Prado): "SMTP do provedor da VPS por enquanto"; #arquitetura [2019-06-03 15:42] Rafael Lima: "por enquanto síncrono mesmo, são 3 clínicas" | Evidente, mas não estável: foi declarada provisória duas vezes e trocada em 2020. É o contexto da [ADR-006](ADR-006-fila-redis-para-envio-de-lembretes.md). |
| D02 | Adoção do php-cs-fixer | linter/formatter | `d747518` 2019-04-25 (`.php_cs.dist`) | Não estrutural: não muda componentes nem contratos. |
| D03 | Troca do php-cs-fixer pelo Pint e reformatação geral | linter/formatter | `d179407` e `97ab0bf` 2023-01-10 (`pint.json`); #geral [2023-01-10 10:00] Marcos Teixeira | Não estrutural: o commit de estilo toca uns 120 arquivos sem mudar comportamento. |
| D04 | Upgrades de Laravel e PHP (6/7.4, 8/8.0, 9/8.1, 10/8.2) e os ajustes que vieram depois | upgrade de versão sem mudança de estrutura | `5f57d55`, `2069974`, `9cae2ef`, `40d1dc9`; ajustes `607f9c8`, `110855e`, `d83fcc2`, `9e96e89`; #arquitetura [2023-07-05 10:05] Rafael Lima: "nada, só dependência" | Não estrutural: a arquitetura é a mesma antes e depois. |
| D05 | Upgrades de imagens e dependências (Postgres 13/15/16, Redis 7, sentry-laravel 4, atualizações do composer, tags fixas) | upgrade de versão sem mudança de estrutura | `ea99585`, `3962b4f`, `c83bd4a`, `4e03756`, `eb3dad3`, `70b1928`, `30f1859`, `989d7cc` | Não estrutural: são os mesmos componentes em outra versão. |
| D06 | Busca de pacientes com Laravel Scout + Meilisearch | POC | `a08461f`, `0494bd3`, `8629f57`; reverts `a9de541`, `307e564` e `c99efbb` (2023-06-06); #geral [2023-05-09 11:10] Rafael Lima: "é teste. duas semanas"; [2023-06-06 10:30] Marcos Teixeira: "não compensou" | Não estável: foi revertida em três semanas e não existe no HEAD. |
| D07 | Hotfix dos lembretes saindo 3h adiantados (UTC × horário de Brasília) | bug/hotfix | `81c9949` 2022-11-08; #geral [2022-11-08 21:52–23:41] Juliana Prado | Não estrutural: corrige uma comparação de fuso sem mudar componentes. |
| D08 | Demais correções de bug | bug/hotfix | `bb17563`, `13eb367`, `7be0a67`, `6ac7756`, `3c1ddda`, `a00525b`, `0ff7246`, `70931e1`, `c982411`, `db89af8`, `c068e49`, `9b91cf8` | Não estruturais: são correções locais. |
| D09 | Incidente do deploy travado em 12/04/2022 e os ajustes no `tenants:migrate` (progresso, seguir se um schema falhar, tempo por schema no log) | incidente sem mudança arquitetural | `docs/postmortems/2022-04-12-deploy-travado.md` (`a3612e0`); `6d40f5d`, `827eee1`, `d2bbdab`; #arquitetura [2022-04-20 11:30] Juliana Prado | Não estrutural: a mudança arquitetural que o incidente motivou é a [ADR-014](ADR-014-schema-unico-com-tenant-id.md). |
| D10 | Ajuste de timeout, tries e backoff do job e do worker após a instabilidade do Twilio | configuração trivial (depois de incidente) | `83763e2` 2024-03-12; #arquitetura [2024-03-12 09:50–10:01] Thiago Fonseca e Marcos Teixeira | Não estrutural: muda parâmetros de componentes que já existiam, sem componente nem fluxo novo. |
| D11 | Remoção da classe `EmailCanal` | refatoração interna (código morto) | `5b4aca3` 2023-12-05; desde `16d93d2` a classe já não era usada no binding | Não estrutural: o canal já estava fora da cadeia. O porquê de o e-mail ter saído é Needs Input na [ADR-015](ADR-015-whatsapp-como-canal-principal-de-lembretes.md). |
| D12 | Extração da disponibilidade da agenda para um serviço | refatoração interna | `e3b2252` 2025-01-21 (`app/Agenda/Disponibilidade.php`); `a09664a`; `8cd4f7d` | Não estrutural: a lógica muda de lugar dentro do monólito, sem mudar comportamento nem contrato. |
| D13 | Comandos de migração pontual (anexos para o S3, unificação de schemas) e a remoção deles depois de executados | decisão temporária | `220dd2e`, `f60eb60`; removidos em `d7a7363` 2022-08-09 | Não estável: são ferramentas de uso único, partes da implementação das ADR-011 e ADR-014. |
| D14 | Configurações de ambiente e de dev (pt-BR e fuso, log diário, health check, gzip, remoção do mailhog, entrypoint, banco de testes, `composer.lock` versionado) | configuração trivial | `9657955`, `abd9fdd`, `3f8c39d`, `239b90b`, `9ca4b39`, `eff7ee9`, `5bedfc9`, `23ac85a`, `d1d3c8e`, `40d1dc9`; #arquitetura [2023-07-05 10:05] Rafael Lima | Não estruturais: são ajustes de configuração sem efeito na arquitetura. |
| D15 | Evento de mudança de status do agendamento com listeners (log e aviso à lista de espera) | design de funcionalidade | `8aad4ed` 2022-10-04, `9c5c3ab` 2022-10-06, `3f24942` 2023-11-14 (`app/Events/AgendamentoStatusAlterado.php`) | Evidente e estável, mas não estrutural: são listeners síncronos dentro do monólito, sem fila nem integração nova, e nenhum rastro discute o assunto. |
