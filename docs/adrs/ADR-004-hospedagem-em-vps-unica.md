# ADR-004: Produção em uma única VPS, com deploy por script

- Status: Superseded
- Data: 2019-04-02
- Decisores: Rafael Lima (segundo a ata, a VPS foi "contratada pelo Rafael; ele cuida do servidor e dos backups")
- Relações: superseded by [ADR-010](ADR-010-migracao-da-producao-para-aws.md)

## Contexto e problema

O MVP precisava estar em produção no começo de julho de 2019 (ADR-001). No kickoff técnico, a hospedagem aparece entre os "outros pontos de stack": "Hospedagem: uma VPS contratada pelo Rafael; ele cuida do servidor e dos backups."

Needs Input: por que uma VPS e qual o provedor. As fontes não registram o motivo.

## Opções consideradas

1. Uma VPS única.

Needs Input: se outras formas de hospedagem foram consideradas. As fontes não citam alternativas.

## Decisão

Produção numa única VPS, com nginx, PHP-FPM, PostgreSQL e o cron no mesmo servidor (`docs/ARQUITETURA.md`, seção "Infraestrutura"). As fontes não concordam sobre quem cuidava do backup do banco (ver "Desencontro de fato entre fontes"). O deploy é feito pelo `scripts/deploy.sh`, e o agendamento pelo `scripts/crontab`, ambos do commit `48fa4b5`. O README da época dizia que o deploy "precisa de acesso SSH à VPS" (trecho removido em `cad4e26`).

## Consequências

### Positivas

- O MVP entrou no ar para as três parceiras em 2019-07-01 (#arquitetura [2019-07-01 09:00] Rafael Lima).

### Negativas

- O SMTP do provedor da VPS "fica lento de tarde" (#arquitetura [2020-02-11 09:22] Juliana Prado), o que contribuiu para os lembretes duplicados (ADR-006).
- O Postgres "já fica apertado na VPS de tarde" (#arquitetura [2020-02-12 10:15] Rafael Lima), e por isso o driver de fila `database` foi descartado.
- O SQS foi descartado porque a empresa não estava na AWS (#arquitetura [2020-02-12 10:18] Juliana Prado e [2020-02-12 10:19] Rafael Lima).
- Operação manual do disco do servidor: ele chegou a 85% por causa de dumps antigos (#arquitetura [2020-05-06 14:20] Marcos Teixeira e [2020-05-11 09:10] Rafael Lima).

## Desencontro de fato entre fontes

As fontes não concordam sobre quem fazia o backup do banco na VPS. O desencontro é sobre um fato da operação, e não sobre o motivo da decisão. Por isso esta ADR só registra as três versões, sem escolher uma:

- `contexto/atas/2019-04-02-kickoff-tecnico.md` (ata de 2019-04-02, redigida por Juliana Prado): a VPS foi "contratada pelo Rafael; ele cuida do servidor e dos backups".
- `docs/ARQUITETURA.md` (Rafael Lima, julho de 2019), seção "Infraestrutura": "com backup diário do banco feito pelo provedor".
- `contexto/slack/arquitetura.md`, [2020-05-06 14:20] Marcos Teixeira: "quem cuida dos backups?"; [2020-05-06 14:24] Rafael Lima: "eu. tem dump velho lá, limpo hoje".

## Evidências

### Commits

- `48fa4b5`, 2019-06-25: "script de deploy na vps"
- `e4cf1d5`, 2020-02-12: "redis e worker no docker-compose" (inclui `scripts/supervisor/horalis-worker.conf`)

### Arquivos

- `scripts/deploy.sh`
- `scripts/crontab`
- `scripts/supervisor/horalis-worker.conf`

### Rastros

- `contexto/atas/2019-04-02-kickoff-tecnico.md`: ata de 2019-04-02, redigida por Juliana Prado, seção 2 ("Outros pontos de stack").
- `docs/ARQUITETURA.md`: Rafael Lima, julho de 2019, seção "Infraestrutura".
- `contexto/slack/arquitetura.md`: [2020-02-11 09:22] Juliana Prado; [2020-02-12 10:15] Rafael Lima; [2020-05-06 14:20] Marcos Teixeira; [2020-05-06 14:24] Rafael Lima.

## Needs Input

- Motivo da escolha de uma VPS e o provedor.
- Alternativas de hospedagem consideradas, se houve.
