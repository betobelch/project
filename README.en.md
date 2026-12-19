<div align="center">

# News portal · Work in progress

**The foundation for a responsive news portal, with images, styles and the section plan ready, and the page itself still to be built.**

![Status](https://img.shields.io/badge/status-work%20in%20progress-orange?style=flat-square)
![HTML](https://img.shields.io/badge/HTML-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
[![MIT License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](LICENSE)

[🇧🇷 Português](README.md) · 🇺🇸 English

</div>

> **Unfinished project (2025).** This is the starting point of a course exercise: `home.html` has no content yet, so it
> opens blank. This README describes what exists and what is missing.

## The problem

News portals pack many interface patterns into a single page: navigation bar, main headline, an auto-scrolling
breaking-news ticker, banners, ads, tabs, a carousel and a footer. That makes them a good exercise in responsive layout
and JavaScript interaction.

## The planned solution

A home page with these sections, already outlined in `style.css`:

1. Navbar · 2. Main headline (hero) · 3. Breaking-news ticker with buttons and automatic rotation · 4. Banners ·
5. Ad · 6. Featured news · 7. Newsletter call to action · 8. News list · 9. Carousel (Splide library) · 10. Tabs ·
11. Footer

What the exercise practices: CSS custom properties, units (`rem`, `%`, `vh`, `vw`), BEM, media queries, Flexbox, CSS
Grid, pseudo-elements and pseudo-classes; in JavaScript, `for...of`, `querySelector`, `addEventListener`, `classList` and
`setInterval`.

## Tech stack

HTML, CSS, vanilla JavaScript, [Splide](https://splidejs.com) for the carousel, Font Awesome and Google Fonts (Open Sans).

## Results so far

| Done | Missing |
|---|---|
| 21 images (news, banners, ads, slides and logo) | The section markup inside `home.html` |
| Variables, base styles, article, footer and basic responsive rules in the CSS | Styles for sections 2 to 13 |
| Sample copy in `src/pages/texto.html` | The ticker and tab functions in `script.js` (currently empty) |
| Splide included | A published page |

That is why the page opens blank and the console shows an error: the script looks for elements that are not in the HTML
yet.

## Running locally

Open `home.html` in a browser.

## Project structure

```
home.html             home page (empty for now)
src/
  css/style.css       styles and section plan
  css/splide.min.css  carousel styles
  js/script.js        ticker and tabs (skeleton)
  js/slipe.min.js     Splide library
  pages/texto.html    sample copy for the sections
  assets/img/         images
```

## License

Code released under the [MIT License](LICENSE). The images are sample material from the exercise.

---

<div align="center">

Made by **Roberto Belchior** · [Bit & Traço](https://any.bittracos.workers.dev)

</div>
