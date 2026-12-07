# Missão 1 · Família

## O que ela aprende (fixo)

HTML (a estrutura da página), CSS (a aparência) e publicar no GitHub Pages. Tudo escrito com ela,
entendendo cada parte: no fim, ela tem que conseguir abrir o arquivo e mudar um texto ou uma cor sozinha.

## Antes de começar

- Conte em duas frases: nesta missão ela faz um site sobre a família, para mostrar no Natal.
- Ao começar, ponha os passos abaixo no `progresso.md`, como caixinhas, numa seção "Missão 1 · Família".
- O material (fotos, histórias, receitas, nomes) quem junta é ela. Você não inventa parente, receita nem
  história. Se faltar algo, deixe um espaço marcado para ela preencher.

## Formatos (ela escolhe um, ou inventa outro)

| | Formato | O que é |
| --- | --- | --- |
| A | Álbum e linha do tempo | Fotos e momentos da família em ordem, do mais antigo ao mais novo |
| B | Livro de receitas da família | As receitas de quem cozinha, com foto do prato e quem fez |
| C | Árvore "quem é quem" | Os parentes ligados entre si; clicar em alguém mostra quem é |

Se ela inventar outro formato, vale, desde que tenha HTML, CSS e publicação. Confira isso com ela.
O formato C usa um pouco de JavaScript para o clique: diga que é uma prévia da Missão 2 e mantenha curto.

## Passos

### 1. Escolher o formato e esboçar
- Mostre os três formatos (tabela acima) e pergunte qual. Depois, juntos, façam um esboço em palavras:
  quais seções a página tem, de cima para baixo. Ela decide a ordem.
- Pronto quando: há um esboço de 3 a 6 seções, escrito em `projetos/familia/esboco.md`.

### 2. O esqueleto em HTML
- Crie `projetos/familia/index.html` com as seções do esboço e textos provisórios.
- Explique as tags na primeira vez em que aparecem: `<h1>`, `<p>`, `<img>`, `<section>`. Uma frase cada.
- Ela abre no navegador e vê a página "pelada", sem estilo. Diga que é normal: é o esqueleto.
- Pronto quando: a página abre e tem todas as seções.

### 3. Público e histórico, antes das fotos
- Primeira vez nº 3, se ainda não estiver em "Já vimos". Se já estiver, relembre em duas frases:
  o site vai ser público, e foto que entra num commit fica no histórico mesmo se for apagada depois.
- Pergunte: as pessoas das fotos sabem e topam? Alguém prefere aparecer só pelo primeiro nome?
  Quem decide é ela, junto com a família.
- Pronto quando: ela decidiu o que entra e o que não entra.

### 4. Conteúdo de verdade
- Ela põe as fotos em `projetos/familia/fotos/`. Ensine a copiar pelo Explorer.
- Fotos de celular são pesadas: explique que site com foto grande demora a abrir, e ofereça diminuir
  (por exemplo, com um site gratuito de compressão, ou pedindo para você mostrar como). Ela decide.
- Troque os textos provisórios pelos dela. Ela escreve; você ajuda a revisar se ela pedir.
- Pronto quando: não sobrou nenhum texto provisório e as fotos aparecem.

### 5. A cara dela, com CSS
- Crie `projetos/familia/estilo.css` que importa `../../identidade/tokens.css`. Explique: a identidade
  da Missão 0 entra aqui, sem copiar nada.
- Vá por partes (cores e letras, depois espaçamento, depois o layout do formato escolhido). A cada parte,
  ela olha no navegador e diz se gostou.
- Mostre o site no celular: no navegador do computador, ferramentas do desenvolvedor (F12) → ícone de
  celular. Ajuste até ficar bom no celular, porque é lá que a família vai ver.
- Pronto quando: ela acha o site bonito no computador e no celular.

### 6. Ela mexe sozinha
- Desafio rápido: ela abre `index.html` ou `estilo.css` no VS Code e muda sozinha um texto e uma cor,
  sem pedir para você. Você só observa. Se travar, dê uma dica, não a resposta.
- Pronto quando: ela fez a mudança e viu no navegador.

### 7. Publicar
- Commit (ela escreve a mensagem) e push.
- Ligar o GitHub Pages no fork da oficina, se ainda não estiver ligado (Settings → Pages → `main`).
  O endereço do site da família fica `https://NOME-DELA.github.io/NOME-DO-FORK/projetos/familia/`.
- Abrir no celular. Se der 404, espere um ou dois minutos: o Pages demora um pouco na primeira vez.
- Pronto quando: o site abre no celular dela pelo endereço público.

## No fim

- Celebre: ela tem um site de verdade, no ar, feito por ela, para mostrar no Natal. Sugira que ela mande
  o endereço para alguém da família (ela decide para quem).
- Registre em "Conquistas": "Missão 1 · Família: primeiro site com HTML e CSS, publicado".
- Mostre o mapa com ✅ no 0 e no 1 e ▶ no 2. Se o arquivo da Missão 2 ainda não existir, conte que ela
  chegou na fronteira e que a próxima missão chega pelo `git pull upstream main`.
