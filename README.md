# my-portfolio

Mostafa Fathy's personal portfolio: a single-page site with a hero, three live projects and a contact form.

**Live:** https://mostafafathy367.github.io/my-portfolio/

## What's in it

One page, three anchored sections, no router:

- **Hero** (`#home`): name, a short intro, a "Download resume" button, GitHub / LinkedIn / email icon links, and a scrolling strip of the tools used (Vue, React, TypeScript, JavaScript, HTML, CSS, Tailwind CSS, Element Plus, Bootstrap, Vite, Node.js, Git).
- **Projects** (`#projects`): three cards, each with a screenshot, a short description, a stack list and live + code links.
  1. **GEMSTORE**: Arabic-first (RTL) Vue storefront with a promo carousel, product grid and header cart. [Live](https://e-commerce-754.netlify.app/) · [Code](https://github.com/MostafaFathy367/e-commerce)
  2. **Bundle Builder**: four-step React and TypeScript security-system builder whose review panel recalculates savings and totals on every change, with the cart saved locally. [Live](https://bundle-builder-pi.vercel.app/) · [Code](https://github.com/MostafaFathy367/bundle-builder)
  3. **WYSIWYG Editor**: Draft.js rich-text editor on Next.js with controlled, uncontrolled and custom-toolbar variants. [Live](https://wysiwyg-editor-pink.vercel.app/) · [Code](https://github.com/MostafaFathy367/wysiwyg-editor)
- **Contact** (`#contact`): name / email / message form, plus direct links to GitHub, LinkedIn and email.
- **Navbar**: sticky, and highlights the section you are reading as you scroll.
- **Footer**: copyright line and a link to this repo.

## Tech stack

Everything here is in `package.json`. There is no router, no state library, no CSS framework and no email service installed.

- **Vue 3**: the only runtime dependency; each section is a single-file component.
- **Vite 6** with **@vitejs/plugin-vue**: dev server and production bundler.
- **TypeScript** with **vue-tsc**: typed script blocks; `npm run build` type-checks before bundling.
- **npm-run-all2**: runs the type-check and the Vite build side by side inside `npm run build`.
- **gh-pages**: pushes `dist/` to the `gh-pages` branch for the GitHub Pages deploy.
- **vite-plugin-vue-devtools**: Vue devtools panel, development only.
- **Prettier**: `npm run format`; config in `.prettierrc.json` (no semicolons, single quotes, 100 columns).

## Getting started

```sh
npm install

npm run dev        # dev server with hot reload
npm run build      # type-check, then build to dist/
npm run preview    # serve the built dist/ locally
npm run deploy     # publish dist/ to GitHub Pages
```

Two smaller scripts are available as well: `npm run build-only` (Vite build with no type-check) and `npm run type-check` (`vue-tsc --build`). `deploy` uploads whatever is already in `dist/`, so run `build` first.

### The base path matters

The site is served from a subpath, not the domain root, so `vite.config.ts` sets:

```ts
base: '/my-portfolio/'
```

Anything in `public/` has to be referenced through `import.meta.env.BASE_URL` (as `Home.vue` and `Projects.vue` do) rather than a leading `/`, or it 404s once deployed. Changing the repo name means changing `base` to match.

## Project structure

```
index.html                      Page shell: meta and Open Graph tags, mounts #app
vite.config.ts                  Vue plugin, devtools, @ alias, base path
public/
  favicon.ico
  resume.pdf                    The CV the hero button serves (add it here)
  projects/                     Screenshots for the three project cards
src/
  main.ts                       Creates the app, imports the global stylesheet
  App.vue                       Composes Navbar, Home, Projects, Contact, SiteFooter; re-runs hash jumps on mount
  assets/main.css               Design tokens, resets and shared button/section styles
  components/
    Navbar.vue                  Sticky nav with scroll-spy
    Home.vue                    Hero: intro, resume button, social links, skills marquee
    Projects.vue                Project cards, with the data inline at the top of the file
    Contact.vue                 Contact form and "Elsewhere" links
    SiteFooter.vue              Copyright and repo link
    icons/                      15 inline SVG components (Vue, React, TS, Git, LinkedIn, ...)
  shims-vue.d.ts                *.vue module declaration
  vite-env.d.ts                 Vite client types
```

## Notes

- **Resume**: the CV is not generated at build time. `public/resume.pdf` is copied to the site root as-is, and the hero's "Download resume" button points at it through `import.meta.env.BASE_URL`. To update the CV, replace that file; keep the filename `resume.pdf` or change `resumeUrl` in `src/components/Home.vue`.
- **Contact form**: it sends nothing itself. On submit it builds a `mailto:` link (`Portfolio message from <name>`, with the message, name and email in the body) and navigates to it, so the visitor's own mail app opens with the text ready to send. There is no backend, no API key and no third-party form service, which also means a visitor without a mail app configured gets nothing: the plain email link in the "Elsewhere" panel is the fallback.
