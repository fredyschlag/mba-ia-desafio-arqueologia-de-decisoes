# ADR-002: PostgreSQL como banco de dados

- Status: Accepted
- Data: 2019-04-01
- Decisores: Rafael Lima (segundo a ata, "o Rafael já deixou configurado")
- Relações: nenhuma

## Contexto e problema

O projeto inicial já foi criado apontando para o PostgreSQL. No kickoff técnico do dia seguinte, a ata registra o banco entre os "outros pontos de stack", sem discussão: "Banco: Postgres (o Rafael já deixou configurado)".

Needs Input: por que o PostgreSQL foi escolhido. Nenhuma fonte registra o motivo.

## Opções consideradas

1. PostgreSQL.

Needs Input: se outros bancos foram considerados. As fontes não citam alternativas.

## Decisão

Usar PostgreSQL como banco da aplicação. O commit `c5c258b` configura `DB_CONNECTION=pgsql` no `.env.example` e um serviço `postgres:11` no `docker-compose.yml`.

## Consequências

### Positivas

- O isolamento por clínica decidido no mesmo kickoff usa schemas do Postgres e a troca do schema ativo da conexão por requisição (ADR-003, commit `7a4da6a`).
- O banco foi atualizado no compose de dev (Postgres 13 em `ea99585`, 15 em `3962b4f`, 16 em `c83bd4a`) sem troca de SGBD. Em produção passou a rodar no RDS (postmortem de 2022-04-14).

### Negativas

- Needs Input: as fontes não registram consequências negativas atribuídas à escolha do PostgreSQL.

## Evidências

### Commits

- `c5c258b`, 2019-04-01: "projeto inicial (laravel 5.8)", com `DB_CONNECTION=pgsql` e a imagem `postgres:11`
- `c83bd4a`, 2024-05-14: "chore(infra): postgres 16"

### Arquivos

- `.env.example`
- `docker-compose.yml`
- `config/database.php`

### Rastros

- `contexto/atas/2019-04-02-kickoff-tecnico.md`: ata de 2019-04-02, redigida por Juliana Prado, seção 2: "Banco: Postgres (o Rafael já deixou configurado)".
- `docs/postmortems/2022-04-12-deploy-travado.md`: Thiago Fonseca, 2022-04-14: "Postgres gerenciado na AWS (RDS)".

## Needs Input

- Motivo da escolha do PostgreSQL.
- Alternativas consideradas, se houve.
