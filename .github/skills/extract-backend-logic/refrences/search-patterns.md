# Candidate Search Patterns (Angular)

Heuristics only: they find candidates, not findings. Confirm each hit by reading
the symbol and its callers. Files matching 2+ categories are the strongest
candidates.

`(S)` = strong signal, `(W)` = weak, noisy alone.

## Search Rules

- Run case-insensitive, except constant-style patterns (`RATES`, `MAX_`,
  `TIERS`, `THRESHOLD`), which are case-sensitive.
- Exclude: `*.spec.ts`, `*.stories.*`, `*.mock.ts`, `__mocks__`, `*.d.ts`,
  generated API clients, `node_modules`, `dist`, `.angular`, `.nx`,
  `coverage`, `e2e/`, `cypress/`.
- Search both external `*.html` templates and inline `template:` strings.

## Money & Domain Math
- (S) A money term followed by arithmetic:
  `\b\w*(price|total|tax|discount|fee|commission|interest)\w*\b\s*[-+*/]`
  and `\*\s*0\.\d`, `/\s*100\b`
- (S) `.reduce(` over amounts, `Decimal|BigNumber|dinero|currency.js`
- (S) `toFixed` or `Math.round` with a money term nearby (otherwise (W): often
  pixel or chart sizing)
- (S) `@Pipe` classes whose `transform` computes a value, not just formats it
- (S) NgRx `createSelector` / signal `computed(` deriving totals or eligibility
- (W) `Math.floor`, `parseFloat`, bare `rate`/`total`, built-in `CurrencyPipe`
  (display only)

## Authorization & Policy
- (S) `role\s*[!=]==`, `isAdmin`, `hasPermission`, `hasRole`, `hasAnyRole`,
  `isInRole`, `roles.includes`, `permissions.includes`, `authorities`,
  `claims`, `scope`, `user.plan`
- (S) `CanActivate`, `CanActivateFn`, `CanMatch`, `CanActivateChild`,
  `ResolveFn` (including inline guards in `*.routes.ts`) containing
  role/plan/ownership checks
- (S) Route `data: { roles` / `permissions` consumed by a guard
- (S) `HttpInterceptor` or functional interceptors that decide access or mutate
  business payloads

## Workflow & RxJS Orchestration
- (S) `switchMap`, `concatMap`, `mergeMap`, `exhaustMap` where one API result
  feeds the next call
- (S) `forkJoin`, `combineLatest`, `zip`, `withLatestFrom` joining API
  responses, followed by `.find(` / `.filter(` matching IDs across payloads
- (S) NgRx `createEffect` or Angular signal `effect(` sequencing multiple calls
  or triggering follow-up business mutations
- (S) `switch (status)`, `status ===` chains, transition maps such as
  `{ PENDING: [...] }`
- (W) `tap(` triggering secondary HTTP calls, or plain `async/await` chains in
  services

## Time-Based Rules
- (S) `Date.now()` / `new Date(` compared against expiry, cutoff, or
  eligibility windows (`<`, `>`, `differenceInDays` in a business condition)
- (W) bare `moment(`, `dayjs(`, `differenceInDays` (formatting and display)

## Hardcoded Domain Config
- (S) `const RATES`, `THRESHOLD`, `MAX_`, `LIMIT_`, `MIN_`, `MULTIPLIER`, `TIERS`
  in components, services, reducers, or `InjectionToken` values
  (case-sensitive)
- (S) Tier/price/limit tables in `constants/`, `config/`, or shared libs

## Feature Gating
- (W) `isEnabled(`, `hasFeature(`, `featureFlag`, feature checks in guards or
  templates (flag only if client-only)

## Secrets & Bundle Leaks
- (S) Keys/tokens/secrets in `environment.ts`, `environment.prod.ts`,
  `environment.*.ts`; `apiKey`, `secret`, `privateKey`, hardcoded token
  strings, `(token|jwt|secret).*Storage`
- (W) `Bearer ` (often a normal auth header)
- Judge by what the key can do, not by its name. Public base URLs, public
  client IDs, Firebase web config, and referrer-restricted browser keys are
  fine. Flag only secret values.

## Client-Supplied Trust & Client-Held State
- (S) Request bodies containing computed or privileged fields: `total`,
  `price`, `amount`, `discount`, `role`, `isAdmin`, `userId`, `status` in
  `.post(` / `.put(` / `.patch(` payloads
- (S) `jwtDecode`, `jwt-decode`, `atob(` on a token, then role/plan checks
- (S) `localStorage|sessionStorage` + `getItem` for role, plan, permissions,
  entitlements, cart totals
- (W) `HttpParams` built from business-derived values

## Templates (inline and external)
- (W) `*ngIf`, `@if (`, `[hidden]`, `[disabled]` with role, plan, status, or
  amount comparisons (fine if the server enforces)

## Client-Only Business Validation
- (S) Custom `ValidatorFn`, `AsyncValidatorFn`, and group validators with
  cross-field business rules or domain thresholds; `setValidators(`,
  `updateValueAndValidity` chains driven by business state
- (W) `Validators.required`, `email`, `minLength`, `pattern` (format checks)

## Analysis Steps (not searches)

These can't be grepped. Check them while reviewing candidates:
- Same constants or formulas appearing in multiple apps/libs
- Shared libs (`libs/`, `shared/`) holding business rules reused by several
  apps

## Starter Command (ripgrep)

Run from the workspace root (or pass only the source roots discovered in
Phase 1):

```bash
rg -n -i \
   --glob '!**/*.spec.ts' --glob '!**/*.mock.ts' --glob '!**/*.d.ts' \
   --glob '!**/*.stories.*' --glob '!**/__mocks__/**' \
   --glob '!**/node_modules/**' --glob '!**/dist/**' \
   --glob '!**/.angular/**' --glob '!**/.nx/**' --glob '!**/coverage/**' \
   --glob '!**/e2e/**' --glob '!**/cypress/**' \
   -e 'role\s*[!=]==' -e 'hasPermission|hasRole|hasAnyRole|isAdmin' \
   -e 'switchMap|concatMap|forkJoin|combineLatest' \
   -e 'jwtDecode|jwt-decode|atob\(' \
   .