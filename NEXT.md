# Next

## Done (2026-12-07)

Upgrade to the current stack, merged to master:

- Laravel 11 → 13, Statamic 5 → 6, PHP ≥ 8.3 (Composer platform pinned to 8.3, which Herd serves the site with)
- Slim Laravel structure (`bootstrap/app.php`, no kernels); config keeps flat-file defaults (file cache/session, sync queue), the `assets` disk and Mailgun
- Vite 7 + Tailwind 4, theme in `resources/css/app.css`; utilities imported unlayered so the site CSS behaves as with Tailwind 3. Computed styles on every page at five widths matched the old build.
- Smoke test: every published entry renders, main CP screens load (`php artisan test`)

## Done (2026-12-08)

- Production content and assets downloaded; globals migrated locally (`php please updates:run 5.74.7`)
- `please` replaced with Statamic 6's version: the old one needed `App\Console\Kernel`, which the slim structure dropped
- Visual comparison with the real content, old build `c911431` against master: 58 pages × 5 widths, same page heights and the same position and size for every element. The only computed-style differences are the invisible Tailwind 3 → 4 ones (tap highlight, `translate` instead of `transform`, oklab colours, full-radius value, focus-outline defaults)

## Next

**Deploy to production:**
- Server on PHP ≥ 8.3
- `composer install` (the front-end build is committed, no npm on the server)
- `php please updates:run 5.74.7`
- In `.env`: `CACHE_DRIVER` → `CACHE_STORE`, `BROADCAST_DRIVER` → `BROADCAST_CONNECTION`
- `php artisan optimize:clear`
- CP users have to log in once more (session cookie name changed)
