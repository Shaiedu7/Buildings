# Handoff package status

**Current package:** `Buildings-Resources-Handoff-2026-11-28-r2.zip` (revision 2, 28 November 2026). It replaces the earlier `…-validated.zip`, which had not actually been validated.

This page summarizes the package. The full detail is inside the ZIP. Start with `HANDOFF-START-HERE.md`, then read `KNOWN-ISSUES-AND-NEXT-STEPS.md` (every open problem, with cause and suggested fix) and `CHANGE-REPORT.md` (exact commands and results).

## Verified from a fresh extraction, with no private settings

| Check | Result |
|---|---|
| .NET restore and build (Release) | Pass, 0 warnings, 0 errors |
| .NET tests | 426 passed, 0 failed, 50 skipped (SQL, HTTP, browser and mail suites need resources that are not available) |
| Two tool projects outside the solution | Build |
| Frontend `npm ci` | **Blocked**: private package `@ced/dev` is not on the public registry |
| Frontend lint and tests (diagnostic copy without `@ced/dev`, Node 24 and 25) | Lint passes. 269–272 of 273 tests pass in serial runs. See below. |
| Secret and personal-data scan of the full contents | Nothing found |

## Problems found and fixed in revision 2 (package copy only, no behavior changes)

1. The .NET test project did not compile (xUnit1025). The earlier sanitization had made two test inputs identical.
2. Several target-guard tests contradicted themselves for the same reason. Each test's intent was restored with a distinct placeholder host.
3. Test fixtures and assertions had been renamed inconsistently. They were made consistent, without weakening any assertion.
4. Real-looking client names, project names, project numbers and a personal name remained in 17 test files. All were replaced with synthetic values.
5. There was no configuration reference. Added `CONFIGURATION-REFERENCE.md`, with placeholders only.
6. ZIP entries used Windows backslash paths. The ZIP was rebuilt with portable paths.

## Open issues (full detail and suggested fixes in `KNOWN-ISSUES-AND-NEXT-STEPS.md`)

- **`@ced/dev` unavailable.** It blocks the frontend install and build, and one test file. Fix: feed access, or a `npm pack` tarball supplied outside the repo.
- **Timing-dependent DataGrid tests.** They pass or fail from run to run on both Node 24 and 25, because their waits are fixed and short. Fix: more robust waits, with owner approval. Do not loosen assertions.
- **`scheduleSaving.test.tsx` fails every time.** The "start date after due date" message appears in two places: the live task-editor alert and the Save Draft page alert. **Needs an owner decision** on whether both are intended. The live alert also calls an invalid value "Missing for submission".
- **Placeholder guard host names in the package source** (`isolated-sql-host`) must not be committed back over the real repository.
- **Two tool projects are not in `Buildings.sln`**, so CI does not build them.
- **Not verifiable here:** SQL Server behavior and migrations, Entra sign-in, Graph email, BST/Unanet lookups, the deployed state.

## Open product decisions

Append-from-template, a Due-versus-Workplan-End rule, deferred reminders, the duplicate schedule message, and the future of `@ced/dev`.
