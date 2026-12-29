# ADR-008: API REST no monólito, versionada na URL (/api/v1)

- Status: Accepted
- Data: 2021-02-17
- Decisores: Rafael Lima, Beatriz Nogueira (#arquitetura, 2021-02-17)
- Relações: relates to [ADR-001](ADR-001-monolito-laravel-com-blade.md)

## Contexto e problema

Em 2021-02-17, Rafael Lima e Beatriz Nogueira fecharam o escopo da primeira versão do app do paciente: ver horários livres, marcar, ver os agendamentos e cancelar. Até ali, tudo no sistema era Blade, sem API (ADR-001). Beatriz Nogueira apontou a restrição principal: "app de loja não dá pra forçar atualização, tem paciente que vai ficar meses com a versão velha instalada".

## Opções consideradas

1. REST com a versão na URL (`/api/v1/...`), proposta por Beatriz Nogueira: na URL a versão "é mais fácil de enxergar no log e de rotear. e no app é só a base url".
2. Versão no header, levantada por Marcos Teixeira como talvez mais "correta". Beatriz Nogueira respondeu que "até seria", mas a URL é mais simples.

Needs Input: `docs/ARQUITETURA.md` (julho de 2019) previa "App do paciente em React Native, consumindo uma API GraphQL", mas a conversa de 2021-02-17 não menciona GraphQL. Não se sabe se ele foi considerado e por que ficou de fora.

## Decisão

Opção 1. Rafael Lima: "vai de URL. simples".

- A API mora no mesmo monólito, em `routes/api.php` ([2021-02-17 10:03] Rafael Lima).
- O contrato não pode ser quebrado. Se mudar muito, vira `/api/v2`, e a v1 continua viva até o pessoal atualizar ([2021-02-17 10:11] Beatriz Nogueira).
- Fechamento: "REST, /api/v1, Sanctum com um token por dispositivo" ([2021-02-17 10:30] Rafael Lima). A autenticação é a ADR-009.

## Consequências

### Positivas

- A v1 foi para produção em 2021-03-24 (#arquitetura [2021-03-24 10:05] Beatriz Nogueira).
- O upgrade para Laravel 10 não mudou "nada pra fora" na API (#arquitetura [2023-07-05 10:04–10:05] Beatriz Nogueira e Rafael Lima).
- "o app 3.0 continua usando /api/v1, não precisou de v2" (#arquitetura [2023-08-01 14:30] Beatriz Nogueira).

### Negativas

- No incidente de 2022-04-12, o app do paciente teve "erro 500 em `GET /api/v1/agendamentos` e no fluxo de marcação" para as clínicas não migradas (postmortem de 2022-04-14, "Impacto").
- O contrato da v1 foi documentado fora do repositório, num workspace do Postman ([2021-02-22 11:00] Beatriz Nogueira), e o link no README chegou a ficar quebrado ([2022-01-19 14:00] Beatriz Nogueira).

## Evidências

### Commits

- `4381c6b`, 2021-03-02: "feat(api): instala sanctum" (primeira alteração de `routes/api.php`)
- `e75f608`, 2021-03-04: "feat(api): login do paciente por token"
- `c1f87bc`, 2021-03-09: "feat(api): horários livres do profissional"
- `5d1b376`, 2021-03-11: "feat(api): agendamentos do paciente"
- `b267361`, 2021-03-17: "feat(api): cancelamento pelo app"
- `4f09b9c`, 2021-03-23: "test(api): endpoints da v1"

### Arquivos

- `routes/api.php`
- `app/Http/Controllers/Api/V1/AgendamentoController.php`
- `app/Http/Resources/AgendamentoResource.php`
- `tests/Feature/Api/AgendamentosTest.php`

### Rastros

- `contexto/slack/arquitetura.md`: [2021-02-17 10:00–10:16] Rafael Lima, Beatriz Nogueira e Marcos Teixeira (decisão em [2021-02-17 10:16] Rafael Lima); [2021-02-17 10:30] Rafael Lima; [2021-03-24 10:05] Beatriz Nogueira; [2023-08-01 14:30] Beatriz Nogueira.
- `docs/ARQUITETURA.md`: Rafael Lima, julho de 2019, "Próximos passos".
- `docs/postmortems/2022-04-12-deploy-travado.md`: Thiago Fonseca, 2022-04-14, "Impacto".

## Needs Input

- Se GraphQL, previsto em `docs/ARQUITETURA.md`, foi considerado em 2021 e por que ficou de fora.
