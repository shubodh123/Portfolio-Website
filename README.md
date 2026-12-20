# Shubodh C — Portfolio Website

A minimal, bold, static 3-page personal portfolio built with **Astro** and **plain CSS**.

- **Colors:** `#FFFFFF` (white), `#000000` (black), `#E10600` (red accent)
- **Fonts:** Khand 700 (headings, nav, buttons) and Switzer 400 (body text) via Fontshare
- **Hosting:** Cloudflare Pages (static output in `dist/`)

---

## Project Structure

```text
├── public/
│   ├── favicon.svg        # Simple black/white/red favicon
│   └── robots.txt         # Search engine crawler rules
├── src/
│   ├── components/
│   │   ├── Footer.astro       # Shared footer (edit email/social placeholders here)
│   │   ├── Nav.astro          # Shared navigation bar
│   │   └── ProjectCard.astro  # Reusable card for /projects
│   ├── layouts/
│   │   └── BaseLayout.astro   # Shared <head>, fonts, meta tags, skip link, nav, footer
│   ├── pages/
│   │   ├── index.astro        # Home page (/)
│   │   ├── about.astro        # About page (/about)
│   │   └── projects.astro     # Projects page (/projects)
│   └── styles/
│       └── global.css         # Colors, fonts, typography, layout (plain CSS)
├── astro.config.mjs
├── package.json
└── tsconfig.json
```

---

## 1. Local Setup & Preview

Make sure Node.js is installed, then run:

```bash
cd /Users/shubodhc/Desktop/Vibe
npm install
npm run dev
```

Open the local URL printed in the terminal (usually `http://localhost:4321`).

To test the exact production build locally:

```bash
npm run build
npm run preview
```

---

## 2. Editing Your Content

Every temporary string is marked with `[PLACEHOLDER: ...]`.

- **Home copy:** `src/pages/index.astro`
- **About copy:** `src/pages/about.astro`
- **Projects list:** `src/pages/projects.astro` (edit the `projects` array at the top)
- **Email & social links:** `src/components/Footer.astro`
- **Accent color / fonts:** `src/styles/global.css` (`:root` variables at the top of the file)

---

## 3. Push to GitHub

1. Create a new empty repository on [GitHub](https://github.com/new) (do **not** add a README or `.gitignore` on GitHub).
2. Run these commands from the project folder (replace the URL with your repo URL):

```bash
git init
git add .
git commit -m "Initial portfolio site"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
git push -u origin main
```

---

## 4. Deploy on Cloudflare Pages (Free Plan)

1. Log in to the [Cloudflare Dashboard](https://dash.cloudflare.com/).
2. Go to **Workers & Pages** → **Create** → **Pages** → **Connect to Git**.
3. Authorize GitHub and select your portfolio repository.
4. Use these build settings:
   - **Framework preset:** `Astro`
   - **Build command:** `npm run build`
   - **Build output directory:** `dist`
5. Click **Save and Deploy**.

Cloudflare will build your site and give you a `*.pages.dev` URL. Every future `git push` to `main` automatically rebuilds and updates the live site.

---

## 5. Connect a Custom Domain (Later)

1. In Cloudflare Dashboard, open your Pages project → **Custom domains** → **Set up a custom domain**.
2. Enter your domain (for example, `petemcpherson.com`) and follow Cloudflare's DNS instructions.
3. Uncomment the `site` line in `astro.config.mjs`:
   ```js
   site: 'https://your-domain.com',
   ```
4. Optionally uncomment the `og:url` (and `og:image` once you add `public/og-image.png`) tags in `src/layouts/BaseLayout.astro`.
5. Commit and push to GitHub to redeploy.

---

## Optional: Sitemap

This project keeps dependencies minimal by omitting extra integrations. If you want an automatic `sitemap-index.xml` once your live domain is set in `astro.config.mjs`:

1. Run `npx astro add sitemap`
2. Add `Sitemap: https://your-domain.com/sitemap-index.xml` to `public/robots.txt`.
