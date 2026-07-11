# Catalog-Z

A photo gallery landing page built with plain HTML and CSS (no frameworks, no JavaScript).

## Project Structure

```
catalog-z/
├── index.html
├── css/
│   └── style.css
└── img/
    ├── img-01.jpg
    ├── img-02.jpg
    └── ... (img-03 through img-16)
```

## Setup

1. Download `index.html` and `style.css`.
2. Place `style.css` inside a `css` folder next to `index.html`.
3. Create an `img` folder next to `index.html`.
4. Add 16 images named `img-01.jpg` through `img-16.jpg` to the `img` folder.
5. Open `index.html` in a web browser.

## Layout Techniques Used

- **Flexbox**: navbar, search form, footer sections, pagination bar.
- **CSS Grid**: the main photo gallery (4 columns, responsive down to 1 column on small screens).

## Sections

- **Navbar**: logo and page links.
- **Hero**: full-width banner with a search bar.
- **Gallery**: 16 photo cards with hover overlay, date, and view count.
- **Pagination**: page number input at top, previous/next and numbered links at bottom.
- **Footer**: about text, quick links, social links, and copyright.

## Notes

- No Bootstrap or Font Awesome used, everything is custom CSS.
- No JavaScript, layout and hover effects are CSS only.

## Live Link
https://snazzy-concha-2908f3.netlify.app/