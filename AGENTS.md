# PRC Icon Library (`@prc/icon-library`)

This plugin holds the PRC icon SVGs and approved brand marks, and registers them with the WordPress Icon API as the `prc` and `brands` collections. Other plugins and themes render them through the PHP and JavaScript icon helpers in `prc-shared`.

## Code map

- Bootstrap: `prc-icon-library.php`
- PHP: `includes/`. Icon sources: `src/icons/`. Generator and check scripts: `bin/`.
- WP-CLI: `includes/class-icon-audit-cli.php`, `includes/class-icon-migrate-dropped-cli.php`
- Depends on: `prc-shared` (plugin header)
- Used by: `prc-shared` (`plugins/prc-shared/includes/utils.php` and `plugins/prc-shared/includes/scripts/src/@prc/icons/`) and `prc-block-bits`. Many plugins use it through those helpers.

## Rules: do not break

- Do not edit or add SVG files in `src/icons/prc/` or `src/icons/brands/` by hand. `npm run build:fill-svgs -w @prc/icon-library` writes them and deletes SVG files it does not know. The inputs are `src/icons/icon-source-map.json`, `includes/approved-brands.json` and `bin/fill-icon-catalog.mjs`.
- Next, run `npm run generate:icon-manifest -w @prc/icon-library`. It writes `includes/icon-manifest.php`, `includes/brands-manifest.php`, `includes/skipped-brands.json`, `includes/icon-library-hash.php`, `build/icons/prc.svg`, `build/icons/brands.svg` and `plugins/prc-shared/includes/scripts/src/@prc/icons/src/curated-prc-icons.json`.
- Then run `npm run build:index -w @prc/icons` to update the JavaScript picker index. Run `npm run icons:check -w @prc/icon-library` to find old generated files.
- This plugin has no `build` script, and its `build/icons/` folder is in git. Commit the new sprites. PHP also reads the files in `src/icons/` at run time, so a release must include them.
- `prc-shared` uses `PRC_ICON_LIBRARY_CONTENT_HASH` in its icon cache keys and keeps icons for seven days. If the hash file is old, pages show old icons. The hash does not include icons that other plugins add with the `prc_icon_library_manifest` filter.
- Icon names are saved in post content. A missing name renders as an HTML comment in PHP. If you rename or remove one, add an alias in both `plugins/prc-shared/includes/utils.php` and `plugins/prc-shared/includes/scripts/src/@prc/icons/src/resolve-icon-source.js`.
- Do not add Font Awesome Pro packages or a `build/icons/sprites` folder. `bin/check-fa-pro-gone.mjs` fails if it finds them. Icons come from the Font Awesome Free packages or from custom shapes in `bin/fill-icon-catalog.mjs`.

## Test

- PHP: `npm run test:php -- prc-icon-library`
- JS unit: `npm run test -w @prc/icon-library`
- Add a changeset (`npx changeset`) when you change source files.

## Docs

- Developer docs: `docs/plugins/prc-icon-library/`
