# CLAUDE.md

## Resume here (updated 2026-12-31)

Read this first when the owner says "resume". **Stable library, nothing in progress.** Latest
release is `v0.1.2` (2026-11-28, optional `footerNote`); see `CHANGELOG.md`. No engine change
is in progress; three requirements are recorded for the framework work (next section).

- Ask the owner what he wants next, and raise the three requirements when the framework is designed.
- If an engine change is asked for: build both fixtures, tag `vX.Y.Z`, then re-sync each
  consuming atlas (see "Rules" below) and redeploy the agent-gateway atlas bundle if any
  atlas page changes: `agent-gateway/tools/deploy.sh thc-da05`.

Good to know: branch `main`, clean, no unmerged branches, no open PRs. Consumers on
`v0.1.2`: math, body, astronomy, nesummits. `country_concepts` is still on `v0.1.0`;
science and finance are the pre-engine twins and do not vendor it.

## Requirements from the portal (recorded 2026-12-31, not designed or built)

The owner plans one public portal for all the atlases, with Google ads, at `afewthingsabout.com`
(`../atlas-portal/CLAUDE.md`). It starts only after the engine framework and Cuisine Atlas are done and
every atlas, Science and Finance included, is merged into the framework. On 2026-12-31 he asked for these
three requirements to be noted here:

1. **A real page for every entry**: its own address (no `#`), its own title and description, and its full
   text in the HTML itself, with the animation loading on top. Today every entry sits behind `#/c/<id>`,
   so a search engine sees a whole atlas as one page.
2. **A sitemap** listing every entry page, made by the build.
3. **An on/off switch for ad places**, so that the private staging copy (ads off, behind Authentik) and the
   public site are the same build. Ad places are never over or inside an animation.

To settle in the framework's design, because they touch the rules below:
- The engine builds a single file that must also work from `file://`, with frozen `#/` routes. Real pages
  need either a second build output next to it or a change to those rules.
- Old `#/c/<id>` links must still reach the right entry. A server never sees the part after the `#`, so
  the page itself has to forward them.

## What this is

**atlas-engine** — the shared engine behind the Atlas family of fully-static
educational sites (science-atlas, finance-atlas, country-atlas, …). Extracted
from finance-atlas 2026-07-30. Consuming atlases **vendor** `engine/app` →
`app/src/engine/` and `engine/tools` → `tools/engine/` via
`tools/sync_engine.py`; a sha256 manifest check in every atlas build fails
loudly if vendored files are edited in place. Read `README.md` first;
config reference in `docs/CONFIG.md`; frozen invariants in
`docs/DATA_FORMAT.md`.

## Commands

```
python tools/sync_engine.py --to <atlas-root>    # vendor into an atlas
python tools/sync_engine.py --init <dir>         # scaffold a new atlas
test-atlas\formula\tools\build.cmd               # build the KaTeX fixture (Windows)
test-atlas\fact\tools\build.cmd                  # build the no-math fixture
```

Before building fixtures locally, vendor into them first (CI does the same):
`python tools/sync_engine.py --to test-atlas/formula` (and fact). CI
(`.github/workflows/smoke.yml`) builds both fixtures on every push and
asserts KaTeX is bundled ONLY in the formula fixture (marker: `KaTeX_` font
prefix — bare "katex" matches inert CSS selectors).

## Rules (violating these breaks the deployed atlases)

- **Data via classic `<script src>` only** — never fetch()/ESM imports; must
  work from file://.
- **No dynamic imports** in engine code (vite-plugin-singlefile + file://).
- **KaTeX is imported ONLY in `engine/app/math/katex.jsx`** — that is the
  whole optional-math mechanism.
- Route tokens and compact index keys are **frozen** (docs/DATA_FORMAT.md).
- Engine reads atlas config at **runtime** via `engine/app/config.js`
  (`getConfig()`), never at module top level — avoids import cycles.
- Python tools: **stdlib only**, all driven by the atlas's
  `atlas.config.json` through `engine/tools/atlas_config.py`.
- Nothing becomes configurable until a second atlas needs it different.
- After changing engine code: build BOTH fixtures, tag (`vX.Y.Z`), then
  re-sync consuming atlases (each gets a `engine: sync to vX.Y.Z` commit).

## Google Drive constraint

This folder is on `G:\` (Google Drive): no node_modules/Vite builds here.
Fixture build.ps1 mirrors to `C:\_builds\atlas_fixture_*` automatically —
same dance as every atlas (see any atlas's docs/build-filesystem-constraint.md).
