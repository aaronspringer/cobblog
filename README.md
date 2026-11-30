# COBB log viewer

A single-page viewer for COBB Accessport CSV datalogs. Everything runs in the browser; logs you open are never uploaded.

- Pick any channels to plot, stack or overlay them on charts with a shared cursor and zoom.
- Compare two logs: open one, then "Compare with…" (or drop two CSVs at once). Log B is drawn dashed in the same colour, can be shifted in time or auto-aligned on the first 80% pedal moment (falls back to peak RPM), and the range table shows B − A averages.

## Default logs

The page opens the logs listed in `logs/defaults.json`:

```json
{
  "a": { "file": "first-log.csv",  "label": "Baseline" },
  "b": { "file": "second-log.csv", "label": "Rev 5" },
  "offset": 0
}
```

`file` is relative to `logs/`. Set `"b": null` to open a single log. `offset` (seconds, optional) shifts log B; leave it out to auto-align.

## Hosting on GitHub Pages

1. Put `index.html`, `.nojekyll` and the `logs/` folder at the root of a repository.
2. In the repository, go to Settings → Pages, choose "Deploy from a branch", pick `main` and `/ (root)`.
3. The site appears at `https://<user>.github.io/<repo>/` after a minute.

`index.html` has uPlot 1.6.30 (MIT) inlined, so there are no build steps or runtime dependencies besides Google Fonts. Opening `index.html` straight from disk works too, but browsers block loading the default logs from `file://`, so use Open log there.
