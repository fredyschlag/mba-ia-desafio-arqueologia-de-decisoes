# ADR-005: Sentry para captura de erros

- Status: Accepted
- Data: 2019-09-10
- Decisores: Needs Input (o commit `2bc64ae` é de Rafael Lima, mas nenhuma fonte mostra quem decidiu)
- Relações: nenhuma

## Contexto e problema

Needs Input: nenhuma fonte registra por que a captura de erros foi adotada em setembro de 2019, nem que problema ela resolvia. O único registro da adoção é o commit `2bc64ae`.

## Opções consideradas

1. Sentry.

Needs Input: se outras ferramentas foram avaliadas. As fontes não citam alternativas.

## Decisão

Integrar o Sentry ao tratamento de exceções da aplicação. O commit `2bc64ae` adiciona a dependência no `composer.json`, a configuração `config/sentry.php`, o envio no `app/Exceptions/Handler.php` e a variável `SENTRY_LARAVEL_DSN` no `.env.example`.

## Consequências

### Positivas

- No incidente de 2022-04-12, "o Sentry detectou o problema em dois minutos e agrupou os erros por mensagem, o que deixou claro que era a coluna faltando" (postmortem de 2022-04-14, "O que funcionou"). O primeiro sinal no Slack também veio dele (#arquitetura [2022-04-12 10:18] Thiago Fonseca).
- A integração foi mantida nos upgrades, inclusive na troca para o sentry-laravel 4 (`4e03756`, 2024-09-24).

### Negativas

- Needs Input: as fontes não registram consequências negativas.

## Evidências

### Commits

- `2bc64ae`, 2019-09-10: "sentry"
- `4e03756`, 2024-09-24: "chore(deps): sentry-laravel 4"

### Arquivos

- `config/sentry.php`
- `app/Exceptions/Handler.php`
- `.env.example`

### Rastros

- `docs/postmortems/2022-04-12-deploy-travado.md`: Thiago Fonseca, 2022-04-14, "O que funcionou" e a ação de alerta no Sentry.
- `contexto/slack/arquitetura.md`: [2022-04-12 10:18] Thiago Fonseca ("Sentry cheio de 'column convenio does not exist'").

## Needs Input

- Motivo da adoção e o problema que ela resolvia.
- Quem decidiu.
- Alternativas avaliadas, se houve.
