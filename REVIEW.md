# Review guide

Instructions for the AI reviewer (and for me when I review). Keep this short and
specific; every line should change what gets flagged.

## What a failure looks like here

This repo is the public skillrunner.dev landing page. GitHub Pages builds it from
`main` at `/`, so anything merged is live at https://skillrunner.dev immediately —
there is no staging copy and no CI to catch a mistake first.

- A change to `CNAME`, whose only content is `skillrunner.dev`. Edit or delete it
  and the custom domain stops serving this site, and the HTTPS certificate issued
  for skillrunner.dev / www.skillrunner.dev no longer has anything to cover.
- Deleting `.nojekyll`, which puts the page back through a Jekyll build it was
  never written for.
- A broken install command in the Install section of `index.html`: the
  `brew tap jbctechsolutions/tap` / `brew install skillrunner` lines and the
  `curl -sSL .../releases/latest/download/install.sh | bash` line are copy-pasted
  into a terminal by strangers. A typo in the tap name or the release URL points
  them at something that is not ours.
- A new third-party `<script>` or stylesheet. The page already loads Prism from
  cdnjs with no integrity attribute; adding more remote code (analytics, fonts,
  widgets) puts another origin in charge of what skillrunner.dev executes.
- A product claim on the page that the CLI does not deliver — the
  "cut API costs 70-90%" subtitle, the provider list (Ollama, Anthropic, OpenAI,
  OpenRouter, Groq), the Features cards, or the "MIT License" footer when
  jbctechsolutions/skillrunner says otherwise.
- Any form, email address, or field that collects a visitor's details. This is a
  static page with nowhere to send data and no privacy notice.
- Markup that breaks the page on a phone: the layout is one hand-written
  `<style>` block with a single `@media (max-width: 768px)` rule, so a changed
  class name or grid value is not caught by anything but looking at it.

## Always flag

- Secrets, tokens or personal data in code, logs, fixtures or docs.
- A new endpoint, action or page with no auth check where its neighbors have one.
- Changes to the High-risk paths below without a "How to revert" in the PR.
- A behavior change with no test, or a test that cannot fail.

## High-risk paths

Changes here are never "low risk", whatever the diff size.

- `CNAME`
- `.nojekyll`
- `index.html` — the Install section and the `<script>` / `<link rel=stylesheet>`
  tags specifically
- `.github/` — anything added here runs with repository credentials

## Skip

"Always flag" wins over this list: secrets and personal data get flagged even
in a skipped path.

- Generated and vendored files, lockfiles, build output.
- Formatting and naming nits inside the `<style>` block — there is no linter or
  formatter in this repo, so do not argue about whitespace or property order.
- Copy preferences (wording, emoji choice, feature ordering) unless the copy is
  wrong about the product.

## Output rules

- Start the summary with a count: "N important, N nits".
- Tag each finding Important, Nit, or Pre-existing.
- Every finding cites a file and line and says what breaks, not just what looks odd.
- At most 5 nits per review.
- Do not repeat a finding already posted on this PR.
- After three rounds, say so and ask me to reconsider the approach.
- After the first two passes, review only the new diff.
