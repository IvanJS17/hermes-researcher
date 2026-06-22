# Facturama portal phase review pattern

Use this as a compact reference when working on `facturama-portal` or similar Flask apps with Codex.

## Learned pattern

After a Codex implementation commit that changes model-layer validation, run an independent review before starting the next phase. The review should explicitly check whether new exceptions can escape Flask routes as 500s.

Effective review prompt shape:

```text
Review the latest commit for spec compliance and code quality. Do not modify files.
Compare against the intended scope: <scope bullets>.
Check for missing columns, naming issues, unsafe validation, route regressions, uncaught exceptions, migration problems, or overreach.
Output PASS or concrete fix list. Run relevant tests if needed.
```

## Concrete regression caught

A Phase 1 commit added fiscal helpers and model normalization:

- `normalize_rfc`
- `normalize_postal_code`
- `normalize_legal_name`

The model methods then raised `ValueError` for invalid issuer/client fields. Existing HTML/API routes did not catch those exceptions, causing potential 500 responses.

Fix pattern:

- Add failing route tests first.
- HTML routes: catch `ValueError`, flash/display validation error, avoid 500.
- API routes: catch `ValueError`, return JSON error with HTTP 400.
- Run targeted route tests plus full suite.
- Commit fix separately, e.g. `fix: handle fiscal validation errors in routes`.

## Why this matters

Codex may correctly implement the model-level behavior and pass model/helper tests while missing route-level error handling. Independent phase review catches integration regressions before they compound across later phases.

## Dependent writes / association atomicity checklist

When a phase adds dependent records or join-table associations (for example, client/product links), review whether the parent row is saved before all dependent validations pass.

Concrete regression caught:

- A client create/update route called `upsert_client(...)` before `set_client_products(...)` validated issuer scope.
- If cross-issuer `product_ids` were submitted, the route showed a controlled validation error but the client row had already been created or mutated.

Fix patterns:

- Prefer pre-validating selected association IDs against the selected parent scope before saving the parent record.
- Or use a single DB transaction helper that persists the parent and associations together and rolls back on any validation failure.
- Keep DB-layer validation too; route pre-validation is for UX/atomicity, DB validation is defense-in-depth.

Regression tests to require:

- Invalid association on create does not persist the new parent row.
- Invalid association on update does not mutate existing parent fields.
- Existing associations remain unchanged after rejected update.
- Controlled validation error is shown/returned; no 500.

Review prompt add-on:

```text
Check dependent-write atomicity: if association validation fails, confirm the parent row is not created or mutated and existing associations remain unchanged. Require regression tests for create and update rejection paths.
```

## Blueprint/subset app compatibility checklist

When a Flask phase adds links/buttons in shared templates, especially via `url_for`, review whether all tests and app factories register the target blueprint.

Concrete regression caught:

- An issuer edit template added `url_for('products.new_product', issuer_id=issuer.id)`.
- Several issuer/CSD tests mounted only issuer-related routes, not the products blueprint.
- Rendering the issuer form raised `werkzeug.routing.exceptions.BuildError` even though the full app would have the products route.

Fix patterns:

- Compute route availability in the route/controller using `'<endpoint>' in current_app.view_functions` or equivalent.
- Pass a boolean such as `has_products_routes` / `has_cfdi_routes` to the template.
- Gate optional cross-blueprint CTAs in templates with that boolean.
- If the route exists, emit the normal `url_for`; otherwise omit or degrade the CTA.

Regression tests to require:

- Template renders in partial app factories with the optional blueprint absent.
- Template renders and includes the CTA/link when the optional blueprint is registered.
- Full suite runs after adding any cross-blueprint `url_for` in shared templates.

Review prompt add-on:

```text
Check blueprint/template compatibility: any new `url_for` in shared templates must be safe when tests or partial app factories do not register the target blueprint. Verify optional CTAs are gated and templates do not raise BuildError.
```

## List filtering/sorting safety checklist

When a phase adds admin list filters, search, or sorting:

- Use bound SQL parameters for search/filter values.
- Use a strict sort allowlist mapping user-facing keys to trusted SQL fragments; never interpolate raw `sort` values.
- Invalid query params should fall back safely or produce empty results, not 500.
- Keep issuer filters conjunctive with text/status/date filters so search cannot bypass issuer scope.
- Add tests for search narrowing, invalid sort fallback, selected filter state in the template, and no cross-issuer leakage.

## File upload / external API phase review checklist

When a Codex phase adds uploads or an external API call, the independent review should also check:

- required files/fields are validated before processing
- extensions/content expectations are enforced when practical
- empty files are rejected
- oversized uploads are rejected before full in-memory read
- parser errors are converted to controlled route responses
- external API failures are converted to controlled route responses, not unhandled 500/502 flows
- duplicate/already-exists upstream states are classified intentionally (fatal vs non-fatal)
- secrets/raw files/passwords are not persisted or logged
- legacy schema migrations cover missing columns from earlier local/prod databases

Effective follow-up prompt add-on:

```text
Check route hardening for uploads/API calls: missing fields, wrong extensions, empty/oversized files, parser failures, upstream API errors, duplicate upstream state, secret persistence/logging, and legacy migration compatibility. Output PASS or concrete fix list.
```
