# Arqueologia de decisões da Horalis

Reconstrução, a partir do código, do histórico do git e dos rastros (`contexto/`, `docs/ARQUITETURA.md` e `docs/postmortems/`), das decisões arquiteturais da Horalis entre 2019 e 2025 e do retrato da arquitetura de hoje. Este README conta como a IA foi conduzida nesse trabalho.

O enunciado original do desafio está em <https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes/blob/683762f/README.md>.

## Como navegar a entrega

Ordem de leitura sugerida:

1. **[docs/adrs/README.md](docs/adrs/README.md)**: índice das decisões. Traz a tabela das 15 ADRs, a linha do tempo de 2019 a 2025, o grafo de relações em Mermaid e os candidatos avaliados que não viraram ADR, com a justificativa pela regra dos 3 Es.
2. **As ADRs** (os 15 arquivos `ADR-NNN-…` em [docs/adrs/](docs/adrs/)): uma decisão por arquivo, em MADR, com status, data, decisores, relações e evidências (commits, arquivos e rastros).
3. **[docs/HLD.md](docs/HLD.md)**: a Horalis como ela está no HEAD, com objetivo técnico, arquitetura, componentes, fluxos, modelo de dados, interfaces públicas, escalabilidade, segurança, observabilidade e riscos. Cada escolha com ADR vigente linka a ADR.
4. **[docs/c4/](docs/c4/)**: diagramas C4 em PlantUML do mesmo sistema do HLD. São três arquivos: [horalis-c1.puml](docs/c4/horalis-c1.puml) (contexto), [horalis-c2.puml](docs/c4/horalis-c2.puml) (containers) e [horalis-c3.puml](docs/c4/horalis-c3.puml) (componentes da aplicação Laravel).
5. **[docs/adrs/mapeamento.md](docs/adrs/mapeamento.md)**: o material de trabalho. Tem as janelas de data, a avaliação dos 3 Es, as lacunas, as relações, os descartados, o que foi citado sem commit, o que `docs/ARQUITETURA.md` diz e não vale mais, os riscos para o HLD e o levantamento "Estado do HEAD" com `caminho:linha` de cada fato.

Três marcações aparecem nas ADRs e no HLD, e elas não são a mesma coisa:

- **Needs Input**: as fontes não respondem. Pode faltar o porquê, as alternativas, os decisores ou um fato da produção. A marcação diz o que falta saber e não traz uma resposta inventada. Exemplo: o motivo da migração para a AWS ([ADR-010](docs/adrs/ADR-010-migracao-da-producao-para-aws.md)) e como o scheduler roda em produção.
- **Divergência entre fontes**: duas fontes discordam sobre o **motivo** de uma decisão. A ADR cita as duas e diz qual adotou e por quê. Exemplo: a [ADR-014](docs/adrs/ADR-014-schema-unico-com-tenant-id.md), em que a ata de 2022-05-20 diz que o motivo da unificação foi o deploy e o #geral de 2023-10-17 diz que foi economia de RDS. A ata foi adotada.
- **Desencontro de fato**: as fontes discordam sobre um **fato**, não sobre o motivo. A ADR registra as versões sem escolher uma. Exemplo: na [ADR-004](docs/adrs/ADR-004-hospedagem-em-vps-unica.md), não se sabe se quem fazia o backup da VPS era o provedor ou o Rafael.

### Como compilar os diagramas

```bash
java -jar plantuml.jar -checkonly "docs/c4/*.puml"
```

Os três arquivos usam a biblioteca C4 embutida no PlantUML (`!include <C4/C4_Context>`, `!include <C4/C4_Container>` e `!include <C4/C4_Component>`). A versão usada foi a 1.2026.10, e o PlantUML atual exige **Java 11 ou mais novo**: com Java 1.8 o jar nem abre (`UnsupportedClassVersionError`). Numa JRE headless, sem as bibliotecas gráficas, é preciso passar `-Djava.awt.headless=true`:

```bash
java -Djava.awt.headless=true -jar plantuml.jar -checkonly "docs/c4/*.puml"
```

## Ferramentas

| Ferramenta | Papel |
|------------|-------|
| **Claude Code, sessão de orientação e revisão** (fora do fork) | Planejou as ondas e escreveu os prompts de cada uma. Revisou cada entrega conferindo as afirmações contra `git log`, `git show`, o código e os rastros, com scripts próprios. Registrou os erros encontrados e as correções. Nunca editou o fork. |
| **Claude Code, sessão de implementação** (dentro do fork) | Leu as fontes e gerou o mapeamento, as ADRs, o índice, o HLD e os diagramas C4. Também escreveu e rodou scripts de verificação, fora do repositório, antes de cada entrega. |
| **Navegador embarcado do Claude Code** | Leitura do enunciado e das aulas do curso (estrutura MADR, regra dos 3 Es, Needs Input, linkagem, HLD e C4). |
| **git** | Fonte e verificação ao mesmo tempo: `git log --name-status`, `git show`, `git log -S`, `git cat-file -e` para cada hash citado e `git log main --oneline -- <caminho>` para cada caminho citado. |
| **PlantUML 1.2026.10 com Java 11** | Compilação (`-checkonly`) dos três níveis do C4 e geração de PNGs só fora do repositório, para conferir o desenho. |

**Os plugins do professor não foram instalados.** O gerador de ADRs traduz os status e a marcação Needs Input para o português, usa outro formato de data e não cita commits, o que quebraria três critérios do enunciado. O gerador de C4 parte de um FDD, que este repositório não tem: no lugar dele, a entrada dos diagramas foi o HLD já revisado. O fluxo do curso foi seguido mesmo assim, em quatro etapas: **mapear** (ler todas as fontes), **identificar** (candidatos com os 3 Es), **gerar** (ADRs em MADR) e **linkar** (relações nos metadados e no grafo).

## Como o trabalho foi organizado

### Ordem de leitura das fontes

1. `contexto/LEIA-ME.md`, que explica o que foi exportado, o que se perdeu e que o material é "fonte, não verdade absoluta".
2. Os rastros: as duas atas (`contexto/atas/`), o e-mail da DPO (`contexto/emails/`), os canais `#arquitetura` e `#geral` (`contexto/slack/`), `docs/ARQUITETURA.md` (de 2019) e o postmortem de 2022 (`docs/postmortems/2022-04-12-deploy-travado.md`).
3. O histórico inteiro, do mais antigo ao mais novo, com os arquivos de cada commit (`git log --reverse --date=short --format='%h %ad %an | %s' --name-status`). São 163 commits sem merges. Nenhum commit tem corpo, só título, exceto os 3 reverts. Por isso o porquê das decisões só pode vir dos rastros.
4. O código do HEAD (compose, `docker/`, `config/`, `routes/`, `app/` e as migrations), lido só para o HLD e o C4. `docs/ARQUITETURA.md` não foi usado como fonte do estado atual.

### As quatro ondas

| Onda | O que produziu | Commit |
|------|----------------|--------|
| 1. Mapear e identificar | `docs/adrs/mapeamento.md`: 15 candidatos com janela de datas, commits, arquivos, rastros, alternativas, data proposta e status; avaliação pelos 3 Es; lacunas; a divergência de C14; relações; 14 grupos de descartados; itens citados sem commit; o que `docs/ARQUITETURA.md` diz e não vale mais | `1e360f6` |
| 2. Gerar e linkar | 15 ADRs em MADR, `docs/adrs/README.md` (tabela, linha do tempo, Mermaid e descartados) e a seção "Riscos para o HLD" no mapeamento | `2a0b38e` |
| 3. Estado atual | Seção "Estado do HEAD" no mapeamento, `docs/HLD.md` e os três diagramas C4 | `78bf48b` |
| 4. Processo | Este README, a verificação no formato do avaliador e o merge fast-forward na `main` | commit deste README |

### O ciclo de revisão

Cada onda seguiu o mesmo ciclo:

1. **Prompt**: a sessão de orientação escreveu o prompt da onda, com regras fixas (que arquivos podem mudar, nada sem fonte, sem rebase nem force push) e uma etapa de verificação obrigatória.
2. **Entrega**: a sessão de implementação produziu os arquivos e a saída dos scripts de verificação, sem commit.
3. **Conferência nas fontes**: a sessão de orientação reconferiu a entrega por conta própria, com `git log`, `git show`, o código e os rastros, sem confiar no script da outra sessão.
4. **Correção**: o que estava errado virou o **passo 0** do prompt da onda seguinte. Só depois da correção a onda anterior era commitada, com a mensagem definida na revisão.

Por isso, cada commit acima contém a entrega da onda já com as correções da revisão.

## Prompts

Abaixo estão os prompts das ondas 1 e 2. Os das ondas 3 e 4 seguem o mesmo formato e estão no arquivo de notas da sessão de orientação, que fica fora do repositório.

### Onda 1: mapeamento

```text
Você vai trabalhar no fork mba-ia-desafio-arqueologia-de-decisoes (Horalis, Laravel). Converse em pt-BR.

Regras fixas desta sessão:
- Só podem mudar docs/adrs/, docs/HLD.md, docs/c4/ e README.md. Não crie CLAUDE.md nem .claude/ no repositório e não mexa no .gitignore.
- Nada de rebase, squash ou force push. Não faça commit nem push: ao final, me mostre a mensagem de commit sugerida, sem Co-Authored-By.
- Não invente: toda afirmação precisa apontar para um commit (hash curto), um arquivo do repositório ou um rastro (arquivo de contexto/, docs/ARQUITETURA.md ou docs/postmortems/, com data e autor da mensagem).

Tarefa desta onda: mapear e identificar candidatos a ADR. NÃO escreva ADRs ainda.

1. Crie a branch docs/arqueologia a partir de main (683762f).
2. Leia nesta ordem: contexto/LEIA-ME.md, todos os arquivos de contexto/, docs/ARQUITETURA.md, docs/postmortems/. Depois rode git log --reverse --date=short --format='%h %ad %an | %s' --name-status e leia o histórico inteiro, com os arquivos de cada commit. Use git show quando precisar ver o conteúdo.
3. Crie docs/adrs/mapeamento.md com:
   a) Uma tabela de candidatos a ADR, em ordem cronológica. Para cada um: decisão em uma frase; categoria do curso (tecnologia base, comunicação, persistência, autenticação, observabilidade, deploy/infra, resiliência, versionamento de API, troca de componente crítico); janela de datas (primeiro registro nas fontes, seja discussão ou commit, até o último commit que implementa); commits que implementam (hash + data); pelo menos um caminho de arquivo tocado por esses commits; rastros com o porquê (arquivo + data + autor); alternativas citadas nas fontes; data proposta para a ADR (precisa ser a data de um commit ou rastro listado, dentro da janela); status provável no HEAD.
   b) Para cada candidato, a avaliação pela regra dos 3 Es (estrutural, evidente, estável) e a conclusão: vira ADR ou é descartado.
   c) Lacunas: quando as fontes não dizem o porquê ou as alternativas, escreva "Needs Input" e o que falta saber. Não preencha com o que parece razoável.
   d) Divergências: quando duas fontes discordam sobre o motivo de uma decisão, cite as duas com data e autor e diga qual adotaria e por quê.
   e) Relações entre os candidatos (supersedes, amends, depends on, relates to), com a evidência de cada uma.
   f) Descartados: casos que os critérios do curso dizem que não pedem ADR (refatoração interna, POC ou decisão temporária, linter e formatter, bug e hotfix, configuração trivial, incidente sem mudança arquitetural, upgrade de versão sem mudança de estrutura). Para cada um, evidência (hash ou rastro) e a justificativa pelos 3 Es. Um caso desses não pode virar ADR em nenhum status, nem Rejected.
   g) Uma seção "Coisas citadas nos rastros sem commit correspondente" e outra "O que docs/ARQUITETURA.md diz que não vale mais no HEAD", cada item com a evidência.
4. Verifique você mesmo, antes de me entregar: todo hash citado com git cat-file -e <hash>, todo caminho com git log main --oneline -- <caminho> (não pode voltar vazio). Mostre a saída resumida dessa verificação.
5. Para cada data proposta, mostre a linha do git log ou o trecho do rastro que a sustenta.

Entregue o arquivo e um resumo curto: quantos candidatos viram ADR (a meta final é entre 8 e 16), quantos foram descartados, quais têm Needs Input, quais têm divergência. Não avance para a escrita das ADRs.
```

### Onda 2: ADRs e índice (com cortes)

````text
Onda 2: correção do mapeamento, commit da onda 1, ADRs e índice. Valem as mesmas regras fixas da onda 1 (só docs/adrs/, docs/HLD.md, docs/c4/ e README.md; nada de .claude/ ou CLAUDE.md; nada de rebase, squash ou force push; sem push; nada sem fonte).

PASSO 0. Correção revisada no mapeamento (docs/adrs/mapeamento.md):
- C10 afirma que, na AWS, a aplicação e o worker rodam "em contêineres atrás de balanceador, com o scheduler num contêiner próprio". As fontes não dizem isso. d93c79b só toca docker-compose.yml, que é o ambiente de dev. #arquitetura [2021-06-07 09:35] diz "RDS, ElastiCache, aplicação e worker rodando lá", e o postmortem 2022-04-14 diz "Duas instâncias da aplicação Laravel atrás de um balanceador" e "Um contêiner de worker". Reescreva C10 só com isso. Cite d93c79b como evidência do compose de dev e acrescente em (c) o Needs Input "como o scheduler roda em produção".
- Troque a categoria de C12 para persistência (estado da sessão).
Mostre o diff. Depois faça o commit só de docs/adrs/mapeamento.md, com esta mensagem exata, sem Co-Authored-By (commit autorizado):
[...]

PASSO 1. Gere as 15 ADRs diretamente em docs/adrs/, uma por candidato C01–C15, a partir do mapeamento revisado. Não use o plugin adr-generator: ele traduz os status, usa outro formato de data e não cita commits.
- Nome: ADR-NNN-titulo-em-kebab-case.md (minúsculas, sem acento), de 001 a 015, sem buraco, na ordem da data proposta (C01=001 ... C15=015).
- Metadados no topo, nesta forma:
  - Status: um destes, em inglês, exatamente assim: Proposed, Accepted, Rejected, Deprecated, Superseded
  - Data: AAAA-MM-DD (a data proposta no mapeamento)
  - Decisores: só quem as fontes mostram decidindo
  - Relações: termos em inglês (supersedes, superseded by, amends, amended by, depends on, relates to), cada um com link relativo para a outra ADR [...]
- Corpo em MADR, com títulos em português: Contexto e problema; Opções consideradas; Decisão; Consequências (subseções Positivas e Negativas); Evidências; e, quando houver, Needs Input e Divergência entre fontes.
- Evidências: liste os commits (hash curto + data + título), pelo menos um caminho de arquivo que exista no HEAD ou na main, e os rastros (arquivo + data/hora + autor). A data dos metadados precisa aparecer literalmente na seção Evidências, num commit ou num rastro citado. [...]
- Porquê, opções e consequências: só o que as fontes dizem. Consequência também pode vir de um fato posterior com evidência (ex.: um commit ou rastro que mostra o efeito). Se não houver fonte, escreva literalmente "Needs Input" e o que falta saber. Não preencha com o que soa razoável. Nada de opinião, recomendação ou "lições aprendidas": a ADR registra o que foi decidido na época.
- Substituídas e emendadas: ADR-003 e ADR-004 com Status: Superseded e "superseded by" para a ADR nova. [...] O texto da ADR antiga descreve a decisão como foi tomada: só o status e as relações registram a mudança.
- ADR-014: seção "Divergência entre fontes" com a ata 2022-05-20 contra o #geral 2023-10-17 (Helena Duarte e Thiago Fonseca), dizendo qual fonte foi adotada e por quê, como está no mapeamento.
- depends on e relates to: use só as relações da seção (e) do mapeamento. Em depends on e relates to basta registrar numa das pontas, mas seja consistente.
- Problemas e riscos que você enxergar no código ou nas fontes não entram nas ADRs: anote numa seção nova "Riscos para o HLD" no final do mapeamento.md, com evidência.

PASSO 2. Crie docs/adrs/README.md (índice):
- Tabela com todas as ADRs em ordem: número, título, status, data e link.
- Linha do tempo de 2019 a 2025 (lista ou tabela por ano, com data e ADR).
- Um diagrama Mermaid (bloco ```mermaid, flowchart) com as relações. Cada relação dos metadados precisa virar uma seta, rotulada com o termo [...]. Não pode haver seta que não esteja nos metadados.
- Seção "Candidatos avaliados que não viraram ADR", com os descartados D01–D14 do mapeamento (e o dos eventos de domínio), cada um com evidência (hash ou rastro) e a justificativa pela regra dos 3 Es.
- Link para mapeamento.md como material de trabalho.

PASSO 3. Verificação. Escreva o script em /tmp, não no repositório, e me mostre a saída:
a) ls docs/adrs/ADR-*.md: quantidade entre 8 e 16, numeração contínua a partir de 001 e datas em ordem não decrescente;
b) em cada ADR: Status com um dos 5 valores, Data no formato AAAA-MM-DD, presença das seções [...] e a data aparecendo na seção Evidências;
c) em cada ADR: todos os hashes com git cat-file -e e todos os caminhos com git log main --oneline -- <caminho> (não pode voltar vazio);
d) todos os links relativos entre ADRs apontando para arquivos que existem;
e) os pares de relação dos metadados de todas as ADRs comparados com as setas do Mermaid: listar o que falta e o que sobra (as duas listas precisam sair vazias). Confira também as duas pontas de supersedes/superseded by e amends/amended by;
f) git status: só pode haver mudanças em docs/adrs/.

Não faça commit das ADRs. Ao final, me mostre a mensagem de commit sugerida e um resumo: ADRs geradas, quais têm Needs Input e quais as relações.
````

## Erros da IA pegos na revisão

O primeiro erro a sessão de implementação pegou sozinha. Os outros quatro só apareceram na conferência independente feita pela sessão de orientação.

**E1 (onda 1, pego pela própria verificação).** A IA citou como "caminho de arquivo" dois nomes soltos de arquivo, um diretório inexistente e um nome de pacote. O passo de verificação exigido no prompt, `git log main --oneline -- <caminho>`, voltou vazio para 4 deles. A sessão trocou esses itens pelos caminhos completos e tirou a marcação de caminho do que não era arquivo. A segunda rodada passou limpa, e o mapeamento já entrou corrigido em `1e360f6`.

**E2 (onda 1): produção descrita a partir do compose de desenvolvimento.**
- *O que a IA afirmou*: no candidato C10, que na AWS a aplicação e o worker rodavam "em contêineres atrás de balanceador, com o scheduler num contêiner próprio".
- *Evidência*: `git show --stat d93c79b` mostra que o commit "scheduler em contêiner próprio" (2021-06-15) só toca `docker-compose.yml`, que é o ambiente de dev. O #arquitetura [2021-06-07 09:35] Rafael Lima diz só "RDS, ElastiCache, aplicação e worker rodando lá", e o postmortem de 2022-04-14 diz "Duas instâncias da aplicação Laravel atrás de um balanceador" e "Um contêiner de worker". Nenhuma fonte fala do scheduler em produção.
- *Correção*: C10 foi reescrito só com o que as fontes dizem, `d93c79b` ficou como evidência do compose de dev, e "como o scheduler roda em produção" virou Needs Input. Entrou em `1e360f6` e depois na [ADR-010](docs/adrs/ADR-010-migracao-da-producao-para-aws.md) (`2a0b38e`).

**E3 (onda 2): duas versões de um fato misturadas sem registro.**
- *O que a IA afirmou*: na ADR-004, a Decisão dizia "backup diário do banco feito pelo provedor" (tirado de `docs/ARQUITETURA.md`). Na mesma ADR, o campo Decisores citava a ata, segundo a qual Rafael "cuida do servidor e dos backups".
- *Evidência*: a ata de 2019-04-02 (§2) diz "uma VPS contratada pelo Rafael; ele cuida do servidor e dos backups". No #arquitetura, [2020-05-06 14:20] Marcos Teixeira pergunta "quem cuida dos backups?" e, às 14:24, Rafael Lima responde "eu. tem dump velho lá". `docs/ARQUITETURA.md` (julho de 2019) diz "com backup diário do banco feito pelo provedor".
- *Correção*: a frase saiu da Decisão, e a [ADR-004](docs/adrs/ADR-004-hospedagem-em-vps-unica.md) ganhou uma seção "Desencontro de fato entre fontes" com as três versões, sem escolher uma. É um desencontro de fato, não divergência de motivo. Entrou em `2a0b38e`.

**E4 (onda 2): consequências inferidas apresentadas como fato.**
- *O que a IA afirmou*: na ADR-006, a negativa "Dois serviços novos para operar: Redis e worker". Na ADR-008, a negativa "Como a API compartilha código e banco com o painel, o incidente também derrubou o app".
- *Evidência*: nenhum rastro reclama de operar Redis ou worker. `git show --stat e4cf1d5` só adiciona os serviços, e a IA transformou esse fato num ônus. O postmortem de 2022-04-14 registra só o "erro 500 em `GET /api/v1/agendamentos` e no fluxo de marcação", sem a explicação causal. É exatamente o "preencher com o que soa razoável" que o enunciado proíbe.
- *Correção*: a negativa inferida saiu da [ADR-006](docs/adrs/ADR-006-fila-redis-para-envio-de-lembretes.md), onde ficaram só as negativas com fonte (o postmortem e o #arquitetura de 2024-03-12), e a da [ADR-008](docs/adrs/ADR-008-api-rest-versionada-na-url.md) foi reescrita só com o fato do postmortem. Entrou em `2a0b38e`.

**E5 (onda 3): relatório "tudo verificado" com um critério sem verificação.**
- *O que a IA afirmou*: que o C2 tinha "o protocolo em cada relação". O script de verificação da sessão passou OK.
- *Evidência*: `grep -nE '^Rel\([^,]+,[^,]+,\s*"[^"]*"\s*\)' docs/c4/horalis-c2.puml` encontrou 3 relações sem tecnologia: a do paciente com o app e as entregas de WhatsApp e de SMS ao paciente. O enunciado exige que, "no C2, cada relação diz a tecnologia ou o protocolo usado". O script da sessão comparava a lista de containers, mas não olhava as relações.
- *Correção*: as três relações ganharam tecnologia ("app móvel", "WhatsApp" e "SMS"), sem inventar a tecnologia do app, e o script passou a exigir o 4º argumento em todo `Rel` do C2. Entrou em `78bf48b`.

O padrão é o mesmo nos cinco casos: a IA escreve com segurança, e cada afirmação só vale depois de conferida contra um comando git ou um trecho de rastro. Um "verificação OK" também só vale para aquilo que o script de fato verificou.

## Verificação

Antes de cada commit, e de novo no formato do fluxo do avaliador antes do merge, foram verificados os seguintes pontos:

- O commit do base (`683762f`) é ancestral da entrega, e fora de `docs/adrs/`, `docs/HLD.md`, `docs/c4/` e `README.md` nada mudou em relação a ele.
- São 15 ADRs, numeradas de 001 a 015 sem buraco, com datas em ordem, status entre os cinco do curso, data no formato AAAA-MM-DD, todas as seções e a data repetida na seção Evidências.
- Todo hash citado nas ADRs, no índice, no HLD, no mapeamento e neste README passa em `git cat-file -e`, e todo caminho citado tem histórico na `main`.
- As relações dos metadados batem com as setas do Mermaid, com as duas pontas de supersedes e amends conferidas.
- Os três arquivos PlantUML passam no `-checkonly` com código 0.
- Nenhum commit das ondas tem Co-Authored-By, e o histórico do base ficou intacto (sem rebase, squash ou force push; o merge na `main` foi fast-forward).

Os scripts de verificação ficaram fora do repositório, porque a entrega só pode mudar os quatro destinos acima.
