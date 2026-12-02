# sample-error-pages

Sample custom error pages for Heroku.

- `error.html` – shown on application errors (H10, H12, etc.)
- `maintenance.html` – shown when maintenance mode is on

## Usage

Host the files on a public URL (e.g. GitHub Pages), then set:

```
heroku config:set ERROR_PAGE_URL="https://boomlee.github.io/sample-error-pages/error.html" -a <app>
heroku config:set MAINTENANCE_PAGE_URL="https://boomlee.github.io/sample-error-pages/maintenance.html" -a <app>
```

Test the maintenance page with `heroku maintenance:on -a <app>` (and `maintenance:off` afterwards).
