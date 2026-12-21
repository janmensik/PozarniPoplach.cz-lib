# PozarniPoplach.cz-lib

Shared PHP classes for the PozarniPoplach.cz apps:

- [Alarm.PozarniPoplach.cz](https://github.com/janmensik/Alarm.PozarniPoplach.cz) (kiosk)
- [PozarniPoplach.cz](https://github.com/janmensik/PozarniPoplach.cz) (admin)

| Class | What it does |
|---|---|
| `PozarniPoplach\Dispatch` | Dispatch model, KOPIS email parsing, Maps enrichment |
| `PozarniPoplach\DeviceAuth` | OAuth 2.0 Device Flow for kiosks (pairing, refresh tokens) |
| `PozarniPoplach\Ad` | Advertisement rotation ("sticky ad"), hit tracking, QR codes |
| `PozarniPoplach\Unit` | Fire brigade unit model and regional lookups |

The classes are autoloaded (PSR-4, `src/`), so the apps don't need `require_once`.
Everything depends on [`janmensik/jmlib`](https://packagist.org/packages/janmensik/jmlib) (`Modul`, `Database`).

## Use in an app

```json
{
    "repositories": [
        { "type": "vcs", "url": "https://github.com/janmensik/PozarniPoplach.cz-lib" }
    ],
    "require": {
        "janmensik/pozarnipoplach-lib": "^1.0"
    }
}
```

Then `composer update janmensik/pozarnipoplach-lib`.

If this repository is private, Composer (on the servers and in CI) needs a GitHub token:
`composer config --global github-oauth.github.com <token>` or a `COMPOSER_AUTH` secret.
If it is public, nothing else is needed.

## Environment

| Variable | Used by |
|---|---|
| `ADMIN_URL` | `DeviceAuth` activation link (falls back to `ABSOLUTE_URL`) |
| `GOOGLE_MAPS_API_KEY`, `MAPBOX_API_KEY` | `Dispatch` maps and Street View |

## Release

```bash
./vendor/bin/pest
composer validate
git tag 1.0.1 && git push origin 1.0.1
```

Then run `composer update janmensik/pozarnipoplach-lib` in both apps.
