# Ward Constructions — project guide

## What this is

Ward Constructions is the practice, not a product. It is the layer above 72,
p_AI_lot, Omni, StayVague and WTVR/WNVR/WEXT — those are things built; this is
who is building them.

This repo holds the practice's own documents and site. Static HTML, no build
step, no framework. Open a file in a browser and you see the real thing.

## The sheets

Documents are numbered like drawing sheets. Lower number = deeper foundation.

| Sheet | File | What it is |
|-------|------|-----------|
| A-000 | `lexicon.html` | The Lexicon — definitions of construction, builder, structure, foundation, blueprint, outcome, system, principle |
| A-001 | `index.html` | The Charter — the standard, the seven articles, the Builder's Oath |

`index.html` is the charter because that is the front door for a visitor.
The lexicon is numbered *before* it because the charter is written in words the
lexicon defines. Reading order and door order are not the same thing.

## The reasoning standard

**Before adding anything to this repo, test it against A-000.** That is what the
lexicon is for — it is not decoration, it is the check.

- *Is this construction, or is it assembly?* Assembly is parts placed together.
  Construction makes the whole stronger than the parts.
- *Does it rest on the foundation, or beside it?* If it doesn't depend on the
  minimum set of truths, it is probably a different project.
- *Reduce before you add.* Every unnecessary file is maintenance. The charter
  says this out loud; the repo has to obey it.
- *Measure by outcome, never by effort.*

A new page is the least likely right answer. Consolidating or deleting one is
more often the correct construction.

## Working conventions

- One clear, descriptive commit per change.
- Keep `main` presentable — it is the production branch (see below).
- Both pages are self-contained: inline CSS, no external assets except the
  Inter webfont. Keep it that way. No build step, no bundler, no dependencies.
- Design language is fixed and shared across sheets: near-black `#0a0b0c`,
  steel `#8fa8bd` as the only accent, drawing-sheet grid, architectural title
  block at the foot. New sheets inherit it rather than inventing their own.
- Verify in a real browser before committing — at minimum check no horizontal
  overflow at 320px and 390px.

## 🚨 The one rule that prevents the drift

The 72 repo's recurring failure was that edit-branch, deploy-branch and
source-of-truth were three different things, so work was re-derived cold by
sessions that landed in the wrong place.

**Here: `main` is the only production branch. Edit branch = deploy branch =
source of truth.** Feature branches merge into `main` and are deleted. Do not
create a parallel long-lived branch, and do not point a host at anything but
`main`. Leaving no gap is the whole point.

## Domain

**`ward.build`** — the canonical home. Owned on Cloudflare, so nameservers are
already correct and DNS changes land in seconds-to-minutes. Both sheets declare
it via `<link rel="canonical">` and `og:url`; if the domain ever changes, those
tags change with it.

- `https://ward.build/` → A-001, the charter
- `https://ward.build/lexicon.html` → A-000, the lexicon

**Host: Cloudflare Pages, deploying from `main`.** Settings that matter — build
command **empty**, build output directory **`/`**. This is static HTML; any build
command will fail or emit nothing.

**To confirm a change without waiting on DNS, open the `.pages.dev` URL.** It
serves the exact same deploy, bypasses DNS entirely, and updates immediately.
The custom domain is only a pointer at it.

"Site can't be found" is almost always one of: the Pages custom domain isn't
attached, SSL is still provisioning, or a stale/conflicting record sits on the
apex. Check those in the dashboard — do not wait it out. The "up to 48 hours"
warning applies **only** to changing nameservers at a registrar, which does not
apply here.

If the repo doesn't appear when connecting Pages to Git, the Cloudflare GitHub
app is scoped to selected repositories and this one isn't in the list. Fix the
connection's repo access — don't recreate the project.
