# gittydocs

## 0.0.9

### Patch Changes

- [#13](https://github.com/Blankeos/gittydocs/pull/13) [`3ca16a6`](https://github.com/Blankeos/gittydocs/commit/3ca16a664fa5a80981e04c019a891950cfbc3d7b) Thanks [@Blankeos](https://github.com/Blankeos)! - fix: `gittydocs build` and `dev` work again

  Fresh installs crashed with "vike-solid requires vike version >=0.5.0". gittydocs now runs on Vike 0.5, so new sites and CI builds go through again.

## 0.0.8

### Patch Changes

- [#11](https://github.com/Blankeos/gittydocs/pull/11) [`933889c`](https://github.com/Blankeos/gittydocs/commit/933889c28b62fbbe0fdb23be44ae7eeb3f462ff7) Thanks [@Blankeos](https://github.com/Blankeos)! - fix: tables fit the page, no more sideways scroll

  A simple two-column table now fills the page and wraps its text, on phones too. Sideways scrolling is back to being a fallback for tables with too many columns to fit.

## 0.0.7

### Patch Changes

- [`1370f39`](https://github.com/Blankeos/gittydocs/commit/1370f39e9510b8a3416ea46c012f7837834659fd) Thanks [@Blankeos](https://github.com/Blankeos)! - feat: explore props and options in neat rows

  You can now browse docs with the new type tables.
  Open any row to see defaults, notes, and links.

- [`1370f39`](https://github.com/Blankeos/gittydocs/commit/1370f39e9510b8a3416ea46c012f7837834659fd) Thanks [@Blankeos](https://github.com/Blankeos)! - feat: make key notes pop with GitHub callouts

  You get all five callouts with crisp icons and colors.
  Use the same Markdown you already know from GitHub.

- [`1370f39`](https://github.com/Blankeos/gittydocs/commit/1370f39e9510b8a3416ea46c012f7837834659fd) Thanks [@Blankeos](https://github.com/Blankeos)! - fix: skip empty defaults in type tables

  You only see Default when a value is set.
  Less clutter, clearer props.

- [`1370f39`](https://github.com/Blankeos/gittydocs/commit/1370f39e9510b8a3416ea46c012f7837834659fd) Thanks [@Blankeos](https://github.com/Blankeos)! - feat: ship crisp black and white docs

  Give your docs a crisp black and white look.
  Keep text and alerts clear in light and dark mode.

- [`1370f39`](https://github.com/Blankeos/gittydocs/commit/1370f39e9510b8a3416ea46c012f7837834659fd) Thanks [@Blankeos](https://github.com/Blankeos)! - feat: pick your package manager in slick tabs

  You can switch between npm, pnpm, yarn, and bun.
  Your pick stays in sync, with no wall of tabs on reload.

- [`1370f39`](https://github.com/Blankeos/gittydocs/commit/1370f39e9510b8a3416ea46c012f7837834659fd) Thanks [@Blankeos](https://github.com/Blankeos)! - feat: turn your types into neat docs tables

  You can write prop tables or make them from TypeScript.
  Open neat, smooth rows to see defaults and notes with no imports.

## 0.0.6

### Patch Changes

- [#8](https://github.com/Blankeos/gittydocs/pull/8) [`5cc4e4a`](https://github.com/Blankeos/gittydocs/commit/5cc4e4aebab252a5adbf70987eb2b46d31e53f44) Thanks [@Blankeos](https://github.com/Blankeos)! - feat: copy any page as Markdown, jump to source in one click

  Docs for humans and AI. One click copies a clean Markdown take of any page, `llms.txt` maps your whole site, and each page links straight to its GitHub source. Paste into ChatGPT, Claude, or your notes — done.

- [#8](https://github.com/Blankeos/gittydocs/pull/8) [`5cc4e4a`](https://github.com/Blankeos/gittydocs/commit/5cc4e4aebab252a5adbf70987eb2b46d31e53f44) Thanks [@Blankeos](https://github.com/Blankeos)! - feat: fresh building blocks — Steps, Files, Accordions, code titles

  Make how-tos pop. New Steps for guides, Files for slick file trees with file-type icons, Accordions for FAQs, and titled code blocks that look sharp. All live in the docs with demos you can steal — smooth moves, kind to reduced-motion too.

- [#8](https://github.com/Blankeos/gittydocs/pull/8) [`5cc4e4a`](https://github.com/Blankeos/gittydocs/commit/5cc4e4aebab252a5adbf70987eb2b46d31e53f44) Thanks [@Blankeos](https://github.com/Blankeos)! - feat: nested sidebar groups with icons, crumbs, and prev/next

  Build docs that feel real. Nest groups as deep as you like, add an icon to any link, and let long sidebars fold up neat with accordions. Readers always know where they are with auto crumbs and prev/next buttons — plus a sleek footer zone for GitHub links and more.

- [#8](https://github.com/Blankeos/gittydocs/pull/8) [`5cc4e4a`](https://github.com/Blankeos/gittydocs/commit/5cc4e4aebab252a5adbf70987eb2b46d31e53f44) Thanks [@Blankeos](https://github.com/Blankeos)! - fix: snappier, steadier nav and search under the hood

  All the glue in one place now — routes, crumbs, page order, search. Fixes pesky trailing-slash bugs and flaky group toggles, with fresh browser tests to keep file trees and tables of contents solid.

- [#8](https://github.com/Blankeos/gittydocs/pull/8) [`5cc4e4a`](https://github.com/Blankeos/gittydocs/commit/5cc4e4aebab252a5adbf70987eb2b46d31e53f44) Thanks [@Blankeos](https://github.com/Blankeos)! - feat: search that knows your docs

  Find stuff fast. Hits now group by your nav sections, match headings deep in the page, and jump straight to the right anchor with a live snippet. No lag, no weird routes — just type and go.

- [#8](https://github.com/Blankeos/gittydocs/pull/8) [`5cc4e4a`](https://github.com/Blankeos/gittydocs/commit/5cc4e4aebab252a5adbf70987eb2b46d31e53f44) Thanks [@Blankeos](https://github.com/Blankeos)! - feat: show your app version with zero fuss

  Ship docs that stay in sync with your code. Point `site.version` at a plain string, your `package.json`, or even a Rust `Cargo.toml` with workspaces — paths stay short and local. The version badge pops in the header, and `dev` hot-reloads it the second you bump.

- [#8](https://github.com/Blankeos/gittydocs/pull/8) [`5cc4e4a`](https://github.com/Blankeos/gittydocs/commit/5cc4e4aebab252a5adbf70987eb2b46d31e53f44) Thanks [@Blankeos](https://github.com/Blankeos)! - fix: "On this page" now follows you right

  Scroll and the right link lights up. Clicks land clean, back button keeps your spot — no more lost highlight.

## 0.0.5

### Patch Changes

- [`53a089d`](https://github.com/Blankeos/gittydocs/commit/53a089d0b0d4c8b30154159d41077057c21fc887) Thanks [@Blankeos](https://github.com/Blankeos)! - feat: inline code headings in toc are displayed as format

- [`53a089d`](https://github.com/Blankeos/gittydocs/commit/53a089d0b0d4c8b30154159d41077057c21fc887) Thanks [@Blankeos](https://github.com/Blankeos)! - feat: custom landing pages using .tsx files

- [`53a089d`](https://github.com/Blankeos/gittydocs/commit/53a089d0b0d4c8b30154159d41077057c21fc887) Thanks [@Blankeos](https://github.com/Blankeos)! - fix: command palette vertical position when searching is stable

- [`53a089d`](https://github.com/Blankeos/gittydocs/commit/53a089d0b0d4c8b30154159d41077057c21fc887) Thanks [@Blankeos](https://github.com/Blankeos)! - fix: codeblock colors fixed

- [`53a089d`](https://github.com/Blankeos/gittydocs/commit/53a089d0b0d4c8b30154159d41077057c21fc887) Thanks [@Blankeos](https://github.com/Blankeos)! - feat: upgraded to latest vike+hono versions

- [`53a089d`](https://github.com/Blankeos/gittydocs/commit/53a089d0b0d4c8b30154159d41077057c21fc887) Thanks [@Blankeos](https://github.com/Blankeos)! - fix: bad styling

## 0.0.4

### Patch Changes

- [`c93481d`](https://github.com/Blankeos/gittydocs/commit/c93481de14e56af9326ff41d264c1261c6b53e41) Thanks [@Blankeos](https://github.com/Blankeos)! - fix: ui responsiveness for mobile docs.

- [`c93481d`](https://github.com/Blankeos/gittydocs/commit/c93481de14e56af9326ff41d264c1261c6b53e41) Thanks [@Blankeos](https://github.com/Blankeos)! - fix: proper mdx rendering clientside.

## 0.0.3

### Patch Changes

- [`d9c5107`](https://github.com/Blankeos/gittydocs/commit/d9c51078df32fe96ddb815051f6cf86978a6173c) Thanks [@Blankeos](https://github.com/Blankeos)! - feat: used zod for config + autogeneration of schema.json.

- [`d9c5107`](https://github.com/Blankeos/gittydocs/commit/d9c51078df32fe96ddb815051f6cf86978a6173c) Thanks [@Blankeos](https://github.com/Blankeos)! - feat: socialBanner feature for og:image and twitter:image.

- [`d9c5107`](https://github.com/Blankeos/gittydocs/commit/d9c51078df32fe96ddb815051f6cf86978a6173c) Thanks [@Blankeos](https://github.com/Blankeos)! - fix: [object Object] for codeblocks, made the content reactive, maybe that helped.

## 0.0.2

### Patch Changes

- [`5c7e4e5`](https://github.com/Blankeos/gittydocs/commit/5c7e4e56f63a4cd52b22b4087e7b7836deb48d9e) Thanks [@Blankeos](https://github.com/Blankeos)! - fix: removed all `bunx --bun` since it causes cloudflare build errors.

## 0.0.1

### Patch Changes

- [`428f176`](https://github.com/Blankeos/gittydocs/commit/428f1763644c2ac348185ae1e58813fe86db03ff) Thanks [@Blankeos](https://github.com/Blankeos)! - feat: gittydocs web-runtime working!

- [`428f176`](https://github.com/Blankeos/gittydocs/commit/428f1763644c2ac348185ae1e58813fe86db03ff) Thanks [@Blankeos](https://github.com/Blankeos)! - feat: gittydocs cli working!

- [`428f176`](https://github.com/Blankeos/gittydocs/commit/428f1763644c2ac348185ae1e58813fe86db03ff) Thanks [@Blankeos](https://github.com/Blankeos)! - feat: first release!
