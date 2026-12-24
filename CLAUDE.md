# skillrunner.dev

Static landing page for Skillrunner, served by GitHub Pages from `main` at `/`
(legacy build, custom domain `skillrunner.dev`, HTTPS enforced). The whole site
is `index.html` plus `CNAME` and `.nojekyll` — no build step, no dependencies.

## Checks (run before opening a PR)

Show the output in the PR under Testing.

- Install: none — no package manager in this repo
- Lint: none — no linter or formatter is configured, and there is no CI
- Types: none
- Tests: none
- Build: none — GitHub Pages serves `index.html` as-is (`.nojekyll` disables the
  Jekyll build)
- Instead, open the page locally and look at it: `open index.html`, check the
  mobile layout at 375px wide, and attach a screenshot for any visual change
- If `CNAME` changed: its only content must be the domain `skillrunner.dev`
  (`cat CNAME`), and the Pages config must still agree
  (`gh api repos/jbctechsolutions/skillrunner.dev/pages`)

Repeated review comments get fixed at the source: add the rule here, to a
skill, or to a lint rule, instead of fixing the same thing PR after PR.
See REVIEW.md for what the reviewer flags and which paths are high risk.
