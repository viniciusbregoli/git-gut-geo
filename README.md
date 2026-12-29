<img src="assets/icon.svg" width="64" height="64" alt="">

# git-gut-geo

A local trainer for recognizing countries from road markings, signs and other clues in GeoGuessr’s No Move and NMPZ modes. It runs separately from the game.

**What works on main** · The importer downloads and classifies guide content. The API responds at `/api/health`. The web page currently displays the project name.

## Review preview

The [review screen](https://github.com/viniciusbregoli/git-gut-geo/pull/6) is still in development. In the [preview build](https://github.com/viniciusbregoli/git-gut-geo/tree/43819284130d52e8d5378cb1a9ac274f5605be22), press **1** through **4** to choose a country or **Space** to reveal the answer.

![A sample review question with a speed limit sign and four country choices](docs/review.png)

This screenshot uses a one-card test deck with a [US speed limit sign from Wikimedia Commons](https://commons.wikimedia.org/wiki/File:MUTCD_R2-1.svg). The screen always shows the Plonk It credit, including for this local test card.

## Requirements

- Node.js 24 or newer (runs TypeScript directly)
- pnpm 11

## Getting started

```sh
pnpm install --frozen-lockfile
pnpm test       # exercises the parser and importer with local fixtures
pnpm dev        # API on 127.0.0.1:4317, app on http://localhost:5317
```

`pnpm build && pnpm start` serves the built app and the API together on port 4317.

## Content and licensing

Clue content comes from [Plonk It](https://www.plonkit.net), licensed [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). It is fetched into `data/plonkit/`, which is gitignored: fetched text and images are for personal use and are never committed to this repository. Every card credits its source guide.

```sh
pnpm fetch:plonkit                   # every guide that changed since the last run
pnpm fetch:plonkit --only portugal   # one guide (repeat --only for more)
pnpm fetch:plonkit --force           # re-fetch even if a guide is unchanged
```

The script reads Plonk It's guide index, then each country page's embedded data, one page every 2 seconds and one image every 250 ms (`--page-delay` and `--image-delay` change these). Images come from the same resize endpoint the site's own pages use, and each one takes a few seconds the first time it is rendered, so a first full run takes a long while. Later runs only fetch guides whose update date changed, plus any image that failed before. Set `FIRECRAWL_URL` (for example `http://127.0.0.1:3002`) to retry pages a plain request cannot read through a self-hosted Firecrawl.

No fetched Plonk It content is published in this repository.

## Scripts

| Script | What it does |
| --- | --- |
| `pnpm dev` | Runs the API and the Vite dev server |
| `pnpm build` | Builds the frontend into `dist/` |
| `pnpm start` | Serves `dist/` and the API |
| `pnpm fetch:plonkit` | Fetches Plonk It guides and images into `data/plonkit/` |
| `pnpm lint` | ESLint |
| `pnpm typecheck` | TypeScript, for the web and Node projects |
| `pnpm test` | Vitest |
