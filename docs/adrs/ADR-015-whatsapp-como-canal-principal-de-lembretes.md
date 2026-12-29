# ADR-015: WhatsApp pela Cloud API como canal principal dos lembretes, com fallback para SMS

- Status: Accepted
- Data: 2023-09-12
- Decisores: Rafael Lima (anúncio de 2023-09-12). Juliana Prado participou da avaliação dos BSPs ("olhamos dois BSPs"). Needs Input sobre quem mais decidiu
- Relações: amends [ADR-007](ADR-007-lembretes-por-sms-com-twilio.md)

## Contexto e problema

Desde 2020 as clínicas pediam lembrete por WhatsApp (#arquitetura [2020-03-10 10:06] Helena Duarte), mas a opção ficou para depois porque o WhatsApp oficial era "bem burocrático" (ADR-007). Em 2023, um piloto em 40 clínicas, em julho e agosto, mostrou as faltas caindo de 18% para 11% com WhatsApp (#geral [2023-09-12 10:02] Rafael Lima).

## Opções consideradas

1. Continuar só no SMS. Rafael Lima: "o SMS é o 18% do piloto. é caro por mensagem e paciente lê muito menos que whatsapp" ([2023-09-12 10:18]).
2. WhatsApp por meio de um BSP, que Thiago Fonseca achava "o caminho mais comum". Juliana Prado: "olhamos dois BSPs. cobram por mensagem em cima do que a meta já cobra, e seria mais um intermediário guardando dado de paciente" ([2023-09-12 10:24]).
3. WhatsApp direto pela Cloud API da Meta. Rafael Lima: "ficou simples: template aprovado no gerenciador da Meta e uma chamada HTTP por lembrete" ([2023-09-12 10:25]).

## Decisão

Opção 3. Rafael Lima: "a partir de hoje o WhatsApp é o canal principal dos lembretes em todas as clínicas. SMS fica de fallback" ([2023-09-12 10:00]).

- O WhatsApp só vai para paciente com `aceita_whatsapp` marcado. Sem aceite, ou se a mensagem falhar, sai SMS "como antes" ([2023-09-12 10:01]).
- O WhatsApp entrou como mais uma implementação do `CanalLembrete` (`WhatsAppCloud`, `174d1ba`), com uma cadeia que tenta o WhatsApp e cai para o SMS (`CanalComFallback` e `FabricaDeCanais`, `16d93d2`; [2023-09-12 10:05] Marcos Teixeira).
- A configuração passa de um canal único (`'canal'`) para a lista ordenada `'canais' => ['whatsapp', 'sms']` em `config/lembretes.php` (`16d93d2`).
- O aceite fica no cadastro do paciente no painel (`e1dc55f`). No app, entraria "na próxima versão" ([2023-09-12 10:09] Beatriz Nogueira).

## Consequências

### Positivas

- No piloto, as faltas caíram de 18% para 11% ([2023-09-12 10:02] Rafael Lima). Helena Duarte foi autorizada a divulgar os números dizendo "nas clínicas do piloto" ([2023-09-12 10:32] Rafael Lima).
- O job de envio quase não mudou ([2023-09-12 10:05] Marcos Teixeira).

### Negativas

- O envio depende de um template aprovado no gerenciador da Meta ([2023-09-12 10:25] Rafael Lima).
- O WhatsApp só alcança pacientes com aceite registrado, e o aceite só existe no painel. Nenhum commit levou o aceite para a API do app (`app/Http/Controllers/PacienteController.php` é o único ponto de entrada).
- O e-mail deixou de ser canal: com `16d93d2`, o `EmailCanal` saiu do binding do `CanalLembrete`, e a classe foi apagada depois em `5b4aca3` (2023-12-05).

## Evidências

### Commits

- `174d1ba`, 2023-09-05: "feat: canal de whatsapp pela cloud api"
- `e1dc55f`, 2023-09-06: "feat: opt-in de whatsapp no cadastro do paciente"
- `16d93d2`, 2023-09-12: "feat: whatsapp como canal principal com fallback para sms"
- `0e38e8f`, 2023-09-19: "test: fallback dos canais de lembrete"

### Arquivos

- `app/Lembretes/Canais/WhatsAppCloud.php`
- `app/Lembretes/CanalComFallback.php`
- `app/Lembretes/FabricaDeCanais.php`
- `config/lembretes.php`
- `database/migrations/2023_09_06_104000_add_aceita_whatsapp_to_pacientes_table.php`

### Rastros

- `contexto/slack/geral.md`: [2023-09-12 10:00–10:32] Rafael Lima, Helena Duarte, Marcos Teixeira, Juliana Prado, Beatriz Nogueira e Thiago Fonseca.
- `contexto/slack/arquitetura.md`: [2020-03-10 10:06] Helena Duarte; [2020-03-10 10:10] Juliana Prado; [2020-03-10 10:22] Helena Duarte.

## Needs Input

- Por que o e-mail deixou de ser canal, nem mesmo como último fallback. Nenhum rastro explica `16d93d2` e `5b4aca3` nesse ponto.
- Como o piloto de julho e agosto de 2023 rodou. O primeiro commit de WhatsApp na `main` é `174d1ba` (2023-09-05), depois do piloto.
- Quem participou da decisão além de Rafael Lima.
