# portfolio-site handoff

- Project: portfolio-site
- Path: C:/Users/drhea/estate/apps/portfolio-site
- Verified state: 17bd70e 2026-10-01 "feat(site): refresh portfolio for behavioral-science audience", deployed by GitHub Actions and verified live (all article URLs return 200). Branch master. Push as the htleffew GitHub account (`gh auth switch -u htleffew`); the HeatherLeffew account gets a 403.
- drheatherleffew.com and www run on the Fly.io app `drheatherleffew-www` since 2027-01-01 (moved from GitHub Pages); see README.md, How it deploys.
- Open as of 2027-01-01: the GitHub secret `FLY_API_TOKEN` is not set yet, so a push to master does not publish. Until it is, run `npm run deploy` in `site/`. Remove this line after a push publishes by itself.
- Voice rules for article prose live in estate lessons LESSON-686 to LESSON-689 (people act, no contrastives, no defensive framing, generous teaching voice with I and you and never we, approach pages carry no employer metrics). Read ai-safety-audit-framework, constitutional-ai-defense, and trajectory-investigation for the house voice before writing.
- In progress / uncommitted: none, all committed

## Tech

Astro + MDX website for drheatherleffew.com (Netflix AI-Evals). Articles are .mdx files under site/src/pages/; shared frame is CinematicLayout.astro. Deploy: push to master branch, GitHub Actions builds and deploys to Fly.io via production-deploy.yml. No manual build, no hand-edited HTML.

## Open decisions

- Voice audit (avg reading score 4.2): articles should re-ground in real specifics from projects/, not de-tic generics. Fix spec in memory at portfolio-voice-audit.md.
- Resume export: portfolio_deploy/resume.pdf is Heather's exported PDF, not generated (brand fonts absent). Copy over any local version.

## Next actions

1. Read site/README.md for authoring rules (MDX gotchas, figures, widgets).
2. To edit an article: open site/src/pages/<slug>.mdx, commit and push to master.
3. To add an article: create site/src/pages/<new-slug>.mdx with same frontmatter shape (title, description, category, tags, time).
4. Index, Related Works grid, and next-article link auto-regenerate from frontmatter at build via scripts/gen-index.mjs.

## Run

Dev: cd site && npm run dev (Astro dev server at localhost:3000)
Verify live: https://drheatherleffew.com

## Orient with

/orient portfolio-site
