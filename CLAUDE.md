# music-warehouse

## Verifying changes

For changes to `migrations/`, `/auth/*`, or the shape of an `/api/*` response (fields, types, paging), prove the change end to end with the `verify-warehouse` skill before calling it done, and include the evidence path in your report. The five clients depend on these shapes, and unit tests start from an empty database. For anything else (docs, tests, refactors, small fixes), the unit tests are enough; skip it.

## Owner-neutral

This is a public repo for anyone to self-host. Never hardcode a deployment's regions, timezones, eras, start dates, domains or CORS origins: put them in vars or secrets with neutral defaults and an entry in `.dev.vars.example`. A new route is optional (404 when its config or secret is missing) and ships with setup steps in `docs/`.
