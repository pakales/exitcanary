# HANDOFF

## 2026-11-28 12:13 · claude · deps/security-updates-2026-11 · temporary fresh clone
- Done: cleared the high and critical production dependency advisories, including the Next.js remote code execution advisories. `next` 16.4.6, `react` and `react-dom` 19.3.1, `eslint-config-next` 16.4.6, `zod` within its range; pnpm overrides `postcss` 8.5.34, `sharp` 0.35.5 and `browserslist` 4.28.9. No source code changed.
- Validated: `pnpm install --frozen-lockfile` and `pnpm verify` pass locally (88 vitest tests, 5 preflight and 7 smoke tests, production build, audit at high level). `next start` serves `/` with 200 and the expected title.
- Open / next: the live demo at exitcanary.vercel.app still runs the old Next.js until it is redeployed from this change.
- Risk: the production deployment was not touched. Redeploy after merging, then check the public demo.
