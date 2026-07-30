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

Not yet wired. Per the standing hardline rule, the live URL gets set and
confirmed loading **first**, not last — pick the domain, attach it to the host,
and verify it serves before building further on this repo.

If the host is Cloudflare Pages: the `.pages.dev` URL serves the same deploy and
updates immediately, so use it to confirm a fix without waiting on DNS. DNS
changes on a domain whose nameservers already point at Cloudflare land in
seconds-to-minutes, not 48 hours — the 48-hour warning applies only to changing
nameservers at the registrar.
