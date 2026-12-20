---
name: extract-backend-logic
description: >-
  Audits Angular codebases (including Nx and multi-app workspaces) to identify
  business logic, domain calculations, validation, authorization rules,
  secrets, client-supplied trust, and multi-API RxJS orchestration that belong
  in a backend service, using Principal Architect standards. Designs backend
  contracts and a safe rollout on request, and performs the migration only
  when explicitly asked. Use when asked to extract Angular frontend logic to
  backend, audit client-side business rules, migrate UI calculations or state
  machines to backend services, or design backend APIs from Angular code. Do
  not use for pure UI styling, CSS/template layout fixes, or isolated
  component refactors.
license: MIT
---

# Extract Angular Frontend Logic to Backend

Audits an Angular codebase (Angular 2+), isolates logic that violates
thin-client principles, designs backend service boundaries and contracts, and
guides safe migration. Document only behavior verifiable from source files or
terminal output. Never infer or assume.

## Operating Rules

- **Default mode is read-only audit (Phases 1-3).** Do not create or modify any
  file until the user confirms. Phases 4 and 5 run only when requested.
- **Whole-project scope by default:** When invoked on the whole workspace
  (e.g., `@workspace`, `@project`) or with no path, scan every Angular app and
  library in the workspace using targeted search patterns (see Phase 1) rather
  than asking the user to pick a subfolder. If the user names a path, scope to
  it.
- **Context-budget discipline:** Do not load whole component files or
  templates into context. Locate candidates with search first, then read only
  the relevant methods, selectors, effects, or template expressions and their
  immediate callers. List excluded paths in the report.
- **Budget exhaustion:** If you cannot cover every app or library, finish the
  ones you started, then list the rest under "Not Yet Audited". Never imply
  full coverage you did not achieve.
- **Server-side code is not a finding:** Skip code that already runs on the
  server (Angular SSR `server.ts`, server routes, any Node/BFF code in the
  workspace). Treat those as backend.
- **Non-interactive runs:** If you cannot ask questions (CLI automation, coding
  agent), state your assumptions and continue through the audit (Phases 1-3).
  Never start Phase 4 or 5 without an explicit request, even if you cannot
  ask.
- **Never invent line numbers.** Verify them against the actual file.
- **Secret safety:** Never echo raw secrets or tokens in output; mask them as
  `[REDACTED:<KEY_TYPE>]`.

## Workflow Checklist

Copy and track this checklist in your response:
- [ ] Phase 1: Workspace & Existing Contract Discovery
- [ ] Phase 2: Principal Architect Logic Audit
- [ ] Phase 3: Architectural Boundary Alignment
- [ ] Phase 4: Backend Contract & Rollout Spec (on request)
- [ ] Phase 5: Backend Scaffolding & Cutover (on explicit request)
- [ ] Phase 6: Final Validation Gate

---

## Phase 1: Workspace & Existing Contract Discovery

1. **Map the workspace:** Read `angular.json` (or `project.json` files in Nx),
   `nx.json`, root `package.json`, and `tsconfig.base.json` (path aliases such
   as `@org/shared`) to list every application and library, its source root,
   and its Angular version and style (NgModule vs. standalone, RxJS vs.
   signals, NgRx vs. service-based state). If the workspace is AngularJS 1.x
   or hybrid (`ngUpgrade`: `$http`, `$scope`, `.controller(`), say so in Audit
   Coverage and audit the AngularJS parts on a best-effort basis.
2. **Targeted sweep:** Across all source roots, locate and inspect:
   - **Data services:** classes using `HttpClient`, plus `HttpInterceptor` /
     functional interceptors, `APP_INITIALIZER` / `provideAppInitializer`.
   - **State:** NgRx (`createReducer`, `createEffect`, `createSelector`),
     NgRx SignalStore, Akita/NGXS, `BehaviorSubject` stores, and signals
     (`computed`, `effect`).
   - **Routing and access:** `*.routes.ts`, `*-routing.module.ts`,
     `CanActivate`/`CanActivateFn`, `CanMatch`, `CanDeactivate`,
     `Resolve`/`ResolveFn`, and route `data: { roles: ... }`.
   - **Forms:** `Validators`, custom `ValidatorFn` / `AsyncValidatorFn`,
     cross-field group validators.
   - **Templates:** external `*.html` files and inline `template:` strings
     using `*ngIf`, `*ngFor`, `@if`, `@for`, `[hidden]`, `[disabled]`, and
     pipes (`@Pipe`) containing business conditions or calculations.
   - **Config:** `environment*.ts`, `InjectionToken` constants, `constants/`,
     `config/`, `shared/` libraries.
   - **Client-held state:** `localStorage` / `sessionStorage` access, JWT
     decoding, and request payloads that carry computed or privileged values.
   Use the patterns in `references/search-patterns.md` to locate files before
   reading them.
3. **Check existing backend contracts:** Scan the workspace for OpenAPI/Swagger
   specs, generated API clients (e.g., `openapi-generator` output), `.proto`
   files, GraphQL schemas, or backend DTOs so you do not propose endpoints
   that already exist. If the backend is not in the workspace, note that and
   mark enforcement as `Unknown`.

## Phase 2: Principal Architect Logic Audit

Classify every candidate rule (`EXT-01`, `EXT-02`, ...) across the workspace.

### Extract to Backend

1. **Business & Financial Math:** Pricing, discounts, taxes, fees, eligibility
   thresholds, and domain formulas in components, services, selectors, or
   pipes. Flag JS `number` currency arithmetic that needs server-side
   `BigDecimal` or integer minor-unit precision. A custom pipe that computes
   a business value (not just formats it) is a finding.
2. **Authorization & Policy Enforcement:** Role, plan, or ownership checks in
   guards, resolvers, interceptors, services, or templates
   (`*ngIf="user.role === 'ADMIN'"`), and client-side filtering of sensitive
   API arrays.
   - Hiding a control or guarding a route is acceptable UX if the server also
     enforces the rule.
   - Report it only when the client is the sole enforcement.
3. **Business-Rule Validation:** Custom `ValidatorFn` / `AsyncValidatorFn` or
   group validators with domain rules and no server-side equivalent. Format
   checks (required, email, length) are fine. Cross-field business invariants
   are not.
4. **Workflow & Data Orchestration:** RxJS chains where one API result feeds
   the next (`switchMap`, `concatMap`, `mergeMap`), `forkJoin` /
   `combineLatest` joins across API responses, NgRx effects or signal
   `effect()` blocks that sequence multiple calls, and implicit state machines
   deriving domain status.
5. **Hardcoded Domain Config:** Rate tables, thresholds, tier maps, or
   constants in components, services, `InjectionToken`s, or NgRx reducers.
6. **Secrets & Keys in the Bundle:** Keys, tokens, or private URLs in
   `environment*.ts`, constants, or code. Everything in an Angular bundle is
   public. Judge by what the key can do, not by its name: public identifiers
   and restricted browser keys (e.g., Firebase web config, referrer-restricted
   Maps keys) are not findings.
7. **Cross-Client Duplication:** The same rule implemented in separate Angular
   apps, a shared lib and a mobile client, or duplicated across modules.
8. **Client-Supplied Trust & Client-Held State:** Computed or privileged
   values the client sends for the server to accept (`total`, `price`,
   `discount`, `role`, `userId`, `status` in request bodies); roles, plans,
   or entitlements read from `localStorage`/`sessionStorage` or decoded from
   a JWT in the client (`jwtDecode`, `atob`) and used for decisions; business
   state (cart totals, workflow status) persisted only client-side. Default
   risk is High, since the server must recompute or verify.

### Retain on Frontend

- Pure presentation state (dialogs, tabs, spinners, form dirty/touched flags,
  signals used only for view state).
- Display formatting pipes (dates, number formatting, masks) with no business
  meaning.
- Local sorting/filtering of small, already-paginated views (default threshold
  ~100 items, tunable).
- Format-only validators and validators that merely mirror a server rule.
- Route guards used purely for UX redirect where the API enforces the same
  rule.

### Assign Target Tier

- **Core Domain Service:** Enforces invariants, mutates DB/ledger state, handles
  money/auth, or serves multiple clients.
- **BFF / API Gateway:** Composes RxJS/API waterfalls or shapes heavy DTOs for
  the client.
- **Shared Schema:** Structural rules shared via JSON Schema / OpenAPI /
  Protobuf.
- **Config Service:** Rate tables, thresholds, and flags that change without a
  client release.

### Risk Rubric

- **High:** Tamperable by a user, or financial/security/compliance impact.
- **Medium:** Multi-client drift, consistency or concurrency issues, chatty API
  waterfalls.
- **Low:** Performance or cleanliness gains with no trust impact.

### Verification Requirement

Re-open each cited file and confirm line ranges before writing the report. Use
the symbol (class and method, selector, effect, validator, or pipe name) as
the primary reference, and mark any line range you could not confirm as
`Unverified`.

## Phase 3: Architectural Boundary Alignment

Present the Summary Table sorted by risk (High first), with a Module column
for grouping. Give full Detailed Findings for all High items and up to 15
Medium items. For remaining Medium/Low items, give counts per module and offer
to expand on request. Follow with **Top 5 Moves** across the workspace. Then
ask concise, numbered questions for any unresolved decision:

- Target service ownership and protocol (REST vs. gRPC).
- Precision, idempotency (`Idempotency-Key`), and optimistic concurrency
  (`version`) requirements.
- Backward-compatibility window for older web/mobile clients.

**Stop after the report and questions.** Wait for confirmation before
Phase 4. If you cannot ask, list your assumptions in the report and end there.
If the user asked for an audit only, the work ends here.

## Phase 4: Backend Contract & Rollout Spec (on request)

After the user confirms, write `docs/backend-extraction/CONTRACT_SPECS.md`
containing:

- **Endpoint / RPC Signature:** Method, path, auth policy, idempotency headers.
- **Request & Response Schemas:** Exact decimal/integer types for monetary
  values. Note the TypeScript interface or generated client the Angular app
  would consume.
- **Domain Error Taxonomy:** HTTP/gRPC status codes plus machine-readable error
  codes the Angular app can map to form control errors
  (`setErrors({ code })`).
- **Strangler-Fig Rollout Plan:** Dark-launch shadow comparison, then
  feature-flagged cutover, then client code deletion.

## Phase 5: Backend Scaffolding & Cutover (only on explicit request)

Run only if the user explicitly asks for implementation.

1. Scaffold backend DTOs, controller/handler, and domain service layer. Read
   the `*.spec.ts` files covering the logic being moved and port their cases
   (plus any edge cases found in the code) as backend unit tests.
2. Update the Angular data service to call the new endpoint behind a feature
   flag, replacing the client logic (service method, selector, validator, or
   pipe) only after shadow comparison passes. Keep the existing Jasmine/Jest
   specs for the old logic until deletion.

## Phase 6: Final Validation Gate

Verify before concluding:
- [ ] Every finding cites a file path and symbol, with verified line numbers or
      an `Unverified` mark.
- [ ] Every finding with a target tier (Core, BFF, Shared Schema, Config) has a
      matching entry in `CONTRACT_SPECS.md` (if Phase 4 ran) with error codes
      (where applicable) and rollout steps.
- [ ] No secrets, tokens, or real `.env`/`environment*.ts` values appear in
      generated files or in your report (mask them as `[REDACTED:<KEY_TYPE>]`).
- [ ] Secrets found in the bundle are flagged for rotation, since anything
      shipped to a client must be treated as compromised.

---

## Output Format

### Audit Coverage
- **Angular Apps / Libraries Scanned:** Project names and source roots, with
  Angular version and state-management style.
- **Excluded Paths:** `node_modules`, `dist`, `.angular`, `.nx`, `coverage`,
  `e2e/`, `cypress/`, `*.spec.ts`, `*.stories.*`, `*.mock.ts`, `__mocks__`,
  `*.d.ts`, generated API clients.
- **Not Yet Audited:** Apps/libraries skipped due to budget or access limits.

### Summary Table (sorted by risk)

`Module` is the feature folder or library name (e.g., `checkout`,
`libs/billing`).

| ID | Module | File & Symbol | Lines (verified) | Category | Server-enforced? | Target Tier | Risk |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `EXT-01` | Checkout | `src/app/checkout/pricing.service.ts#calculateTotal` | `L14-L39` | Business Math | No | Core Domain Service | High |

`Server-enforced?` is `Yes` / `No` / `Unknown`. Use `Unknown` when the backend
is not available to check.

### Detailed Findings

For each ID:
- **Current Behavior:** Exact logic and the services, state, or API calls it
  depends on.
- **Failure Mode Today:** Security bypass, multi-client drift, chained HTTP
  calls, or race condition.
- **Target Responsibility:** What moves to the backend vs. what stays in the
  Angular app.

### Top 5 Moves

A short ranked list of the changes across the workspace with the greatest risk
reduction.

### No Findings

If nothing qualifies, say "No findings" and list the apps, libraries, and
categories checked, plus any limits (e.g., backend not in workspace).