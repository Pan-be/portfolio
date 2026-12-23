# Updating WordPress core and plugins

Staging first, production second, same versions on both. `publish.sh` refuses to run when the active
plugins (name + version) differ between the two, so a half-done update also blocks publishing.

## When

- Monthly, in the first week.
- At once for a security release of core or of an installed plugin.
- Hostinger updates WordPress core on production by itself (7.1.3 → 7.1.4 seen on 2026-11-10), so
  staging can fall behind without anyone touching it: the monthly check catches that.

## Steps

1. **See what's waiting:** `tools/versions.sh` (read-only) prints core, PHP and every plugin on both
   sides, with the update each one has waiting.
2. **Read the changelogs** of everything you're about to update. Stop at a major version, a PHP
   requirement change, or anything touching ACF field storage, Polylang or Contact Form 7 submissions.
3. **Staging:**
   - back up its database: the WP-CLI container's `wp db export -` (as `publish.sh` does) into
     `~/backups/pan-be-staging-<date>.sql`;
   - update with the one-off WP-CLI container (as in `publish.sh`, but without `:ro` on the volumes):
     `wp core update --version=X`, `wp plugin update <slug> --version=X`, naming exact versions;
     if `plugin update --version` fails with `Undefined property: stdClass::$download_link` (seen with
     ACF), install the exact zip: `wp plugin install https://downloads.wordpress.org/plugin/<slug>.<X>.zip --force`;
     the version WP-CLI lists as waiting can lag behind wordpress.org, so check the latest there;
     in a script fed over stdin (`ssh host 'bash -s' < file`) give every `docker run` / `ssh` its own
     `</dev/null` (or `ssh -n`), otherwise the first one swallows the rest of the script silently;
   - check: home PL and EN, `/cennik/`, `/en/pricing/`, a blog post, the contact form (submit once),
     `wp-admin` login (2FA), editing a page with ACF fields, and the PHP error log.
4. **Production**, the same day:
   - back up the database: WPvivid "Backup now" in wp-admin, or the `mariadb-dump` command from
     `backup_prod()` in `publish.sh` (`wp db export` doesn't work on Hostinger: `exec()` is disabled);
   - the same `wp core update --version=X` / `wp plugin update <slug> --version=X` over SSH, the same
     versions as staging;
   - `wp cache flush` and `wp sg purge`;
   - check the same pages; `tools/versions.sh` shows both columns identical.
5. **Rollback** of one plugin: `wp plugin install <slug> --version=<old> --force` on that side. A
   database problem: `tools/publish.sh --rollback <backup>` on production, the staging dump on staging.

## Log

| Date | What | Staging | Production |
|---|---|---|---|
| 2026-12-23 | Third round (security fixes, ahead of January): ACF 6.8.13.1, Polylang 3.9.3, WPvivid 0.9.141, SG Optimizer 7.8.7, SVG Support 2.6.5. WordPress 7.2 (major, 2026-12-08) left out on purpose: `wp_kses()` rewritten, no 7.2.1 yet, Two Factor tested up to 7.1.5 only. Backups: staging `~/backups/pan-be-staging-2026-12-23-before-updates.sql`, prod `prod-20261223-before-updates.sql.gz`. Staging: pages 200, no PHP messages, CF7 empty submit gives validation_failed; 2FA login, ACF page save and the language switcher flag ok (Konrad). Prod (script run by Konrad): 10 PL/EN pages 200 without PHP messages, plugin assets 200 with the new versions, CF7 empty submit gives validation_failed, checksums of all 5 plugins ok, `error_log` last entry 2026-10-28; real CF7 mail, 2FA login and ACF edit on prod not checked. PHP: staging 8.5.12, prod 8.5.14 (hosting) | core 7.1.5, all identical | core 7.1.5, all identical |
| 2026-12-07 | Second round: core 7.1.5 (staging; prod already had it from Hostinger), ACF 6.8.12 (security), CF7 6.2.6, SVG Support 2.6.4. Backups: staging `~/backups/pan-be-staging-2026-12-07-before-updates.sql`, prod `prod-20261207-before-updates.sql.gz`. Checked on staging: PL/EN/pricing/blog/login 200, no PHP messages, log quiet; prod commands run by Konrad from script files, prod pages checked by Konrad: ok; later read-only check from zingy, from outside plus SSH (all 10 PL/EN pages 200, no PHP messages, H1 from ACF present, CF7/theme/svg-support assets 200 with the new versions, CF7 empty submit gives validation_failed and sends no mail, `wp-login.php` behind the Cloudflare challenge, `versions.sh` identical, prod `error_log` last entry 2026-10-28); real CF7 mail, 2FA login and ACF page edit on prod not checked (a pasted block had merged two lines on the first backup try, 0-byte file, nothing changed). PHP still differs: staging 8.5.12, prod 8.5.13 (hosting) | core 7.1.5, all identical | core 7.1.5, all identical |
| 2026-11-10 | First round (security fixes): core 7.1.4 on staging; ACF 6.8.11, CF7 6.2.5, Polylang 3.9.2, SG Optimizer 7.8.6, SVG Support 2.6.3, WPvivid 0.9.140 on both. Backups: staging `~/backups/pan-be-staging-2026-11-10-before-updates.sql`, prod `prod-20261110-before-updates.sql.gz`. Checked: pages 200 without PHP messages, PL/EN, CF7 validation, error log quiet | core 7.1.4, all identical | core 7.1.4, all identical |
| 2026-11-10 | Baseline. Two Factor 0.17.0 added (2FA). Waiting: core 7.1.4 (staging only), ACF 6.8.11, CF7 6.2.4.1, Polylang 3.9.2, SG Optimizer 7.8.6, SVG Support 2.6.3, WPvivid 0.9.140 | core 7.1.3 | core 7.1.4 |
