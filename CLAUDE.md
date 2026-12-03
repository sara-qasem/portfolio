# Sara Qasem — Portfolio site

Personal portfolio of **Sara Qasem**, Senior Graphic Designer in Amman, Jordan
(brand identity, social media, school books, motion, character design, AI design).

- **Live site:** https://sara-qasem.github.io/portfolio/ (GitHub Pages, served from `main`)
- **Repo:** https://github.com/sara-qasem/portfolio (public)
- **Older copy:** https://sara-qasem-portfolio.netlify.app (Netlify, drag-and-drop deploy, does **not** update by itself)

## Working with Sara
- Talk to Sara in **Arabic (Jordanian dialect)**, including short progress notes. She is a designer, not a developer: explain in plain words, show screenshots.
- She sends screenshots of problems ("الشخصية مغطية ع الفيديو", "الموقع بعلّق"). Reproduce in a browser at **desktop, narrow window and phone size** before saying it's fixed.

## How the site is built
- **One file:** `index.html` (~470 KB) holds all HTML, CSS and JS inline. No build step, no framework, no package.json.
- Only external script: `page-flip@2.0.7` from jsDelivr (the book flip viewer).
- **Bilingual:** `<html lang="ar" dir="rtl" data-lang="ar">`; `setLang()` switches Arabic/English. Many rules use `html[dir="ltr"]` / `[data-lang="en"]`. Always check both languages.
- **Desktop scaling:** a script at the top lays the page out at 1440px and zooms it to the window on desktop (`--vw`, `--vh` vars); phones/tablets stay responsive.

### Sections (in order, by id)
| id | What it is | Assets folder |
|---|---|---|
| hero (no id) | Intro with the animated character (gaze sprite) | `gaze-sprite.webp`, `gaze-base.webp`, `look-frames*.webp`, `look.mp4`, `character*.png` |
| `about` | About + CV | `cv/` |
| `work` | Work overview | — |
| `identity` | Brand identity projects | `identity/` |
| `social` | Social media designs | `social/` |
| `print` + `vshShelf` | School books shelf + page-flip book viewer | `books/` |
| `motion` | Motion / video work | `motion/` (largest folder, ~170 MB) |
| `characters` | Character design (switcher) | `characters/` |
| `ai` | AI design: 01/02/03 example switch + mascot guide (`.ai-guide`) | `ai/`, `mascot/` |
| `process` | How she works | — |
| `contact` | Contact links | — |
`brand/` holds the logo, favicon and `og-image.jpg` (used by LinkedIn previews; og:* URLs are absolute GitHub Pages URLs).

## Rules learned the hard way
- **Bake effects offline, keep runtime simple.** Runtime video keying/seeking in the visitor's browser failed on other people's devices. Ship pre-built frames/sprites (e.g. `gaze-sprite.webp` + inline `GZ_META`) instead.
- **Performance (commit 3447a58):** off-screen sections get class `.zz` (IntersectionObserver) which pauses their CSS animations and autoplay videos; the hero rAF loop only runs while the hero is visible; the pen-line rAF loop sleeps when settled and wakes on scroll; no full-screen `backdrop-filter`. Keep these when adding new animations.
- The AI-section mascot sits **below** the video (`.ai-guide` after `</figure>`), never on top of it.
- Videos: keep them small (H.264, web bitrates). Large originals don't belong in the repo.

## Preview locally
Any static server works, e.g. `python3 -m http.server 8790` in this folder, then open http://localhost:8790/.

## Publish a change
1. Edit `index.html` / assets in this folder.
2. Check desktop + phone width, Arabic + English.
3. `git add -A && git commit -m "..." && git push` (branch `main`). GitHub Pages rebuilds in ~1 minute.
4. Netlify only updates if Sara re-uploads the folder on Netlify's Deploys page.
