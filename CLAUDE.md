# lexipower-support

Public support, privacy and terms pages for **LexiPower**, a CosmoCrew app.
Three static HTML files, no build step, all sharing `_style.css`.

Deployed by **GitHub Pages** from `main` at the repo root, served at
<https://cosmocrew.dev/lexipower-support/>. That URL is registered as the
**Support URL** on App Store Connect, so it is a surface reviewers and vendors
actually land on. Note it is *not* `lexipower.app` — that domain serves the
Flutter web app from `WordPower-app` on Firebase Hosting.

## Hard rules

- **Every page carries the Luvita attribution line, verbatim.** In the footer of
  all three pages:

  ```html
  © 2026 CosmoCrew — a brand of <a href="https://luvita.tr/">Luvita Teknoloji Ltd. Şti.</a>
  ```

  The wording is ratified in [ADR 0001: Public brand attribution](https://github.com/AnunnakiCosmoCrew/luvita-docs/blob/main/adr/0001-public-brand-attribution.md).
  Do not re-derive it, reword it, or shorten it. A new page ships with the line,
  not as a later fix.
- **`Luvita Teknoloji Ltd. Şti.` is the link text**, target `https://luvita.tr/`.
  A bare `luvita.tr` link next to the sentence does not satisfy the ADR — that is
  exactly the form a Google for Startups reviewer looked at and reported finding
  no company (case #00302760).
- **Link to luvita.tr directly, never via cosmocrew.dev.** One hop is not enough;
  the observed failure was a reviewer going no further than the page they landed on.
- **Short form of the name only.** Never the full registered trade name — it
  contains "Enerji", and spreading it across software surfaces undoes the
  software-only positioning that `luvita-web/adr/0003` protects.
- **Keep the CosmoCrew brand.** `© CosmoCrew` leads and the clause is appended.
  Do not rebrand these pages to Luvita — the defect ADR 0001 fixes is missing
  attribution, not wrong attribution.
- **The copyright holder is the company, never a person and never a brand.** These
  pages previously read `© 2026 Mert Ertugrul · LexiPower`; do not reintroduce a
  personal name or a bare brand as the holder anywhere, including legal prose.

## Enforcement

`.githooks/pre-push` greps all three pages for the attribution line and fails the
push if any is missing it. Enable it once per clone or worktree:

```bash
git config core.hooksPath .githooks
```

Per ADR 0001 this is deliberately a hook and a rule here, not a CI workflow — a
one-line string per site does not justify a workflow to guard it.

## Accessibility

Per [ADR 0011](https://github.com/AnunnakiCosmoCrew/luvita-docs/blob/main/adr/0011-front-end-platform-and-accessibility-baseline.md) §5.1
this repo follows the first row of the table: **WCAG 2.2 Level AA** for anything
rendered in a browser. Every page keeps `lang` on `<html>`, a skip link to
`<main id="main">`, all content inside landmarks, and the global `:focus-visible`
style in `_style.css`. Colours come from the variables in `_style.css` only; there
is no inline `<style>` any more.

- **Automated check:** `.github/a11y/axe-check.mjs` runs axe-core (WCAG 2.0/2.1/2.2
  A and AA tags plus axe's best-practice rules, which is where a missing `<main>`
  is caught) on every `*.html` in the repo root, in the `build` job of `ci.yml`.
  Any violation fails the job. Exceptions go in `.github/a11y/allowlist.json` as
  `{page, rule, reason}`; an entry with no reason, or one that no longer matches a
  violation, also fails. Review the list in every PR that grows it.
- **Run it locally:**

  ```bash
  cd ~/Projects/lexipower-support
  mkdir -p /tmp/a11y && npm install --prefix /tmp/a11y puppeteer@24 axe-core@4.11.4
  NODE_PATH=/tmp/a11y/node_modules node .github/a11y/axe-check.mjs
  ```

- **Manual pass:** keyboard-only walk of the three pages (Tab shows the skip link
  first; focus is visible everywhere) plus VoiceOver landmarks rotor. Last pass:
  **not yet done** (the founder or a reviewer records the date here after the first
  one). Automation finds roughly half of the issues, so this stays a per-release step.
- **Required check:** `build` must be listed under the `main-protection` ruleset's
  required checks (ADR 0011 §5.3).

## Production does not depend on a local machine

The founder's rule for every Luvita repository (2026-12-12): production is as independent of any
local environment as it can be. It is the Twelve-Factor App approach (all twelve factors, listed at
the end of this section) plus infrastructure as code.

Apply each point where it fits this repository. A static site, a library or an app that runs on
the user's own device has no live server, but its build and release still come from CI. Where a
point clashes with an older rule in this file, this section states the goal and the older rule
states today's setup: work towards the goal and don't break today's setup.

- Nothing that runs live needs the founder's Mac, an agent's workspace, or a file that only one
  machine holds.
- Build, test and deploy from the repository through CI (GitHub Actions). A deploy by hand from a
  laptop is the emergency path only, and each use is written down in the release's issue.
- Build once (a container image, or the stack's own artifact) and run that same build in every
  environment. Environments differ only in settings, never in code paths.
- Settings and secrets come from the environment and the hosting platform's secret store (Azure
  Key Vault on Azure, Secret Manager on Google Cloud, the platform's own secrets elsewhere), never
  from a file on one machine. Nothing secret is committed or logged.
- Cloud resources are created and changed from code kept in the repository (Bicep, Terraform or a
  script that is safe to run twice), not by hand in the portal. A step that still has to be done by
  hand is written down in the repository.
- Local development stays easy and is a copy of production for development, never a part of it.
- Where this repository still needs the founder's Mac today (a scheduled job, a token, a deploy by
  hand), that is a known gap, not the model: keep it working, add nothing new that needs it, and
  move it to CI when work touches it.
- A pull request that adds a step only one machine can do (a deploy or release by hand, a setting
  or secret in a local file, a path on one machine, a scheduled job on the Mac) says why in its
  body. The review treats a missing reason as a finding.

### The twelve factors here

All twelve Twelve-Factor rules, one line each for this repository. Where a line above already
says it, the list points there. These are static pages on GitHub Pages with no server of their
own, so the server factors say what holds here instead.

1. **Codebase:** this repository is the one codebase of the LexiPower support, privacy and terms
   pages; the app lives in `WordPower-app`. Code shared with another repository is vendored with
   its source named, as `.github/scripts/brand-check.py` is (from `project-templates`).
2. **Dependencies:** the pages need no build; the CI checks install their tools in
   `.github/workflows/ci.yml` on Node 24: `axe-core@4.11.4` exactly, `puppeteer` to major 24 only,
   and the brand check uses the runner's unpinned `python3` (both known gaps). Nothing is assumed
   from the Mac.
3. **Config:** the pages have no settings or secrets; the brand rules CI checks are in
   `brand-rules.json`.
4. **Backing services:** none; the pages are self-contained HTML and `_style.css`.
5. **Build, release, run:** no build step: a merge to `main` is the release, and GitHub Pages
   serves that commit's files as they are (above). Nothing is changed by hand where it runs.
6. **Processes:** not a server here: the pages are static files and keep no state.
7. **Port binding:** not a server here: GitHub Pages serves the pages at
   `https://cosmocrew.dev/lexipower-support/`.
8. **Concurrency:** not a server here: GitHub Pages carries the load.
9. **Disposability:** not a server here: every page is a static file, so any Pages server can
   serve it at any time.
10. **Dev/prod parity:** a local run serves the same files from the repository root that Pages
    serves, and the accessibility check runs the same script, `.github/a11y/axe-check.mjs`, with
    the same package versions locally and in CI (see "Accessibility").
11. **Logs:** not a server here: the pages keep no logs, and each check's output is in its Actions
    run.
12. **Admin processes:** one-off tasks (a new page, an accessibility exception in
    `.github/a11y/allowlist.json`) are commits through a pull request and CI, never an edit on the
    live site.
