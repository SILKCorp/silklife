# silklife

_Last verified: 2026-12-06._

Static HTML magazine website for the SILK brand (articles, categories, ads, contact form). No build step; the files are served as they are.
Owned by the reserve unit (Commander cmd-reserve). Tracked in SILKCorp/silklife#1 (admiral#197).

## Where the code is
- `master` (default) holds only README.md and LICENSE. It has no CI file and no site.
- The site lives on `demo` (GitLab Pages, internal via Ziti) and `gh-pages` (public GitHub Pages mirror). Work on `demo`.
- `demo` carries its own CLAUDE.md (org-synced site standards) and AGENTS.md. Do not merge this file over them without deciding which one wins.

## Build, test, run, ship
- Build: none. CI builds; never build locally. CI copies the repo root to `public/` for Pages.
- Test: no local test. The preflight lint job runs `PREFLIGHT_COMMANDS`, which this repo never sets, so it checks nothing. Check pages in a browser.
- Pipeline (`.gitlab-ci.yml` on `demo`, includes FocusApiary/ci-templates `pipelines/static-site.yml`): preflight lint, then pages deploy (`demo` only), then github mirror (`gh-pages` only).
- Deploy: GitLab Pages from `demo`. No Argo CD application and no namespace.
- The mirror force-pushes `gh-pages` to the public GitHub repo WorldEnterpriseGroup/silklife. Get an owner decision before any push to `gh-pages`.

## Layout and traps
- Articles: `articles/<slug>/index.html` with `media/` beside it. Catalog data is in `article_catalog.csv`; the `generate_*.py` scripts sit at the root on `demo`.
- Images: AVIF is the required format (plan.md on `demo`).
- Never delete `CNAME`; it is the custom domain.
- `contact_form/` is PHP. GitLab Pages and GitHub Pages do not run PHP, so that form cannot work on either host.
- `image_backups/` and `image_upgrade/` hold old backups and reports, not site content.

## Decisions
- No ADRs in this repo.

## Standards and ownership
- Fleet standards: `~/.claude/CLAUDE.md`. Ownership: hypervoid/hyperharness `src/hyperharness/prompts/ownership.md`. Not copied here.
