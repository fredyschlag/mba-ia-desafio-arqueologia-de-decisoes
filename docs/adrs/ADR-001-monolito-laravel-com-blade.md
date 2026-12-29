# ADR-001: Monólito Laravel com telas renderizadas em Blade

- Status: Accepted
- Data: 2019-04-01
- Decisores: Helena Duarte, Rafael Lima, Juliana Prado (participantes do kickoff técnico em que a decisão foi registrada)
- Relações: nenhuma

## Contexto e problema

O MVP do Horalis tinha prazo de três meses, com as três clínicas parceiras usando o sistema em produção no começo de julho de 2019. Segundo a ata, esse prazo era "inegociável", porque a primeira mensalidade das parceiras começava a contar em julho. O escopo era agenda por profissional, cadastro de pacientes, marcação pela recepção, lembrete por e-mail e um relatório simples. O time técnico era formado por Rafael Lima e Juliana Prado.

A ata registra três motivos para a escolha da stack:

- o time domina PHP e Laravel;
- o prazo não deixa espaço para aprender uma stack nova nem para manter dois projetos (API + front);
- as telas do MVP são formulários e listagens.

## Opções consideradas

1. Monólito em PHP com Laravel e telas renderizadas no servidor em Blade, sem front-end separado.
2. Back-end em Node com uma SPA em React. Descartada porque ninguém do time tinha experiência real com essa combinação e o prazo do MVP não comportava a curva de aprendizado.

## Decisão

Opção 1: o Horalis é um monólito Laravel com as telas em Blade. O commit `92b00f0` tira do skeleton o front-end que vinha nele (`package.json`, `webpack.mix.js`, os arquivos em `resources/js` e `resources/sass` e o componente Vue de exemplo), com a mensagem "vamos de blade puro". O commit `5a498bb` cria o layout base do painel em Blade com um CSS simples.

## Consequências

### Positivas

- O MVP entrou no ar para as três parceiras em 2019-07-01 (#arquitetura [2019-07-01 09:00] Rafael Lima).
- Quando veio o app do paciente, a API foi criada dentro do mesmo monólito, em `routes/api.php` (#arquitetura [2021-02-17 10:03] Rafael Lima). Ver ADR-008.

### Negativas

- A ata registra que a escolha não serve para uma interface mais rica. Segundo ela, Rafael "comentou que pode fazer sentido rever no futuro se houver app ou front mais rico, mas não agora".

## Evidências

### Commits

- `c5c258b`, 2019-04-01: "projeto inicial (laravel 5.8)"
- `92b00f0`, 2019-04-01: "remove frontend do skeleton, vamos de blade puro"
- `5a498bb`, 2019-04-04: "layout base do painel"

### Arquivos

- `webpack.mix.js` (removido em `92b00f0`)
- `resources/views/layouts/painel.blade.php`
- `public/css/painel.css`

### Rastros

- `contexto/atas/2019-04-02-kickoff-tecnico.md`: ata de 2019-04-02, redigida por Juliana Prado, seção 2 ("Stack e forma de construir o sistema").
- `docs/ARQUITETURA.md`: Rafael Lima, julho de 2019, "É um monólito Laravel (5.8) com as telas renderizadas no servidor em Blade".
- `contexto/slack/arquitetura.md`: [2019-07-01 09:00] Rafael Lima ("MVP no ar pras três parceiras").

Os commits `c5c258b` e `92b00f0` (2019-04-01) são de um dia antes da ata (2019-04-02). A data desta ADR segue o primeiro commit que materializa a decisão. A ata é a fonte dos motivos.
