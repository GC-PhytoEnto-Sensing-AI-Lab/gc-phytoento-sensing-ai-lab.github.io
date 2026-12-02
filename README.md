# GC PhytoEnto Sensing & AI Lab

Website for the GC PhytoEnto Sensing & AI Lab, Department of Entomology & Plant
Pathology, University of Tennessee, Knoxville. The lab uses sensing and artificial
intelligence to study agroecosystems, including plants and beneficial and harmful
organisms such as insect pests and pathogens.

The site is a static website hosted on GitHub Pages.

## Pages

| File | Content |
| --- | --- |
| `index.html` | Home |
| `research.html` | Research areas |
| `people.html` | Lab members |
| `publications.html` | Publications |
| `news.html` | Lab news |
| `funding.html` | Funding |
| `join.html` | Open positions and how to join |
| `collaboration.html` | Collaboration |
| `contact.html` | Contact information |

Shared files:

- `styles.css` — styles for all pages
- `script.js` — mobile navigation menu, active page link and footer year
- `favicon.svg` — site icon

## Local preview

No build step is needed. Serve the folder with any static server, for example:

```sh
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

## Editing

- Each page is a standalone HTML file. The header navigation and footer are
  repeated in every page, so update all pages when changing them.
- Keep JavaScript and CSS in `script.js` and `styles.css`; avoid inline scripts
  and styles.
- When adding a new page, copy the `<head>` of an existing page and add a link to
  it in the navigation of every page.

## Deployment

Pushing to the `main` branch publishes the site through GitHub Pages.
