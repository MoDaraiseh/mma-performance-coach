---
name: browser-qa
description: Run mma-performance-coach's Playwright browser suite (five viewports, isolated API on port 8123, disposable database, mocked AI) and regenerate the README screenshots, then review the results. Use after a UI, layout, styling or user-journey change, when the README screenshots are out of date, or when asked for browser or accessibility testing.
---

# Browser QA and screenshots

## Run the suite

```bash
cd frontend
npm run test:browser          # builds, type-checks the e2e code, runs every spec in frontend/e2e/
npm run test:browser:report   # open the last report
```

- It starts its own API on port **8123** with a disposable database under the ignored
  `.qa-runtime/`, clears provider keys, and refuses to reuse a server already on that port. It
  never uses `backend/mma.db`.
- Default browser is installed Microsoft Edge. Without Edge: `npx playwright install chromium`
  and `PW_CHANNEL=chromium` (PowerShell: `$env:PW_CHANNEL='chromium'`). A missing browser is a
  failed prerequisite, never a pass.
- Viewports: 1440, 1920, 768, 390 and 375 CSS pixels. Specs include automated accessibility
  checks (axe); they do not replace screen-reader or real-device testing, so do not claim that.
- Reports and traces can hold synthetic recovery credentials: keep `test-results*` and
  `playwright-report` uncommitted (they are git-ignored).

Report the pass/fail counts per viewport from the run, and the first failure with its spec and
step.

## README screenshots

`npm run screenshots` rebuilds `docs/images/*.png` from the built-in demo athlete (synthetic data)
on the same disposable server. Open every changed image and check it before committing: no
recovery token or personal data visible, text readable, and the README captions still true. Do not
edit images by hand.

Then run the `verify` skill.
