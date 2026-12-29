# Mapeamento de candidatos a ADR (onda 1)

Artefato intermediário. Nenhuma ADR foi escrita nesta onda.

Base: `main` em `683762f`. Fontes lidas, nesta ordem: `contexto/LEIA-ME.md`, `contexto/atas/2019-04-02-kickoff-tecnico.md`, `contexto/atas/2022-05-20-reuniao-tenancy.md`, `contexto/emails/2022-05-03-dpo-criptografia.md`, `contexto/slack/arquitetura.md`, `contexto/slack/geral.md`, `docs/ARQUITETURA.md`, `docs/postmortems/2022-04-12-deploy-travado.md` e o `git log --reverse --name-status` completo (163 commits), com `git show` nos commits-chave.

Como citar:

- **commit**: hash curto + data do autor (`git log --date=short`);
- **Slack**: canal + `[AAAA-MM-DD HH:MM] Autor`, como aparece no export;
- **ata / e-mail / postmortem**: arquivo + data do documento + autor ou redator.

Os IDs `C01`…`C15` são provisórios. A numeração `ADR-NNN` sai na próxima onda, seguindo a ordem da coluna "Data proposta".

---

## a) Candidatos a ADR, em ordem cronológica

| ID | Decisão (uma frase) | Categoria | Janela (1º registro → último commit que implementa) | Commits que implementam | Arquivo tocado | Rastros com o porquê | Alternativas citadas | Data proposta | Status provável no HEAD |
|----|---------------------|-----------|------------------------------|-------------------------|----------------|----------------------|----------------------|---------------|-------------------------|
| C01 | O Horalis é um monólito PHP/Laravel com telas renderizadas no servidor em Blade, sem front-end separado nem build de JS. | tecnologia base | 2019-04-01 (`c5c258b`) → 2019-04-04 (`5a498bb`) | `c5c258b` 2019-04-01; `92b00f0` 2019-04-01 ("vamos de blade puro"); `5a498bb` 2019-04-04 | `webpack.mix.js` (removido em `92b00f0`); `resources/views/layouts/painel.blade.php` | ata kickoff 2019-04-02 (redação Juliana Prado), seção 2: o time domina PHP/Laravel, o prazo do MVP é de 3 meses, as telas são formulários e listagens | Node no back-end + SPA em React (descartada: ninguém tinha experiência e o prazo não comportava a curva de aprendizado) | 2019-04-01 | Accepted |
| C02 | PostgreSQL como banco de dados da aplicação. | tecnologia base | 2019-04-01 (`c5c258b`) → 2019-04-01 (`c5c258b`) | `c5c258b` 2019-04-01 (`DB_CONNECTION=pgsql`, `postgres:11` no compose) | `.env.example`; `docker-compose.yml` | ata kickoff 2019-04-02 (Juliana Prado): só "Banco: Postgres (o Rafael já deixou configurado)". **Porquê: Needs Input** | **Needs Input** | 2019-04-01 | Accepted |
| C03 | Isolar os dados de cada clínica num schema Postgres próprio (`clinica_<slug>`), trocando o `search_path` a cada requisição. | persistência | 2019-04-02 (ata) → 2019-05-17 (`47031f4`) | `3b304c1` 2019-05-06; `7a4da6a` 2019-05-08; `797ec44` 2019-05-10; `47031f4` 2019-05-17 | `app/Http/Middleware/DefinirSchemaTenant.php`; `app/Tenancy/GerenciadorSchemas.php`; `app/Console/Commands/TenantsMigrate.php` | ata kickoff 2019-04-02 (Juliana Prado), seção 3: orientação do advogado (Dr. Otávio) sobre dado de saúde ser dado sensível na LGPD; `docs/ARQUITETURA.md` (Rafael, jul/2019) | banco único com coluna `clinica_id` (descartada pelo risco de uma consulta sem filtro vazar dados de outra clínica) | 2019-04-02 | Superseded (por C14) |
| C04 | Produção numa única VPS (nginx, PHP-FPM, Postgres e cron no mesmo servidor), com deploy por script via SSH. | deploy/infra | 2019-04-02 (ata) → 2019-06-25 (`48fa4b5`) | `48fa4b5` 2019-06-25 | `scripts/deploy.sh`; `scripts/crontab` | ata kickoff 2019-04-02 (Juliana Prado): "uma VPS contratada pelo Rafael; ele cuida do servidor e dos backups"; `docs/ARQUITETURA.md`, seção Infraestrutura. **Porquê: Needs Input** | **Needs Input** | 2019-04-02 | Superseded (por C10) |
| C05 | Sentry para capturar e agrupar os erros da aplicação. | observabilidade | 2019-09-10 (`2bc64ae`) → 2019-09-10 (`2bc64ae`) | `2bc64ae` 2019-09-10 | `config/sentry.php`; `app/Exceptions/Handler.php` | Nenhum rastro diz o porquê. O uso aparece no postmortem 2022-04-14 (Thiago Fonseca, "O que funcionou") e no #arquitetura [2022-04-12 10:18] Thiago Fonseca. **Porquê: Needs Input** | **Needs Input** | 2019-09-10 | Accepted (`4e03756` 2024-09-24 sobe o sentry-laravel para a v4) |
| C06 | Tirar o envio de lembretes de dentro do comando agendado: o comando `lembretes:enfileirar` despacha um job por lembrete numa fila Redis (`notificacoes`), consumida por um worker dedicado, com `withoutOverlapping` e uma trava em cache contra duplicidade. | comunicação | 2020-02-11 (#arquitetura) → 2020-02-27 (`8142e75`) | `e4cf1d5` 2020-02-12; `2fb26b9` 2020-02-13; `d79772d` 2020-02-17; `6252025` 2020-02-19; `8142e75` 2020-02-27 | `app/Jobs/EnviarLembreteAgendamento.php`; `app/Console/Commands/EnfileirarLembretes.php`; `scripts/supervisor/horalis-worker.conf` | #arquitetura [2020-02-11 09:12–09:36] Marcos Teixeira, Juliana Prado, Rafael Lima: lembrete duplicado porque o comando levava 14 min e o cron chama a cada 10; envio síncrono por SMTP lento. [2020-02-12 10:10–10:29]: escolha do Redis | (1) só `withoutOverlapping`: resolve a duplicação, não o tempo ([2020-02-11 09:31] Juliana Prado); (2) driver `database`: polling e lock pesariam no Postgres da VPS, e não se sabia em qual schema a tabela ficaria ([2020-02-12 10:15–10:16] Rafael Lima); (3) SQS: não estavam na AWS ([2020-02-12 10:18–10:19] Juliana Prado, Rafael Lima) | 2020-02-12 | Accepted (`QUEUE_CONNECTION=redis`; serviço `worker` no compose) |
| C07 | Lembretes por SMS através de um provedor externo (Twilio), atrás da interface `CanalLembrete`, com um canal único para todas as clínicas definido no `.env`. | comunicação | 2020-03-10 (#arquitetura) → 2020-03-16 (`ecca671`) | `850b301` 2020-03-10; `8aad430` 2020-03-12; `ecca671` 2020-03-16 | `app/Lembretes/CanalLembrete.php`; `app/Lembretes/Canais/SmsTwilio.php`; `config/lembretes.php` | #arquitetura [2020-03-10 10:02–10:31] Helena Duarte (faltas a 22% na Odonto Vila Mariana, "paciente não lê e-mail"), Rafael Lima (Twilio: "API simples e tem número brasileiro"; interface para acomodar WhatsApp depois) | (1) continuar só no e-mail, ajustando texto e horário ([10:12] Marcos Teixeira; rejeitada em [10:14] Helena Duarte e [10:15] Rafael Lima); (2) WhatsApp oficial, "bem burocrático" ([10:10] Juliana Prado), adiado. Outros provedores de SMS: **Needs Input** | 2020-03-10 | Accepted, amended by C15 (SMS passa a ser o fallback) |
| C08 | Expor uma API REST para o app do paciente dentro do próprio monólito, com a versão na URL (`/api/v1`) e sem quebrar o contrato. Mudança incompatível vira `/api/v2`. | versionamento de API | 2021-02-17 (#arquitetura) → 2021-03-23 (`4f09b9c`) | `4381c6b` 2021-03-02; `e75f608` 2021-03-04; `c1f87bc` 2021-03-09; `5d1b376` 2021-03-11; `b267361` 2021-03-17; `4f09b9c` 2021-03-23 | `routes/api.php`; `app/Http/Controllers/Api/V1/AgendamentoController.php` | #arquitetura [2021-02-17 10:03–10:16] Rafael Lima ("a api mora no mesmo monolito"), Beatriz Nogueira (app de loja não força atualização; versão na URL aparece no log e é fácil de rotear). Confirmação de estabilidade: [2023-08-01 14:30] Beatriz Nogueira | (1) versão no header ([10:13] Marcos Teixeira); (2) GraphQL aparece só como plano em `docs/ARQUITETURA.md` ("Próximos passos"), sem discussão de descarte: **Needs Input** | 2021-02-17 | Accepted |
| C09 | Autenticar o app do paciente com Laravel Sanctum: token opaco guardado no banco, um por dispositivo, revogado apagando a linha. | autenticação | 2021-02-17 (#arquitetura) → 2021-03-04 (`e75f608`) | `4381c6b` 2021-03-02; `e75f608` 2021-03-04 | `config/sanctum.php`; `app/Http/Controllers/Api/V1/AuthController.php` | #arquitetura [2021-02-17 10:20–10:30] Beatriz Nogueira, Juliana Prado (JWT stateless é difícil de revogar), Rafael Lima ("revogar é apagar a linha"); [2021-02-18 15:12–15:20]: tabela de tokens no schema da clínica, slug no login e header `X-Clinica` | JWT com o pacote tymon/jwt-auth, com blacklist em cache ou token curto com refresh ([10:20] e [10:25] Beatriz Nogueira; descartado em [10:27] Rafael Lima: "a gente reinventa sessão em cima de jwt") | 2021-02-17 | Accepted |
| C10 | Migrar a produção da VPS para a AWS: "RDS, ElastiCache, aplicação e worker rodando lá" (#arquitetura [2021-06-07 09:35]), com "duas instâncias da aplicação Laravel atrás de um balanceador" e "um contêiner de worker" (postmortem 2022-04-14). | deploy/infra | 2021-05-11 (`69b2887`) → 2021-06-08 (`cad4e26`) | `69b2887` 2021-05-11 (configuração para rodar atrás do load balancer); `cad4e26` 2021-06-08 (remove o deploy da VPS). Só do compose de dev: `d93c79b` 2021-06-15 (scheduler em contêiner próprio no `docker-compose.yml`) | `scripts/deploy.sh` (removido em `cad4e26`); `app/Http/Middleware/TrustProxies.php` | #arquitetura [2021-06-07 09:35] Rafael Lima: só registra que a migração terminou e que a VPS desliga no dia 30; postmortem 2022-04-14 (Thiago Fonseca), "Contexto da infraestrutura". Antecedente: [2020-02-12 10:19] Rafael Lima ("se um dia a gente for pra lá a gente revê"). **Porquê: Needs Input** | **Needs Input** | 2021-06-07 | Accepted (infra descrita no postmortem 2022-04-14; nenhum script de VPS no HEAD) |
| C11 | Guardar os anexos num bucket S3 privado, com download por URL pré-assinada de curta duração (`temporaryUrl`), em vez do disco local do servidor. | persistência | 2021-08-10 (#arquitetura e `72295a3`) → 2021-08-12 (`220dd2e`) | `72295a3` 2021-08-10; `1eec607` 2021-08-11; `220dd2e` 2021-08-12 | `app/Anexos/ArmazenamentoAnexos.php`; `config/filesystems.php`; `app/Console/Commands/MigrarAnexosParaS3.php` | #arquitetura [2021-08-10 10:40–11:12] Marcos Teixeira (anexo dando 404), Juliana Prado (disco local; upload numa instância, download em outra), Rafael Lima ("o arquivo nunca fica público"), Thiago Fonseca (bucket com bloqueio público, criptografia e role só com put/get); [2021-08-18 08:50] Thiago Fonseca (cerca de 41 mil arquivos copiados) | Nenhuma alternativa de armazenamento citada; tirar a segunda instância foi só paliativo ([2021-08-10 10:50] Rafael Lima). **Needs Input** | 2021-08-10 | Accepted (`temporaryUrl` em `ArmazenamentoAnexos`; S3 local no compose) |
| C12 | Guardar as sessões web no Redis (`SESSION_DRIVER=redis`) em vez de arquivos locais, para que qualquer instância atenda qualquer usuário. | persistência (estado da sessão) | 2021-08-10 (#arquitetura) → 2021-08-17 (`4e96d46`) | `4e96d46` 2021-08-17 | `config/session.php`; `.env.example` | #arquitetura [2021-08-10 10:46–10:47] Thiago Fonseca, Juliana Prado (usuário deslogado ao trocar de instância; sessão em `storage/framework/sessions`); [11:06] e [11:13] Rafael Lima ("a sessão vai pro Redis, que a gente já tem no ElastiCache") | Nenhuma citada. **Needs Input** | 2021-08-10 | Accepted (`SESSION_DRIVER=redis` no `.env.example`) |
| C13 | Criptografar na aplicação, campo a campo, `cpf` e `notas_clinicas` (cast `encrypted`), e buscar CPF por um `cpf_hash` HMAC-SHA256 com chave própria, antes de qualquer unificação de dados. | persistência | 2022-05-03 (e-mail da DPO) → 2022-05-24 (`0b019de`) | `1be1d22` 2022-05-10; `98ff77d` 2022-05-12; `1896d92` 2022-05-17; `0b019de` 2022-05-24 | `app/Criptografia/HashCpf.php`; `app/Models/Paciente.php`; `app/Console/Commands/CriptografarDadosPacientes.php` | e-mail 2022-05-03 17:42, Paula Mendes (DPO), itens 1 a 4; resposta de Rafael Lima em 2022-05-04 09:15 ("Vamos fazer a criptografia de CPF e notas clínicas antes de qualquer unificação") e encaminhamento às 09:21; ata 2022-05-20 (redação Marcos Teixeira), seção "Condição para a migração" | (1) confiar só na criptografia em repouso do RDS: insuficiente, porque não protege contra acesso pela aplicação nem contra consultas (e-mail, item 2); (2) unificar ao mesmo tempo, ou "criptografar depois": não recomendado (e-mail, item 4) | 2022-05-04 | Accepted (casts `encrypted` em `Paciente` e `Agendamento`) |
| C14 | Trocar o schema por clínica por um schema único com `tenant_id` em todas as tabelas da clínica, escopo global (`BelongsToTenant`/`TenantScope`) e um middleware que identifica o tenant pelo usuário ou pelo dono do token. `tenants:migrate` deixa de existir. | persistência | 2022-04-14 (postmortem) → 2022-07-12 (`9356b12`) | `396964c` 2022-06-07; `e75b0d0` 2022-06-08; `08fab1a` 2022-06-09; `f60eb60` 2022-06-14; `f61f605` 2022-06-21; `827b1b7` 2022-06-28; `9356b12` 2022-07-12 | `app/Tenancy/BelongsToTenant.php`; `app/Http/Middleware/IdentificarTenant.php`; `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`; `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php` | postmortem 2022-04-14 (Thiago Fonseca): 5h30 de migration em 380 schemas e estado misto durante o deploy, com a ação "Avaliar o modelo de multi-tenancy"; ata 2022-05-20 (redação Marcos Teixeira): opção (d) escolhida; #arquitetura [2022-06-27 09:10] Thiago Fonseca (janela de migração concluída) | (a) manter os schemas e migrar em paralelo; (b) um banco por clínica; (c) schema único com Row Level Security do Postgres. As três estão descartadas, com motivo, na ata de 2022-05-20 | 2022-05-20 | Accepted (supersedes C03). **Divergência registrada em (d)** |
| C15 | WhatsApp, pela Cloud API da Meta e sem intermediário, vira o canal principal dos lembretes, só para paciente com `aceita_whatsapp`. Se não houver aceite ou o envio falhar, sai SMS (cadeia `CanalComFallback`). | troca de componente crítico | 2020-03-10 (#arquitetura, primeiro pedido de WhatsApp) → 2023-09-19 (`0e38e8f`) | `174d1ba` 2023-09-05; `e1dc55f` 2023-09-06; `16d93d2` 2023-09-12; `0e38e8f` 2023-09-19 | `app/Lembretes/Canais/WhatsAppCloud.php`; `app/Lembretes/CanalComFallback.php`; `app/Lembretes/FabricaDeCanais.php` | #geral [2023-09-12 10:00–10:27] Rafael Lima (faltas no piloto de 40 clínicas caíram de 18% para 11%; SMS "é caro por mensagem e paciente lê muito menos"), Marcos Teixeira, Juliana Prado (BSPs). Antecedentes: #arquitetura [2020-03-10 10:06] e [10:22] Helena Duarte | (1) continuar só no SMS ([2023-09-12 10:18] Rafael Lima); (2) WhatsApp por meio de um BSP: cobra por mensagem além da Meta e é mais um intermediário com dados de paciente ([10:24] Juliana Prado) | 2023-09-12 | Accepted (amends C07) |

Nota sobre C01: o primeiro commit (`c5c258b`) e a remoção do front-end do skeleton (`92b00f0`) são de 2019-04-01, um dia antes da ata que registra a decisão e os motivos. Por isso a data proposta é 2019-04-01. 2019-04-02 também cai na janela só se `5a498bb` contar como implementação.

---

## b) Avaliação pelos 3 Es

Estrutural: muda a forma do sistema, os seus limites, contratos ou componentes. Evidente: há prova no código ou no histórico. Estável: valeu por um período relevante e não foi um teste ou paliativo.

| ID | Estrutural | Evidente | Estável | Conclusão |
|----|------------|----------|---------|-----------|
| C01 | Sim. Define a forma do sistema: monólito, renderização no servidor, sem SPA. | Sim: `92b00f0` remove `webpack.mix.js`, `package.json` e o Vue do skeleton. | Sim: valeu de 2019 ao HEAD (Laravel 10, `40d1dc9`; painel em Blade). | **Vira ADR** |
| C02 | Sim. Banco único da aplicação, e C03 e C14 dependem de recursos do Postgres (schemas, `search_path`, RLS discutido). | Sim: `c5c258b` (`.env.example`, compose). | Sim: Postgres de 11 a 16 (`c83bd4a`), sem troca de SGBD. | **Vira ADR** (com Needs Input no porquê e nas alternativas) |
| C03 | Sim. Modelo de multi-tenancy e de isolamento de dados. | Sim: `7a4da6a`, `797ec44`, `47031f4`. | Sim: 2019-05 a 2022-06. | **Vira ADR** (Superseded) |
| C04 | Sim. Topologia de produção e forma de deploy. | Sim: `48fa4b5` (`scripts/deploy.sh`, `scripts/crontab`). | Sim: 2019-06 a 2021-06. | **Vira ADR** (Superseded, com Needs Input) |
| C05 | Sim. Integração externa de que a operação depende (postmortem 2022-04-14, "O que funcionou" e as ações de alerta). | Sim: `2bc64ae`, `config/sentry.php`. | Sim: de 2019 ao HEAD (`4e03756`). | **Vira ADR** (com Needs Input) |
| C06 | Sim. Introduz fila, worker e Redis, e o envio passa a ser assíncrono. | Sim: `e4cf1d5`, `2fb26b9`, `d79772d`, `8142e75`. | Sim: de 2020 ao HEAD (worker no compose). | **Vira ADR** |
| C07 | Sim. Integração com um provedor externo e uma abstração de canal que é ponto de extensão. | Sim: `850b301`, `8aad430`, `ecca671`. | Sim: de 2020 ao HEAD (`SmsTwilio` como fallback). | **Vira ADR** |
| C08 | Sim. Interface pública e política de versionamento. | Sim: `routes/api.php` com `prefix('v1')`. | Sim: de 2021 ao HEAD. O app 3.0 continua na v1 (#arquitetura [2023-08-01 14:30] Beatriz Nogueira). | **Vira ADR** |
| C09 | Sim. Mecanismo de autenticação da API. | Sim: `4381c6b`, `e75f608`. | Sim: de 2021 ao HEAD (`auth:sanctum` em `routes/api.php`). | **Vira ADR** |
| C10 | Sim. Troca do ambiente de produção e da forma de deploy. | Parcial: `69b2887` e `cad4e26` estão no repositório, mas a infra (RDS, ElastiCache, balanceador) não. `d93c79b` só mostra o compose de dev. | Sim: de 2021 ao HEAD (#arquitetura [2024-02-07 09:40] Thiago Fonseca sobre o RDS). | **Vira ADR** (com Needs Input) |
| C11 | Sim. Muda onde vive um dado sensível e como ele é entregue. | Sim: `1eec607`, `220dd2e`. | Sim: de 2021 ao HEAD. | **Vira ADR** |
| C12 | Sim. Tira o estado da instância e é pré-requisito para escalar horizontalmente. | Sim: `4e96d46`. | Sim: de 2021 ao HEAD. | **Vira ADR** (separada de C11: componente, categoria e commit diferentes, embora decididas na mesma conversa) |
| C13 | Sim. Muda o modelo de proteção dos dados sensíveis e o de busca. | Sim: `1be1d22`, `98ff77d`, `1896d92`. | Sim: de 2022 ao HEAD. | **Vira ADR** |
| C14 | Sim. Novo modelo de multi-tenancy. | Sim: `396964c` a `9356b12`. | Sim: de 2022 ao HEAD. | **Vira ADR** |
| C15 | Sim. Troca o canal principal de um fluxo crítico, cria a cadeia de fallback e adiciona um consentimento ao modelo de dados. | Sim: `174d1ba`, `16d93d2`, `e1dc55f`. | Sim: de 2023 ao HEAD (`'canais' => ['whatsapp', 'sms']`). | **Vira ADR** |

### Outros candidatos avaliados que falham nos 3 Es, sem ser uma das categorias fixas do curso

| Caso | Evidência | Avaliação | Conclusão |
|------|-----------|-----------|-----------|
| Evento de mudança de status do agendamento com listeners (log e aviso à lista de espera) | `8aad4ed` 2022-10-04; `9c5c3ab` 2022-10-06; `3f24942` 2023-11-14; `app/Events/AgendamentoStatusAlterado.php` | Estrutural: não. São listeners síncronos dentro do monólito, sem fila e sem integração nova. Evidente: sim. Estável: sim. Nenhum rastro discute o assunto. | Descartado (é design de funcionalidade, não decisão arquitetural) |

---

## c) Lacunas (Needs Input)

| Candidato | O que falta saber |
|-----------|-------------------|
| C02 | **Needs Input**: por que Postgres e quais alternativas houve. A ata de 2019-04-02 diz só que "o Rafael já deixou configurado". |
| C04 | **Needs Input**: por que uma VPS única, qual provedor e quais alternativas foram consideradas. A ata registra só que Rafael contratou a VPS e cuida dela. |
| C05 | **Needs Input**: por que Sentry, quem decidiu além do autor do commit (Rafael Lima, `2bc64ae`) e quais alternativas houve. Nenhum rastro fala da adoção. |
| C06 | **Needs Input**: em 2020-02-12 10:19 Rafael Lima disse que o SQS seria revisto "se um dia a gente for pra lá". A ida para a AWS aconteceu (2021-06-07), mas nenhuma fonte diz se o SQS foi reavaliado. Só se sabe que o Redis foi para o ElastiCache. |
| C07 | **Needs Input**: se outros provedores de SMS foram comparados com o Twilio. A planilha de custo citada em [2020-03-11 14:15] Marcos Teixeira não foi exportada. |
| C08 | **Needs Input**: por que REST, e não a API GraphQL prevista em `docs/ARQUITETURA.md` ("Próximos passos"). A conversa de 2021-02-17 não menciona GraphQL. |
| C10 | **Needs Input**: o motivo da migração para a AWS, as alternativas, a data da decisão (só existe o registro da conclusão, em 2021-06-07) e como a pipeline de deploy citada no postmortem 2022-04-14 funciona. Não há arquivo de CI no repositório. **Needs Input**: como o scheduler roda em produção. `d93c79b` só cria o serviço `scheduler` no `docker-compose.yml` de dev, e nenhum rastro descreve o scheduler na AWS. |
| C11 | **Needs Input**: se houve alternativa ao S3 (por exemplo, outro armazenamento compartilhado). As fontes só registram a escolha. |
| C12 | **Needs Input**: se houve alternativa ao Redis para a sessão. As fontes só registram a escolha. |
| C13 | **Needs Input** (operacional): se o comando de conversão rodou em todos os schemas sem pendência. Era a ação da Juliana com prazo 2022-05-27 na ata de 2022-05-20, e nenhuma fonte registra o resultado. |
| C15 | **Needs Input**: (1) por que o e-mail deixou de ser canal, nem mesmo como último fallback. `16d93d2` tira o `EmailCanal` do binding e `5b4aca3` apaga a classe, sem nenhum rastro que explique; (2) como o piloto de julho e agosto de 2023 rodou, se o primeiro commit de WhatsApp é de 2023-09-05 (ver g). |

---

## d) Divergências

### C14: motivo da unificação dos schemas

- **Fonte 1**: ata 2022-05-20 (redação Marcos Teixeira; participantes Rafael Lima, Juliana Prado, Marcos Teixeira, Thiago Fonseca e Beatriz Nogueira). O motivo é o deploy: a migration roda uma vez só e acaba o estado misto. Sobre a economia de RDS, a ata diz: "**Não foi motivo da escolha**; Rafael pediu para não vender a mudança internamente como economia, porque o motivo é o deploy." O postmortem 2022-04-14 (Thiago Fonseca) aponta na mesma direção, porque a ação nasce da causa raiz do deploy.
- **Fonte 2**: #geral [2023-10-17 15:00] Helena Duarte: "a unificação do banco foi pra economizar no RDS". [2023-10-17 15:04] Thiago Fonseca: "sim, a conta caiu bastante depois disso".
- **Adotaria a fonte 1.** A ata foi escrita no dia da decisão, por quem participou dela, e trata e descarta explicitamente o argumento de custo. A fala da Helena é de memória, 17 meses depois. Ela não está entre os participantes da reunião, e o próprio LEIA-ME avisa que "as pessoas falam de memória". A resposta do Thiago confirma o efeito (a conta caiu), que a ata já previa como "efeito colateral bem-vindo", e não o motivo.

Nenhuma outra divergência sobre o motivo de uma decisão foi encontrada. Também há desencontros de fato, que não tratam de motivo e por isso não são divergência:

- a ata 2022-05-20 diz que os casts e o `cpf_hash` estão "em produção desde 17/05", mas os commits são de 2022-05-10 (`1be1d22`) e 2022-05-12 (`98ff77d`). Data de commit não é data de deploy, então não há contradição provada;
- a ata 2022-05-20 manda identificar o tenant da API "do token", mas `827b1b7` (2022-06-28) criou `IdentificarTenantPorCabecalho` (header `X-Clinica`), e só `9356b12` (2022-07-12, "fix") passou a usar o dono do token. A implementação divergiu do plano por duas semanas e foi corrigida.

---

## e) Relações entre os candidatos

| Relação | Evidência |
|---------|-----------|
| C14 **supersedes** C03 | `827b1b7` 2022-06-28 apaga `app/Http/Middleware/DefinirSchemaTenant.php`, `app/Console/Commands/TenantsMigrate.php` e `app/Tenancy/GerenciadorSchemas.php`; `08fab1a` tira as migrations de `database/migrations/tenant`; ata 2022-05-20: "o comando `tenants:migrate` deixa de existir". |
| C10 **supersedes** C04 | `cad4e26` 2021-06-08 apaga `scripts/deploy.sh`, `scripts/crontab` e `scripts/supervisor/horalis-worker.conf`; #arquitetura [2021-06-07 09:35] Rafael Lima: "a VPS desliga dia 30". |
| C15 **amends** C07 | `16d93d2` 2023-09-12 altera `app/Lembretes/CanalLembrete.php` e `app/Lembretes/Canais/SmsTwilio.php` e troca `'canal'` por `'canais' => ['whatsapp', 'sms']` em `config/lembretes.php`; #geral [2023-09-12 10:01] Rafael Lima ("sai SMS como antes") e [10:05] Marcos Teixeira ("mais uma implementação do `CanalLembrete`"). |
| C14 **depends on** C13 | ata 2022-05-20: "A unificação só começa depois que estiver em produção a criptografia de campos"; e-mail 2022-05-03 (Paula Mendes), item 4. |
| C03 **depends on** C02 | ata 2019-04-02: "um schema por clínica no banco"; `7a4da6a` troca o schema da conexão por clínica (`GerenciadorSchemas::usar`). Schema e `search_path` são recursos do Postgres. |
| C07 **depends on** C06 | `850b301` 2020-03-10 altera `app/Jobs/EnviarLembreteAgendamento.php`; #arquitetura [2020-03-10 10:24] Rafael Lima: "o job não chama o Twilio direto". |
| C12 **depends on** C06 | #arquitetura [2021-08-10 11:06] Rafael Lima: "a sessão vai pro Redis, que a gente já tem" (o Redis entrou com a fila, `e4cf1d5`); [11:13]: "usa a conexão que já existe". |
| C11 **relates to** C12 | #arquitetura [2021-08-10 11:06] Rafael Lima: "no mesmo movimento a sessão vai pro Redis". O gatilho foi o mesmo, a segunda instância ([2021-08-10 09:12] Thiago Fonseca). |
| C11 **relates to** C10 | O problema surgiu ao subir a segunda instância atrás do balanceador ([2021-08-10 09:12] Thiago Fonseca), na topologia AWS registrada em [2021-06-07 09:35] e descrita no postmortem 2022-04-14. |
| C12 **relates to** C10 | "que a gente já tem no ElastiCache" ([2021-08-10 11:06] Rafael Lima); ElastiCache entrou com a AWS ([2021-06-07 09:35]). |
| C10 **relates to** C06 | #arquitetura [2020-02-12 10:19] Rafael Lima condiciona rever o SQS à ida para a AWS; [2021-06-07 09:35]: worker e ElastiCache na AWS. |
| C09 **relates to** C08 | Decididos na mesma conversa: #arquitetura [2021-02-17 10:30] Rafael Lima, "fechado: REST, /api/v1, Sanctum com um token por dispositivo". |
| C09 **relates to** C03 | #arquitetura [2021-02-18 15:20] Rafael Lima: tokens "no schema da clínica", com o header `X-Clinica`; `e75f608` altera `app/Http/Middleware/DefinirSchemaTenant.php`. |
| C14 **relates to** C09 | `9356b12` 2022-07-12: "tenant identificado pelo dono do token", remove `app/Http/Middleware/IdentificarTenantPorCabecalho.php`; ata 2022-05-20, item de Beatriz Nogueira ("Ajustar API `/api/v1` e jobs para carregar o tenant"). |
| C08 **relates to** C01 | #arquitetura [2021-02-17 10:03] Rafael Lima: "a api mora no mesmo monolito, em routes/api.php"; ata 2019-04-02: rever "se houver app ou front mais rico". |

---

## f) Descartados (categorias que o curso diz que não pedem ADR)

Nenhum destes vira ADR, em nenhum status, nem como Rejected.

| # | Caso | Categoria do curso | Evidência | Justificativa pelos 3 Es |
|---|------|--------------------|-----------|--------------------------|
| D01 | Lembretes enviados de forma síncrona pelo comando no cron, via SMTP do provedor | decisão temporária | `2187466` 2019-06-04 (`app/Console/Commands/EnviarLembretes.php`); ata 2019-04-02: "SMTP do provedor da VPS **por enquanto**"; #arquitetura [2019-06-03 15:42] Rafael Lima: "**por enquanto** síncrono mesmo, são 3 clínicas" | Evidente: sim. Estável: não, foi declarada provisória duas vezes e trocada em 2020 (C06). Entra como contexto de C06. |
| D02 | Adoção do php-cs-fixer | linter/formatter | `d747518` 2019-04-25 (`.php_cs.dist`) | Estrutural: não. Não muda componentes nem contratos. |
| D03 | Troca do php-cs-fixer pelo Pint e reformatação geral | linter/formatter | `d179407` e `97ab0bf` 2023-01-10 (`pint.json`); #geral [2023-01-10 10:00] Marcos Teixeira | Estrutural: não. O commit de estilo toca 120 arquivos sem mudar comportamento. |
| D04 | Upgrades de Laravel e PHP (6/7.4, 8/8.0, 9/8.1, 10/8.2) e os ajustes que vieram depois | upgrade de versão sem mudança de estrutura | `5f57d55` 2019-12-10; `2069974` 2021-01-12; `9cae2ef` 2022-09-13; `40d1dc9` 2023-07-11; ajustes `607f9c8`, `110855e`, `d83fcc2`, `9e96e89`; #arquitetura [2023-07-05 10:05] Rafael Lima: "nada, só dependência" | Estrutural: não. A arquitetura é a mesma antes e depois. |
| D05 | Upgrades de imagens e dependências (Postgres 13/15/16, Redis 7, sentry-laravel 4, `composer update`, tags fixas) | upgrade de versão sem mudança de estrutura | `ea99585`; `3962b4f`; `c83bd4a`; `4e03756`; `eb3dad3`; `70b1928`; `30f1859`; `989d7cc` (`docker-compose.yml`) | Estrutural: não. São os mesmos componentes em outra versão. |
| D06 | Busca de pacientes com Laravel Scout + Meilisearch | POC | `a08461f` e `0494bd3` 2023-05-16; `8629f57` 2023-05-18; reverts `a9de541`, `307e564` e `c99efbb` 2023-06-06 (`config/scout.php`); #geral [2023-05-09 11:10] Rafael Lima: "é teste. duas semanas"; [2023-06-06 10:30–10:35] Marcos Teixeira: "não compensou", "revertido" | Estável: não. Foi revertida em três semanas e não existe no HEAD. |
| D07 | Hotfix dos lembretes saindo 3h adiantados (UTC × horário de Brasília) | bug/hotfix | `81c9949` 2022-11-08 (`app/Console/Commands/EnfileirarLembretes.php`); #geral [2022-11-08 21:52–23:41] Juliana Prado | Estrutural: não. É uma correção de comparação de fuso, sem mudança de componente. |
| D08 | Demais correções de bug | bug/hotfix | `bb17563`; `13eb367`; `7be0a67`; `6ac7756`; `3c1ddda`; `a00525b`; `0ff7246`; `70931e1`; `c982411`; `db89af8`; `c068e49`; `9b91cf8` | Estrutural: não. São correções locais. |
| D09 | Incidente do deploy travado em 12/04/2022 e os ajustes no `tenants:migrate` (progresso, seguir se um schema falhar, tempo por schema no log) | incidente sem mudança arquitetural | `docs/postmortems/2022-04-12-deploy-travado.md` (`a3612e0` 2022-04-14); `6d40f5d` 2019-11-05; `827eee1` 2020-12-02; `d2bbdab` 2022-04-20; #arquitetura [2022-04-20 11:30] Juliana Prado | Estrutural: não. A mudança arquitetural que o incidente motivou é C14, que tem ADR própria. |
| D10 | Ajuste de `timeout`, `tries` e `backoff` do job e do worker após a instabilidade do Twilio | configuração trivial (depois de incidente) | `83763e2` 2024-03-12 (`app/Jobs/EnviarLembreteAgendamento.php`, `docker-compose.yml`); #arquitetura [2024-03-12 09:50–10:01] Thiago Fonseca, Marcos Teixeira | Estrutural: não. Muda parâmetros de componentes que já existiam (fila, worker e job de C06), sem componente nem fluxo novo. |
| D11 | Remoção da classe `EmailCanal` | refatoração interna (código morto) | `5b4aca3` 2023-12-05 (`app/Lembretes/Canais/EmailCanal.php`). Desde `16d93d2` o `AppServiceProvider` não referenciava mais a classe | Estrutural: não. O canal já estava fora da cadeia. O porquê de o e-mail ter saído dos lembretes é lacuna de C15. |
| D12 | Extração da disponibilidade da agenda para um serviço | refatoração interna | `e3b2252` 2025-01-21 (`app/Agenda/Disponibilidade.php`); `a09664a` 2025-01-23; `8cd4f7d` 2025-02-18 | Estrutural: não. A lógica muda de lugar dentro do monólito, sem mudar comportamento nem contrato. |
| D13 | Comandos de migração pontual (anexos para o S3, unificação de schemas) e a remoção deles depois de executados | decisão temporária | `220dd2e` 2021-08-12; `f60eb60` 2022-06-14; removidos em `d7a7363` 2022-08-09 (`app/Console/Commands/UnificarSchemas.php`) | Estável: não. São ferramentas de uso único, partes da implementação de C11 e C14. |
| D14 | Configurações de ambiente e de dev | configuração trivial | `9657955` 2019-04-03 (pt-BR e fuso); `abd9fdd` 2019-08-20 (log diário); `3f8c39d` 2021-06-22 (rota de health check, `tests/Feature/HealthTest.php`); `239b90b` 2024-11-12 (gzip); `9ca4b39` 2024-06-11 (remove mailhog); `eff7ee9` 2025-03-11 (`docker/entrypoint.sh`); `5bedfc9` 2025-10-14 (banco de testes); `23ac85a` 2025-07-08; `d1d3c8e` 2024-08-20; `composer.lock` versionado a partir de `40d1dc9` (#arquitetura [2023-07-05 10:05] Rafael Lima) | Estrutural: não. São ajustes de configuração sem efeito na arquitetura. |

---

## g1) Coisas citadas nos rastros sem commit correspondente

| Item citado | Rastro | Busca no histórico |
|-------------|--------|--------------------|
| Pausar o worker automaticamente durante deploys com migration de tenant | postmortem 2022-04-14 (Thiago Fonseca), ações: Marcos Teixeira, prazo 2022-04-29 | `git log -i --grep="pausa\|worker"` só devolve `e4cf1d5` (2020). Nenhum commit do tipo, e a ação perdeu o sentido com C14. |
| Alerta no Sentry acima de 500 eventos em 5 minutos | postmortem 2022-04-14, ação de Thiago Fonseca | Nenhum commit. A configuração seria externa (Sentry). |
| Janela de deploy fora do horário comercial, "sem deploy na sexta" e congelamentos de fim de ano | postmortem 2022-04-14; #arquitetura [2020-02-14 15:31], [2020-11-27 16:51], [2021-08-13 15:20], [2022-12-15 16:45]; #geral [2024-12-13 15:00] Camila Rocha | É processo, sem commit. |
| Pipeline de deploy ("O deploy é feito pela pipeline") | postmortem 2022-04-14, "Contexto da infraestrutura" | Não há diretório .github nem outro arquivo de CI/CD no repositório. Depois de `cad4e26` não existe script de deploy. |
| Infra AWS: RDS, ElastiCache, balanceador, bucket S3 com bloqueio público e role só com put/get | #arquitetura [2021-06-07 09:35] Rafael Lima; [2021-08-10 11:08] e [2021-08-12 10:15] Thiago Fonseca | Não há IaC no repositório. Os commits só têm o lado da aplicação (`72295a3`, `69b2887`). |
| Protótipo do `tenants:migrate` em paralelo (8 processos, cerca de 50 min) | ata 2022-05-20, opção (a), Juliana Prado | Nenhum commit. O protótipo não entrou na `main`. |
| Ensaio da migração completa em cópia de produção | ata 2022-05-20, ação de Thiago Fonseca, prazo 2022-06-17 | É operacional, sem commit. A conclusão da janela está em [2022-06-27 09:10] Thiago Fonseca. |
| Piloto de WhatsApp em 40 clínicas, julho e agosto de 2023 | #geral [2023-09-12 10:02] Rafael Lima | O primeiro commit de WhatsApp é `174d1ba` (2023-09-05), depois do piloto. O código do piloto não está na `main`. |
| Aceite de WhatsApp no app do paciente "na próxima versão" | #geral [2023-09-12 10:09] Beatriz Nogueira | `git grep aceita_whatsapp HEAD -- app routes` só acha o painel (`PacienteController`), o model e o `WhatsAppCloud`. Nenhuma rota ou controller da API. |
| PR de push notification do app ("toca só na api") | #arquitetura [2021-11-03 15:30] Beatriz Nogueira | `git log -i --grep=push` vem vazio. Não há FCM/APNs em `app/`, `config/` ou `routes/`. |
| Correção do link da documentação da API no README ("arrumei") | #arquitetura [2022-01-19 14:08] Marcos Teixeira | Nenhum commit em `README.md` entre 2021-12 e 2022-03. `git log -S Postman` só acha `c6caa5f` (o export do contexto). |
| Contrato da v1 num workspace do Postman | #arquitetura [2021-02-22 11:00] Beatriz Nogueira | Externo, nunca entrou no repositório (`git log -S Postman`). |
| Alerta para o Meilisearch | #geral [2023-05-24 10:05] Thiago Fonseca | Nenhum commit. A POC foi revertida (D06). |
| Atualização do RIPD pela DPO | e-mail 2022-05-03 (Paula Mendes); ata 2022-05-20, ação de Rafael Lima | Externo, sem commit nem registro de conclusão. |
| Ambiente de staging | #arquitetura [2022-09-14 11:20] Marcos Teixeira; [2023-07-05 10:00] Rafael Lima | Nenhuma configuração de staging no repositório. |

## g2) O que `docs/ARQUITETURA.md` diz que não vale mais no HEAD

`docs/ARQUITETURA.md` foi criado em `fd9a487` (2019-06-14), atualizado pela última vez em `dd800dc` (2019-07-03) e diz "Última atualização: julho de 2019 (Rafael)".

| Afirmação em `docs/ARQUITETURA.md` | Situação no HEAD | Evidência |
|------------------------------------|------------------|-----------|
| "monólito Laravel (5.8)" | Laravel 10, PHP 8.2 | `40d1dc9` 2023-07-11 |
| "Os pacientes não acessam o sistema: só recebem os lembretes por e-mail" | Há API `/api/v1` para o app do paciente, e os lembretes saem por WhatsApp e SMS. O e-mail não é mais canal | `e75f608`; `routes/api.php`; `16d93d2`; `5b4aca3` |
| Diagrama: `cron --> schedule:run --> lembretes:enviar --> SMTP` | `lembretes:enfileirar` despacha jobs na fila Redis, um worker consome. No compose de dev, o scheduler roda em contêiner próprio (`schedule:work`); em produção, Needs Input | `d79772d`; `d93c79b`; `docker-compose.yml` |
| Diagrama e seção Anexos: disco local do servidor (pasta `anexos` dentro de `storage/app`, segundo o documento), download que passa pelo Laravel | Anexos no S3, com URL temporária | `1eec607`; `app/Anexos/ArmazenamentoAnexos.php` |
| Seção "Banco de dados e clínicas": schema `clinica_<slug>` por clínica, `DefinirSchemaTenant`, `database/migrations/tenant`, `tenants:migrate`, `tenants:criar` | Schema único com `tenant_id`, `IdentificarTenant` e `BelongsToTenant`. Middleware, comandos e pasta foram removidos | `08fab1a`; `827b1b7` |
| "Toda migration nova de tabela da clínica vai para `database/migrations/tenant`" | A pasta não existe mais. As migrations ficam em `database/migrations` | `08fab1a` |
| Status do agendamento: "agendado, confirmado ou cancelado" | Também existem "faltou" e "realizado" | `fc66a73` 2020-10-07 |
| Lembretes: envio "síncrono, pelo SMTP", e o comando grava `lembrete_enviado_em` | O job assíncrono grava `lembrete_enviado_em` depois de enviar pelo `CanalLembrete` | `2fb26b9`; `app/Jobs/EnviarLembreteAgendamento.php` |
| Autenticação: "só para a equipe da clínica"; sessão "em arquivo (`storage/framework/sessions`)" | Pacientes autenticam por token Sanctum, e a sessão web está no Redis | `4381c6b`; `4e96d46` |
| Infraestrutura: "uma única VPS", backup do provedor, deploy com `scripts/deploy.sh` | AWS (RDS, ElastiCache, balanceador). O script foi removido | `cad4e26`; #arquitetura [2021-06-07 09:35] Rafael Lima |
| Desenvolvimento: compose com "app, nginx, postgres e mailhog" | O compose tem nginx, app, worker, scheduler, postgres, redis e s3 (s3mock). O mailhog saiu | `9ca4b39`; `docker-compose.yml` |
| Próximos passos: "App do paciente em React Native, consumindo uma API GraphQL" | A API é REST, versionada na URL. O framework do app não aparece no repositório | `routes/api.php`; #arquitetura [2021-02-17 10:10–10:30] |
| Próximos passos: "Separar a agenda num microsserviço em 2020" | Nunca aconteceu. A disponibilidade virou um serviço dentro do monólito | `e3b2252` 2025-01-21 (`app/Agenda/Disponibilidade.php`) |

---

## Apêndice: sustentação das datas propostas

| ID | Data | Linha do `git log` ou trecho do rastro |
|----|------|-----------------------------------------|
| C01 | 2019-04-01 | `92b00f0 2019-04-01 Rafael Lima \| remove frontend do skeleton, vamos de blade puro` |
| C02 | 2019-04-01 | `c5c258b 2019-04-01 Rafael Lima \| projeto inicial (laravel 5.8)` (com `DB_CONNECTION=pgsql` e `postgres:11`) |
| C03 | 2019-04-02 | ata 2019-04-02 (Juliana Prado): "**Decidido:** isolamento por **um schema por clínica** no banco." |
| C04 | 2019-04-02 | ata 2019-04-02 (Juliana Prado): "Hospedagem: uma VPS contratada pelo Rafael; ele cuida do servidor e dos backups." |
| C05 | 2019-09-10 | `2bc64ae 2019-09-10 Rafael Lima \| sentry` |
| C06 | 2020-02-12 | #arquitetura `[2020-02-12 10:25] Rafael Lima: fechado: redis + worker dedicado.`; `e4cf1d5 2020-02-12 Marcos Teixeira \| redis e worker no docker-compose` |
| C07 | 2020-03-10 | #arquitetura `[2020-03-10 10:15] Rafael Lima: ... vamos de SMS`; `850b301 2020-03-10 Rafael Lima \| interface de canal pros lembretes` |
| C08 | 2021-02-17 | #arquitetura `[2021-02-17 10:16] Rafael Lima: vai de URL. simples` |
| C09 | 2021-02-17 | #arquitetura `[2021-02-17 10:30] Rafael Lima: fechado: REST, /api/v1, Sanctum com um token por dispositivo` |
| C10 | 2021-06-07 | #arquitetura `[2021-06-07 09:35] Rafael Lima: ... a migração da VPS pra AWS terminou na sexta.` |
| C11 | 2021-08-10 | #arquitetura `[2021-08-10 11:05] Rafael Lima: anexos vão pro S3.`; `72295a3 2021-08-10 Thiago Fonseca \| feat: disco s3 e serviço s3 local no compose` |
| C12 | 2021-08-10 | #arquitetura `[2021-08-10 11:06] Rafael Lima: e no mesmo movimento a sessão vai pro Redis` |
| C13 | 2022-05-04 | e-mail 2022-05-04 09:15, Rafael Lima: "Vamos fazer a criptografia de CPF e notas clínicas antes de qualquer unificação" |
| C14 | 2022-05-20 | ata 2022-05-20 (Marcos Teixeira), opção (d): "**Escolhida.**"; #arquitetura `[2022-05-20 12:30] Rafael Lima: ata da reunião de hoje tá no Notion` |
| C15 | 2023-09-12 | #geral `[2023-09-12 10:00] Rafael Lima: ... o WhatsApp é o canal principal dos lembretes`; `16d93d2 2023-09-12 Marcos Teixeira \| feat: whatsapp como canal principal com fallback para sms` |

---

## Riscos para o HLD

Problemas e riscos vistos no código ou nas fontes durante a escrita das ADRs. Não entram nas ADRs: são insumo para a seção de riscos do HLD (a ser escrito em docs/HLD.md).

| # | Risco | Evidência |
|---|-------|-----------|
| R01 | O isolamento entre clínicas depende do escopo global da aplicação. Uma consulta fora dele (SQL cru, `DB::table`, `withoutGlobalScopes`) enxerga todas as clínicas. No HEAD, o comando de conversão da criptografia usa `DB::table` sem filtro de tenant. | ata 2022-05-20 (Marcos Teixeira), "Riscos discutidos"; `app/Console/Commands/CriptografarDadosPacientes.php` (linhas 22, 27, 35, 40); `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php` como mitigação |
| R02 | `TrustProxies` confiava em todos os proxies desde `69b2887` (2021-05-11, "rodar atrás do load balancer"), mas voltou a `protected $proxies;` (sem proxies confiáveis) no upgrade `40d1dc9` (2023-07-11), e a produção roda atrás de balanceador. Needs Input: se a produção configura isso de outra forma. | `git log -S"proxies = '*'" -- app/Http/Middleware/TrustProxies.php` → `69b2887` e `40d1dc9`; postmortem 2022-04-14, "Contexto da infraestrutura" |
| R03 | Os tokens Sanctum do app não expiram. | `config/sanctum.php`: `'expiration' => null` |
| R04 | O lembrete é entregue pelo menos uma vez, não exatamente uma vez: o job envia e só depois grava `lembrete_enviado_em`, com `tries = 3`. Um job interrompido entre o envio e a gravação pode repetir a mensagem, o que já aconteceu em 2024-03-11. A trava de enfileiramento vale 1h. | `app/Jobs/EnviarLembreteAgendamento.php`; `app/Console/Commands/EnfileirarLembretes.php` (`Cache::add(..., now()->addHour())`); #arquitetura [2024-03-12 09:50–09:52] Thiago Fonseca |
| R05 | Um único Redis atende fila, sessões e cache, inclusive a trava contra lembrete duplicado. | `.env.example` (`QUEUE_CONNECTION=redis`, `SESSION_DRIVER=redis`, `CACHE_DRIVER=redis`); postmortem 2022-04-14 ("Redis gerenciado (ElastiCache) para fila e sessões") |
| R06 | Produção com uma única instância de RDS, e o limite de conexões já preocupava em 2022. | postmortem 2022-04-14 ("uma instância"); ata 2022-05-20, opção (b) |
| R07 | Infra e deploy não estão no repositório: não há IaC nem CI, e o scheduler de produção não é descrito em lugar nenhum. | `cad4e26` (remove o deploy da VPS); ausência de diretório .github e de arquivos de CI; mapeamento (c), C10 |
| R08 | Dependência de provedores externos no fluxo de lembretes (Meta Cloud API e Twilio). Instabilidade do Twilio já gerou jobs presos e mensagens repetidas. | `app/Lembretes/Canais/WhatsAppCloud.php`; `app/Lembretes/Canais/SmsTwilio.php`; #arquitetura [2024-03-12 09:50] Thiago Fonseca |
| R09 | O aceite de WhatsApp só pode ser registrado no painel. O app não tem rota para isso, embora a mudança tenha sido anunciada "na próxima versão". | `git grep aceita_whatsapp HEAD -- app routes` (só `PacienteController`, model e `WhatsAppCloud`); #geral [2023-09-12 10:09] Beatriz Nogueira |
| R10 | Não existe procedimento automatizado para pausar o worker durante deploys, e a ação do postmortem ficou sem commit. | postmortem 2022-04-14, "O que não funcionou" e "Ações"; mapeamento (g1) |
| R11 | O `.env.example` traz chaves fixas de desenvolvimento (`APP_KEY` e `CPF_HASH_KEY`, esta com o comentário "chave fixa de desenvolvimento"). Reaproveitá-las fora do dev comprometeria a criptografia e o hash do CPF. | `.env.example` |
| R12 | `docs/ARQUITETURA.md` está desatualizado desde julho de 2019 e descreve como vigentes mecanismos que não existem mais (schema por clínica, VPS, disco local, sessão em arquivo). | mapeamento (g2); `dd800dc` 2019-07-03 |
| R13 | A busca de pacientes por nome é feita no banco. A busca tolerante a erro foi testada e revertida, com a ressalva de que a busca atual "dá conta" para o volume de então. | D06; #geral [2023-06-06 10:31–10:32] Marcos Teixeira e Thiago Fonseca |

---

## Estado do HEAD

Levantamento feito no HEAD (`2a0b38e`), lendo o código e a configuração. `docs/ARQUITETURA.md` não é fonte do estado atual; o que ele diz e não vale mais está na seção (g2). Notação: `caminho:linha`.

### 1. O que o código e o compose provam (ambiente de desenvolvimento)

#### Containers do `docker-compose.yml`

| Serviço | Imagem / comando | Evidência |
|---------|------------------|-----------|
| `nginx` | `nginx:1.27.5-alpine`, porta `8080:80`, serve `public/` e repassa PHP para `app:9000` via FastCGI | `docker-compose.yml:11-19`; `docker/nginx/default.conf:20-24` (`fastcgi_pass app:9000`) |
| `app` | imagem `horalis-app:dev` construída por `docker/Dockerfile` (`php:8.2.34-fpm-bookworm`, extensões `pdo_pgsql`, `pgsql`, `zip`, `pcntl`, `bcmath`), `CMD php-fpm`; o entrypoint espera o banco, roda `migrate --force` e `db:seed --force` e marca `/tmp/horalis-pronto` (healthcheck) | `docker-compose.yml:21-38`; `docker/Dockerfile:3,7,25-26`; `docker/entrypoint.sh:4-15`; `docker/aguardar-banco.php:11-15` |
| `worker` | mesma imagem, `php artisan queue:work redis --queue=notificacoes,default --tries=3 --timeout=60` | `docker-compose.yml:40-42` |
| `scheduler` | mesma imagem, `php artisan schedule:work` | `docker-compose.yml:44-46` |
| `postgres` | `postgres:16.15-alpine`, banco `horalis`; script de init cria `horalis_test` | `docker-compose.yml:48-61`; `docker/postgres/criar-banco-testes.sql:1` |
| `redis` | `redis:7.2.16-alpine` | `docker-compose.yml:63-69` |
| `s3` | `adobe/s3mock:4.7.0` (S3 local), bucket inicial `horalis-anexos`, porta `9090` | `docker-compose.yml:71-76` |

Não há outros serviços no compose (nenhum mailhog, minio ou meilisearch).

#### Aplicação

- **Stack**: Laravel 10 / PHP 8.2 (`40d1dc9`; `docker/Dockerfile:3`); fuso `America/Sao_Paulo` e locale `pt_BR` (`config/app.php:77,90`).
- **Banco**: `pgsql` com `search_path` fixo em `public` (`config/database.php:18,66-78`; `.env.example:11-16`). Um único schema.
- **Redis**: fila, sessão e cache (`.env.example:19,21,22,26`; `config/queue.php:66`; `config/session.php:21`; `config/cache.php:18,77-80`); cliente `predis` (`config/database.php:124`). Jobs com falha vão para a tabela `failed_jobs` (`config/queue.php:103-106`).
- **Rotas**: grupo `api` com prefixo `api` e rate limit de 60/min por usuário ou IP (`app/Providers/RouteServiceProvider.php:23-29`); grupo `web` (`app/Providers/RouteServiceProvider.php:30-31`). Rotas do painel em `routes/web.php:12-39`; da API em `routes/api.php:8-17`. `routes/console.php:17` só tem o `inspire` padrão.
- **Middlewares**: alias `tenant` → `IdentificarTenant` (`app/Http/Kernel.php:85`); pilha web com sessão e CSRF (`app/Http/Kernel.php:52-58`); `TrustProxies` global (`app/Http/Kernel.php:39`) com `protected $proxies;` (`app/Http/Middleware/TrustProxies.php:15`).
- **Tenancy**: `IdentificarTenant` lê `tenant_id` do usuário autenticado (sessão ou token) e define o `TenantContext` (`app/Http/Middleware/IdentificarTenant.php:15-27`); `TenantContext` é singleton (`app/Providers/AppServiceProvider.php:14`); `TenantScope` filtra por `tenant_id` só quando há contexto ativo (`app/Tenancy/TenantScope.php:10-13`); `BelongsToTenant` aplica o escopo e preenche `tenant_id` na criação (`app/Tenancy/BelongsToTenant.php:10-16`).
- **Autenticação**: equipe por sessão, guard `web` com provider `users` (`config/auth.php:18-19,41-43,65-67`; `app/Http/Controllers/Auth/LoginController.php:26-34`); paciente por token Sanctum emitido em `POST /api/v1/auth/token`, que localiza a clínica pelo slug e cria o token com o nome do dispositivo (`app/Http/Controllers/Api/V1/AuthController.php:17-45`); `Paciente` usa `HasApiTokens` (`app/Models/Paciente.php:7,10`); tokens sem expiração (`config/sanctum.php:52`).
- **Papéis**: `admin`, `recepcao`, `profissional` (`app/Models/User.php:10-12`; coluna `papel` em `database/migrations/2014_10_12_000000_create_users_table.php`). Nenhuma rota, controller ou view verifica papel: `ehAdmin()` (`app/Models/User.php:28-31`) não é chamado em `app/`, `routes/` ou `resources/`, e o layout só exibe o papel ao lado do nome (`resources/views/layouts/painel.blade.php:20`).
- **Agenda**: `App\Agenda\Disponibilidade` calcula horários livres, conflitos e bloqueios, incluindo feriados de `config/feriados.php` (`app/Agenda/Disponibilidade.php:17-87`); usada pelo painel e pela API (`app/Http/Controllers/AgendamentoController.php:29-55`; `app/Http/Controllers/Api/V1/AgendamentoController.php:31-80`; `app/Http/Controllers/Api/V1/HorarioController.php:15-36`). A API cria agendamento numa transação com `lockForUpdate` no profissional e devolve 409 em conflito (`app/Http/Controllers/Api/V1/AgendamentoController.php:51-56`); reagendamento é o mesmo `POST` com `reagendar_de`, que cancela o anterior (`app/Http/Controllers/Api/V1/AgendamentoController.php:40-45,75`).
- **Lembretes**: agendamento a cada 10 min com `withoutOverlapping` (`app/Console/Kernel.php:14`); `lembretes:enfileirar` percorre os tenants, calcula o "agora" no fuso de cada um, seleciona agendamentos `agendado`/`confirmado` sem lembrete nas próximas 24h e despacha `EnviarLembreteAgendamento` com trava `Cache::add` de 1h (`app/Console/Commands/EnfileirarLembretes.php:17-37`; `config/lembretes.php:5`); o job vai para a fila `notificacoes`, tem `tries=3`, `timeout=30`, `backoff=[30,120,300]`, envia pelo `CanalLembrete` e só depois grava `lembrete_enviado_em` (`app/Jobs/EnviarLembreteAgendamento.php:17-40`); `CanalLembrete` é resolvido pela `FabricaDeCanais` como `CanalComFallback` sobre `config('lembretes.canais')` = `['whatsapp', 'sms']` (`app/Providers/AppServiceProvider.php:15`; `app/Lembretes/FabricaDeCanais.php:12-34`; `config/lembretes.php:7`); a cadeia pula canal que não aceita o paciente e tenta o próximo em caso de exceção (`app/Lembretes/CanalComFallback.php:32-59`); `WhatsAppCloud` exige `aceita_whatsapp` e telefone e chama `https://graph.facebook.com/{versao}/{phone_number_id}/messages` com template `pt_BR` (`app/Lembretes/Canais/WhatsAppCloud.php:19-51`; `config/lembretes.php:9-15`); `SmsTwilio` exige telefone e chama `https://api.twilio.com/2010-04-01/Accounts/{sid}/Messages.json` (`app/Lembretes/Canais/SmsTwilio.php:19-36`); com driver `log` (padrão no `.env.example:45,50`), cada canal é embrulhado por `LogCanal`, que só registra no log (`app/Lembretes/FabricaDeCanais.php:29-31`; `app/Lembretes/Canais/LogCanal.php:23-29`).
- **Anexos**: disco `s3` (`app/Anexos/ArmazenamentoAnexos.php:14`; `config/filesystems.php:47-57`); upload de até 10 MB (`max:10240`, tipos pdf/jpg/jpeg/png/txt) (`app/Http/Controllers/AnexoController.php:17-19`) grava em `tenants/{tenant}/agendamentos/{id}/{uuid}.{ext}` (`app/Anexos/ArmazenamentoAnexos.php:20-38`); download redireciona para URL temporária de 10 min, com endpoint público separado quando configurado (`app/Http/Controllers/AnexoController.php:26-31`; `app/Anexos/ArmazenamentoAnexos.php:16,41-58`); nginx e PHP aceitam até 20 MB (`docker/nginx/default.conf:8`; `docker/php/horalis.ini:2-3`).
- **Criptografia**: `cpf` e `notas_clinicas` com cast `encrypted` (`app/Models/Paciente.php:29`; `app/Models/Agendamento.php:40`), cifra `AES-256-CBC` com `APP_KEY` (`config/app.php:129-131`); `cpf_hash` = HMAC-SHA256 com `CPF_HASH_KEY`, recalculado ao salvar (`app/Criptografia/HashCpf.php:15`; `config/app.php:133`; `app/Models/Paciente.php:36-40`); busca e unicidade por CPF usam o hash (`app/Http/Controllers/PacienteController.php:55,71`); busca por nome com `ilike` (`app/Http/Controllers/PacienteController.php:18`); comando `pacientes:criptografar` ainda existe (`app/Console/Commands/CriptografarDadosPacientes.php:13-49`).
- **Eventos**: `Agendamento::alterarStatus` dispara `AgendamentoStatusAlterado` (`app/Models/Agendamento.php:58-67`); listeners síncronos `RegistrarMudancaDeStatus` (log) e `AvisarListaEspera`, que só marca `avisado_em` e registra log, sem enviar mensagem (`app/Providers/EventServiceProvider.php:21-24`; `app/Listeners/AvisarListaEspera.php:31-38`; `app/Listeners/RegistrarMudancaDeStatus.php:12-18`).
- **Outros comandos**: `relatorios:faltas {clinica} {--mes=}` (`app/Console/Commands/RelatorioFaltas.php:13`), não agendado.
- **Observabilidade**: exceções enviadas ao Sentry (`app/Exceptions/Handler.php:23-25`), DSN por `SENTRY_LARAVEL_DSN` (`config/sentry.php:11`; `.env.example:55-56`), `send_default_pii` falso por padrão (`config/sentry.php:54`); logs em `stderr` (`.env.example:7`; `config/logging.php:97-105`); `GET /health` devolve `{"status":"ok"}` sem tocar no banco (`routes/web.php:12`).
- **Seed de dev**: só roda se não houver clínicas (`database/seeders/DatabaseSeeder.php:12-21`).

#### Esquema final (soma das migrations)

| Tabela | Colunas relevantes | Evidência |
|--------|--------------------|-----------|
| `tenants` | `id`, `nome`, `slug` (único), `timezone` (padrão `America/Sao_Paulo`); a coluna `schema` foi removida | `database/migrations/2019_05_06_140000_create_tenants_table.php`; `database/migrations/2022_06_28_113000_remove_schema_from_tenants_table.php` |
| `users` | `tenant_id` (indexado, sem FK), `name`, `email` (único global), `password`, `papel` (padrão `recepcao`), `remember_token` | `database/migrations/2014_10_12_000000_create_users_table.php` |
| `profissionais`, `servicos`, `disponibilidades`, `bloqueios`, `pacientes`, `agendamentos`, `anexos` | todas ganham `tenant_id` (FK para `tenants`, **nullable**, indexado) | `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php:9-26` |
| `pacientes` | `nome`, `cpf` (`text`, cifrado), `cpf_hash` (64, indexado), `telefone`, `email` (único por `tenant_id`), `data_nascimento`, `senha`, `remember_token`, `aceita_whatsapp` (padrão falso) | `database/migrations/2019_04_16_095000_create_pacientes_table.php`; `database/migrations/2021_03_04_111500_add_senha_to_pacientes_table.php`; `database/migrations/2022_05_10_142000_altera_cpf_para_text_em_pacientes.php`; `database/migrations/2022_05_12_110000_add_cpf_hash_to_pacientes_table.php`; `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php:28-29`; `database/migrations/2023_09_06_104000_add_aceita_whatsapp_to_pacientes_table.php` |
| `agendamentos` | `paciente_id`, `profissional_id`, `servico_id`, `inicio`, `fim`, `status` (padrão `agendado`; valores no model: agendado, confirmado, cancelado, faltou, realizado), `notas_clinicas` (cifrado), `lembrete_enviado_em`, `link_teleconsulta`, `convenio` (indexado); índice `(profissional_id, inicio)` | `database/migrations/2019_04_18_171000_create_agendamentos_table.php`; `database/migrations/2019_06_04_151000_add_lembrete_enviado_em_to_agendamentos_table.php`; `database/migrations/2020_03_24_101500_add_link_teleconsulta_to_agendamentos_table.php`; `database/migrations/2022_04_11_162000_add_convenio_to_agendamentos_table.php`; `app/Models/Agendamento.php:11-22` |
| `anexos` | `agendamento_id` (FK cascade), `caminho` (chave no S3), `nome_original`, `tipo`, `tamanho` | `database/migrations/2019_06_07_110000_create_anexos_table.php` |
| `disponibilidades` | `profissional_id`, `dia_semana`, `hora_inicio`, `hora_fim` | `database/migrations/2019_04_12_164500_create_disponibilidades_table.php` |
| `bloqueios` | `profissional_id` (nulo = clínica inteira), `data`, `data_fim`, `motivo` | `database/migrations/2019_05_28_104000_create_bloqueios_table.php`; `database/migrations/2020_05_20_114000_add_data_fim_to_bloqueios_table.php` |
| `profissionais` / `servicos` | `nome`, `especialidade`, `registro`, `email`, `ativo` / `nome`, `duracao_minutos` | `database/migrations/2019_04_10_103000_create_profissionais_table.php`; `database/migrations/2019_04_10_103100_create_servicos_table.php` |
| `lista_espera` | `tenant_id` (FK, não nulo), `paciente_id`, `profissional_id`, `servico_id`, `data_desejada`, `observacao`, `avisado_em` | `database/migrations/2023_08_08_152000_create_lista_espera_table.php`; `database/migrations/2023_11_14_103000_add_avisado_em_to_lista_espera_table.php` |
| `personal_access_tokens` | `tokenable` (morph), `name`, `token` (único), `abilities`, `last_used_at`, `expires_at` | `database/migrations/2019_12_14_000001_create_personal_access_tokens_table.php`; `database/migrations/2023_07_11_140500_add_expires_at_to_personal_access_tokens_table.php` |
| `failed_jobs`, `password_resets` | tabelas de suporte do framework | `database/migrations/2019_08_19_000000_create_failed_jobs_table.php`; `database/migrations/2014_10_12_100000_create_password_resets_table.php` |

#### O que existe de e-mail no código e na configuração

Não há envio de e-mail na aplicação. O que existe:

- `config/mail.php` (padrão do framework, `MAIL_MAILER` padrão `smtp`) e, no `.env.example:30-32`, `MAIL_MAILER=log` e remetente `nao-responda@horalis.example`. Nenhum Mailable, `Mail::` ou `notify()` em `app/` ou `routes/` (busca por `Mail::|Mailable|->notify(|Notification::` só encontra o item abaixo).
- `app/Providers/EventServiceProvider.php:18-20`: o listener padrão `Registered → SendEmailVerificationNotification` continua registrado, mas nenhum código dispara o evento `Registered` (não há rota de cadastro).
- `User` usa `Notifiable` (`app/Models/User.php:9`) e a tabela `password_resets` existe, mas não há rota de recuperação de senha; `config/auth.php:98` aponta para `password_reset_tokens`, tabela que nenhuma migration cria.
- Colunas `email` em `users` (login da equipe), `pacientes` (login do app) e `profissionais` (cadastro). O e-mail não é canal de lembrete: `config/lembretes.php:7` só lista `whatsapp` e `sms`, e `app/Lembretes/Canais/` não tem canal de e-mail (removido em `5b4aca3`).

### 2. O que os rastros dizem sobre a produção

| Fato | Fonte |
|------|-------|
| Produção na AWS: "RDS, ElastiCache, aplicação e worker rodando lá"; a VPS foi desligada | #arquitetura [2021-06-07 09:35] Rafael Lima |
| "Postgres gerenciado na AWS (RDS), uma instância" | postmortem 2022-04-14, Thiago Fonseca |
| "Duas instâncias da aplicação Laravel atrás de um balanceador" | postmortem 2022-04-14, Thiago Fonseca; #arquitetura [2021-08-18 08:50] Thiago Fonseca |
| "Um contêiner de worker para as filas" | postmortem 2022-04-14, Thiago Fonseca |
| "Redis gerenciado (ElastiCache) para fila e sessões" | postmortem 2022-04-14, Thiago Fonseca; #arquitetura [2021-08-10 11:06] Rafael Lima |
| Anexos num bucket S3 com bloqueio de acesso público e criptografia; role da aplicação só com put/get | #arquitetura [2021-08-10 11:08] e [2021-08-12 10:15] Thiago Fonseca |
| "Sentry para erros" | postmortem 2022-04-14, Thiago Fonseca |
| O deploy "é feito pela pipeline: atualiza o código nas duas instâncias, roda [as migrations] e reinicia o worker" (o texto de 2022 cita o `tenants:migrate`, que não existe mais) | postmortem 2022-04-14, Thiago Fonseca |
| WhatsApp pela Cloud API da Meta com template aprovado; SMS pelo Twilio | #geral [2023-09-12 10:00–10:25] Rafael Lima; #arquitetura [2020-03-10 10:18] Rafael Lima |
| Existe um ambiente de staging | #arquitetura [2022-09-14 11:20] Marcos Teixeira; [2023-07-05 10:00] Rafael Lima |
| Atualizações do RDS com janela de indisponibilidade | #arquitetura [2024-02-07 09:40] Thiago Fonseca |
| 900 clínicas ativas | #geral [2025-02-03 10:00] Helena Duarte |

### 3. O que ninguém diz (Needs Input)

- Como o scheduler (`schedule:work` ou cron) roda em produção. Só o compose de dev tem o serviço `scheduler` (`docker-compose.yml:44-46`, `d93c79b`).
- Como funciona a pipeline de deploy. Não há arquivo de CI no repositório, e o único registro é o postmortem de 2022.
- Se a produção usa nginx e PHP-FPM como no compose, ou outro arranjo de contêiner/balanceador. Nenhum rastro descreve o servidor web de produção.
- Quantas instâncias de aplicação e de worker existem hoje. O último número registrado é de 2022 (duas instâncias, um worker).
- Se `TrustProxies` é configurado de outra forma em produção (R02).
- Se `CPF_HASH_KEY` e `APP_KEY` de produção ficam em algum cofre. As fontes só dizem que a chave do hash "deve ficar separada do banco" (e-mail de 2022-05-03, item 3).
- Como o app do paciente é construído. Ele não está no repositório.
