---
name: extract-backend-logic
description: >-
  Audits frontend codebases (including full-workspace scans) to identify
  business logic, domain calculations, validation, authorization rules,
  secrets, and multi-API orchestration that belong in a backend service, using
  Principal Architect standards. Designs backend contracts and a safe rollout
  on request, and performs the migration only when explicitly asked. Use when
  asked to extract frontend logic to backend, audit client-side business rules,
  migrate UI calculations or state machines to backend services, or design
  backend APIs from frontend code. Do not use for pure UI styling, CSS/DOM
  fixes, or isolated frontend component refactors.
license: MIT
---

# Extract Frontend Logic to Backend

Audits a frontend codebase, isolates logic that violates thin-client principles,
designs backend service boundaries and contracts, and guides safe migration.
Document only behavior verifiable from source files or terminal output. Never
infer or assume.

## Operating Rules

- **Default mode is read-only audit (Phases 1-3).** Do not create or modify any
  file until the user confirms. Phases 4 and 5 run only when requested.
- **Whole-project scope by default:** When invoked on the whole workspace
  (e.g., `@workspace`, `@project`) or with no path, scan the entire frontend
  codebase at once using targeted search/glob patterns (see Phase 1) rather
  than asking the user to pick a subfolder. If the user names a specific path,
  scope to that path.
- **Context-budget discipline on full-repo scans:** Do not dump entire UI
  template/JSX files into context. Use file search and regex/symbol search to
  locate logic-bearing files first, then read only candidate functions and
  their immediate callers. List excluded directories (e.g., `node_modules`,
  `dist`, `build`, `__tests__`, `*.stories.*`) in the report.
- **Budget exhaustion:** If you cannot cover every module, finish the ones you
  started, then list the rest under "Not Yet Audited". Never imply full
  coverage you did not achieve.
- **Server-side code is not a finding:** Skip code that already runs on the
  server (Next.js route handlers/server actions, SSR loaders, Nuxt server
  routes, tRPC routers). Treat those as backend.
- **Non-interactive runs:** If you cannot ask questions (CLI automation, coding
  agent), state your assumptions explicitly and continue.
- **Never invent line numbers.** Verify them against the actual file (see
  Phase 2).
- **Secret safety:** Never echo raw secrets or tokens in output; mask them as
  `[REDACTED:<KEY_TYPE>]`.

## Workflow Checklist

Copy and track this checklist in your response:
- [ ] Phase 1: Whole-Project & Existing Contract Discovery
- [ ] Phase 2: Principal Architect Logic Audit
- [ ] Phase 3: Architectural Boundary Alignment
- [ ] Phase 4: Backend Contract & Rollout Spec (on request)
- [ ] Phase 5: Backend Scaffolding & Cutover (on explicit request)
- [ ] Phase 6: Final Validation Gate

---

## Phase 1: Whole-Project & Existing Contract Discovery

1. **Map project boundaries:** Locate root manifests (`package.json`,
   `nx.json`, `turbo.json`, `pnpm-workspace.yaml`) to identify all frontend
   apps/packages in the workspace.
2. **Targeted whole-project sweep:** Across all frontend source directories,
   locate and inspect:
   - API clients (`fetch`, `axios`, React Query, TanStack Query, Apollo, RTK
     Query, OpenAPI/gRPC clients).
   - State stores (Redux, Zustand, Pinia, NgRx, MobX, React Context) and
     derived selectors (`useMemo`, `computed`, `createSelector`).
   - Route guards, middleware, permission wrappers, and `utils/`, `helpers/`,
     `services/`, `validators/`, `constants/`, and `.env*` / config files.
   - Symbol/pattern search across view components (`*.tsx`, `*.vue`,
     `*.svelte`, `*.ts`) for inline financial arithmetic, role/permission
     checks, and chained `await` API calls.
   Use the patterns in `references/search-patterns.md` to locate
   logic-bearing files before reading them.
3. **Check existing backend contracts:** Scan the workspace for OpenAPI/Swagger
   specs, `.proto` files, GraphQL schemas, or backend DTOs so you do not
   propose endpoints that already exist. If the backend is not in the
   workspace, note that and mark enforcement as `Unknown`.

## Phase 2: Principal Architect Logic Audit

Classify every candidate rule (`EXT-01`, `EXT-02`, ...) across the project.

### Extract to Backend

1. **Business & Financial Math:** Pricing, discounts, taxes, fees, eligibility
   thresholds, and domain formulas. Flag JS `number` currency arithmetic that
   needs server-side `BigDecimal` or integer minor-unit precision.
2. **Authorization & Policy Enforcement:** Role, plan, or ownership checks
   (`role === 'ADMIN'`, client-side filtering of sensitive API arrays).
   - Hiding a button is acceptable UX if the server also enforces the rule.
   - Report it only when the client is the sole enforcement.
3. **Business-Rule Validation:** Validation with no server-side equivalent.
   Client validation is fine only if the server enforces the same rule.
4. **Workflow & Data Orchestration:** Multi-step API waterfalls
   (`await a()` -> `await b()`), client-side joins across API responses, or
   implicit state machines deriving domain status.
5. **Hardcoded Domain Config:** Rate tables, feature thresholds, or business
   constants embedded in UI components or state stores.
6. **Secrets & Keys in the Bundle:** API keys, tokens, or internal URLs/rules
   shipped to the client.
7. **Cross-Client Duplication:** The same rule implemented separately in web,
   mobile, or other clients (logic drift risk).

### Retain on Frontend

- Pure presentation state (modals, active tabs, loading spinners, form dirty
  flags).
- Keystroke-level input formatting/masks.
- Local sorting/filtering of small, already-paginated views (default threshold
  ~100 items, tunable) where a round-trip hurts p99 latency without security or
  consistency gain.
- Client validation that merely mirrors a rule the server already enforces.

### Assign Target Tier

- **Core Domain Service:** Enforces invariants, mutates DB/ledger state, handles
  money/auth, or serves multiple clients.
- **BFF / API Gateway:** Composes downstream API waterfalls or shapes heavy DTOs
  for client bandwidth.
- **Shared Schema:** Structural input rules shared via JSON Schema / Zod /
  Protobuf.
- **Config Service:** Rate tables, thresholds, and feature flags that change
  without a client release.

### Risk Rubric

- **High:** Tamperable by a user, or financial/security/compliance impact.
- **Medium:** Multi-client drift, consistency or concurrency issues, chatty API
  waterfalls.
- **Low:** Performance or cleanliness gains with no trust impact.

### Verification Requirement

Re-open each cited file and confirm line ranges before writing the report. Use
the symbol name as the primary reference, and mark any line range you could not
confirm as `Unverified`.

## Phase 3: Architectural Boundary Alignment

Present the Summary Table sorted by risk (High first), with a Module column for
grouping. Give full Detailed Findings for all High items and up to 15 Medium
items. For remaining Medium/Low items, give counts per module and offer to
expand on request. Follow with **Top 5 Moves** across the entire project. Then
ask concise, numbered questions for any unresolved decision:

- Target service ownership and protocol (REST vs. gRPC).
- Precision, idempotency (`Idempotency-Key`), and optimistic concurrency
  (`version`) requirements.
- Backward-compatibility window for older web/mobile clients.

**Stop here and wait for confirmation** before Phase 4. If the user asked for
an audit only, the work ends at this phase. If you cannot ask, list your
assumptions and stop.

## Phase 4: Backend Contract & Rollout Spec (on request)

After the user confirms, write `docs/backend-extraction/CONTRACT_SPECS.md`
containing:

- **Endpoint / RPC Signature:** Method, path, auth policy, idempotency headers.
- **Request & Response Schemas:** Exact decimal/integer types for monetary
  values.
- **Domain Error Taxonomy:** HTTP/gRPC status codes plus machine-readable error
  codes so the frontend can show inline field errors.
- **Strangler-Fig Rollout Plan:** Dark-launch shadow comparison, then
  feature-flagged cutover, then client code deletion.

## Phase 5: Backend Scaffolding & Cutover (only on explicit request)

Run only if the user explicitly asks for implementation.

1. Scaffold backend DTOs, controller/handler, and domain service layer, with
   unit tests porting all edge cases from the frontend.
2. Update the frontend client to call the new endpoint behind a feature flag.
   Do not delete the client logic until shadow comparison passes.

## Phase 6: Final Validation Gate

Verify before concluding:
- [ ] Every finding cites a file path and symbol, with verified line numbers or
      an `Unverified` mark.
- [ ] Every Core/BFF candidate has a matching contract in `CONTRACT_SPECS.md`
      (if Phase 4 ran) with error codes and rollout steps.
- [ ] No secrets, tokens, or real `.env` values appear in generated files or in
      your report (mask any found in the bundle as `[REDACTED:<KEY_TYPE>]`).
- [ ] Secrets found in the bundle are flagged for rotation, since anything
      shipped to a client must be treated as compromised.

---

## Output Format

### Audit Coverage
- **Scanned Apps / Packages:** List of root frontend paths audited.
- **Excluded Paths:** Build outputs, vendor folders, and test/story files
  skipped.
- **Not Yet Audited:** Modules/packages skipped due to budget or access limits.

### Summary Table (sorted by risk)

| ID | Module | File & Symbol | Lines (verified) | Category | Server-enforced? | Target Tier | Risk |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `EXT-01` | Checkout | `src/utils/pricing.ts#calcTotal` | `L14-L39` | Business Math | No | Core Domain Service | High |

`Server-enforced?` is `Yes` / `No` / `Unknown`. Use `Unknown` when the backend
is not available to check.

### Detailed Findings

For each ID:
- **Current Behavior:** Exact logic and state/API dependencies.
- **Failure Mode Today:** Security bypass, multi-client drift, N+1 HTTP calls,
  or race condition.
- **Target Responsibility:** What moves to the backend vs. what stays in the UI.

### Top 5 Moves

A short ranked list of the changes across the project with the greatest risk
reduction.

### No Findings

If nothing qualifies, say "No findings" and list the files, directories, and
categories checked, plus any limits (e.g., backend not in workspace).