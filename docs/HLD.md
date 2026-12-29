# HLD: Horalis no estado atual

Retrato da Horalis no HEAD do repositório, conferido no código e na configuração. O levantamento detalhado, com `caminho:linha` de cada fato, está na seção "Estado do HEAD" de [adrs/mapeamento.md](adrs/mapeamento.md). As decisões que explicam o porquê de cada escolha estão em [adrs/README.md](adrs/README.md).

Convenção usada em todo o documento:

- **Código** é o que o repositório prova. O `docker-compose.yml` descreve o ambiente de desenvolvimento.
- **Produção (rastro)** é o que as atas, o Slack e o postmortem dizem sobre a produção, com data e autor.
- **Needs Input** é o que nenhuma fonte responde.

## Objetivo técnico

A Horalis é um SaaS de agendamento para clínicas. Em 2025-02-03 eram 900 clínicas ativas (#geral [2025-02-03 10:00] Helena Duarte). O sistema precisa:

- oferecer à equipe da clínica um painel web de agenda, pacientes, profissionais, anexos e lista de espera;
- expor uma API estável e versionada para o app do paciente consultar horários, marcar, reagendar e cancelar;
- enviar lembretes de consulta de forma assíncrona, priorizando WhatsApp e caindo para SMS;
- isolar os dados de cada clínica num banco compartilhado e proteger os dados sensíveis (CPF e notas clínicas) com criptografia de campo.

## Arquitetura geral

Monólito Laravel 10 / PHP 8.2, com telas renderizadas no servidor em Blade ([ADR-001](adrs/ADR-001-monolito-laravel-com-blade.md)) e uma API REST no mesmo código ([ADR-008](adrs/ADR-008-api-rest-versionada-na-url.md)). O mesmo código roda em três papéis:

- **web**: PHP-FPM atrás do nginx, servindo o painel e a API;
- **worker**: `queue:work`, consumindo a fila de lembretes no Redis ([ADR-006](adrs/ADR-006-fila-redis-para-envio-de-lembretes.md));
- **scheduler**: `schedule:work`, disparando `lembretes:enfileirar` a cada 10 minutos.

Os dados ficam em PostgreSQL ([ADR-002](adrs/ADR-002-postgresql-como-banco-de-dados.md)), num schema único com `tenant_id` e escopo global na aplicação ([ADR-014](adrs/ADR-014-schema-unico-com-tenant-id.md)). O Redis guarda fila, sessões e cache ([ADR-012](adrs/ADR-012-sessoes-no-redis.md)). Os anexos ficam num bucket S3 ([ADR-011](adrs/ADR-011-anexos-no-s3-com-url-temporaria.md)). As integrações externas são a Cloud API do WhatsApp (Meta), o Twilio (SMS) e o Sentry ([ADR-005](adrs/ADR-005-sentry-para-captura-de-erros.md)).

```
Equipe (navegador) ──HTTP──> nginx ──FastCGI──> app (PHP-FPM, Laravel) ──> PostgreSQL
App do paciente ──HTTP/JSON + Bearer──┘                │  └──> Redis (sessão, cache, fila)
                                                        └──> S3 (anexos)
scheduler ──> lembretes:enfileirar ──> Redis (fila notificacoes) ──> worker ──> WhatsApp Cloud API ─(falha/sem aceite)─> Twilio
app / worker / scheduler ──> Sentry (exceções)
```

### Desenvolvimento e produção

| Peça | Desenvolvimento (código: `docker-compose.yml`) | Produção (rastro) |
|------|----------------------------------------------|-------------------|
| Hospedagem | Docker Compose local | AWS ([ADR-010](adrs/ADR-010-migracao-da-producao-para-aws.md)): "RDS, ElastiCache, aplicação e worker rodando lá" (#arquitetura [2021-06-07 09:35] Rafael Lima) |
| Entrada HTTP | `nginx` na porta 8080 | Balanceador com duas instâncias da aplicação (postmortem 2022-04-14, Thiago Fonseca). Servidor web atrás do balanceador: Needs Input |
| Aplicação | `app` (PHP-FPM) | Duas instâncias (postmortem 2022-04-14). Número atual: Needs Input |
| Worker | `worker` | "Um contêiner de worker para as filas" (postmortem 2022-04-14) |
| Scheduler | `scheduler` (`schedule:work`) | **Needs Input**: nenhuma fonte diz como o agendamento roda em produção |
| Banco | `postgres:16.15-alpine` | Amazon RDS, uma instância (postmortem 2022-04-14) |
| Redis | `redis:7.2.16-alpine` | Amazon ElastiCache, "para fila e sessões" (postmortem 2022-04-14) |
| Anexos | `adobe/s3mock:4.7.0`, bucket `horalis-anexos` | Amazon S3, bucket com bloqueio de acesso público e criptografia (#arquitetura [2021-08-10 11:08] Thiago Fonseca) |
| Deploy | o entrypoint roda `migrate` e `db:seed` na subida | "pipeline" (postmortem 2022-04-14). Funcionamento atual: **Needs Input** (não há arquivo de CI no repositório) |

### Histórico: o que não faz parte do estado atual

Estes itens aparecem no histórico ou em `docs/ARQUITETURA.md`, mas **não existem no HEAD**. Estão listados aqui só para que ninguém os tome por vigentes:

- o schema por clínica e o comando `tenants:migrate` ([ADR-003](adrs/ADR-003-schema-postgres-por-clinica.md), Superseded, removidos em `827b1b7`);
- a produção numa VPS e o `scripts/deploy.sh` ([ADR-004](adrs/ADR-004-hospedagem-em-vps-unica.md), Superseded, removidos em `cad4e26`);
- o disco local de anexos, que não existe mais desde `1eec607`, e a sessão em arquivo, que não existe mais desde `4e96d46`;
- o lembrete por e-mail via SMTP, removido em `16d93d2` e `5b4aca3`;
- os serviços mailhog e minio no compose (removidos em `9ca4b39` e `23ac85a`) e a POC de Scout/Meilisearch (revertida em 2023-06-06);
- a API GraphQL e o microsserviço de agenda, planos de 2019 em `docs/ARQUITETURA.md` que nunca foram implementados;
- push notification e aceite de WhatsApp pelo app, citados nos rastros mas sem nenhum commit.

## Componentes

### Containers (desenvolvimento) e equivalentes em produção

| Container | Tecnologia | Responsabilidade | Evidência |
|-----------|------------|------------------|-----------|
| `nginx` | nginx 1.27.5 | Serve `public/` e repassa `*.php` para `app:9000` via FastCGI. Limite de corpo de 20 MB | `docker-compose.yml`; `docker/nginx/default.conf` |
| `app` | PHP 8.2 FPM + Laravel 10 | Painel (Blade), API `/api/v1`, upload e download de anexos. Na subida, espera o banco e roda migrations e seed | `docker/Dockerfile`; `docker/entrypoint.sh` |
| `worker` | mesma imagem, `queue:work redis --queue=notificacoes,default --tries=3 --timeout=60` | Executa os jobs de lembrete | `docker-compose.yml` |
| `scheduler` | mesma imagem, `schedule:work` | Dispara `lembretes:enfileirar` a cada 10 minutos | `docker-compose.yml`; `app/Console/Kernel.php` |
| `postgres` | PostgreSQL 16 (RDS em produção) | Dados de todas as clínicas num schema único; banco `horalis_test` para os testes | `docker-compose.yml`; `docker/postgres/criar-banco-testes.sql` |
| `redis` | Redis 7.2 (ElastiCache em produção) | Fila, sessões e cache, inclusive as travas de lembrete e o `withoutOverlapping` | `.env.example`; `config/cache.php` |
| `s3` | s3mock 4.7 (Amazon S3 em produção) | Armazenamento dos anexos | `docker-compose.yml`; `config/filesystems.php` |
| Balanceador (só produção) | AWS, tipo não registrado (Needs Input) | Distribui as requisições entre as instâncias da aplicação | postmortem 2022-04-14 |

### Componentes da aplicação

| Componente | Classes | Papel |
|------------|---------|-------|
| Tenancy | `app/Http/Middleware/IdentificarTenant.php`, `app/Tenancy/TenantContext.php`, `app/Tenancy/TenantScope.php`, `app/Tenancy/BelongsToTenant.php` | Identifica a clínica pelo usuário autenticado e aplica o filtro por `tenant_id` em todos os models da clínica ([ADR-014](adrs/ADR-014-schema-unico-com-tenant-id.md)) |
| Painel | `AgendaController`, `AgendamentoController`, `AnexoController`, `PacienteController`, `ProfissionalController`, `ListaEsperaController`, `Auth/LoginController` (em `app/Http/Controllers/`) | Telas Blade da equipe |
| API v1 | `app/Http/Controllers/Api/V1/AuthController.php`, `HorarioController.php`, `AgendamentoController.php`; `app/Http/Resources/AgendamentoResource.php` | Contrato JSON do app do paciente ([ADR-008](adrs/ADR-008-api-rest-versionada-na-url.md), [ADR-009](adrs/ADR-009-autenticacao-da-api-com-sanctum.md)) |
| Agenda | `app/Agenda/Disponibilidade.php` | Horários livres, conflitos, bloqueios e feriados (`config/feriados.php`), usado pelo painel e pela API |
| Lembretes | `app/Console/Commands/EnfileirarLembretes.php`, `app/Jobs/EnviarLembreteAgendamento.php`, `app/Lembretes/FabricaDeCanais.php`, `app/Lembretes/CanalComFallback.php`, `app/Lembretes/Canais/WhatsAppCloud.php`, `app/Lembretes/Canais/SmsTwilio.php`, `app/Lembretes/Canais/LogCanal.php` | Seleção, enfileiramento e envio com fallback ([ADR-006](adrs/ADR-006-fila-redis-para-envio-de-lembretes.md), [ADR-007](adrs/ADR-007-lembretes-por-sms-com-twilio.md), [ADR-015](adrs/ADR-015-whatsapp-como-canal-principal-de-lembretes.md)) |
| Anexos | `app/Anexos/ArmazenamentoAnexos.php` | Upload para o S3 e URL temporária de 10 minutos ([ADR-011](adrs/ADR-011-anexos-no-s3-com-url-temporaria.md)) |
| Criptografia | `app/Criptografia/HashCpf.php`; casts `encrypted` em `Paciente` e `Agendamento` | CPF e notas clínicas cifrados e busca por `cpf_hash` ([ADR-013](adrs/ADR-013-criptografia-de-campos-sensiveis.md)) |
| Eventos | `app/Events/AgendamentoStatusAlterado.php`, `app/Listeners/RegistrarMudancaDeStatus.php`, `app/Listeners/AvisarListaEspera.php` | Log da mudança de status e marcação `avisado_em` na lista de espera, ambos síncronos |
| Comandos | `lembretes:enfileirar` (agendado), `relatorios:faltas` e `pacientes:criptografar` (manuais) | Tarefas de console |
| Observabilidade | `app/Exceptions/Handler.php`, `config/sentry.php` | Envio de exceções ao Sentry |

## Fluxo de requisição

### Painel (equipe da clínica)

1. Navegador → `nginx` (dev: porta 8080; em produção passa antes pelo balanceador) → `fastcgi_pass app:9000` → PHP-FPM → Laravel (`public/index.php`).
2. Middlewares globais (`TrustProxies`, CORS, manutenção, tamanho do POST) e o grupo `web`: cookies cifrados, sessão no Redis e CSRF (`app/Http/Kernel.php`).
3. `auth` (guard `web`, sessão) → `tenant` (`IdentificarTenant`): lê o `tenant_id` do usuário logado e define o `TenantContext`. Sem usuário, responde 401; sem clínica, 403.
4. Controller (por exemplo, `AgendaController@index`) → models Eloquent com `TenantScope` (`where tenant_id = ?`) → PostgreSQL.
5. A view Blade é renderizada e devolvida ao navegador.

O login (`POST /login`) usa `Auth::attempt` com e-mail e senha da tabela `users` e regenera a sessão (`app/Http/Controllers/Auth/LoginController.php`).

### API do app do paciente

1. App → `POST /api/v1/auth/token` com e-mail, senha, slug da clínica e dispositivo. O `AuthController` encontra a clínica pelo slug, define o contexto, confere a senha do paciente e devolve um token Sanctum do tipo Bearer, um por dispositivo.
2. Chamadas seguintes → grupo `api` (rate limit de 60/min por usuário ou IP) → `auth:sanctum`, que resolve o `Paciente` dono do token → `tenant`, que define a clínica pelo `tenant_id` do dono do token, sem header de clínica.
3. `GET /api/v1/horarios` e `POST /api/v1/agendamentos` usam `App\Agenda\Disponibilidade`. A criação roda numa transação com `lockForUpdate` no profissional e devolve 409 se o horário acabou de ser ocupado. O reagendamento é o mesmo `POST` com `reagendar_de`, que cancela o agendamento anterior.
4. As respostas saem como JSON via `AgendamentoResource`.

### Ciclo dos lembretes

1. `scheduler` → `lembretes:enfileirar` a cada 10 minutos, com `withoutOverlapping` (`app/Console/Kernel.php`).
2. O comando percorre as clínicas, calcula o "agora" no fuso de cada uma e seleciona os agendamentos `agendado` ou `confirmado` sem `lembrete_enviado_em` que começam nas próximas 24 horas.
3. Para cada agendamento, `Cache::add("lembretes:enfileirado:{id}")` com validade de 1 hora evita o despacho duplicado, e `EnviarLembreteAgendamento` é enviado para a fila `notificacoes` no Redis.
4. `worker` → job (`tries=3`, `timeout=30`, `backoff` de 30, 120 e 300 segundos). O job recarrega o agendamento e ignora quem já recebeu ou deixou de estar ativo.
5. `CanalLembrete` = `CanalComFallback(['whatsapp', 'sms'])`. O WhatsApp (Cloud API da Meta, template `pt_BR`) é tentado se o paciente tem `aceita_whatsapp` e telefone. Se o paciente não aceita, ou se o envio lança exceção, o SMS (Twilio) é tentado se há telefone. Se nenhum canal consegue, `FalhaNoEnvioDoLembrete` é lançada, o job volta para a fila e, esgotadas as tentativas, vai para `failed_jobs`.
6. Com sucesso, o job grava `lembrete_enviado_em`.

Com o driver `log` (padrão do `.env.example`), cada canal é embrulhado por `LogCanal` e só registra a mensagem no log, sem chamar a Meta nem o Twilio.

### Anexos

- **Upload**: `POST /agendamentos/{id}/anexos` → `AnexoController@store` valida até 10 MB (pdf, jpg, jpeg, png ou txt) → `ArmazenamentoAnexos::guardar` grava no disco `s3` em `tenants/{tenant}/agendamentos/{id}/{uuid}.{ext}`, com o content-type do arquivo, e cria o registro em `anexos`.
- **Download**: `GET /anexos/{id}` → o `Anexo` é buscado pelo escopo do tenant → `urlTemporaria` gera uma URL pré-assinada válida por 10 minutos, usando o endpoint público quando `AWS_PUBLIC_ENDPOINT` está configurado → redirect 302. O navegador baixa o arquivo direto do S3, e o arquivo nunca é público ([ADR-011](adrs/ADR-011-anexos-no-s3-com-url-temporaria.md)).

## Modelo de dados

Schema único no PostgreSQL (`search_path` = `public`). Tabelas da clínica com `tenant_id` (FK para `tenants`):

| Tabela | Colunas principais | Observações |
|--------|--------------------|-------------|
| `tenants` | `id`, `nome`, `slug` (único), `timezone` | Uma linha por clínica. O slug identifica a clínica no login do app |
| `users` | `tenant_id`, `name`, `email` (único global), `password`, `papel` (`admin`, `recepcao` ou `profissional`) | Equipe da clínica |
| `pacientes` | `tenant_id`, `nome`, **`cpf` (cifrado, `text`)**, **`cpf_hash` (HMAC-SHA256, indexado)**, `telefone`, `email` (único por clínica), `data_nascimento`, `senha` (hash), `aceita_whatsapp` | `cpf_hash` é recalculado a cada gravação do CPF |
| `agendamentos` | `tenant_id`, `paciente_id`, `profissional_id`, `servico_id`, `inicio`, `fim`, `status` (agendado, confirmado, cancelado, faltou ou realizado), **`notas_clinicas` (cifrado)**, `lembrete_enviado_em`, `link_teleconsulta`, `convenio` | Índice `(profissional_id, inicio)` |
| `anexos` | `tenant_id`, `agendamento_id`, `caminho` (chave no S3), `nome_original`, `tipo`, `tamanho` | |
| `profissionais` | `tenant_id`, `nome`, `especialidade`, `registro`, `email`, `ativo` | |
| `servicos` | `tenant_id`, `nome`, `duracao_minutos` | |
| `disponibilidades` | `tenant_id`, `profissional_id`, `dia_semana`, `hora_inicio`, `hora_fim` | |
| `bloqueios` | `tenant_id`, `profissional_id` (nulo = clínica inteira), `data`, `data_fim`, `motivo` | |
| `lista_espera` | `tenant_id` (não nulo), `paciente_id`, `profissional_id`, `servico_id`, `data_desejada`, `observacao`, `avisado_em` | |
| `personal_access_tokens` | `tokenable` (morph para `Paciente`), `token`, `last_used_at`, `expires_at` | Tokens Sanctum |
| `failed_jobs`, `password_resets` | | Tabelas de suporte do framework |

Os campos cifrados usam o cast `encrypted` do Laravel (AES-256-CBC com `APP_KEY`). O `cpf_hash` usa uma chave separada (`CPF_HASH_KEY`), e a busca e a unicidade por CPF comparam o hash ([ADR-013](adrs/ADR-013-criptografia-de-campos-sensiveis.md)). Nas tabelas da clínica, `tenant_id` é nullable no banco (`database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`), e o preenchimento é garantido pela aplicação (`BelongsToTenant`).

## Interfaces públicas

### Painel (`routes/web.php`)

| Método | Caminho | Ação | Middleware |
|--------|---------|------|------------|
| GET | `/health` | `{"status":"ok"}` | nenhum |
| GET, POST | `/login` | formulário e autenticação | `guest` |
| POST | `/logout` | encerra a sessão | `auth` |
| GET | `/` | redireciona para `/agenda` | `auth`, `tenant` |
| GET | `/agenda` | agenda do dia, com filtro de data e profissional | `auth`, `tenant` |
| GET | `/agendamentos/novo` | formulário de agendamento | `auth`, `tenant` |
| POST | `/agendamentos` | cria agendamento | `auth`, `tenant` |
| PATCH | `/agendamentos/{id}/status` | altera o status (dispara o evento) | `auth`, `tenant` |
| POST | `/agendamentos/{id}/anexos` | upload de anexo | `auth`, `tenant` |
| GET | `/anexos/{id}` | redirect para a URL temporária do S3 | `auth`, `tenant` |
| GET | `/pacientes` | lista, com busca por nome (`q`) | `auth`, `tenant` |
| GET | `/pacientes/busca` | busca por CPF (via `cpf_hash`) | `auth`, `tenant` |
| GET | `/pacientes/{id}` | ficha do paciente | `auth`, `tenant` |
| POST | `/pacientes` | cadastra paciente (inclui `aceita_whatsapp`) | `auth`, `tenant` |
| GET | `/profissionais` | profissionais e disponibilidades | `auth`, `tenant` |
| GET | `/lista-espera` | lista de espera | `auth`, `tenant` |

### API do app do paciente (`routes/api.php`, prefixo `/api/v1`)

| Método | Caminho | Ação | Autenticação |
|--------|---------|------|--------------|
| POST | `/api/v1/auth/token` | emite token (e-mail, senha, clínica, dispositivo) | nenhuma |
| GET | `/api/v1/horarios` | horários livres (`profissional_id`, `servico_id`, `data`) | `auth:sanctum`, `tenant` |
| GET | `/api/v1/agendamentos` | agendamentos do paciente, paginados (20) | `auth:sanctum`, `tenant` |
| POST | `/api/v1/agendamentos` | marca ou reagenda (`reagendar_de`); 201, 409 ou 422 | `auth:sanctum`, `tenant` |
| DELETE | `/api/v1/agendamentos/{id}` | cancela (204) | `auth:sanctum`, `tenant` |

Política de versão: mudança incompatível vira `/api/v2`, e a v1 continua no ar ([ADR-008](adrs/ADR-008-api-rest-versionada-na-url.md)).

### Comandos artisan

| Comando | Execução |
|---------|----------|
| `lembretes:enfileirar` | agendado a cada 10 minutos, com `withoutOverlapping` (`app/Console/Kernel.php`) |
| `relatorios:faltas {clinica} {--mes=}` | manual |
| `pacientes:criptografar` | manual (conversão de dados antigos, de 2022) |

### Integrações de saída

- WhatsApp Cloud API: `POST https://graph.facebook.com/{versao}/{phone_number_id}/messages`, com Bearer token.
- Twilio: `POST https://api.twilio.com/2010-04-01/Accounts/{sid}/Messages.json`, com Basic auth.
- Sentry, via SDK `sentry/sentry-laravel`.

## Escalabilidade

- **Aplicação sem estado local**: sessão no Redis e anexos no S3, o que permite várias instâncias atrás do balanceador. Em produção são duas, segundo o último registro, de 2022 ([ADR-011](adrs/ADR-011-anexos-no-s3-com-url-temporaria.md), [ADR-012](adrs/ADR-012-sessoes-no-redis.md)).
- **Migrations em um passo**: com o schema único, a migration roda uma vez, qualquer que seja o número de clínicas ([ADR-014](adrs/ADR-014-schema-unico-com-tenant-id.md)).
- **Lembretes assíncronos**: o comando só enfileira, e o envio fica no worker. A fila `notificacoes` é separada da `default` ([ADR-006](adrs/ADR-006-fila-redis-para-envio-de-lembretes.md)). O comando percorre todas as clínicas em sequência a cada 10 minutos.
- **API**: rate limit de 60 requisições por minuto por usuário ou IP (`app/Providers/RouteServiceProvider.php`).
- **Limites conhecidos**: uma instância de RDS, com o limite de conexões já citado como preocupação na ata de 2022-05-20, e busca de pacientes por nome feita no banco (`ilike`). Ver "Riscos".

## Segurança

- **Isolamento entre clínicas**: escopo global por `tenant_id` nos models e tenant definido pelo usuário autenticado ou pelo dono do token. Testes de isolamento em `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php` ([ADR-014](adrs/ADR-014-schema-unico-com-tenant-id.md)).
- **Dados sensíveis**: `cpf` e `notas_clinicas` cifrados na aplicação; busca por CPF via HMAC com chave separada ([ADR-013](adrs/ADR-013-criptografia-de-campos-sensiveis.md)). Em produção, o RDS também tem criptografia de disco (e-mail da DPO de 2022-05-03).
- **Autenticação**: equipe por sessão (cookie `http_only`, `same_site=lax`, sessão no Redis) com CSRF no grupo web; paciente por token opaco Sanctum, revogável apagando o registro ([ADR-009](adrs/ADR-009-autenticacao-da-api-com-sanctum.md)). Senhas com cast `hashed`.
- **Anexos**: bucket privado, URL pré-assinada de 10 minutos e acesso condicionado ao login e ao escopo do tenant ([ADR-011](adrs/ADR-011-anexos-no-s3-com-url-temporaria.md)). Em produção, a role da aplicação só tem put/get (#arquitetura [2021-08-10 11:08] Thiago Fonseca).
- **Borda**: o nginx nega arquivos ocultos (`location ~ /\.(?!well-known)`) e limita o corpo a 20 MB.
- **Autorização por papel**: não existe. Os papéis estão gravados, mas nenhuma rota os verifica (ver R14).

## Observabilidade

- **Erros**: exceções reportadas ao Sentry pelo `Handler` ([ADR-005](adrs/ADR-005-sentry-para-captura-de-erros.md)), com `send_default_pii` desligado por padrão e `SENTRY_TRACES_SAMPLE_RATE=0` no `.env.example`.
- **Logs**: canal `stderr` (`LOG_CHANNEL=stderr`), lido pelo runtime de contêiner. Há logs estruturados para mudança de status (`RegistrarMudancaDeStatus`), aviso de lista de espera (`AvisarListaEspera`), falha de canal de lembrete (`CanalComFallback`) e envio com driver `log` (`LogCanal`).
- **Jobs**: falhas definitivas em `failed_jobs`.
- **Saúde**: `GET /health` responde `{"status":"ok"}` sem consultar banco nem Redis. No compose, o healthcheck do `app` é o arquivo `/tmp/horalis-pronto` criado pelo entrypoint, e `postgres` e `redis` têm healthchecks próprios.
- **Produção**: o alerta de volume no Sentry sugerido no postmortem de 2022-04-14 não tem registro de implementação (Needs Input).

## Riscos

Os riscos R01–R13 vêm da seção "Riscos para o HLD" do [mapeamento](adrs/mapeamento.md). Os riscos R14–R19 saíram do levantamento do HEAD.

| # | Risco | Evidência |
|---|-------|-----------|
| R01 | O isolamento depende do escopo global: SQL cru, `DB::table` ou `withoutGlobalScopes` enxergam todas as clínicas. `pacientes:criptografar` usa `DB::table` sem filtro. | ata 2022-05-20, "Riscos discutidos"; `app/Console/Commands/CriptografarDadosPacientes.php` |
| R02 | `TrustProxies` sem proxies confiáveis (`protected $proxies;`) desde o upgrade `40d1dc9`, embora `69b2887` o tivesse aberto para o balanceador. Needs Input: se a produção configura isso de outra forma. | `app/Http/Middleware/TrustProxies.php`; `69b2887`; `40d1dc9` |
| R03 | Tokens Sanctum sem expiração. | `config/sanctum.php` (`'expiration' => null`) |
| R04 | Entrega do lembrete pelo menos uma vez: o envio acontece antes da gravação de `lembrete_enviado_em`, com `tries=3`, e já houve repetição em 2024-03-11. | `app/Jobs/EnviarLembreteAgendamento.php`; #arquitetura [2024-03-12 09:50–09:52] Thiago Fonseca |
| R05 | Um único Redis para fila, sessão e cache, inclusive as travas de lembrete. | `.env.example`; postmortem 2022-04-14 |
| R06 | Uma instância de RDS, com o limite de conexões já preocupando em 2022. | postmortem 2022-04-14; ata 2022-05-20, opção (b) |
| R07 | Infra, deploy e scheduler de produção fora do repositório: não há IaC nem CI. | `cad4e26`; mapeamento, seção (c) |
| R08 | Dependência da Meta e do Twilio no fluxo de lembretes. | `app/Lembretes/Canais/WhatsAppCloud.php`; `app/Lembretes/Canais/SmsTwilio.php`; #arquitetura [2024-03-12 09:50] Thiago Fonseca |
| R09 | O aceite de WhatsApp só pode ser registrado no painel, e a API não tem rota para isso. | `app/Http/Controllers/PacienteController.php`; `routes/api.php`; #geral [2023-09-12 10:09] Beatriz Nogueira |
| R10 | Não há procedimento automatizado para pausar o worker em deploys. | postmortem 2022-04-14, "Ações" |
| R11 | Chaves fixas de desenvolvimento (`APP_KEY`, `CPF_HASH_KEY`) no `.env.example`. Reaproveitá-las fora do dev comprometeria a criptografia e o hash. | `.env.example` |
| R12 | `docs/ARQUITETURA.md` está desatualizado desde 2019 e descreve como vigente o que não existe mais. | mapeamento, seção (g2); `dd800dc` |
| R13 | Busca de pacientes por nome com `ilike` no banco. A busca tolerante a erro foi testada e revertida. | `app/Http/Controllers/PacienteController.php`; #geral [2023-06-06 10:31–10:32] |
| R14 | Sem autorização por papel: qualquer usuário autenticado da clínica acessa todas as rotas do painel, inclusive notas clínicas e anexos. | `app/Models/User.php` (`ehAdmin()` sem uso); `routes/web.php`; `resources/views/layouts/painel.blade.php` (só exibe o papel) |
| R15 | `tenant_id` é nullable nas tabelas da clínica, e `users.tenant_id` não tem FK. Uma linha criada sem contexto de tenant (comando, job, seed) fica sem clínica, e o `TenantScope` não filtra nada fora de uma requisição autenticada. | `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`; `database/migrations/2014_10_12_000000_create_users_table.php`; `app/Tenancy/TenantScope.php` |
| R16 | Com o driver `log`, o `LogCanal` grava telefone e texto do lembrete (nome do paciente, clínica, data e profissional) no log. Needs Input: qual driver a produção usa. | `app/Lembretes/Canais/LogCanal.php`; `.env.example` |
| R17 | `GET /health` não verifica banco, Redis nem S3, então o balanceador pode manter no ar uma instância sem dependências. | `routes/web.php` |
| R18 | `AvisarListaEspera` marca `avisado_em` e só registra log: nenhum paciente da lista de espera é de fato avisado. | `app/Listeners/AvisarListaEspera.php`; `3f24942` |
| R19 | Restos de e-mail sem uso: o listener `Registered → SendEmailVerificationNotification` continua registrado, e `config/auth.php` aponta para `password_reset_tokens`, tabela que não existe (a migration cria `password_resets`). Não há envio de e-mail hoje, mas qualquer fluxo de senha que for ativado vai falhar. | `app/Providers/EventServiceProvider.php`; `config/auth.php`; `database/migrations/2014_10_12_100000_create_password_resets_table.php` |
