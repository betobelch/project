<div align="center">

# Portal de notícias · Projeto em construção

**Base de um portal de notícias responsivo, com imagens, estilos e o roteiro de seções prontos, e a montagem da página ainda por fazer.**

![Status](https://img.shields.io/badge/status-em%20constru%C3%A7%C3%A3o-orange?style=flat-square)
![HTML](https://img.shields.io/badge/HTML-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
[![Licença MIT](https://img.shields.io/badge/licen%C3%A7a-MIT-blue?style=flat-square)](LICENSE)

🇧🇷 Português · [🇺🇸 English](README.en.md)

</div>

> **Projeto inacabado (2025).** É o ponto de partida de um exercício de curso: a página `home.html` ainda não tem
> conteúdo e por isso abre em branco. O README descreve o que existe e o que falta.

## O problema

Portais de notícias concentram vários padrões de interface numa página só: barra de navegação, manchete principal,
faixa de últimas notícias que passa sozinha, banners, anúncios, abas, carrossel e rodapé. É um bom exercício para
praticar layout responsivo e interação com JavaScript.

## A solução planejada

Uma página inicial com estas seções, já previstas no `style.css`:

1. Navbar · 2. Manchete principal (hero) · 3. Faixa de últimas notícias (*ticker*) com botões e troca automática ·
4. Banners · 5. Anúncio · 6. Notícias em destaque · 7. Chamada para newsletter · 8. Lista de notícias ·
9. Carrossel (biblioteca Splide) · 10. Abas · 11. Rodapé

Conteúdos que o exercício pratica: variáveis CSS, unidades (`rem`, `%`, `vh`, `vw`), metodologia BEM, media queries,
Flexbox, CSS Grid, pseudo-elementos e pseudo-classes; no JavaScript, `for...of`, `querySelector`,
`addEventListener`, `classList` e `setInterval`.

## Tecnologias

HTML, CSS, JavaScript puro, [Splide](https://splidejs.com) para o carrossel, Font Awesome e Google Fonts (Open Sans).

## Resultado até aqui

| Pronto | Falta |
|---|---|
| 21 imagens (notícias, banners, anúncios, slides e logo) | O HTML das seções dentro de `home.html` |
| Variáveis, estilos gerais, artigo, rodapé e responsividade básica no CSS | Estilos das seções 2 a 13 |
| Textos de exemplo em `src/pages/texto.html` | As funções do ticker e das abas em `script.js` (hoje vazias) |
| Splide incluído | Página publicada |

Por isso a página abre em branco e o console mostra um erro: o script procura elementos que ainda não estão no HTML.

## Como rodar

Abra `home.html` no navegador.

## Estrutura

```
home.html             página inicial (vazia por enquanto)
src/
  css/style.css       estilos e roteiro das seções
  css/splide.min.css  estilos do carrossel
  js/script.js        ticker e abas (esqueleto)
  js/slipe.min.js     biblioteca Splide
  pages/texto.html    textos de exemplo para as seções
  assets/img/         imagens
```

## Licença

Código sob a [licença MIT](LICENSE). As imagens são material de exemplo do exercício.

---

<div align="center">

Feito por **Roberto Belchior** · [Bit & Traço](https://any.bittracos.workers.dev)

</div>
