# Suns of Liberty - Website Build Plan

**Prepared for:** Brandon Clymer and partners (Phil, Tony, Mike)
**Audience:** the coding agent executing this build, plus the owners approving it
**Date:** August 20, 2026

---

## 1. Context

Suns of Liberty is a new, four-partner solar company selling and installing
**Sol Roof** panel systems. There is no brand kit and no domain yet. The goal is
a credible marketing presence that generates assessment requests.

This plan is phased. Phase 1 gets something honest and branded live in days.
Phase 2 builds the real site once the partners supply the content only they can
supply (section 8).

---

## 2. Current state

- Organization `Suns-Of-Liberty` exists
- Repository `Suns-Of-Liberty/suns-of-liberty.github.io` exists, public
- GitHub Pages is live at https://suns-of-liberty.github.io (auto-enabled by the
  `<org>.github.io` repo naming; source is `main` branch, `/` root)
- Phase 0 skeleton is committed: placeholder `index.html`, design tokens in
  `assets/styles.css`, `.nojekyll`, `.gitignore`, README

Outstanding owner actions: promote a second org Owner (a single-owner org is a
single point of failure), and invite Phil, Tony, and Mike with Write access.

---

## 3. Locked decisions

| Decision | Choice | Rationale |
|---|---|---|
| Hosting | GitHub Pages | Free, versioned, zero ops |
| Repo name | `suns-of-liberty.github.io` | Serves at the root URL, not a `/subpath`. Makes the later custom-domain cutover trivial. |
| Visibility | Public | Required for Pages on the Free plan. Never commit secrets. |
| Stack | Static HTML + CSS, no build step | Four non-technical owners. Any of them can edit a file in the GitHub web UI and see it live in 60 seconds. No node_modules, no CI to break. |
| Lead capture | Form to email via Formspree | Free tier, no backend, routes to all four partners. Swappable for a CRM later without touching the markup. |
| Domain | Deferred | Launch on github.io. See section 10 for the cutover. |
| v1 scope | Holding page | Full site is Phase 2, gated on content. |
| Brand | Created from scratch by the agent | No existing assets. See section 6. |

**Explicitly rejected:** Jekyll, Astro, Next.js. For a four-page brochure site
maintained by non-developers, a build step is pure liability - it adds a failure
mode (broken CI blocks all publishing) in exchange for conveniences this site
does not need. Revisit only if a blog with 20+ posts materializes.

---

## 4. Compliance guardrails - READ BEFORE WRITING ANY COPY

This is the highest-risk part of the build. Solar marketing claims are regulated
(FTC Act section 5, plus Indiana's Deceptive Consumer Sales Act). Two industry
facts changed recently and **most solar website copy on the internet - including
templates and competitor sites - is now out of date and wrong.**

### 4.1 The 30% federal tax credit is GONE for homeowner-owned systems

- Section 25D, the credit homeowners claimed directly, **expired January 1, 2026**,
  eliminated by the One Big Beautiful Bill Act (July 2025). No phase-down - it went
  from 30% to 0%.
- Systems **placed in service on or before December 31, 2025** still qualify.
  Nothing installed in 2026 does.
- Section 48E still exists for **commercial** systems and **third-party-owned**
  residential (leases/PPAs), where the *system owner* claims it and passes savings
  through in the rate. Residential lease/PPA eligibility runs through end of 2027.
  Battery storage retains credit availability through 2032.

**Hard rule:** do not put "30% federal tax credit", "claim 30% back", or any
equivalent on this site. Do not carry it over from any template or reference site.
The honest framing depends on whether the company sells cash/loan systems (no
homeowner credit) or lease/PPA (48E, credit taken by the owner). **That is a
business question the partners must answer before any incentive copy is written.**

### 4.2 Indiana ended net metering

- Full retail net metering ended for new solar customers on **July 1, 2022** across
  AES Indiana, CenterPoint, Duke, I&M, and NIPSCO.
- It was replaced by **Excess Distributed Generation (EDG)**: exported power is
  credited at the prior year's average wholesale rate **+ 25%** - substantially
  below retail.
- Grandfathering: pre-2018 systems keep net metering until July 1, 2047; systems
  from Jan 2018 through the cutoff keep it until July 1, 2032.
- Rural electric cooperatives and municipal utilities set their own policies.

**Hard rule:** do not claim or imply 1:1 net metering in Indiana. If export credit
is mentioned at all, describe EDG accurately.

### 4.3 General claims rules

- **No invented numbers.** No made-up savings figures, payback periods, panel specs,
  warranty terms, efficiency ratings, or customer counts. If a number is not supplied
  by the partners or a manufacturer document, it does not go on the site.
- **No fabricated testimonials, reviews, or project photos.** A new company has none.
  Leave those sections out of v1 entirely rather than filling them with placeholders
  that could ship by accident.
- **No stock-photo installs presented as our work.**
- Savings language must be conditional: "your actual savings depend on your usage,
  roof, and utility" beats any specific promise.
- "Licensed and insured" goes on the site **only** once licensing and insurance are
  actually in place. Same for "authorized Sol Roof dealer" - only if the dealer
  agreement is signed.

### 4.4 Placeholder safety mechanism

Every unknown must be visibly marked, never silently guessed:

```html
<span class="todo">describe what is needed here</span>
```

`.todo` renders with a yellow highlight, so an unfinished item is impossible to
miss in a browser. Before any public launch, `grep -r 'class="todo"'` must return
zero results. This is a launch gate, not a suggestion.

---

## 5. Phase 0 - Repository and deploy pipeline (COMPLETE)

Done. The publish loop is verified: a commit to `main` is live within about two
minutes. Remaining: add the three other partners with Write access.

---

## 6. Brand system

No assets exist, so the agent creates them. Deliver as part of Phase 1.

- **Logo:** an inline SVG sun mark plus wordmark. Must render legibly at 32px in a
  nav bar and as a favicon. Inline SVG, not raster - scales cleanly, stays editable.
- **Palette:** deep navy primary (trust, roofing, contrast with the sun mark), warm
  amber/gold accent (solar, energy), white and light grey surfaces. Every value a CSS
  custom property in one `:root` block so rebranding is a two-line change. Starting
  tokens are already in `assets/styles.css`.
- **Type:** one family, multiple weights. A system font stack with an optional
  webfont beats loading three families.
- **Tone:** the name reads patriotic. Lean into *independence* - from utility rate
  hikes, from energy costs you cannot control, from high-pressure sales. Do **not**
  lean into flag imagery, eagles, or stars-and-stripes motifs. That reads as cheap
  and narrows the audience for no gain.
- **Accessibility:** all text/background pairs must meet WCAG AA (4.5:1 body, 3:1
  large text). Verify amber-on-white specifically - it commonly fails. Test it.

---

## 7. Phase 1 - Holding page

**Goal:** one honest, branded page live within days.

**Contains:** logo and company name; a one-line positioning statement; two or three
sentences on what the company does; the Sol Roof relationship (only if the dealer
agreement is signed); phone and email as click-to-call/mailto; service area; a
simple assessment-request form; footer with copyright.

**Does not contain:** invented specs, savings claims, tax-credit claims,
testimonials, project photos, or a fake team section.

**Technical requirements:**

- Single `index.html`, single `assets/styles.css`, no JavaScript beyond a mobile
  nav toggle
- Semantic HTML5 - one `<h1>`, landmark elements, real `<label>`s on every input
- Mobile-first, tested at 375px / 768px / 1440px
- `<title>`, meta description, Open Graph tags (a link pasted into a text message
  should preview properly)
- Lighthouse >= 95 on Performance, Accessibility, Best Practices, SEO
- Total page weight under 200KB
- Keyboard navigable end to end with a visible focus ring

**Form setup (owner action):** create a free form at formspree.io, set notification
recipients to all four partners, give the agent the form ID for the `action`
attribute. Then **submit the form once and confirm the email arrives** - an
unverified form silently dropping leads is the worst possible failure mode here.

**Acceptance:** live at the Pages URL; zero `.todo` markers; form delivers a test
submission to all four inboxes; Lighthouse thresholds met.

---

## 8. Content inventory - required from the partners

Phase 2 cannot start until these exist. This is the real critical path, not the code.

**Company basics**
- [ ] Business phone number
- [ ] Business email (a real company-domain address reads far better than personal)
- [ ] Mailing/office address, or explicitly "service area only, no storefront"
- [ ] Business hours
- [ ] Service area - the actual counties or cities, not "Indiana and surrounding"
- [ ] Legal entity name and state of formation for the footer
- [ ] Contractor license number(s), if licensing applies where they work
- [ ] Insurance status - confirmed before "insured" appears anywhere

**Partners** (for each of Brandon, Phil, Tony, Mike)
- [ ] Full name
- [ ] Role/title in the business
- [ ] Two or three sentences of relevant background
- [ ] A headshot, or a decision to use initial-monogram avatars instead

**Sol Roof product** - from the manufacturer spec sheet, not from memory
- [ ] Exact product/model names carried
- [ ] Rated power, module efficiency, dimensions, weight
- [ ] Wind and snow load ratings
- [ ] Product warranty and performance warranty terms
- [ ] Certifications (UL, IEC)
- [ ] Whether the dealer agreement permits use of the Sol Roof name and logo, and
      any brand-usage rules attached
- [ ] Manufacturer product photography, and its usage license

**Offering and business model**
- [ ] Cash/loan sales, lease/PPA, or both - determines the entire incentives story
      (see 4.1)
- [ ] Financing partners, if any
- [ ] Battery storage: offered now, or later?
- [ ] Commercial and agricultural work: in scope for v1, or residential only?
- [ ] Workmanship warranty terms

**Imagery**
- [ ] Real install photos, once the first jobs are complete
- [ ] Crew/team photo
- [ ] Decision on stock imagery for launch, given the 4.3 restriction

---

## 9. Phase 2 - Full site

**Pages:** Home, About, Products, Contact.

- **Home** - hero with positioning; why-us value props; plain-English process
  walkthrough (assessment, proposal, install, switch-on); call to action. No
  statistics block until there are real statistics.
- **About** - founding story; the four partners; service area; what customers can
  expect. This page carries the trust load for a company with no track record, so
  it deserves the most writing care.
- **Products** - Sol Roof lineup; a specification table populated only from the
  manufacturer sheet; what gets installed, scoped to what is actually offered.
- **Contact** - assessment request form; direct contact details; a "what to have
  handy" list (12 months of utility bills, roof age and material, known shading,
  battery interest).

**Shared:** sticky header with mobile nav, consistent footer, one stylesheet.

**Additions in this phase:** `sitemap.xml`, `robots.txt`, a 404 page,
`LocalBusiness` JSON-LD structured data (verified facts only), per-page canonical
URLs.

**On the duplicated header/footer:** with four static pages, repeating the markup
is correct - it keeps the zero-build-step promise. Keep them byte-identical across
pages. If the site ever exceeds roughly eight pages, revisit and introduce a
generator; below that threshold a build step costs more than it saves.

**Acceptance:** all four pages live; zero `.todo` markers; every internal link
resolves (verify with a crawler, not by eye); Lighthouse >= 95 across all four;
forms tested; proofread by a second person; every factual claim traceable to a
partner-supplied source.

---

## 10. Domain cutover - when ready

1. Check availability and register (`sunsofliberty.com` and close variants;
   consider defensively registering obvious typos).
2. Add a file named `CNAME` at the repo root containing only the bare domain.
3. At the registrar, create four apex `A` records pointing to GitHub's Pages IP
   addresses, and a `CNAME` for `www` pointing to `suns-of-liberty.github.io`.
   **Verify the current IPs against GitHub's Pages documentation at cutover time -
   they have changed historically.**
4. Repo Settings > Pages > enter the custom domain > wait for the DNS check >
   enable **Enforce HTTPS**.
5. Update canonical URLs, Open Graph URLs, and the sitemap to the new domain.
6. Set up matching business email on the domain.

---

## 11. Explicitly out of scope for v1

Listed so they are not silently smuggled in: a blog or resource library, a savings
or payback calculator, live chat, customer portal or project tracking, online
scheduling, e-commerce, CRM integration, multi-language support, and analytics
beyond a basic privacy-respecting pageview counter. Each is defensible later; none
belongs in a first launch by a company that has not yet completed its first install.

---

## 12. Sequencing summary

| # | Step | Owner | Blocked by |
|---|---|---|---|
| 1 | Repo + Pages + skeleton | Agent | done |
| 2 | Promote a second org Owner | Brandon | - |
| 3 | Invite partners with Write access | Brandon | - |
| 4 | Create Formspree form, verify delivery | Brandon | - |
| 5 | Brand system + holding page | Agent | 4 |
| 6 | **Decide cash/loan vs lease/PPA** | Partners | - |
| 7 | Gather content inventory (section 8) | Partners | - |
| 8 | Sol Roof spec sheet + brand-usage rules | Partners | dealer agreement |
| 9 | Full four-page site | Agent | 5, 6, 7, 8 |
| 10 | Proofread + claims review | Partners | 9 |
| 11 | Domain registration and cutover | Brandon + Agent | 10 |

Steps 6 through 8 are the true critical path. The code is the fast part.
