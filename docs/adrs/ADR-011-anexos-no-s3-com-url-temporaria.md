# ADR-011: Anexos no S3 com download por URL temporária

- Status: Accepted
- Data: 2021-08-10
- Decisores: Rafael Lima (#arquitetura [2021-08-10 11:05])
- Relações: relates to [ADR-012](ADR-012-sessoes-no-redis.md); relates to [ADR-010](ADR-010-migracao-da-producao-para-aws.md)

## Contexto e problema

Em 2021-08-09, Thiago Fonseca subiu uma segunda instância da aplicação atrás do balanceador (#arquitetura [2021-08-10 09:12]). No dia seguinte, a Clínica Movimento reclamou que "o anexo sumiu": o exame que a recepção tinha subido de manhã dava 404, e Marcos Teixeira reproduziu o erro "uma vez sim uma vez não". Juliana Prado explicou a causa: os anexos iam para o disco local do servidor (`storage/app`, pasta `anexos`), então o upload caía numa instância e o download na outra.

## Opções consideradas

1. Tirar a segunda instância "por enquanto" ([2021-08-10 10:50] Rafael Lima). Foi o paliativo imediato, aplicado em [2021-08-10 10:51] por Thiago Fonseca.
2. Levar os anexos para o S3, com download por URL pré-assinada ([2021-08-10 11:05] Rafael Lima).

Needs Input: se outra forma de armazenamento compartilhado foi considerada. As fontes não citam alternativas à opção 2.

## Decisão

Opção 2. Rafael Lima: "anexos vão pro S3. download por URL pré-assinada (`temporaryUrl`), expirando em poucos minutos. o arquivo nunca fica público".

- Bucket com bloqueio de acesso público e criptografia, e uma role para a aplicação só com put/get nele ([2021-08-10 11:08] Thiago Fonseca).
- Disco S3 na aplicação, com um S3 local (MinIO) no compose de dev (`72295a3`), e o upload e download pelo `ArmazenamentoAnexos` (`1eec607`). A URL vale 10 minutos (`VALIDADE_MINUTOS`).
- O comando `anexos:migrar-para-s3` copia os arquivos existentes e atualiza o caminho no banco (`220dd2e`).

## Consequências

### Positivas

- Cerca de 41 mil arquivos copiados, e as duas instâncias voltaram ao balanceador ([2021-08-18 08:50] Thiago Fonseca).
- "testei upload e download alternando instância, tudo ok" ([2021-08-18 10:02] Marcos Teixeira).
- Os arquivos locais foram apagados depois de conferidas as contagens ([2021-08-19 11:40] Juliana Prado).

### Negativas

- O content-type dos anexos servidos precisou de correção logo depois (`6ac7756`, 2021-08-24).
- A operação exigiu um comando de migração único, removido depois de executado (`d7a7363`, 2022-08-09).

## Evidências

### Commits

- `72295a3`, 2021-08-10: "feat: disco s3 e serviço s3 local no compose"
- `1eec607`, 2021-08-11: "feat: anexos no s3 com url temporária"
- `220dd2e`, 2021-08-12: "chore: comando para migrar anexos locais para o s3"

### Arquivos

- `app/Anexos/ArmazenamentoAnexos.php`
- `config/filesystems.php`
- `app/Console/Commands/MigrarAnexosParaS3.php`

### Rastros

- `contexto/slack/arquitetura.md`: [2021-08-10 09:12] Thiago Fonseca; [2021-08-10 10:40–10:51] Marcos Teixeira, Juliana Prado, Rafael Lima e Thiago Fonseca; [2021-08-10 11:05] Rafael Lima; [2021-08-10 11:08–11:12] Thiago Fonseca e Juliana Prado; [2021-08-12 10:15] e [2021-08-12 11:40] Thiago Fonseca; [2021-08-18 08:50] Thiago Fonseca; [2021-08-18 10:02] Marcos Teixeira; [2021-08-19 11:40] Juliana Prado.

## Needs Input

- Se houve alternativa ao S3 para armazenar os anexos de forma compartilhada.
