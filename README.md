# Danmed UX UI DEV

Portfólio de [@danmed33](https://github.com/danmed33): design, UX/UI e desenvolvimento.

**Site:** https://danmed-dev.lovable.app

![Danmed UX UI DEV](docs/preview.png)

## A ideia

Um retrato fatiado em fragmentos que reagem ao mouse, como um patch de TouchDesigner rodando no navegador. A foto é cortada em retângulos (menores no rosto, maiores no fundo) que esticam e se distorcem com mola quando o cursor passa por cima.

A foto é só a experiência: os fragmentos não levam a lugar nenhum. Os projetos ficam no retângulo PROJETOS, no canto superior direito, que acompanha a distorção como os outros e abre a lista completa.

## Como navegar

- **Mouse por cima:** os fragmentos distorcem; um deles por vez mostra seus dados (índice, posição e escala).
- **Clique na foto:** gera um novo corte.
- **PROJETOS (canto superior direito):** abre uma janela estilo terminal DOS com todos os projetos. Clique (ou Enter) abre o projeto em outra aba; setas navegam, Esc fecha.
- **Celular:** 33 fragmentos em vez de 66; o toque distorce a foto.

## Projetos

| Projeto | O que é | Link |
|---|---|---|
| Headhuntr | Vagas diárias com quem abordar | [headhuntr-v1.lovable.app](https://headhuntr-v1.lovable.app/) |
| Riscô | Desenho infantil vira cartaz | [riscoaventura.lovable.app](https://riscoaventura.lovable.app/) |
| Sertãozin | Café com grãos em 3D | [sertaozincafes.netlify.app](https://sertaozincafes.netlify.app/) |
| Solto DSG | Estúdio de design e marca | [soltodsg.netlify.app](https://soltodsg.netlify.app/) |
| Ponte Edu | Oficinas de arte urbana | [ponteedu.netlify.app](https://ponteedu.netlify.app/) |
| Art Generator | Artes de franquia em minutos | [art-generator-franquias.lovable.app](https://art-generator-franquias.lovable.app/) |
| Cruel Boosted LP | Booster de bonés em 3D | [cruelxp.lovable.app/boosted](https://cruelxp.lovable.app/boosted) |
| Rinha Minigame | Luta de rua em pixel art | [cruelxp.lovable.app/rinha](https://cruelxp.lovable.app/rinha) |
| Embaixadinha Minigame | Embaixadinhas da Sadia no navegador | [lektrek.lovable.app](https://lektrek.lovable.app/) |
| Manual Expo | Telas de 18 artistas urbanos | [manual-expo.lovable.app](https://manual-expo.lovable.app/) |
| Carioca Infocel | Assistência de celular, Vila Isabel | [site](https://steep-snow-732b.bohmarfu33333.workers.dev/) |
| Calor.IA | Calorias da refeição por foto | [caloria-br.lovable.app](https://caloria-br.lovable.app/) |
| Sob o Sol Expo | Exposição de João Gabriel Salomão | [site](https://withered-sun-e815.bohmarfu33333.workers.dev/) |

## Por dentro

Uma página só, sem framework: HTML, CSS e JavaScript puros num único `index.html`, desenhando tudo num `<canvas>`.

- O corte é uma árvore de divisões (treemap) gerada a partir de uma seed aleatória.
- Cada divisão tem física de mola própria, com polaridade e fase diferentes, o que faz os fragmentos se moverem de forma desencontrada.
- O PROJETOS é um `<button>` real posicionado sobre o canvas, e cada projeto da janela é um `<a>`, então tudo funciona com teclado e leitores de tela.
- Fonte da janela de projetos: [IBM Plex Mono](https://fonts.google.com/specimen/IBM+Plex+Mono).

```
index.html        a página inteira (estilo, estrutura e script)
public/foto.jpg   o retrato
vite.config.ts    Vite servindo o HTML estático
```

## Editar

A lista de projetos fica no começo do script, em `PROJECTS`. Cada item tem:

```js
{ name:'Headhuntr', roles:'produto / ux / dev / ia', desc:'Vagas diárias com quem abordar', url:'https://...' }
```

- `roles` e `desc` aparecem na janela PROJETOS, ao lado do nome.

O projeto está ligado ao [Lovable](https://lovable.dev/projects/3a298256-4468-401e-bf7c-bcda1521b157): o que for enviado para `main` aqui sincroniza lá. Depois de mudar algo, publique de novo no Lovable (Publish → Update).

## Rodar localmente

```sh
npm install
npm run dev
```
