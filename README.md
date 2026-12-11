# Personal Profile (`HTML5` & `CSS3`)

Static single-page developer portfolio built with semantic **HTML5** and **CSS3** (`index.html`, `style.css`) featuring smooth section navigation, Flexbox skill badges, project showcase cards, and a styled contact form—with zero external frameworks or build steps.

![HTML5](https://img.shields.io/badge/HTML5-Semantic%20Markup-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-Flexbox%20%26%20Transitions-1572B6?logo=css3&logoColor=white)

---

## Structure & Features

- **Semantic Page Layout (`index.html`):** Organizes content using `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, and `<footer>` across four anchor-linked sections (`#about`, `#skills`, `#projects`, `#contact`).
- **Styled UI (`style.css`):** Responsive `max-width: 1000px` container, Flexbox skill-pill layout (`flex-wrap: wrap`), hover elevation transitions (`translateY(-5px)` + shadows) on project cards, and `:focus` rings on form inputs.
- **Showcased Sections:** Bio overview, core skills (`Java`, `Python`, `JavaScript`, `HTML & CSS`, `React`, `SQL`, `Machine Learning`), three project cards (*AI Insurance Classifier*, *Learning Management System*, *Invoice Analyzing Agent*), and a validated HTML5 contact form.

---

## Running Locally

No package manager or build step is required. Open `index.html` directly in your browser or start a local static HTTP server:

```bash
git clone https://github.com/ramritheesh/personal-profile.git
cd personal-profile
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

---

## Limitations & Prototype Notes

- **Static Frontend Only:** Project card `"View Project"` links currently use `href="#"` placeholders, and `<form>` uses native HTML5 validation without a backend form handler or JavaScript submission endpoint.
- **Responsiveness & Hygiene:** Uses container `max-width` and Flexbox wrapping rather than custom `@media` breakpoints; no automated tests, CI workflow, or `LICENSE` file is included.

---

## Author

**Ram Ritheesh**
- GitHub: [github.com/ramritheesh](https://github.com/ramritheesh)
- LinkedIn: [linkedin.com/in/k-v-ram-ritheesh](https://www.linkedin.com/in/k-v-ram-ritheesh/)
