# Language catalogs

Files from this folder are copied to `%APPDATA%\RustyWatch\Localization` on first launch.
Afterwards the app reads **only from `%APPDATA%`**, so you can add or edit translations
without rebuilding or reinstalling.

## Adding a language

1. Copy `en.json` to `<code>.json`, for example `de.json`.
2. Set `languageName` to the name of the language in that language.
3. Translate the values under `strings`.
4. In **App Settings** click **Reload languages**.

Missing keys fall back to English (`en.json`). Deleting a file from `%APPDATA%` restores
the bundled original on the next launch.

```json
{
  "languageName": "Deutsch",
  "strings": {
    "AppTitle": "Rusty Watch"
  }
}
```
