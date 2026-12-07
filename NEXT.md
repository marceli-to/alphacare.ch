# Next

## Done (2026-12-07)

Upgrade to the current stack, merged to master:

- Laravel 11 → 13, Statamic 5 → 6, PHP ≥ 8.3 (Composer platform pinned to 8.3, which Herd serves the site with)
- Slim Laravel structure (`bootstrap/app.php`, no kernels); config keeps flat-file defaults (file cache/session, sync queue), the `assets` disk and Mailgun
- Vite 7 + Tailwind 4, theme in `resources/css/app.css`; utilities imported unlayered so the site CSS behaves as with Tailwind 3. Computed styles on every page at five widths matched the old build.
- Smoke test: every published entry renders, main CP screens load (`php artisan test`)

## Next

1. **Download content and assets from production**, then locally:
   - `php please updates:run 5.74.7` (moves globals to `content/globals/default/`)
   - `php artisan optimize:clear`
2. **Visual comparison** with the real content: old build = `c911431`, new = master.
3. **Deploy to production:**
   - Server on PHP ≥ 8.3
   - `composer install` (the front-end build is committed, no npm on the server)
   - `php please updates:run 5.74.7`
   - In `.env`: `CACHE_DRIVER` → `CACHE_STORE`, `BROADCAST_DRIVER` → `BROADCAST_CONNECTION`
   - `php artisan optimize:clear`
   - CP users have to log in once more (session cookie name changed)
