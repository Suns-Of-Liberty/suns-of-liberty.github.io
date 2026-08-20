# Suns of Liberty - Website

This repository is the company website. It is published automatically at
**https://suns-of-liberty.github.io** whenever anything is committed to the
`main` branch.

This README is written for all four partners, including those who have never
used GitHub. You do not need to install anything.

---

## Current status

**Phase 0.** The repository and the publishing pipeline exist. The live page is
a placeholder. No real site content has been written yet.

The full plan is in [`docs/BUILD-PLAN.md`](docs/BUILD-PLAN.md). Read section 4
before writing or approving any marketing copy - it covers two recent industry
changes that make most solar website copy factually wrong.

---

## How to edit a page

1. Click the file you want to change (for example `index.html`)
2. Click the pencil icon in the top right
3. Make your change
4. Scroll down, write one line describing what you changed, click **Commit changes**

Your edit is live in about a minute. Refresh the site to see it.

If you break something, every version is saved. Click **History** on any file to
see past versions and restore one. Nothing here is unrecoverable.

---

## Where things live

```
index.html          the home page
assets/styles.css   all colors, fonts, and layout
docs/BUILD-PLAN.md  the full build plan
.nojekyll           leave this alone - it tells GitHub to publish the files as-is
```

## Changing the colors

Everything visual is controlled from the `:root` block at the top of
`assets/styles.css`:

```css
--navy: #0b1a2b;   /* the dark blue */
--sun:  #f5a623;   /* the gold accent */
```

Change those two values and the entire site follows. Do not hard-code colors
anywhere else.

---

## Finding unfinished content

Anything not yet filled in is wrapped like this:

```html
<span class="todo">phone number goes here</span>
```

It shows up highlighted in yellow in the browser, so unfinished items are
obvious. Before the site is announced publicly, there must be **zero** of these
left. Use the repository search box and search for `class="todo"` to find them.

---

## Previewing locally (optional, for developers)

```bash
git clone https://github.com/Suns-Of-Liberty/suns-of-liberty.github.io.git
cd suns-of-liberty.github.io
python3 -m http.server 8000
# open http://localhost:8000
```

There is no build step. No npm, no dependencies. What is in the repo is exactly
what gets served.

---

## Custom domain (when we have one)

1. Add a file named `CNAME` at the top level containing only the domain,
   for example `sunsofliberty.com`
2. At the domain registrar, point the apex domain at GitHub's four Pages IP
   addresses and point `www` at `suns-of-liberty.github.io`.
   Check the current addresses in GitHub's Pages documentation at the time -
   they have changed before.
3. Repo **Settings > Pages**, enter the domain, wait for the DNS check,
   then tick **Enforce HTTPS**

---

## Important

**This repository is public.** Anyone on the internet can read every file in it.
Never commit passwords, API keys, customer information, pricing agreements, or
anything from the Sol Roof dealer agreement that is not already public.
