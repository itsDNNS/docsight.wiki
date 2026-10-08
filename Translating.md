# Translating DOCSight

DOCSight uses JSON-based translation files. This guide explains how to add a new language or improve an existing translation. The short version is also in [CONTRIBUTING.md](https://github.com/itsDNNS/docsight/blob/main/CONTRIBUTING.md#internationalization-i18n).

**Existing core languages (24):** Български (bg), Čeština (cs), Dansk (da), Deutsch (de), Ελληνικά (el), English (en), Español (es), Eesti (et), Suomi (fi), Français (fr), Gaeilge (ga), Hrvatski (hr), Magyar (hu), Italiano (it), Lietuvių (lt), Latviešu (lv), Norsk bokmål (nb), Nederlands (nl), Polski (pl), Português (pt), Română (ro), Slovenčina (sk), Slovenščina (sl), Svenska (sv)

## File Structure

```
app/
  i18n/                          # Core UI strings
    en.json                      # Source of truth
    de.json, fr.json, ...        # One file per core language
  glossary_i18n/                 # Translated glossary articles, one file per language
  modules/
    <module>/i18n/en.json        # Module strings (English source catalog)
    <module>/i18n/<lang>.json    # Translated module strings, one file per core language
```

- **`app/i18n/en.json`** is the source of truth for core strings; every key must exist there first.
- **Module strings** live in each module's `en.json`, with optional `<lang>.json` files next to it. Missing module keys fall back to English.
- **`template.json`** is not tracked in the repository. Generate it locally when you need an empty skeleton (see below).

> **Main branch (`latest`):** every built-in module with strings ships a complete catalog for all 24 core languages: backup, BNetzA, BQM, Before/After Comparison, Connection Monitor, German TKG compensation, Evidence Journey, Incident Journal, Modulation, MQTT, Reports, Smokeping, Speedtest, and Weather. A contract test requires every key, placeholder, and protected term in each of them. In the `v2026-09-16.1` release, only `reports`, `modulation`, and `de_tkg_compensation` own translated catalogs and the other built-in modules keep `en.json` only.
>
> The Incident Journal also reads its icon keywords from these catalogs (`icon_keywords_*`), so translate them as comma-separated words people would actually write in that language.

## Adding a New Core Language

1. Generate the template from the current English source catalog:

   ```bash
   python scripts/i18n_check.py --generate
   ```

   This writes `app/i18n/template.json` locally.
2. Copy it to `app/i18n/<lang>.json`, using the ISO 639-1 two-letter code (for example `is.json` for Icelandic).
3. Fill in `_meta`:

   ```json
   {
     "_meta": {
       "language_name": "Íslenska",
       "flag": "🇮🇸"
     },
     ...
   }
   ```

   `language_name` uses the native spelling and is shown in the language picker; `flag` is a flag emoji. Module files do not have `_meta`.
4. Translate the values. Keep the keys unchanged.
5. Validate:

   ```bash
   python scripts/i18n_check.py --validate
   ```

   If keys are missing or extra compared to `en.json`, the script lists them.
6. Run DOCSight, switch to your language in **Settings > Appearance and language > Language** (**Settings > General** in the `v2026-09-16.1` release), and walk through the main views to check for truncation, missing strings, or formatting issues.
7. Open a PR, for example titled `i18n: add Icelandic translation`, and mention whether you can keep the translation updated when new strings are added.

We prefer new languages to be contributed by people who actually use DOCSight in that language, so the translation sounds natural and stays maintained.

### Rules

- Translate **values only**, never keys.
- Keep HTML tags (e.g. `<b>`, `<a href='...'>`) intact.
- Keep placeholders like `{dir}`, `{count}`, `{name}` intact.
- Keep protected terms such as `DOCSight`, `DOCSIS`, `SC-QAM`, `dBmV`, `Apprise`, and `Smokeping` unchanged; the catalog contract test checks them.
- Arrays (like `month_names` and `isp_options`) must have the **same number of elements** as `en.json`, unless the list is provider options. Translate each element in order.

## Updating an Existing Translation

When new keys are added to `en.json`, existing translations are missing those keys until someone adds them. Run validation to find them:

```bash
python scripts/i18n_check.py --validate
```

When you change core UI strings in a pull request, update **all** existing core language files. When you change strings of a built-in module, update its `en.json` and all of its language files; `python scripts/i18n_check.py --validate` checks the module catalogs as well. Community modules can ship only `en.json` and fall back to English.

## Tips

- **Partial translations work.** Missing keys fall back to English at runtime.
- **`en.json` is always the source of truth.** Never add a key to a translation file that does not exist in `en.json`.
- **Use a JSON-aware editor** to catch syntax errors (trailing commas, missing quotes) before committing.
- Dates, times, and numbers are formatted with the selected language's locale conventions; you do not translate date formats.
