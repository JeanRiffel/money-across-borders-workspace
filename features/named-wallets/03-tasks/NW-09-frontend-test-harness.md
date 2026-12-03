# NW-09: Frontend test harness

| | |
|---|---|
| **Spec** | [SPEC-T5](../02-specs/specifications.md#spec-t5-frontend-test-harness) |
| **Repo** | `money-across-borders-web` |
| **Depends on** | – |
| **Status** | VERIFY |

## Goal

Give the frontend a test runner, so NW-10 and NW-11 can follow the RED → GREEN flow. Today the repo
has no test files and no `test` script (`package.json` has only `dev`, `build`, `start`, `lint`).

**No RED step:** this task is tooling, with no behavior to test first. Claude implements it (GREEN)
and Codex verifies it.

## Acceptance criteria

1. A test runner suited to Next.js 16.3.5. Read the bundled guide first, per the repo's
   `AGENTS.md`: `node_modules/next/dist/docs/` has testing guides for Vitest and Jest. Prefer
   Vitest + React Testing Library + jsdom unless the guide says otherwise.
2. `npm test` runs once and exits (no watch mode by default) and passes.
3. First tests, describing **current** behavior:
   - `openWalletSchema` (`lib/schemas/wallet.ts`): valid input; invalid account id; unsupported
     currency; negative balance; string balance coerced to a number.
   - `OpenWalletForm` (`components/forms/open-wallet-form.tsx`): invalid input shows an inline
     error and sends no request; valid input POSTs to `/api/wallets` (fetch mocked) and shows the
     success card.
4. The repo's README or `AGENTS.md` explains how to run the tests.
5. `npm run lint` and `npm run build` still pass.

## Out of scope

- End-to-end browser tests.
- The name field (NW-10 changes these tests).

## TDD log

### RED

Skipped: tooling task.

### GREEN (Claude)

- Summary: Added Vitest 4 + React Testing Library + jsdom, following Next's bundled guide
  (`node_modules/next/dist/docs/01-app/02-guides/testing/vitest.md`), and an `npm test` script that
  runs once and exits. Wrote the first 7 tests, which describe current behavior of `openWalletSchema`
  and `OpenWalletForm`, and documented the commands in the frontend README. All checks pass; the
  task is ready for VERIFY.
- Date: 2026-10-16.
- Branch (`money-across-borders-web`): `feat/nw-09-frontend-test-harness`; changes uncommitted.
- Test integrity (new test files, hashes for VERIFY):
  - `__tests__/lib/schemas/wallet.test.ts`:
    `eabd4ee84b2c7b255dec18290b3f4b85f1b4ddc80aeb249dd8a62e38de5277da`
  - `__tests__/components/forms/open-wallet-form.test.tsx`:
    `2695addfe9595474f12f316f4de592fde00fd71609918b5c16ddd294902bebcb`
- Files created or changed:
  - `package.json`: `"test": "vitest run"`; dev dependencies `vitest@^4.1.12`, `vite@^7.3.7`,
    `@vitejs/plugin-react@^5.2.0`, `vite-tsconfig-paths@^6.1.1`, `jsdom@^29.1.1`,
    `@testing-library/react@^16.3.3`, `@testing-library/dom@^10.4.2`.
  - `package-lock.json`: the new packages, plus some deduplication of existing entries by npm 11
    (no direct dependency version changed).
  - `vitest.config.mts`: jsdom environment, `@/` paths from `tsconfig.json`, React plugin, setup file.
  - `vitest.setup.ts`: `cleanup()` after each test (RTL can't register it itself without Vitest globals).
  - `__tests__/lib/schemas/wallet.test.ts`: criterion 3, schema: valid input; non-UUID account id
    (message `Must be a valid account ID`); unsupported currency (`JPY`); negative balance;
    `"1500"` coerced to `1500`.
  - `__tests__/components/forms/open-wallet-form.test.tsx`: criterion 3, form: invalid account id
    shows the inline error and `fetch` is never called; valid input POSTs the parsed values as JSON to
    `/api/wallets` (fetch stubbed with `vi.stubGlobal`) and shows the success card with the returned
    wallet id. `next/navigation` is mocked.
  - `README.md` (frontend): `npm test` under Commands and a new Tests section (criterion 4). The
    Next-managed `AGENTS.md` block was left untouched.
- Commands and results:
  - `npm test`: exit 0, 2 files, 7 tests passed.
  - `npx vitest run __tests__/lib`: exit 0, 5 tests (checks the README's path-filter example).
  - `npm run lint`: exit 0, 0 errors, 2 warnings (`react-hooks/incompatible-library` on `watch()` in
    `open-wallet-form.tsx` and `send-remittance-form.tsx`), both in code this task didn't change.
  - `npm run build`: exit 0. The build's type check covers `__tests__/` and `vitest.config.mts`
    (`tsconfig.json` includes `**/*.ts`, `**/*.tsx`, `**/*.mts`).
  - Format check: the frontend has no formatter or format script, so there is nothing to run.
- Findings, blockers or limitations:
  - The system `npm` (9.2.0, `/usr/bin/npm`) and `npm@10` both crash with
    `Cannot read properties of null (reading 'edgesOut')` (an arborist bug resolving vitest's optional
    `jsdom` peer). `npx npm@11 install` works and is what produced the lockfile.
  - `vitest@5` needs `@types/node` ≥ 22 (the repo pins `^20`) and `@vitejs/plugin-react@6` pulls in a
    Babel 8 peer that conflicts with `shadcn`'s Babel 7. Rather than change existing dependencies,
    the harness uses `vitest@4` and `@vitejs/plugin-react@5`; `vite@^7` is listed explicitly because
    it is a peer of both. Upgrading is a separate task.
- Next: VERIFY, by Codex (REFACTOR logged below).
- For the next agent: run `npm test`, `npm run lint`, `npm run build` in `money-across-borders-web`.
  If you need to reinstall, use `npx -y npm@11 ci` (see the npm bug above). NW-10 will change the
  form test and the schema test when the name field lands; that's expected and is its RED.

### REFACTOR (Claude)

- Summary: No refactoring needed: GREEN touched no production code; the new config and setup files
  are the guide's minimum plus one cleanup hook, and the tests follow one arrange/act/assert shape.
- Date: 2026-10-16.
- Commands and results: `npm test` exit 0 (7 passed), `npm run lint` exit 0 (same 2 warnings),
  `npm run build` exit 0; test hashes unchanged from GREEN.
- Next: VERIFY, by Codex.

### VERIFY (Codex)

- Date:
- Result (pass / findings):
