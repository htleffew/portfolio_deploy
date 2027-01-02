# portfolio_deploy/site: MDX article engine

> Authoring specs (`VISUALIZATIONS.md`, `CITATIONS.md`), design rationale (`STYLE.md`), and
> prose voice live in the **private** `portfolio_studio` repo. The public repo holds the
> token *implementation* (`public/design_system/`) and the published content. See
> `../../AGENTS.md` → "Portfolio Architecture".

Astro + MDX rebuild of the portfolio article pages. Each article is a small
`.mdx` file (frontmatter + prose + components). A shared layout owns the frame
(nav, footer, reading progress, chapter spine, Related Works, next-article
link). To publish an edit, push it to `master` and run `npm run deploy` here.
No HTML is edited by hand.

## How it works

- `src/layouts/CinematicLayout.astro`: the shared frame. Mirrors the live
  `portfolio_deploy` contract: one stylesheet (`institutional.css`) + three
  scripts (`cinematic_engine_v3.js`, `global_chrome.js`, `institutional.js`) and
  all DOM hooks the runtime needs. Reads article frontmatter for the front
  matter block and emits per-article interactive widgets from `frontmatter.scripts`.
- `src/components/`: `Band` (a themed section), `Figure` (styled figure),
  `ApaReferences` (reference list). Articles compose these.
- `src/pages/<slug>.mdx`: one article each. Frontmatter drives title, category,
  description, tags, `visual`, and `scripts`. Read time is computed, never authored;
  the remark plugin `src/plugins/remark-reading-time.mjs` and `scripts/gen-index.mjs`
  both derive it from the article's word count (230 words per minute) through
  `scripts/lib/reading-time.mjs`, so a frontmatter `time:` field is ignored.
- Homepage carousel order is the `FEATURED_SLUGS` list in `scripts/gen-listings.mjs`,
  followed by every other article in category and title order.
- `scripts/gen-index.mjs`: runs before every build; regenerates
  `public/projects_index.json` from article frontmatter, in the exact schema
  `global_chrome.js` consumes. That regeneration keeps the library index, Related
  Works grid, and next-article link in sync. (Replaces the missing `sync_index.js`.)
- `public/design_system/**`: copied from `portfolio_deploy`. The CSS `@import`
  chain (`institutional.css` → `tokens.css` + `global_chrome.css`) resolves here.
- `../.github/workflows/build-check.yml`: build + verify on push.
- `Caddyfile`, `Dockerfile`, `fly.toml`: how Fly serves the built site.

## Editing an article

1. Open `src/pages/<slug>.mdx`.
2. Edit the prose between the `<Band>` tags, or the frontmatter.
3. Commit and push, then run `npm run deploy`.

To add an article: create `src/pages/<new-slug>.mdx` with the same frontmatter
shape; the index, Related Works, and next-article link pick it up automatically.

## Authoring rules (MDX gotchas)

MDX parses `<` and `{` as JSX. In prose, write `&lt;` for a literal less-than
(e.g. `p &lt; .05`) and avoid bare `{ }`. Inside `` `inline code` `` and fenced
code blocks they are safe. The converter (below) handles this automatically.

## Interactive widgets

Widgets are self-contained Astro components in `src/components/widgets/`: markup +
a scoped `<script>` + a token-styled `<style>`. To add one, build the component and
drop `<WidgetName />` into the relevant `.mdx`. Current widgets:

- `MutationBudgetSim`: autonomous-loop mutation-budget simulator (autoresearch-master).
- `ProfileExplorer`: per-participant clinical card selector (multimodal-autism-ai).
- `OutputVsActivation`: output-vs-NLA-activation case explorer (nla_anthropic).

Keep widget logic inside the component. Do **not** add scripts that rebuild the
nav, spine, reveals, or scroll progress, because the design system owns the frame, and
duplicating it fights `institutional.js`.

## Building locally

```bash
cd site
npm install
npm run build      # gen-index + gen-redirects + astro build
npm run verify     # frame contract + no broken asset refs
npm run preview    # serve the built dist for review
```

> The migration from the old hand-authored HTML was a one-time process; its
> tooling has been removed now that `src/pages/*.mdx` is the source of truth.
> History is in `internal/plans/active/mdx-migration-plan.md` and git.

## Deployment (live)

The project lives at `portfolio_deploy/site/` inside the **htleffew/portfolio_deploy**
repo and **is the live site at https://drheatherleffew.com**. It runs on the Fly.io
app `drheatherleffew-www`. See the main README, How it deploys.

**To publish an edit:** change a file under `site/src/pages/*.mdx`, commit, and
push to `master`. Then run `npm run deploy`. Browsers keep a page for
up to 10 minutes, so a hard refresh may be needed to see the change.

### Preview locally before pushing

```bash
npm run build && npm run preview
```

> Note: an earlier private repo `htleffew/portfolio_astro` was created as an
> interim staging spot and is now **superseded** by `portfolio_deploy/site`.
> It can be deleted; the canonical source is here.
