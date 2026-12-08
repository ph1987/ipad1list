# ipad1list

Uma to-do list diária bem simples, feita para rodar no **iPad 1** (iOS 5.1.1 / Safari 5.1).

- Toque em uma tarefa para marcar ou desmarcar
- Tudo volta a ficar desmarcado à meia-noite (pelo horário do aparelho)
- O progresso fica salvo no `localStorage`, então sobrevive ao fechar o Safari
- Um único arquivo `index.html`, sem dependências e sem build; a fonte vai embutida

## Rodando

Na pasta do projeto, rode:

```sh
python3 -m http.server 8000
```

Depois, no iPad, abra `http://<ip-do-computador>:8000` e toque em **Compartilhar → Adicionar à Tela de Início** para abrir em tela cheia.

## Editando as tarefas

No começo do `<script>` do `index.html`:

- `DAILY`: as tarefas que aparecem todo dia
- `WEEKLY`: as tarefas de um dia da semana (0 = domingo, 1 = segunda, 2 = terça...). Por exemplo, `{ weekday: 2, name: "therapy 20:40", after: "desduo", alert: true }` entra às terças logo abaixo de "desduo". Com `alert: true`, ela fica em laranja.
- `MONTHLY`: as tarefas que só aparecem em um dia do mês, por exemplo `{ day: 5, name: "rent and condominium" }`. Elas entram no topo da lista, em laranja.

Se o nome de uma tarefa tiver um horário (ex.: `20:40`), ela pisca suavemente de 30 minutos antes até 10 minutos depois desse horário, enquanto não estiver marcada. Esses tempos ficam em `BLINK_BEFORE_MIN` e `BLINK_AFTER_MIN`.

A altura das linhas se ajusta sozinha para a lista inteira caber na tela.

O progresso é salvo pelo nome da tarefa. Por isso dá para adicionar ou remover tarefas sem perder o que já foi marcado no dia.

## Compatibilidade

O código usa só ES5 (sem `let`/`const`, arrow functions, flexbox ou grid), para que o WebKit do iOS 5 consiga rodar.

## Fonte

[VT323](https://fonts.google.com/specimen/VT323), de Peter Hull, licenciada sob a SIL Open Font License 1.1 (veja `OFL-VT323.txt`). Ela vai embutida em base64 como um subconjunto TTF, que o iOS 5 suporta (não suporta WOFF2).
