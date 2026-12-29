# ADR-013: Criptografia de CPF e notas clínicas na aplicação, com hash do CPF para busca

- Status: Accepted
- Data: 2022-05-04
- Decisores: Rafael Lima (resposta de 2022-05-04 09:15 à DPO, com cópia para Helena Duarte)
- Relações: nenhuma

## Contexto e problema

Depois do incidente de 2022-04-12, a equipe avaliava deixar de separar cada clínica no próprio schema e guardar os dados de todas juntos. Rafael Lima e Helena Duarte consultaram a DPO, Paula Mendes, sobre essa unificação. Na resposta de 2022-05-03, ela disse que a mudança "não é proibida" pela LGPD, mas tira o nível de proteção que hoje vem "de graça" pela separação. Por isso, recomendou:

1. notas clínicas (dado de saúde) e CPF criptografados pela aplicação, campo a campo;
2. não confiar só na criptografia de disco do banco, porque ela "não protege contra acesso pela aplicação nem contra consultas";
3. busca por CPF por uma "impressão digital" calculada com chave secreta, guardada separada do banco;
4. unificar só depois que a criptografia estiver em produção e os dados existentes convertidos.

## Opções consideradas

1. Confiar na criptografia em repouso do banco gerenciado, que já estava ativa. Segundo a DPO, ela protege contra "alguém levar o disco ou um backup", mas não contra uma consulta que traga registros de outra clínica (e-mail, item 2).
2. Criptografar `cpf` e `notas_clinicas` na aplicação, com um hash com chave do CPF para a busca (e-mail, itens 1 e 3).
3. Fazer a criptografia junto com a unificação, ou "criptografar depois". A DPO não recomendou (e-mail, item 4).

## Decisão

Opção 2, antes de qualquer unificação. Rafael Lima respondeu: "Vamos fazer a criptografia de CPF e notas clínicas antes de qualquer unificação, com o hash para a busca por CPF do jeito que você descreveu" (2022-05-04 09:15). No encaminhamento ao time, às 09:21: "só depois disso a gente mexe na estrutura do banco".

- `cpf` e `notas_clinicas` passam a usar o cast `encrypted` do Laravel (`1be1d22`).
- A coluna `cpf_hash` guarda um HMAC-SHA256 com chave própria (`CPF_HASH_KEY`, em `config/app.php`), usado na busca por CPF (`98ff77d`).
- Um comando converte os dados existentes (`1896d92`).
- Os testes cobrem a criptografia e a busca (`0b019de`).

## Consequências

### Positivas

- "Os casts e o `cpf_hash` já estão em produção desde 17/05" (ata de 2022-05-20). Com isso, a condição da DPO para a unificação foi cumprida (ADR-014).
- A busca por CPF continua funcionando, pelo hash (`98ff77d`; `tests/Unit/HashCpfTest.php`).

### Negativas

- A coluna `cpf` mudou de tipo para guardar o texto cifrado (`database/migrations/tenant/2022_05_10_142000_altera_cpf_para_text_em_pacientes.php`).
- O CPF cifrado "não pode ser pesquisado diretamente" (e-mail, item 3). A busca depende do hash e de uma segunda chave, que deve ficar separada do banco.
- Os dados existentes precisaram ser convertidos em todos os schemas, por um comando (`app/Console/Commands/CriptografarDadosPacientes.php`).

## Evidências

### Commits

- `1be1d22`, 2022-05-10: "feat: criptografia de cpf e notas clínicas"
- `98ff77d`, 2022-05-12: "feat: busca de paciente por cpf com hash"
- `1896d92`, 2022-05-17: "chore: comando para criptografar dados existentes"
- `0b019de`, 2022-05-24: "test: criptografia de campos e busca por cpf"

### Arquivos

- `app/Criptografia/HashCpf.php`
- `app/Models/Paciente.php`
- `app/Models/Agendamento.php`
- `database/migrations/tenant/2022_05_12_110000_add_cpf_hash_to_pacientes_table.php`
- `tests/Feature/CriptografiaTest.php`

### Rastros

- `contexto/emails/2022-05-03-dpo-criptografia.md`: e-mail de Paula Mendes (DPO), 2022-05-03 17:42, itens 1 a 4.
- `contexto/emails/2022-05-03-dpo-criptografia.md`: resposta de Rafael Lima, 2022-05-04 09:15 ("Vamos fazer a criptografia de CPF e notas clínicas antes de qualquer unificação"), e o encaminhamento de Rafael Lima ao time, 2022-05-04 09:21.
- `contexto/atas/2022-05-20-reuniao-tenancy.md`: ata de 2022-05-20, redigida por Marcos Teixeira, seção "Condição para a migração".

## Needs Input

- Se o comando de conversão rodou em todos os schemas sem pendência. Era a ação de Juliana Prado com prazo 2022-05-27 na ata de 2022-05-20, e nenhuma fonte registra o resultado.
