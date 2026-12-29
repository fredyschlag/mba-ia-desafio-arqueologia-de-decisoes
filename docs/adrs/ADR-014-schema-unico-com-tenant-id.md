# ADR-014: Schema único com tenant_id e escopo global na aplicação

- Status: Accepted
- Data: 2022-05-20
- Decisores: Rafael Lima, Juliana Prado, Marcos Teixeira, Thiago Fonseca, Beatriz Nogueira (participantes da reunião de 2022-05-20; a opção escolhida foi proposta por Rafael Lima e Marcos Teixeira)
- Relações: supersedes [ADR-003](ADR-003-schema-postgres-por-clinica.md); depends on [ADR-013](ADR-013-criptografia-de-campos-sensiveis.md); relates to [ADR-009](ADR-009-autenticacao-da-api-com-sanctum.md)

## Contexto e problema

No deploy de 2022-04-12, o `tenants:migrate` levou cerca de 5h30 para passar pelos 380 schemas, e as clínicas tiveram erro 500 enquanto seus schemas não eram migrados. Uma das ações do postmortem foi "Avaliar o modelo de multi-tenancy (responsável: Rafael)".

Na reunião de 2022-05-20, Rafael Lima listou os dois problemas que qualquer opção precisava resolver:

1. o tempo de migration cresce com o número de clínicas. Eram 380, e a previsão comercial era passar de 600 até o fim de 2023;
2. durante o deploy existe um estado misto, com parte das clínicas no schema novo e parte no antigo.

## Opções consideradas

- **(a) Manter um schema por clínica e rodar as migrations em paralelo.** Protótipo de Juliana Prado: 8 processos reduziriam 5h30 para perto de 50 minutos. Descartada porque "só reduz o tempo; não muda a natureza do problema": o tempo continua crescendo, o estado misto continua existindo e o paralelismo é limitado pela carga do banco. Thiago Fonseca lembrou que criar índices em tabelas grandes em paralelo pode derrubar o desempenho para todos.
- **(b) Um banco por clínica.** Levantada por Thiago Fonseca. Descartada porque piora a migração (380 bancos com conexões separadas) e complica custo e gestão de conexões, e "o limite de conexões do RDS já é uma preocupação hoje".
- **(c) Schema único com Row Level Security do Postgres.** Levantada por Beatriz Nogueira. Descartada porque conflita com o pool de conexões: a variável de sessão com a clínica poderia ser herdada pela requisição seguinte, e os jobs do worker teriam o mesmo cuidado. Além disso, "ninguém do time domina RLS". Rafael Lima registrou que a ideia pode ser revisitada se o time ganhar experiência.
- **(d) Schema único com coluna `tenant_id` e escopo global na aplicação.** Proposta de Rafael Lima e Marcos Teixeira.

## Decisão

Opção (d), "Escolhida" na ata: "A migration passa a rodar uma vez só, independentemente do número de clínicas, e o deploy deixa de ter estado misto".

- Todas as tabelas da clínica ganham `tenant_id` (`08fab1a`).
- A trait `BelongsToTenant` aplica um escopo global por `tenant_id` e preenche o campo na criação (`396964c`).
- Um middleware identifica a clínica do usuário logado ou do token da API (`e75b0d0`, `9356b12`). Os jobs carregam o tenant no payload.
- O `tenants:migrate` deixa de existir e volta a ser o `php artisan migrate` normal (`827b1b7`).
- Os dados de todos os schemas `clinica_<slug>` são copiados para o schema único, com verificação de contagem por tabela (`f60eb60`).
- Mitigações: testes de isolamento entre clínicas (`f61f605`) e revisão obrigatória de qualquer uso de `withoutGlobalScopes` ou `DB::table`.
- Condição: a unificação só começa com a criptografia de campos em produção (ADR-013).

## Consequências

### Positivas

- A migração em produção foi concluída numa janela de sábado: "contagens batendo em todas as tabelas. Sentry tranquilo até agora" (#arquitetura [2022-06-27 09:10] Thiago Fonseca).
- A ata registra como "efeito colateral bem-vindo" (Thiago Fonseca) a queda no número de conexões e no volume de metadados, com chance de usar uma instância de RDS menor. Ela também registra que isso "não foi motivo da escolha". Em [2023-10-17 15:04], Thiago Fonseca confirmou no #geral que "a conta caiu bastante depois disso".

### Negativas

- Riscos registrados na ata: uma consulta que fuja do escopo global (SQL cru, `DB::table`, `withoutGlobalScopes`) pode trazer dados de outra clínica, e a separação física deixa de existir.
- A reescrita de `lembretes:enfileirar` na unificação (`827b1b7`) passou a comparar o horário com o `now()` do Postgres, em UTC, e os lembretes saíram 3h adiantados até o hotfix `81c9949` de 2022-11-08 (#geral [2022-11-08 21:52–21:56] Juliana Prado e Marcos Teixeira).
- Na API, `827b1b7` identificou o tenant pelo header `X-Clinica` (`IdentificarTenantPorCabecalho`), e não pelo token, como a ata previa. Isso foi corrigido em `9356b12` (2022-07-12, "tenant identificado pelo dono do token").

## Divergência entre fontes

O motivo da unificação aparece de duas formas nas fontes.

- **Ata de 2022-05-20** (`contexto/atas/2022-05-20-reuniao-tenancy.md`, redigida por Marcos Teixeira; presentes Rafael Lima, Juliana Prado, Marcos Teixeira, Thiago Fonseca e Beatriz Nogueira): o motivo é o deploy. Sobre a economia, a ata diz: "**Não foi motivo da escolha**; Rafael pediu para não vender a mudança internamente como economia, porque o motivo é o deploy." O postmortem de 2022-04-14 (Thiago Fonseca) aponta na mesma direção, porque a avaliação nasce da causa raiz do deploy travado.
- **#geral de 2023-10-17** (`contexto/slack/geral.md`): [2023-10-17 15:00] Helena Duarte, "a unificação do banco foi pra economizar no RDS"; [2023-10-17 15:04] Thiago Fonseca, "sim, a conta caiu bastante depois disso".

**Fonte adotada: a ata de 2022-05-20.** Ela foi escrita no dia da decisão, por quem participou dela, e discute e descarta explicitamente o argumento de custo. A fala de Helena Duarte é de memória, 17 meses depois. Ela não estava na reunião, e o `contexto/LEIA-ME.md` avisa que "as pessoas falam de memória". A resposta de Thiago Fonseca confirma o efeito (a conta caiu), que a ata já previa como efeito colateral, mas não o motivo.

## Evidências

### Commits

- `396964c`, 2022-06-07: "feat: escopo global de tenant nos models"
- `e75b0d0`, 2022-06-08: "feat: middleware IdentificarTenant"
- `08fab1a`, 2022-06-09: "feat: tabelas da clínica no schema public com tenant_id"
- `f60eb60`, 2022-06-14: "chore: comando para copiar os dados dos schemas"
- `f61f605`, 2022-06-21: "test: isolamento entre clínicas"
- `827b1b7`, 2022-06-28: "refactor: remove schema por clínica"
- `9356b12`, 2022-07-12: "fix(api): tenant identificado pelo dono do token"

### Arquivos

- `app/Tenancy/BelongsToTenant.php`
- `app/Tenancy/TenantScope.php`
- `app/Http/Middleware/IdentificarTenant.php`
- `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`
- `app/Console/Commands/UnificarSchemas.php`
- `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`

### Rastros

- `docs/postmortems/2022-04-12-deploy-travado.md`: Thiago Fonseca, 2022-04-14, "Causa raiz" e "Ações".
- `contexto/atas/2022-05-20-reuniao-tenancy.md`: ata de 2022-05-20, redigida por Marcos Teixeira.
- `contexto/emails/2022-05-03-dpo-criptografia.md`: Paula Mendes, 2022-05-03 17:42, item 4.
- `contexto/slack/arquitetura.md`: [2022-05-20 12:30] Rafael Lima ("ata da reunião de hoje tá no Notion"); [2022-06-27 09:10] Thiago Fonseca.
- `contexto/slack/geral.md`: [2022-11-08 21:52–21:56] Juliana Prado e Marcos Teixeira; [2023-10-17 15:00] Helena Duarte; [2023-10-17 15:04] Thiago Fonseca.
