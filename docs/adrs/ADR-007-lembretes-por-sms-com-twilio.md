# ADR-007: Lembretes por SMS via Twilio, atrás da interface CanalLembrete

- Status: Accepted
- Data: 2020-03-10
- Decisores: Rafael Lima, Helena Duarte (#arquitetura, 2020-03-10)
- Relações: amended by [ADR-015](ADR-015-whatsapp-como-canal-principal-de-lembretes.md); depends on [ADR-006](ADR-006-fila-redis-para-envio-de-lembretes.md)

## Contexto e problema

Em 2020-03-10, Helena Duarte relatou que as 6 clínicas com quem tinha conversado naquela semana disseram a mesma coisa: "paciente não lê e-mail". Na Odonto Vila Mariana, as faltas subiram para 22% em fevereiro. As clínicas pediam SMS, e muitas também WhatsApp.

## Opções consideradas

1. Continuar só no e-mail, melhorando texto e horário, por exemplo 24h antes e de novo 2h antes (Marcos Teixeira). Helena Duarte rejeitou: "o paciente não abre o e-mail, não é questão de horário". Rafael Lima concordou: "ficar só no e-mail não resolve as faltas".
2. WhatsApp oficial. "hoje é bem burocrático" (Juliana Prado). Ficou para depois, com o pedido de Helena Duarte: "um dia vai ter WhatsApp, deixa preparado".
3. SMS por um provedor externo. Rafael Lima: "provedor externo, não vou inventar nada. olhei o Twilio, API simples e tem número brasileiro".

## Decisão

Opção 3, com uma abstração de canal ([2020-03-10 10:24] Rafael Lima):

- o job não chama o Twilio direto. Uma interface `CanalLembrete` com `enviar($paciente, $mensagem)` é chamada pelo job, e o e-mail vira só uma implementação dela;
- o SMS pelo Twilio é outra implementação, e "quando vier whatsapp é só mais uma";
- o canal é um só para todas as clínicas, configurado no ambiente ([2020-03-10 10:27] Rafael Lima). O padrão passou a ser `sms` em `ecca671`;
- o SMS foi primeiro para as 3 parceiras e depois para o resto, "se não aparecer problema" ([2020-03-16 11:45] Marcos Teixeira).

## Consequências

### Positivas

- Em 2023, o WhatsApp entrou "como mais uma implementação do `CanalLembrete`, com uma cadeia que tenta o whatsapp e cai pro sms. quase não mexemos no job" (#geral [2023-09-12 10:05] Marcos Teixeira); "a interface de 2020 se pagou" (#geral [2023-09-12 10:06] Juliana Prado).
- A abstração permitiu um canal de log para desenvolvimento (`8e6ba6a`, 2020-07-08).

### Negativas

- Custo por mensagem: "uns centavos" ([2020-03-11 14:15] Marcos Teixeira). Em 2023, Rafael Lima disse que o SMS "é caro por mensagem e paciente lê muito menos que whatsapp" (#geral [2023-09-12 10:18]).
- Telefone sem DDD quebrava o envio, corrigido em `13eb367` (2020-09-09).
- Dependência da disponibilidade do Twilio. Em 2024-03-11, o provedor ficou instável, com timeouts, jobs presos e lembretes repetidos (#arquitetura [2024-03-12 09:50] Thiago Fonseca).

## Evidências

### Commits

- `850b301`, 2020-03-10: "interface de canal pros lembretes"
- `8aad430`, 2020-03-12: "canal de sms (twilio)"
- `ecca671`, 2020-03-16: "config dos lembretes no env"

### Arquivos

- `app/Lembretes/CanalLembrete.php`
- `app/Lembretes/Canais/SmsTwilio.php`
- `app/Lembretes/Canais/EmailCanal.php`
- `config/lembretes.php`

### Rastros

- `contexto/slack/arquitetura.md`: [2020-03-10 10:02–10:31] Helena Duarte, Rafael Lima, Juliana Prado e Marcos Teixeira (decisão em [2020-03-10 10:15] Rafael Lima: "vamos de SMS"); [2020-03-11 14:10–14:15] Marcos Teixeira; [2020-03-16 11:45] Marcos Teixeira.
- `contexto/slack/geral.md`: [2023-09-12 10:05] Marcos Teixeira; [2023-09-12 10:06] Juliana Prado.

## Needs Input

- Se outros provedores de SMS foram comparados com o Twilio. A planilha de custo citada em [2020-03-11 14:15] não foi exportada.
