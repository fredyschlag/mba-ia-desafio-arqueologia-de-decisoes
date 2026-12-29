# ADR-009: Autenticação do app do paciente com Laravel Sanctum

- Status: Accepted
- Data: 2021-02-17
- Decisores: Rafael Lima, Beatriz Nogueira (#arquitetura, 2021-02-17)
- Relações: relates to [ADR-008](ADR-008-api-rest-versionada-na-url.md); relates to [ADR-003](ADR-003-schema-postgres-por-clinica.md)

## Contexto e problema

O app do paciente (ADR-008) precisava autenticar pacientes. Juliana Prado levantou o requisito de revogação: "paciente perde o celular, clínica bloqueia o paciente, como derruba o token?".

## Opções consideradas

1. JWT com o pacote jwt-auth da tymon, que Beatriz Nogueira usava no emprego anterior. Para revogar, seria preciso uma blacklist no cache ou um token curto com refresh (Beatriz Nogueira). Rafael Lima: "aí a gente reinventa sessão em cima de jwt".
2. Laravel Sanctum, com token opaco guardado no banco: "revogar é apagar a linha" (Rafael Lima). Beatriz Nogueira acrescentou que "é oficial do laravel, menos uma dependência de terceiro".

## Decisão

Opção 2: "Sanctum com um token por dispositivo" ([2021-02-17 10:30] Rafael Lima).

No dia seguinte ficou definido onde os tokens moram. A tabela `personal_access_tokens` fica no schema da clínica. O app manda o slug da clínica no login e no header `X-Clinica`, e o middleware ajusta o `search_path` antes do Sanctum ([2021-02-18 15:20] Rafael Lima). Os commits `4381c6b` e `e75f608` implementam isso, com a migration dos tokens em `database/migrations/tenant` e o `DefinirSchemaTenant` lendo o header `X-Clinica` quando ainda não há usuário.

## Consequências

### Positivas

- Revogação simples, apagando o token no banco (motivo registrado em [2021-02-17 10:27] Rafael Lima).
- Nenhuma dependência de terceiro para autenticação ([2021-02-17 10:28] Beatriz Nogueira).

### Negativas

- Como os tokens ficam no schema da clínica, a autenticação depende de o app informar a clínica antes de o paciente ser identificado (header `X-Clinica`, [2021-02-18 15:12–15:20] Beatriz Nogueira e Rafael Lima).

## Evidências

### Commits

- `4381c6b`, 2021-03-02: "feat(api): instala sanctum"
- `e75f608`, 2021-03-04: "feat(api): login do paciente por token"

### Arquivos

- `config/sanctum.php`
- `app/Http/Controllers/Api/V1/AuthController.php`
- `database/migrations/tenant/2019_12_14_000001_create_personal_access_tokens_table.php`
- `app/Http/Middleware/DefinirSchemaTenant.php`

### Rastros

- `contexto/slack/arquitetura.md`: [2021-02-17 10:20–10:30] Beatriz Nogueira, Juliana Prado e Rafael Lima (decisão em [2021-02-17 10:30] Rafael Lima); [2021-02-18 15:12] Beatriz Nogueira; [2021-02-18 15:20] Rafael Lima.
