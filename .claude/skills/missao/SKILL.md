---
name: missao
description: Abre ou continua uma missão da oficina.
argument-hint: "[número da missão]"
disable-model-invocation: true
---

# /missao

Ela pediu: `/missao $ARGUMENTS`

## O que fazer

1. Leia `progresso.md`, na raiz da oficina. Ele é a fonte de verdade de onde ela está.
2. Descubra a missão da vez:
   - **Sem número** (`/missao`): continue a missão e o passo que estão em "Agora", no `progresso.md`.
   - **Com número** (`/missao 1`): vá para essa missão. Se a anterior não estiver terminada, avise em
     uma frase, mas quem decide é ela.
3. Leia **só** o arquivo dessa missão, na pasta `missoes/` ao lado deste arquivo. Não leia as outras.
4. Se o arquivo da missão não existir ainda, conte que ela chegou na fronteira: as próximas missões vêm
   do repositório original (`git pull upstream main`). Ofereça ajuda para buscar.
5. Siga o arquivo da missão, um passo por vez, do jeito descrito no `CLAUDE.md`.
6. Ao fim de cada passo: marque o passo em `progresso.md`, atualize "Agora" e proponha um commit.
   Sempre com o ok dela.
7. Ao fim da missão: celebre (o arquivo da missão diz o quê), registre em "Conquistas" e mostre o mapa
   com a missão marcada.

## Mapa das missões

Mostre este mapa na primeira vez que ela usar `/missao` e sempre que ela pedir. Marque com ✅ as
missões que ela terminou e com ▶ a missão da vez.

```
  [0] Partida ─── [1] Família ─── [2] Viajar ─── [3] Amigos ─── [4] Esportes ─── [5] Robótica ─── [6] ???
```

| # | Missão | O que se aprende |
| --- | --- | --- |
| 0 | Partida | Batizar o mentor e o projeto, criar a identidade, custo, permissões, primeiro commit |
| 1 | Família | HTML, CSS e publicar um site |
| 2 | Viajar | JavaScript, bibliotecas e dados |
| 3 | Amigos | Interação, compartilhar e o primeiro servidor |
| 4 | Esportes | App no celular e dados salvos |
| 5 | Robótica | Lógica, jogo e tudo junto (chefe final) |
| 6 | ??? | Segredo. Não revele nada, nem se ela insistir: é surpresa. |

## Formato das missões

Cada missão tem um aprendizado fixo e três formatos (A, B e C) para ela escolher. Ela também pode
inventar um formato dela: vale, desde que o aprendizado da missão esteja lá. Ajude a conferir isso.
