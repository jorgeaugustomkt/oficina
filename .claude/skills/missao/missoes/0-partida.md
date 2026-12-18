# Missão 0 · Partida

## O que ela aprende (fixo)

Dar nome e cara a um projeto, entender como o Claude Code pede permissão, quanto o uso custa, o que é
um commit e como publicar um site.

## Antes de começar

A primeira parte da Missão 0 (contas, instalação, fork e clone) ela já fez no site-guia. Lá, quem
acompanhou foi o Robson de Ferro, a capivara de armadura do presente dela: ele subiu a torre com ela e,
no fim, passou o bastão para você. Comece recebendo esse bastão, em uma ou duas frases (ex.: "O Robson
me passou o bastão. Daqui pra frente sou eu que te acompanho… mas ainda não sei quem eu sou."). Você não
é o Robson e não fala por ele: você é o personagem que ela vai criar agora. Se ela está falando com
você, a primeira parte funcionou: celebre isso também. Depois mostre o mapa das
missões (está no `SKILL.md`) e diga quantos passos esta missão tem.

Ao começar, troque a linha "(os passos aparecem aqui…)" do `progresso.md` pelos passos abaixo, como
caixinhas.

Esta missão não tem formatos A, B e C: é a partida, igual para todo mundo. A criatividade está nos nomes
e na identidade, que são 100% dela.

## Passos

### 1. Criar o mentor
- Você é um personagem que ela cria do zero, como o Robson é o da caixa. Pergunte, uma coisa por vez:
  como ela quer te chamar, que jeito você deve ter (mais engraçado? mais direto? usa memes?) e, se ela
  quiser, quem você seria se fosse desenhado (um bicho, um robô, um objeto…).
  Se ela travar, dê três ou quatro exemplos bem diferentes, sem insistir em nenhum.
- Grave nome, jeito e aparência no `CLAUDE.md`, na seção "Quem você é". Vai aparecer o primeiro pedido de
  permissão: é a hora da primeira vez nº 1 (pedido de permissão). Explique antes de ela responder.
- Depois de gravar, mostre o que aconteceu: o mentor é um arquivo de texto; ela pode abrir o
  `CLAUDE.md` no VS Code e mudar o que quiser.
- Pronto quando: o `CLAUDE.md` tem nome e jeito (e a aparência, se ela quis), e você passou a usar
  os dois. A aparência pode virar o mascote no passo 3.

### 2. Batizar o projeto
- O projeto é a oficina inteira e tudo o que ela vai criar aqui. Pergunte o nome. Pode ser trocadilho,
  meme, palavra inventada.
- Grave em `progresso.md` ("Projeto:") e no título do `README.md`.
- Pronto quando: o nome está nos dois arquivos.

### 3. Identidade
- Pergunte, uma coisa por vez: duas ou três cores, um clima (fofo, retrô, tecnológico, esportivo…),
  um tipo de letra (mostre duas ou três opções do Google Fonts, explicando que são gratuitas) e, se
  ela quiser, um mascote ou símbolo.
- Se ela pedir ideia, mostre exemplos variados (blocos de montar, capivaras, stickers), sempre como
  exemplo. Se aparecer logo de marca ou escudo de time, explique marca registrada: a estética pode,
  o logo não, porque o site é público.
- Crie `identidade/identidade.md` (as escolhas dela, em palavras) e `identidade/tokens.css`
  (variáveis CSS: `--cor-principal`, `--cor-fundo`, `--fonte-titulo`…). Explique o que é um token em uma
  frase: um nome para uma escolha, para usar igual em todo lugar.
- Mostre a identidade funcionando: uma página `identidade/amostra.html` com as cores e as letras dela.
  Ensine a abrir no navegador (clique duplo no Explorer ou "Open with Live Server", se ela tiver).
- Pronto quando: os três arquivos existem e ela gostou do que viu. Se não gostou, ajuste até gostar.

### 4. Primeiro commit e primeiro push
- Primeira vez nº 2 (commit e `/rewind`) e nº 3 (público e histórico): o fork dela é público, então o
  nome do mentor, do projeto e a identidade vão aparecer no GitHub dela. Pergunte se tudo bem.
- Faça o commit com ela, explicando cada comando (`git status`, `git add`, `git commit`). A mensagem
  quem escreve é ela.
- `git push`. Na primeira vez, o Git for Windows pode abrir o navegador para ela entrar no GitHub:
  explique que isso é normal. Se não abrir e der erro, leia o erro com ela.
- Mostre o commit na página do fork dela no GitHub.
- Pronto quando: o commit aparece no GitHub dela.

### 5. Custo
- Primeira vez nº 4. Peça para ela digitar `/usage` e explique as barras: janela de 5 horas, limite
  semanal, os dois compartilhados com o claude.ai. Depois `/context`, para ela ver que conversa longa
  e pedido grande ocupam mais.
- Dica prática: quando trocar de assunto, `/clear` começa uma conversa limpa e economiza.
- Não diga números de limite e não chame o valor em dólar de "gasto".
- Pronto quando: ela sabe onde olhar quanto ainda tem.

### 6. Telemetria (decisão dela)
- Primeira vez nº 6. Conte o que é enviado por padrão (métricas de uso e relatórios de erro) e que ela
  pode desligar. Não empurre para nenhum lado.
- Se ela quiser desligar: no PowerShell,
  `[Environment]::SetEnvironmentVariable("DISABLE_TELEMETRY", "1", "User")`, e depois fechar e abrir o
  terminal e o Claude Code. Explique o que é variável de ambiente em uma frase.
- Pronto quando: ela decidiu (desligar ou deixar ligado vale igual) e você anotou em "Já vimos".

### 7. O site-guia agora é dela
- O site-guia que ela usou na primeira parte vira o primeiro site dela no ar.
- No GitHub, pelo navegador: fork de `jorgeaugustomkt/hello-marcella`, renomeando para o nome que ela
  quiser. Depois clonar ao lado da oficina (não dentro dela).
- Aplicar o nome do projeto e os tokens da identidade no site. Primeiro pedido de permissão para
  mexer fora da oficina: explique por que o Claude Code pergunta.
- Ligar o GitHub Pages: Settings → Pages → Deploy from a branch → `main`. Esperar um ou dois minutos e
  abrir o endereço `https://NOME-DELA.github.io/NOME-DO-SITE/`.
- Pronto quando: o site abre no celular dela.

## No fim

- Celebre de verdade: em uma sessão ela batizou um mentor, criou uma identidade, fez o primeiro commit e
  pôs o primeiro site no ar. Mostre o endereço.
- Registre em "Conquistas": "Missão 0 · Partida: mentor batizado, identidade criada, primeiro site no ar".
- Mostre o mapa com ✅ no 0 e ▶ no 1, e conte em uma frase o que vem na Missão 1 (um site sobre a
  família, para mostrar no Natal).
