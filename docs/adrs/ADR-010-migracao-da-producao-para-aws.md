# ADR-010: Migração da produção da VPS para a AWS

- Status: Accepted
- Data: 2021-06-07
- Decisores: Needs Input (o registro é de Rafael Lima, anunciando a migração já concluída)
- Relações: supersedes [ADR-004](ADR-004-hospedagem-em-vps-unica.md); relates to [ADR-006](ADR-006-fila-redis-para-envio-de-lembretes.md)

## Contexto e problema

Needs Input: nenhuma fonte registra por que a produção saiu da VPS (ADR-004), nem quando isso foi decidido. Só existe o registro da migração concluída. O único antecedente é de 2020-02-12, quando Rafael Lima descartou o SQS dizendo "não vou abrir conta na aws só pra ter fila. se um dia a gente for pra lá a gente revê" (ADR-006).

## Opções consideradas

1. Migrar para a AWS.

Needs Input: se outros provedores ou formas de hospedagem foram consideradas. As fontes não citam alternativas.

## Decisão

A produção foi para a AWS. Em [2021-06-07 09:35], Rafael Lima registrou: "a migração da VPS pra AWS terminou na sexta. RDS, ElastiCache, aplicação e worker rodando lá. a VPS desliga dia 30".

O postmortem de 2022-04-14 descreve a infraestrutura assim:

- Postgres gerenciado na AWS (RDS), uma instância;
- "Duas instâncias da aplicação Laravel atrás de um balanceador";
- "Um contêiner de worker para as filas";
- Redis gerenciado (ElastiCache) para fila e sessões;
- deploy feito pela pipeline, que atualiza o código nas duas instâncias, migra e reinicia o worker.

No repositório:

- `69b2887` (2021-05-11) prepara a aplicação para rodar atrás do load balancer (`TrustProxies` e log em `stderr`);
- `cad4e26` (2021-06-08) remove o script de deploy da VPS e a seção de deploy do README.

O commit `d93c79b` (2021-06-15) cria o serviço `scheduler` no `docker-compose.yml`, que é o ambiente de desenvolvimento. Ele não mostra como o scheduler roda em produção.

## Consequências

### Positivas

- A aplicação passou a poder rodar com uma segunda instância atrás do balanceador. A primeira tentativa foi em [2021-08-10 09:12] (Thiago Fonseca), e as duas instâncias voltaram a funcionar em [2021-08-18 08:50] (Thiago Fonseca), depois das ADR-011 e ADR-012.

### Negativas

- A segunda instância expôs o estado guardado no disco local: anexos dando 404 e usuários deslogados (#arquitetura [2021-08-10 10:40–10:47]). Ela foi retirada até que as ADR-011 e ADR-012 resolvessem o problema.
- "o limite de conexões do RDS já é uma preocupação hoje" (ata de 2022-05-20, opção b).
- As atualizações do RDS exigem uma janela de indisponibilidade, como os 10 minutos agendados em [2024-02-07 09:40] (Thiago Fonseca).

## Evidências

### Commits

- `69b2887`, 2021-05-11: "chore: configuração para rodar atrás do load balancer"
- `cad4e26`, 2021-06-08: "chore: remove script de deploy da vps"
- `d93c79b`, 2021-06-15: "feat(infra): scheduler em contêiner próprio" (só o compose de dev)

### Arquivos

- `app/Http/Middleware/TrustProxies.php`
- `scripts/deploy.sh` (removido em `cad4e26`)
- `docker-compose.yml`

### Rastros

- `contexto/slack/arquitetura.md`: [2021-06-07 09:35] Rafael Lima; antecedente em [2020-02-12 10:19] Rafael Lima; [2021-08-10 09:12] e [2021-08-18 08:50] Thiago Fonseca; [2024-02-07 09:40] Thiago Fonseca.
- `docs/postmortems/2022-04-12-deploy-travado.md`: Thiago Fonseca, 2022-04-14, "Contexto da infraestrutura".
- `contexto/atas/2022-05-20-reuniao-tenancy.md`: ata de 2022-05-20, redigida por Marcos Teixeira, opção (b).

## Needs Input

- Motivo da migração para a AWS.
- Alternativas consideradas.
- Data da decisão e quem decidiu. Só existe o registro da conclusão, em 2021-06-07.
- Como o scheduler roda em produção. `d93c79b` só cria o serviço no compose de dev, e nenhum rastro descreve o scheduler na AWS.
- Como funciona a pipeline de deploy citada no postmortem. Não há arquivo de CI no repositório.
- Se o SQS foi reavaliado na migração, como Rafael Lima tinha dito em 2020-02-12.
