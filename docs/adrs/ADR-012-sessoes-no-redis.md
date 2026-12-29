# ADR-012: Sessões web no Redis

- Status: Accepted
- Data: 2021-08-10
- Decisores: Rafael Lima (#arquitetura [2021-08-10 11:06])
- Relações: depends on [ADR-006](ADR-006-fila-redis-para-envio-de-lembretes.md); relates to [ADR-010](ADR-010-migracao-da-producao-para-aws.md)

## Contexto e problema

No mesmo dia do problema dos anexos (ADR-011), havia reclamação de "gente sendo deslogada do nada" ([2021-08-10 10:46] Thiago Fonseca). Juliana Prado explicou: "sessão também tá em arquivo, storage/framework/sessions. trocou de instância, perdeu a sessão" ([2021-08-10 10:47]).

## Opções consideradas

1. Tirar a segunda instância ([2021-08-10 10:50] Rafael Lima). Foi o paliativo imediato, o mesmo da ADR-011.
2. Guardar a sessão no Redis que já existia ([2021-08-10 11:06] Rafael Lima).

Needs Input: se outra forma de compartilhar a sessão foi considerada. As fontes não citam alternativas à opção 2.

## Decisão

Opção 2. Rafael Lima: "e no mesmo movimento a sessão vai pro Redis, que a gente já tem no ElastiCache" e "sessão é só SESSION_DRIVER=redis, usa a conexão que já existe" ([2021-08-10 11:13]). O commit `4e96d46` altera `config/session.php`, `config/cache.php` e o `.env.example`. Segundo o postmortem de 2022-04-14, a partir daí o ElastiCache serve "para fila e sessões".

## Consequências

### Positivas

- As duas instâncias voltaram ao balanceador com a sessão no Redis ([2021-08-18 08:50] Thiago Fonseca).

### Negativas

- Needs Input: as fontes não registram consequências negativas.

## Evidências

### Commits

- `4e96d46`, 2021-08-17: "feat: sessões no redis"

### Arquivos

- `config/session.php`
- `config/cache.php`
- `.env.example`

### Rastros

- `contexto/slack/arquitetura.md`: [2021-08-10 10:46] Thiago Fonseca; [2021-08-10 10:47] Juliana Prado; [2021-08-10 11:06] e [2021-08-10 11:13] Rafael Lima; [2021-08-18 08:50] Thiago Fonseca.
- `docs/postmortems/2022-04-12-deploy-travado.md`: Thiago Fonseca, 2022-04-14, "Contexto da infraestrutura".

## Needs Input

- Se houve alternativa ao Redis para a sessão.
- Consequências negativas observadas depois da mudança.
