# AGENTS.md

Instructions for any AI coding agent working in this repository.
Read this fully before your first edit.

---

## What this is

The marketing website for **Suns of Liberty**, a four-partner solar company that
sells and installs **Sol Roof** panel systems. Published automatically to
https://suns-of-liberty.github.io on every commit to `main`.

The full phased spec is **[`docs/BUILD-PLAN.md`](docs/BUILD-PLAN.md)**.
**Read it before starting work.** Section 4 is not optional - it is the one part
of this repo where a mistake creates legal exposure rather than a bug.

Current state: Phase 0. Repo, deploy pipeline, and design tokens exist. The live
page is a placeholder. No real content has been written.

---

## The five rules that matter most

### 1. Never claim a 30% federal tax credit

Section 25D - the credit homeowners claimed directly - **expired January 1, 2026**.
It went from 30% to 0% with no phase-down. Systems placed in service on or before
December 31, 2025 still qualified; nothing installed in 2026 does.

Most solar marketing copy on the internet, including templates and competitor
sites you might use as reference, still advertises this credit. **It is wrong.**
Do not copy it. Do not reintroduce it. If you find it anywhere in this repo,
remove it and say so.

Section 48E still exists for commercial and third-party-owned (lease/PPA)
residential, where the system owner claims it. Whether that applies here depends
on a business decision the partners have not yet made. Until they do, **write no
incentive copy at all.**

### 2. Never claim net metering in Indiana

Full retail 1:1 net metering ended for new Indiana solar customers on **July 1,
2022**. It was replaced by Excess Distributed Generation (EDG): exports credited
at the prior year's average wholesale rate plus 25%, well below retail. If export
credit is mentioned at all, describe EDG accurately.

### 3. Never invent a number or a fact

No savings figures, payback periods, panel specifications, efficiency ratings,
warranty terms, certifications, customer counts, or years-in-business. This is a
brand-new company and the Sol Roof spec sheet has not been supplied yet.

If a number is not in this repo or given to you directly by the owners, it does
not go on the site. Mark it instead (rule 4).

Also forbidden: testimonials, reviews, project photos, or team bios that you
wrote. A new company has no customers yet. Leave the section out entirely rather
than filling it with plausible-looking placeholder people.

### 4. Mark every unknown visibly

```html
<span class="todo">what is needed here</span>
```

This renders with a yellow highlight, so unfinished items are impossible to miss
in a browser. Never guess silently. Never leave a lorem-ipsum-style filler that
could ship by accident.

Launch gate: `grep -rn 'class="todo"' .` must return zero results before the site
is announced publicly.

### 5. Do not add a build step

This site is intentionally plain HTML and CSS. No npm, no bundler, no framework,
no Jekyll, no TypeScript, no CSS preprocessor, no CI beyond the built-in Pages
deploy.

The reason is not simplicity for its own sake: three of the four owners are
non-technical and edit files directly in the GitHub web UI. A build step means a
broken build blocks all of them from publishing anything. That trade is not worth
it for a four-page brochure site.

If you believe the site has genuinely outgrown this, say so and explain why -
do not just introduce tooling.

---

## Conventions

**Colors and spacing** live in the `:root` block at the top of
`assets/styles.css`. Change a token there; never hard-code a color anywhere else.

**Header and footer** are duplicated across pages by design (no build step, see
rule 5). If you change one, change all of them, byte-identical. Verify with diff,
not by eye.

**HTML** must be semantic: one `<h1>` per page, landmark elements, a real
`<label>` for every form input, `alt` text on every image.

**Accessibility** is a requirement, not a nice-to-have. All text/background pairs
meet WCAG AA (4.5:1 body, 3:1 large text). The amber accent on white commonly
fails - test it rather than assuming. Everything must be keyboard-navigable with
a visible focus ring.

**JavaScript** only where there is no CSS alternative. Currently that means the
mobile nav toggle and nothing else. No analytics, no trackers, no third-party
embeds without asking.

**Responsive** and mobile-first. Test at 375px, 768px, and 1440px.

**Performance** target: Lighthouse >= 95 on all four categories, total page
weight under 200KB.

---

## Files

```
index.html          home page (currently a placeholder)
assets/styles.css   design tokens + all styles
docs/BUILD-PLAN.md  the full phased spec - read this
README.md           written for the non-technical owners - keep it that way
.nojekyll           makes Pages serve files verbatim; do not delete
```

---

## Verifying your work

```bash
python3 -m http.server 8000     # then open http://localhost:8000
grep -rn 'class="todo"' .       # find unfinished content
grep -rni '30%\|net meter\|tax credit' .   # catch forbidden claims before commit
```

Check every internal link resolves. Use a crawler, not your eyes.

---

## Committing

Small, focused commits with plain-English messages. Anyone here should be able to
read the history and understand what changed.

This repository is **public**. Never commit credentials, API keys, customer
information, pricing agreements, or anything from the Sol Roof dealer agreement
that is not already public.

---

## When to stop and ask

Stop and ask the owners rather than guessing if you hit any of these:

- Anything requiring a specific number, spec, warranty term, or credential
- Whether the company sells cash/loan systems or lease/PPA (this determines the
  entire incentives story and is still undecided)
- Whether the Sol Roof dealer agreement is signed, and whether it permits use of
  the Sol Roof name and logo
- Whether licensing and insurance are actually in place before writing
  "licensed and insured"
- The exact service area - counties or cities, not "Indiana and surrounding"

A visible `.todo` marker and a question is always the right answer. A confident
guess is not.
