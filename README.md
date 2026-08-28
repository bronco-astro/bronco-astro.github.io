# Shiqi “Bronco” Yang — Personal Website

A responsive academic and professional portfolio for Shiqi “Bronco” Yang. The site presents research experience across scientific imaging, quantitative data analysis, numerical modeling, and applied physics, and is designed to run directly on GitHub Pages without a build step.

## Project structure

```text
/
├── index.html
├── dogs.html
├── css/
│   └── style.css
├── js/
│   └── main.js
├── assets/
│   └── images/
└── README.md
```

## Preview locally

You can open `index.html` directly in a browser. For a more accurate local preview, run a small static server from the repository root:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Update the site

- **Text and links:** Edit `index.html`. Each major section is clearly identified by its `id` and semantic heading.
- **Colors and layout:** Edit the custom properties near the top of `css/style.css`.
- **Navigation and small interactions:** Edit `js/main.js`.
- **Profile photo:** The current image is stored at `assets/images/profile.jpg`. Replace it with another image using the same filename to update the portrait without changing the page markup.
- **Project images:** The current design intentionally uses no fabricated research figures. If you add real project images later, place them in `assets/images/`, add descriptive `alt` text, and insert them into the relevant project card.
- **Dog photos:** The three images are stored at `assets/images/dog-01.jpg` (Boltzie), `assets/images/dog-02.jpg` (DooDoo), and `assets/images/dog-03.jpg` (Schtan). Replace a file with another image using the same name to update it without changing the page markup.
- **Favicon:** Add a square PNG at `assets/images/favicon.png` (32×32 or larger).
- **CV:** Add the real PDF at `assets/Shiqi_Yang_CV.pdf`, then uncomment the CV link near the contact section in `index.html`. No placeholder PDF is included.

## Deploy with GitHub Pages

A personal GitHub Pages user site normally uses a repository named `<username>.github.io`. For the GitHub username `bronco-astro`, the ideal repository name is:

```text
bronco-astro.github.io
```

The published address will be:

```text
https://bronco-astro.github.io
```

To publish:

1. Create a public GitHub repository named `bronco-astro.github.io`.
2. Push the contents of this project to the repository's default branch.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select the default branch and the root (`/`) folder, then save.

Because all assets use relative paths and the project has no build dependencies, GitHub Pages can serve the repository root directly.

## Accessibility and performance

The site uses semantic HTML, keyboard-visible focus styles, an accessible mobile menu, a skip link, reduced-motion support, and lightweight vanilla JavaScript. No external fonts, frameworks, trackers, or runtime dependencies are required.
