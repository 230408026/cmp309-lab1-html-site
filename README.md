# Lab 1 — Biruni Campus Cinema Club (HTML-only website)

**Student:** Taylan Emre Timur (230408026@st.biruni.edu.tr)

## Theme

My four-page website introduces a fictional student film society, the **Biruni Campus Cinema
Club**. It presents the club's weekly screenings, a short-film project, the autumn programme
table and a crew contact form. Only HTML5 is used; there are no CSS rules and no JavaScript.

## File organization

```
lab1/
├── index.html            Home: header, nav list, two articles with images, footer
├── about.html            About: purpose section, figure/figcaption, aside, details, blockquote, mark, time
├── services.html         Screenings: table with thead, tbody, tfoot, 5 columns and 5 body rows
├── contact.html          Contact: form, fieldset, legend, text/email/date inputs, select, textarea, submit
├── assets/
│   ├── projector.svg     Film projector illustration (home)
│   ├── short-film.svg    Clapperboard illustration (home)
│   └── audience.svg      Audience illustration (about)
└── README.md
```

Every page shares the same `<nav>` with relative links to the other three pages, so the site
works when opened from a local folder.

## Requirements checklist

- **index.html:** `<header>` with title and navigation `<ul>`, `<main>` with two `<article>`
  blocks (each has a heading, paragraph and `<img>`), and a `<footer>` with my name/copyright.
- **about.html:** `<section>` explaining the purpose, `<figure>` + `<img>` + `<figcaption>`, and
  several semantic elements: `<aside>`, `<time>`, `<mark>`, `<blockquote>`, `<details>`,
  `<summary>` and a second `<nav>`.
- **services.html:** `<table>` with `<caption>`, `<thead>`, `<tbody>`, `<tfoot>`, five columns
  and five body rows; row headers use `<th scope="row">`.
- **contact.html:** form built with `<form>`, `<fieldset>`, `<legend>`, three `<label>`/`<input>`
  pairs (text, email, date), a `<select>` with four options, a `<textarea>` and a submit button.

## Challenges

1. **Describing a visual club with no CSS.** I used headings, sections and lists to create a
   clear reading order because colours and layout were not available.
2. **Consistent navigation.** I copied the same navigation list into all four files and checked
   every relative link manually.
3. **Accessible form fields.** Each input has a matching `for`/`id` pair, a descriptive label and
   `required` where appropriate.
4. **Drawing SVG artwork by hand.** I planned the three illustrations with a small palette so
   they look like a set and work offline inside the `assets` folder.
