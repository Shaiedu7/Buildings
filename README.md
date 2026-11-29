# Buildings

## Receiving agent: start here

The handoff package has been prepared and reviewed. Read in this order:

1. **[HANDOFF-STATUS.md](HANDOFF-STATUS.md)** (this repo): a one-page summary of the review. It covers what was verified, what was fixed, every open issue, and the decisions still needed from the owner.
2. **`Buildings-Resources-Handoff-2026-11-28-r2.zip`** (this repo): the package itself. Extract it outside this repo, then read these files inside it, in order:
   - `HANDOFF-START-HERE.md`: purpose, snapshot (branch `Develop`, base `191d522`), boundaries and first task.
   - `AGENTS.md`: working rules and **the report you must produce when you finish**.
   - `KNOWN-ISSUES-AND-NEXT-STEPS.md`: each open problem with its cause, suggested fix, and whether it needs an owner decision.
   - `CHANGE-REPORT.md`: what the review found and fixed ("Revision 2 corrections"), the exact commands and results (including Node 24 vs 25), and the security scan.
   - `PRODUCT-WORKFLOWS.md`, `ARCHITECTURE-CODE-MAP.md`, `CONFIGURATION-REFERENCE.md`, `OFFLINE-TESTING.md`, `TEST-MATRIX.md`: product rules, code map, settings (placeholders only), setup and the test plan.

Key points before you touch anything:
- You have no access to the real databases, internal services or the private `@ced/dev` npm package. A connection or install failure here does not mean production is broken.
- Do not start the API: in Development it runs migrations and background workers by default.
- Placeholder SQL host names (`isolated-sql-host`) in the package's target-guard code must not be committed back over the real repository.
- Do not settle open product decisions yourself. They are listed in HANDOFF-STATUS.md.

The rest of this README is the original brief used to prepare the package.

---

## Original handoff brief

Prepare a complete, secure handoff package for another coding agent that will work with this application through GitHub and VS Code. The receiving agent will not have access to our databases, internal network, populated settings, or credentials.

Your task is to inspect the project, document its actual behavior, and create a compact ZIP containing everything necessary to understand, modify, run, and test it in an isolated environment. Do not make unrelated application changes while preparing the handoff.

1. Inspect and reconcile the current project

Read applicable AGENTS.md instructions and project documentation first. Inspect Git status, tracked changes, untracked files, migrations, and current source before packaging.

Preserve existing uncommitted work. Clearly identify the branch, base commit, and any included changes that have not been committed. Do not commit, push, deploy, or alter databases unless already authorized.

Treat older reports and transcripts as evidence. Compare them with the current implementation and flag contradictions. Distinguish:
- Confirmed requirements.
- Implemented functionality.
- Partially implemented or broken functionality.
- Proposed features and unresolved decisions.
- Locally tested, deployed, user-confirmed, and still-unverified behavior.
Do not present an assumption as a confirmed requirement.

2. Explain the application’s purpose and workflows

Start the handoff with enough background for an agent unfamiliar with the project:
- What problem the application solves and why it was created.
- Who uses it and what each role is allowed to do.
- Important terminology, business rules, and external dependencies.
- The main workflows from initial entry through completion.
- How modules interact and which records or state they share.
For every feature/module, explain its purpose, expected behavior, inputs, outputs, permissions, validation rules, persistence, and known limitations. Include failure, cancellation, retry, reopening, and recovery behavior where applicable.

Document what users expect to happen—not just which buttons and files exist.

3. Trace behavior through every relevant layer

Create a feature-to-code map showing the implementation path:

Screen/component → frontend state and API call → route/controller → service/handler → validation and authorization → persistence → external dependency → response and UI update.

Identify the relevant files and explain:
- Data models, relationships, constraints, migrations, and ownership boundaries.
- Authentication, identity matching, role checks, and record-level permissions.
- Frontend caches, invalidation, saved preferences, and draft handling.
- Background jobs, notifications, email, file storage, and integrations.
- Transactions, concurrency checks, retry identity, and duplicate prevention.
- Error handling, logging, and recovery.
Adapt this map to the project’s actual architecture. Do not introduce a framework rewrite.

4. Remove sensitive and unnecessary material

The ZIP and GitHub-safe source must contain no secrets or confidential operational data.

Exclude:
- Populated appsettings files, private .env files, connection strings, database credentials, API keys, tokens, certificates, and private keys.
- Database files, backups, exports, production records, and real user data.
- Logs, screenshots, attachments, or test recordings containing sensitive information.
- .git, dependency folders such as node_modules, build outputs, caches, temporary files, and unrelated reference repositories.
Do not include sensitive values in documentation, fixtures, scripts, reports, or command examples. Never print credentials while inspecting configuration.

Provide a sanitized configuration reference with placeholder values and explain which settings are required, optional, or disabled. Follow the repository’s rules for configuration filenames and locations.

Inspect the actual final ZIP contents, including nested archives and generated artifacts, for secrets. Do not rely only on .gitignore or filename exclusions. Report what was checked without exposing sensitive matches.

5. Provide a working environment without internal database access

Explicitly tell the receiving agent:
You cannot access the real databases or internal services. A connection failure here does not prove that the application’s deployed configuration is broken. Do not invent credentials, weaken authentication, bypass security controls, or change shared settings to make tests pass.

Provide a reproducible isolated test environment using the project’s supported tooling. Include:
- Required runtime/package versions and exact setup commands.
- A clean dependency installation procedure.
- Safe local configuration instructions.
- Isolated database creation and migrations where supported.
- Synthetic fixtures covering relevant roles, relationships, statuses, and workflows.
- Fake or captured implementations of unavailable integrations.
- Email capture with external delivery disabled.
- Reset and cleanup instructions scoped to disposable test resources.
Fixtures must never enter normal application storage. Do not create new runtime settings files if project instructions prohibit them.

Document differences between the local test database and the production database provider. Identify behavior that must later be checked against the real provider, including migrations, SQL translation, constraints, collation, transactions, and concurrency.

Ensure the packaged project can run independently of files outside the ZIP. If a dependency cannot be included or replaced safely, describe the blocker precisely.

6. Create a critical test and validation plan

Inventory every module and assign concrete test cases to it. Include expected results, relevant roles, data setup, affected layers, and whether the case can run offline.

Cover:
- Normal workflows and persistence after reload.
- Required fields, invalid values, boundary dates, empty states, and large datasets.
- Authorization through both UI and direct API requests.
- Cross-module updates, cache refreshes, counts, filters, and navigation.
- Unsaved drafts, cancellation, refresh, back navigation, and failed saves.
- Multiple users editing the same record and related records.
- Stale versions, double clicks, repeated requests, duplicate jobs, and uncertain save outcomes.
- Partial failures, atomic rollback, timeouts, unavailable dependencies, and recovery.
- Date/time zones and daylight saving behavior where relevant.
- Assignment changes, deactivated users, changed deadlines, completion, reopening, and deletion.
- Notification recipients, read state, preferences, reminder cancellation, retries, and deduplication.
- Pagination, sorting, grouping, accessibility, keyboard controls, and narrow layouts where relevant.
Use unit, integration, API, and browser tests where each provides meaningful evidence. Test the real application path with isolated persistence for important workflows; mocked frontend responses alone do not establish end-to-end correctness.

For a reported bug, require a test or reproducible scenario that fails before the fix and passes afterward. Add regression coverage for connected modules. Avoid tests that simply mirror the implementation or weaken assertions to obtain passing results.

Treat a heavily used, multiuser deployment as the target. Look specifically for race conditions, lost updates, N+1 queries, unbounded data loading, resource leaks, inconsistent permissions, duplicate delivery, and failure paths that leave users stuck.

7. Package the handoff clearly

Include a concise entry point such as HANDOFF-START-HERE.md, plus focused documents covering:
- Product purpose, roles, business rules, and workflows.
- Current requirements and feature status.
- Architecture and feature-to-code map.
- Safe setup and offline testing instructions.
- Test matrix and actual validation results.
- Known issues, open decisions, deployment checks, and next priorities.
- Instructions for the receiving agent.
Include the relevant source, project files, dependency lockfiles, migrations, tests, safe fixtures, and required non-sensitive assets. Keep the package compact without removing code needed to build or verify the application.

Run the documented setup and relevant checks from a fresh extraction, with private settings absent. Record exact outcomes, failures, and blockers. Do not claim the package is validated merely because the original working directory builds.

8. Give the receiving agent these working instructions

Before editing, read the handoff and applicable repository instructions, inspect Git status, and confirm the current feature status.

Preserve existing architecture, business rules, data boundaries, and unrelated work. Make focused changes and inspect their impact across modules.

Do not silently decide unresolved product questions, remove existing functionality, disable validation, bypass permissions, or suppress errors to make the application appear functional.

Use the isolated environment for testing. Never send real email, write to external systems, use production data, deploy, or change access permissions without explicit authorization.

After completing its work, the receiving agent must produce a report containing:
- Each change or fix and the user-visible problem it addresses.
- Why that approach was chosen.
- Files, layers, and modules affected.
- Schema or configuration changes and any migration requirements.
- Tests performed, commands used, and actual results.
- Before/after reproduction evidence for fixes.
- Edge cases and cross-module regressions checked.
- Remaining issues, limitations, assumptions, and risks.
- Checks requiring real databases, internal identity, integrations, or deployment access.
The report must distinguish implemented, verified locally, and unverified in the live environment. It must be understandable to someone who has not read the conversation.

Finally, provide the ZIP, its filename and size, a brief contents summary, and the recommended first task for the receiving agent.
