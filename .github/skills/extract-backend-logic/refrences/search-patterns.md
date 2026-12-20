# Candidate Search Patterns

Heuristics only: they find candidates, not findings. Run case-insensitive,
exclude tests/stories/generated files, and confirm each hit by reading the
symbol and its callers. Files matching 2+ categories are the strongest
candidates. (S) = strong signal, (W) = weak, noisy alone.

- **Money & Domain Math:** (S) `toFixed`, `Math.round`, `* 0.`, `/ 100`,
  `\b(price|total|tax|discount|fee|commission|interest)\b` near arithmetic,
  `.reduce(` over amounts, `Decimal|BigNumber|dinero|currency.js`;
  (W) `Math.floor`, `parseFloat`, bare `rate`/`total`
- **Authorization & Policy:** (S) `role ===`, `role !==`, `isAdmin`,
  `hasPermission`, `hasRole`, `permissions.includes`, `user.plan`,
  `canActivate`, router `beforeEach`; (W) `can(`, `v-if="isAdmin"`
  (fine if server-enforced)
- **Workflow & Orchestration:** consecutive `await` API calls where one result
  feeds the next, `Promise.all` with dependent `.map()` requests, client-side
  joins (`.find(`/`.filter(` matching IDs across two payloads),
  `switch (status)` and transition maps
- **Time-Based Rules:** `Date.now()` / `new Date` compared to expiry, cutoff,
  or eligibility windows
- **Hardcoded Domain Config:** `const RATES`, `THRESHOLD`, `MAX_`, `LIMIT_`,
  `MIN_`, `MULTIPLIER`, `TIERS` inside components, hooks, or stores
- **Feature Gating:** `isEnabled(`, `useFeatureFlag`, `hasFeature(`
- **Secrets & Bundle Leaks:** (S) `apiKey`, `secret`, `privateKey`, hardcoded
  token strings, `(token|jwt|secret).*Storage`; (W) `Bearer `. For
  `NEXT_PUBLIC_`, `VITE_`, `REACT_APP_`, flag only if the value is a secret.
  Public base URLs are fine.
- **Client-Only Business Validation:** (S) `refine(`, `superRefine(`,
  `.min(`/`.max(` with domain numbers, `validate(` with cross-field business
  rules; (W) `yup.`, `z.object` (format checks only)