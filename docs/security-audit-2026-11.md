# Security & quality audit — November 2026

Scope: PHP and npm dependencies, application code, configuration and the full test suite.

## Result

| Check | Before | After |
|---|---|---|
| Known-vulnerable PHP packages | 5 packages, 44 production advisories | 0 |
| npm advisories | 0 | 0 |
| Test suite (after the update) | — | 879 / 879 pass |

## Fixed

### PHP dependency updates

Each package moved to the newest release of its current line, which is what `composer update <package>` does for a
patch release. Packages with no advisory moved only because an updated package requires the newer version.

| Package | From | To | Why |
|---|---|---|---|
| spomky-labs/pki-framework | 1.5.0 | 1.6.3 | 27 advisories (GHSA-34rx-vp5j-q2wr, GHSA-c67f-8q64-6hxh, GHSA-x673-qv99-7268, …) |
| web-token/jwt-library | 4.1.7 | 4.1.11 | 12 advisories (GHSA-3vqw-452c-g726, GHSA-5cc5-v8qv-6cw7, GHSA-5pj7-wx9m-cjh6, …) |
| symfony/mailer | 8.1.10 | 8.1.12 | 2 advisories (CVE-2026-133755, CVE-2026-133751) |
| symfony/routing | 8.1.11 | 8.1.12 | 2 advisories (CVE-2026-133746, CVE-2026-133754) |
| symfony/http-kernel | 8.1.11 | 8.1.13 | 1 advisory (CVE-2026-133743) |
| symfony/http-foundation | 8.1.11 | 8.1.13 | none — required by another updated package |

`spomky-labs/pki-framework` had no fixed release in the 1.5 line, so it moved to 1.6.3 (a minor release in the same major version, allowed by `web-token/jwt-library`'s `^1.2.1` constraint). The full test suite passes with it.

## Reviewed, no change needed

- Raw SQL in `Product` scopes and `ReportController` interpolates only a stock expression built in code, never user input; user values are bound as parameters.
- `{!! !!}` in emails and the invoice PDF prints icon markup and layout cells built in code; the blog body is escaped with `e()` before `nl2br`.
- Image uploads go through `ImageUploadService`; review photo uploads are validated in their Form Request.
- Admin routes sit behind `auth`, `verified` and `admin` middleware; public write endpoints are rate limited.
- No secrets or `.env` files tracked in git.

## After merging

On the server: `composer install --no-dev --optimize-autoloader`, then `php artisan optimize`.
