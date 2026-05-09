# Fluxport CI Contract

Fluxport stores shareable work products in the repository under `.fluxport/`.

CI tools can discover executable artifacts from:

- `.fluxport/load-tests/*.yaml`
- `.fluxport/graph-load-tests/*.yaml`

Every file includes `schemaVersion`, `appVersion`, `kind`, and `id`. Runners should ignore unknown fields for forward compatibility and fail only when required fields for the declared `kind` are missing.
