# portfolio

Afif's portfolio site. Astro + Tailwind, deployed on GitHub Pages (r5th.github.io).

## How it works
- Project content is authored as curated notes in the **afif Obsidian vault** at
  `~/vaults/afif/Projects/*.md` (the source of truth).
- `src/content/projects/` is a **generated mirror** of those notes — never hand-edit it.
  Edit the vault, then run the publish step.
- Astro reads the mirror via a content collection (`src/content.config.ts`) and builds
  static pages. Only notes with `publish: true` ship.

## Publish
Edit the vault, then from this repo on the Mac run:

```sh
./publish.sh
```

It does, in order:
1. Mirrors `~/vaults/afif/Projects/` into `src/content/projects/` (covers from `_img/` go to `public/projects/`).
2. Gate 1: file types. Only markdown and images are allowed (plus static bundles under a project's `architecture/`).
3. Gate 2: secrets/PII regex scan. Patterns come from `~/.config/portfolio/pii-patterns`, which **must exist**
   (one regex per line, `#` for comments); the gate fails closed if it's missing or empty.
   A hit in either gate **aborts the publish**: nothing is built or pushed.
4. `npm run build` (→ `dist/`).
5. Commits the source and pushes `main` (plain push).
6. Rebuilds the `gh-pages` branch from `dist/` and **force-pushes** it. That force push is expected.

GitHub Pages serves `gh-pages`; the site goes live about a minute after the push.

## Dev
```sh
npm run dev      # local dev server
npm run build    # static build to dist/
```

## Security
Never copy raw content from the `qojix` or `school` vaults here — they hold secrets/PII.
Only `Projects/` notes and `resume/Career Facts.md` from the hub vault feed this site.
