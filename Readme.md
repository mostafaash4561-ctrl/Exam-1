# EliteHomes

A responsive real estate landing page built with HTML, CSS and Bootstrap 5. Visitors can browse featured properties, explore services by category, read client testimonials, check the FAQ and contact the team.

## Sections

- Navbar with a mega dropdown menu (properties, types, locations, resources)
- Hero with a property search form and company stats
- Featured properties cards
- Services tabs (Buying, Selling, Renting, Investing, Commercial)
- Testimonials carousel
- FAQ accordion
- Contact cards, info, social links and message form
- Footer

## Tech Stack

- HTML5
- CSS3 (custom properties)
- Bootstrap 5 (grid, utilities, dropdown, tabs, carousel, accordion)
- Font Awesome

No custom JavaScript: all interactions use Bootstrap's built-in components.

## Project Structure

```
EliteHomes/
├── Images/
├── JS/
│   ├── all.min.js              # Font Awesome
│   └── bootstrap.bundle.min.js
├── Styles/
│   ├── all.min.css             # Font Awesome
│   ├── bootstrap.min.css
│   └── main.css                # custom styles
├── webfonts/
├── index.html
└── README.md
```

## CSS Approach

Repeated styles are shared instead of copied:

- **Color themes** (`.t1` to `.t7`) set `--c` and `--c-soft`. Buttons, icons and stat numbers reuse `.bg-accent`, `.bg-soft`, `.text-accent` and `.btn-accent`.
- **`.field`** is one style for every input and select.
- **`.section-pill`**, **`.section-title`** and **`.title-gradient`** style every section heading.

## Getting Started

Open `index.html` in any modern browser.

## Note

This is a front-end practice project. The search and contact forms have no backend.
