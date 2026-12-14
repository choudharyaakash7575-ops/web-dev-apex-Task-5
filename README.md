# Web Development Internship - Task 5: Final Project and Optimization

**ApexPlanet Software Pvt. Ltd. | HTML, CSS & JavaScript**

## Capstone project: ApexShop (demo online store)
A complete shopping web app built with plain HTML, CSS and JavaScript (no frameworks).

**Features**
- Product catalogue with **search**, **category filter**, **price filter** and **sorting** (rating, price, name)
- **Product details** pop-up
- **Shopping cart** with quantity controls, delivery fee logic (free above ₹999) and totals, **saved in localStorage**
- **Checkout form** with full JavaScript validation (name, email, 10-digit mobile, 6-digit PIN, address) and an order confirmation
- **Dark mode** toggle (remembers your choice, follows the system setting on first visit)
- Keyboard friendly: Esc closes dialogs, focus stays inside open dialogs, ARIA labels on controls
- Fully responsive (mobile, tablet, desktop)

> This is a demo. No real orders or payments are processed and no data leaves the browser.

## Performance optimization
| Technique | What was done |
|---|---|
| Minify CSS | `src/style.css` 10255 B -> `dist/style.min.css` 8440 B (2644 B gzipped) |
| Minify JavaScript | `src/app.js` 16404 B -> `dist/app.min.js` 10730 B (4083 B gzipped) |
| Lazy loading images | Product images use `loading="lazy"` and `decoding="async"`, so images far below the screen load only when you scroll near them |
| Fewer HTTP requests | Only 1 CSS file + 1 JS file. Favicon and dark-mode setup are inline. No external fonts, libraries or frameworks |
| Light images | 12 small SVG images (5980 B in total) with width and height set to avoid layout shift |
| Non-blocking script | `<script defer>` so the page can render before the JavaScript runs |
| Efficient rendering | Product grid built with a DocumentFragment, event delegation instead of many listeners |

The page loads the minified files from `dist/`. The readable source is kept in `src/`.

To rebuild the minified files (needs esbuild):
```
npx esbuild src/style.css --minify --target=chrome70,firefox70,safari12 --outfile=dist/style.min.css
npx esbuild src/app.js   --minify --target=chrome70,firefox70,safari12 --outfile=dist/app.min.js
```

## Cross-browser and mobile compatibility
- Code is compiled for Chrome 70+, Firefox 70+ and Safari 12+ and avoids newer features (no `gap` on flex, no `aspect-ratio`, no `inset`); `-webkit-` prefixes are used for `sticky` and `transform`.
- Browser storage is wrapped in try/catch, so the app still works if storage is blocked (e.g. private mode).
- Tested in **Chromium (Chrome engine)** at desktop, tablet and phone sizes, including emulated iPhone 13, Pixel 7 and iPad Mini: no horizontal scrolling, dialogs fit the screen, no console errors.

### Manual test checklist (Firefox, Safari, real phone)
Open `index.html` in each browser and tick:
- [ ] Page loads and product images appear
- [ ] Search, category chips, price and sort work
- [ ] Add to cart, change quantity, refresh (cart is still there)
- [ ] Checkout shows errors for empty or wrong data, and a confirmation for valid data
- [ ] Dark mode toggle works and is remembered
- [ ] No sideways scrolling on a phone

## Project structure
```
.
├── index.html
├── dist/
│   ├── style.min.css
│   └── app.min.js
├── src/
│   ├── style.css
│   └── app.js
├── images/  (p1.svg ... p12.svg)
└── README.md
```

## How to run
Open `index.html` in any browser. No installation needed.

## Author
Aakash
