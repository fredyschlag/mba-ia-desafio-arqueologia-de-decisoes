# ADR-003: Isolamento dos dados de cada clínica em um schema Postgres próprio

- Status: Superseded
- Data: 2019-04-02
- Decisores: Helena Duarte, Rafael Lima, Juliana Prado (participantes do kickoff técnico)
- Relações: superseded by [ADR-014](ADR-014-schema-unico-com-tenant-id.md); depends on [ADR-002](ADR-002-postgresql-como-banco-de-dados.md)

## Contexto e problema

O sistema vai guardar dados de saúde de pacientes, que a LGPD trata como dados sensíveis. Helena Duarte trouxe ao kickoff a orientação do advogado da empresa (Dr. Otávio): os dados de cada clínica devem ficar isolados uns dos outros "da forma mais forte que for viável, para que um erro de programação não exponha pacientes de uma clínica para outra".

## Opções consideradas

1. Um schema por clínica no banco (`clinica_<slug>`), todos com as mesmas tabelas.
2. Banco único com uma coluna `clinica_id` em cada tabela, filtrando por ela nas consultas. Descartada pelo risco de vazamento: "basta uma consulta sem o filtro para mostrar dados de outra clínica".

## Decisão

Opção 1. Cada clínica ganha o próprio schema. A aplicação identifica a clínica pelo usuário logado e aponta para o schema certo em cada requisição. Segundo `docs/ARQUITETURA.md`, a implementação ficou assim:

- o schema `public` guarda só a tabela `tenants` e a `users`;
- o middleware `DefinirSchemaTenant` troca o `search_path` da conexão para o schema da clínica e o `public`;
- as migrations das tabelas da clínica ficam em `database/migrations/tenant` e rodam em todos os schemas com `php artisan tenants:migrate`;
- clínica nova é criada com `php artisan tenants:criar`.

## Consequências

### Positivas

- Com schemas separados, "uma consulta esquecida não enxerga outra clínica" (ata), e "um filtro esquecido numa consulta não tem como mostrar o paciente de outra clínica" (`docs/ARQUITETURA.md`).
- O middleware foi testado com dois schemas logo depois de criado (#arquitetura [2019-05-14 10:07] Juliana Prado).

### Negativas

- Passa a ser preciso rodar as migrations em todos os schemas e criar o schema quando uma clínica nova entra. Rafael Lima registrou isso na ata, e isso gerou os commits `797ec44` e `47031f4`.
- Migration de tabela da clínica colocada na pasta errada cria a tabela só no `public` "e a tela quebra" (`docs/ARQUITETURA.md`).
- Outras decisões precisaram responder em que schema cada coisa fica: a tabela de jobs da fila (#arquitetura [2020-02-12 10:16] Rafael Lima) e os tokens do app, que exigiram o header `X-Clinica` antes da autenticação (#arquitetura [2021-02-18 15:20] Rafael Lima).
- O tempo de migration cresce com o número de clínicas. Em 2022-04-12, o `tenants:migrate` levou cerca de 5h30 para passar por 380 schemas, e as clínicas não migradas tiveram erro 500 nesse intervalo (postmortem de 2022-04-14).

## Evidências

### Commits

- `3b304c1`, 2019-05-06: "wip tenancy"
- `7a4da6a`, 2019-05-08: "schema por clinica: migrations da clinica separadas e search_path no middleware"
- `797ec44`, 2019-05-10: "comando tenants:migrate"
- `47031f4`, 2019-05-17: "comando pra criar clinica nova (tenants:criar)"

### Arquivos

- `app/Http/Middleware/DefinirSchemaTenant.php`
- `app/Tenancy/GerenciadorSchemas.php`
- `app/Console/Commands/TenantsMigrate.php`
- `app/Console/Commands/CriarTenant.php`

### Rastros

- `contexto/atas/2019-04-02-kickoff-tecnico.md`: ata de 2019-04-02, redigida por Juliana Prado, seção 3 ("Dados das clínicas e LGPD").
- `docs/ARQUITETURA.md`: Rafael Lima, julho de 2019, seção "Banco de dados e clínicas".
- `contexto/slack/arquitetura.md`: [2019-05-14 10:07] Juliana Prado e [2019-05-14 10:09] Rafael Lima.
- `docs/postmortems/2022-04-12-deploy-travado.md`: Thiago Fonseca, 2022-04-14, "Resumo" e "Causa raiz".
