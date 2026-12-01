# `composer update guzzlehttp/guzzle` deprecation warnings + security upgrade (2026-12-01)

The first part is the investigation. The upgrade and the warning fix were applied the same day: see
[Applied](#applied-2026-12-01).

## Symptom

Running `composer update guzzlehttp/guzzle` on the host (PHP 8.4.3, Composer 2.8.12) prints ~78 lines like:

```
Deprecated: Symfony\Component\Console\Application::run(): Implicitly marking parameter $input as nullable is
deprecated, the explicit nullable type must be used instead in .../vendor/symfony/console/Application.php on line 132
Deprecated: League\Flysystem\Filesystem::get(): Implicitly marking parameter $handler as nullable is deprecated ...
```

The command still exits 0.

## Root cause

- The warnings come from the `post-update-cmd` script `vendor/bin/mozart compose`, not from Guzzle. `--dry-run` skips scripts, so it does not show them.
- `coenjacobs/mozart` 0.7.1 requires `symfony/console ^4|^5` and `league/flysystem ^1.0`. The lock has `symfony/console` **5.2.11** and `league/flysystem` **1.1.10**. Both use implicit nullable parameters (`Type $x = null`), which PHP 8.4 deprecates.
  - 74 lines come from symfony/console and 4 from flysystem.
- `symfony/console` stays at 5.2.11 because every 5.4.x release declares `conflict: psr/log >=3`, and the lock has `psr/log` 3.0.2. 5.2.x does not declare that conflict.
- The local REDCap container runs PHP 8.3.33, which does not raise this deprecation. Only the host's PHP 8.4 does.

**Impact: cosmetic, build-time only.** Module source (excluding `vendor*`) references neither
`Symfony\Component\Console` nor `League\Flysystem`, so these classes are never loaded at runtime. They are
shipped in `vendor/` and registered with the autoloader, though, because mozart is in `require`, not `require-dev`.

## More important findings

1. **`composer update guzzlehttp/guzzle` is a no-op.** `composer.json` pins `guzzlehttp/guzzle` to exactly
   `7.9.3`, along with `psr7` `2.7.1`, `promises` `2.2.0`, `google/auth` `1.47.1` and `firebase/php-jwt` `6.11.1`.
   The output says "Nothing to modify in lock file". To upgrade, the constraint in `composer.json` must change.
2. **Plain `composer audit` hides the vulnerabilities in the code that actually runs.** Mozart (`delete_vendor_directories: true`) deletes
   `vendor/guzzlehttp`, `vendor/firebase` and `vendor/google/auth` after copying them into `vendor_prefixed/`.
   `composer audit` only checks installed packages, so it reports 1 advisory (flysystem, build tool).
   `composer audit --locked` reports **15**:
   - guzzlehttp/guzzle 7.9.3: 9 advisories (cookie scope/disclosure, proxy auth leak, HTTPS proxy downgrade, ...), fixed in **>= 7.15.2**
   - guzzlehttp/psr7 2.7.1: 4 advisories (CRLF injection, host confusion), fixed in **>= 2.12.3**
   - firebase/php-jwt 6.11.1: CVE-2025-45769, fixed in **>= 7.0.0**
   - league/flysystem 1.1.10: 1 low advisory (mozart's tooling, not runtime)

   **Always use `composer audit --locked` for this module.**

## Options evaluated (in scratch copies, not in the repo)

| Option | Result |
| --- | --- |
| Change the script to `@php -d error_reporting="E_ALL & ~E_DEPRECATED" vendor/bin/mozart compose` (both `post-install-cmd` and `post-update-cmd`) | 0 deprecations, exit 0, and `vendor_prefixed/` + `vendor_prefixed_classmap/` are **byte-identical** to the current build. Safe, recommended for the warnings. |
| Upgrade mozart to 1.2.3 | Silences the warnings, but it is **not drop-in**: it leaves `vendor/guzzlehttp` etc. in place and registers bare `GuzzleHttp\` / `Firebase\JWT\` in the autoloader. That re-introduces the collision from `2026-07-16-guzzle-google-auth-vendor-collision.md`. It also reformats all 166 prefixed files and needs PHP >= 8.2. Rejected. |
| Move mozart to `require-dev` | Breaks `composer install --no-dev`, because `post-install-cmd` calls `vendor/bin/mozart`. Rejected as-is. |

## Security upgrade: pre-check

A dry-run with the current toolchain resolves cleanly:

```
composer require "guzzlehttp/guzzle:^7.15.2" "guzzlehttp/psr7:^2.12.3" "guzzlehttp/promises:^2.2" \
  "firebase/php-jwt:^7.0" "google/auth:^1.47" -W
# guzzle 7.9.3 -> 7.17.1, psr7 2.7.1 -> 2.13.6, promises 2.2.0 -> 2.6.2,
# php-jwt 6.11.1 -> 7.2.2 (major), google/auth 1.47.1 -> 1.55.3
```

Before shipping, re-check `bin/patch-vendor-references.php` against the new google/auth and php-jwt sources. Then run an E2E MaIS lookup
(data entry form, public survey, WebAuth survey) and `composer audit --locked`.

## Applied (2026-12-01)

### Changes

`composer.json`:

| Package | Before | After | Installed |
| --- | --- | --- | --- |
| guzzlehttp/guzzle | `7.9.3` | `^7.17.1` | 7.17.1 |
| guzzlehttp/psr7 | `2.7.1` | `^2.13.6` | 2.13.6 |
| guzzlehttp/promises | `2.2.0` | `^2.6.2` | 2.6.2 |
| google/auth | `1.47.1` | `^1.55.3` | 1.55.3 |
| firebase/php-jwt | `6.11.1` | `^7.2.2` | 7.2.2 |

- Exact pins became caret constraints with the floor at the patched version, so `composer update <pkg>` can pick up
  future patch releases. `composer.lock` still fixes the exact build.
- Side effects: `symfony/deprecation-contracts` 3.7.1 → 3.8.1 and `symfony/polyfill-php80` 1.37.0 → 1.43.0.
  Nothing else moved; command used:
  `composer update guzzlehttp/guzzle guzzlehttp/promises guzzlehttp/psr7 google/auth firebase/php-jwt -W`.
- Both mozart script lines are now `@php -d error_reporting="E_ALL & ~E_DEPRECATED" vendor/bin/mozart compose`.

No module PHP/JS code changed. `bin/patch-vendor-references.php` needed no change.

### Verification

| Check | Result |
| --- | --- |
| `composer update` / fresh `composer install` from the new lock | exit 0, **0** `Deprecated:` lines |
| `composer audit --locked` | 15 → **1** (only flysystem, mozart's build tooling) |
| Fresh install vs. working copy | `vendor_prefixed/` identical; `vendor/` identical apart from the autoloader hash |
| Bare `GuzzleHttp\` / `Google\Auth\` / `Firebase\JWT\` / `Psr\Http\` refs | none in `vendor_prefixed/`. In `vendor/` only docblocks, plus `google/grpc-gcp/cloudprober` (pre-existing, never loaded) |
| Module autoloader | registers only `MaisLookupVendor\`; no bare Guzzle/Firebase/Google-Auth namespaces |
| `php -l` (container PHP 8.3.33) | 193 files (module + `vendor_prefixed/`), 0 errors |
| Composer platform check | PHP >= 8.2, **unchanged** (already required by `grpc/grpc` 1.85.0) |
| Library smoke test in REDCap's process (core's Guzzle loaded too), before and after | 8/8 both: prefixed Guzzle sync TLS GET, async + `Utils::settle` incl. a rejected promise, `cert`/`ssl_key` options, php-jwt RS256 round trip, google/auth self-signed service-account JWT, core `GuzzleHttp\Client` still core's |
| mTLS leg: the real `MAISClient` (unchanged options) with a stub `CertificateManager`, against a local `openssl s_server -Verify 1` that requires a client cert from a throwaway CA, old build vs. new | 6/6 both: sync `get()` and 2× `getAsync()` + `settle`, with an encrypted key + passphrase and with an unencrypted key (`'null'` passphrase). The server saw the client cert. A wrong passphrase and a missing client cert are both rejected |
| Module chain via `getModuleInstance('mais_lookup')` on PID 202 (`lookupUser` and the async `saveUser` fetch, no save), before and after | Same result both times: the request reaches Secret Manager with signed credentials and Google answers `UNAUTHENTICATED / ACCOUNT_STATE_INVALID` for the local service account. No class/signing errors, temp `.pem` files cleaned up, no PHP errors in the web log |

### Browser E2E (Playwright, headed Chromium, 2026-12-01)

The user signed in. Lookups used the fake SUNet `zzqnotreal9x`, and Save was never clicked.

| Case | Result |
| --- | --- |
| Data entry form, PID 202 record 9001, desktop 1400×950 | ✅ Lookup POST to `/?__passthru=ExternalModules&prefix=mais_lookup&ajax=1&pid=202`. HTTP 200 JSON: framework `{success:true, payload:{success:false, message:"API call failed … ACCOUNT_STATE_INVALID …"}}`. The modal opens with the red "Error:" box; loader hidden; modal inside viewport; no horizontal scroll; no page/console errors; modal closes |
| Same, iPhone 13 emulation (Chromium) | ✅ Same results; modal 12–378 px of a 390 px viewport |
| WebAuth survey `/webauth/surveys/?s=UmpKn2Gsp6fUs3BT`, desktop + iPhone | ⏸ Redirect to `/webauth/surveys/` works, but Apache answered 401: `AH01617 user ihabz: authentication failure … Password Mismatch`. The password entered doesn't match the October simulator hash. Re-run once the simulator password is known or reset |
| Web container log during the runs | No PHP fatals, warnings or uncaught exceptions |

WebKit was not run: no cached WebKit build matches the installed Playwright 1.62.1 (it needs `webkit-2336`). The upgrade is server-side only and `jsmo.js` is unchanged.

Side observations (all pre-existing, not caused by the upgrade):

- **First run hit a REDCap core redirect.** `Records::determineBuildRecordListCache()` (`Classes/Records.php:878`) redirects any
  `index.php` request, **POST included**, while the project's record-list cache isn't `COMPLETE`. The JSMO endpoint
  `/?__passthru=ExternalModules…` counts as `index.php`, so a lookup fired while the cache is being rebuilt returns a 302 to
  `route=DataEntryController:buildRecordListCache` and loses its POST body. This affects every JSMO module, not only MaIS;
  the next request succeeds once the cache is built.
- **Raw Google error shown to the user.** The modal prints the whole Secret Manager error JSON, including the service-account
  email and the GCP project `som-rit-phi-redcap-prod`. On surveys that reaches respondents. The detail should be logged
  and a generic message shown.
- **Mobile overflow of long unbroken strings** in the error box (e.g. `…SecretManagerService.`): it scrolls sideways inside the modal.

### Not verified locally (blockers)

1. **Real MaIS lookup.** The local Secret Manager key (system setting, service account
   `ehs-dev-secret-manager-access@som-rit-phi-redcap-prod.iam.gserviceaccount.com`) is rejected by Google with
   `ACCOUNT_STATE_INVALID`, **before and after** the upgrade. The account is disabled or deleted, or its key was revoked.
   Until a working key is installed, no lookup can complete locally, upgrade or not.
2. **Browser E2E (data entry form, WebAuth survey).** The WebAuth simulator's password file inside the web container was
   lost in the 2026-11-25 rebuild, and only the `ihabz` user is in the host copy. Adding a throwaway test user
   was not permitted in this session. A REDCap login for PID 202 is needed for the data entry form test.

Once both are available, re-run the 2026-10-07 matrix (`2026-10-07-webauth-survey-lookup-fix.md`, #2, #11, #12)
before deploying.
