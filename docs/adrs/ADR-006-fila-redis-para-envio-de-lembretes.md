# ADR-006: Envio de lembretes por fila Redis com worker dedicado

- Status: Accepted
- Data: 2020-02-12
- Decisores: Rafael Lima, Marcos Teixeira, Juliana Prado (#arquitetura, 2020-02-11 e 2020-02-12)
- Relações: nenhuma

## Contexto e problema

Em 2020-02-11, a Clínica Movimento reclamou que pacientes recebiam o mesmo lembrete duas ou três vezes. Marcos Teixeira encontrou a causa no log: o comando `lembretes:enviar` tinha levado 14 minutos para rodar, e, como o cron o chama a cada 10 minutos, "a próxima execução começa antes da anterior acabar e as duas pegam os mesmos agendamentos". Juliana Prado completou: quando o comando foi escrito, eram 3 clínicas e ele rodava em 20 segundos. O envio era síncrono, uma conexão SMTP por e-mail, e o SMTP da VPS fica lento de tarde.

## Opções consideradas

1. Só acrescentar `withoutOverlapping` ao agendamento. Juliana Prado observou que isso "resolve a duplicação, não o tempo", porque a execução seguinte só pula e os lembretes atrasam.
2. Fila com o driver `database`. Era o mais fácil, sem nada novo para subir (Marcos Teixeira). Rafael Lima descartou porque o worker fica fazendo polling e lock na tabela `jobs`, o que "pesaria no Postgres, que já fica apertado na VPS de tarde", e porque não estava claro em qual schema essa tabela ficaria.
3. SQS. Descartada porque a empresa não estava na AWS: "não vou abrir conta na aws só pra ter fila. se um dia a gente for pra lá a gente revê" (Rafael Lima).
4. Redis num contêiner na VPS, com o worker num contêiner separado (Marcos Teixeira; Juliana Prado: "redis eu topo, é leve").

## Decisão

Opção 4, decidida por Rafael Lima em [2020-02-12 10:25]: "fechado: redis + worker dedicado".

- O comando passa a se chamar `lembretes:enfileirar`. Ele só seleciona o que tem que sair e despacha um job por lembrete.
- O job `EnviarLembreteAgendamento` vai para a fila `notificacoes`, separada da `default` "pq vai ter outras coisas lá".
- O `withoutOverlapping` entra junto ([2020-02-11 09:33] Rafael Lima).
- Uma trava em cache por agendamento impede despachar o mesmo lembrete duas vezes ([2020-02-12 10:28] Juliana Prado; [2020-02-12 10:29] Marcos Teixeira).
- O worker roda num contêiner próprio, com supervisor para reiniciá-lo se cair ([2020-02-17 09:40] Marcos Teixeira).

## Consequências

### Positivas

- "o enfileirar tá rodando em 3 segundos agora" (#arquitetura [2020-02-17 11:20] Juliana Prado).
- "nenhuma reclamação de duplicado desde ontem" (#arquitetura [2020-02-18 09:05] Marcos Teixeira).
- No incidente de 2022-04-12, os jobs de lembrete "ficaram no Redis e puderam ser reprocessados" (postmortem de 2022-04-14).

### Negativas

- No incidente de 2022-04-12, os jobs da fila `notificacoes` falharam para as clínicas não migradas, o worker teve de ser pausado manualmente, e o postmortem registra que "não existe procedimento para pausar o worker durante deploy com migration".
- Em 2024-03-11, com o provedor de SMS instável, apareceram jobs presos e lembretes repetidos, porque o worker matava o job antes do timeout do próprio job (#arquitetura [2024-03-12 09:50–09:52] Thiago Fonseca). Os parâmetros foram ajustados em `83763e2`.

## Evidências

### Commits

- `e4cf1d5`, 2020-02-12: "redis e worker no docker-compose"
- `2fb26b9`, 2020-02-13: "job de envio do lembrete"
- `d79772d`, 2020-02-17: "lembretes:enviar vira lembretes:enfileirar" (inclui o `withoutOverlapping` no `app/Console/Kernel.php`)
- `6252025`, 2020-02-19: "tabela de failed jobs"
- `8142e75`, 2020-02-27: "evita lembrete duplicado na fila" (`Cache::add` por agendamento)

### Arquivos

- `app/Jobs/EnviarLembreteAgendamento.php`
- `app/Console/Commands/EnfileirarLembretes.php`
- `app/Console/Kernel.php`
- `scripts/supervisor/horalis-worker.conf`
- `config/queue.php`

### Rastros

- `contexto/slack/arquitetura.md`: [2020-02-11 09:12–09:36] Marcos Teixeira, Juliana Prado e Rafael Lima; [2020-02-12 10:10–10:29] Marcos Teixeira, Rafael Lima e Juliana Prado (decisão em [2020-02-12 10:25] Rafael Lima); [2020-02-17 09:40] Marcos Teixeira; [2020-02-17 11:20] Juliana Prado; [2020-02-18 09:05] Marcos Teixeira.
- `docs/postmortems/2022-04-12-deploy-travado.md`: Thiago Fonseca, 2022-04-14.

## Needs Input

- Em [2020-02-12 10:19], Rafael Lima condicionou rever o SQS à ida para a AWS. A ida aconteceu (ADR-010), mas nenhuma fonte diz se o SQS foi reavaliado. Só se sabe que o Redis passou a ser o ElastiCache.
