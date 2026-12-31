# TOTStats Translations

Community translations for [OutlastTrialsStats](https://outlasttrialsstats.com), the stats platform for *The Outlast Trials*.

This repository holds only the texts of the website. Translating happens right here through pull requests, no
account on a translation platform needed and no developer skills required.

**Want to see TOTStats in your language? [Start here.](CONTRIBUTING.md)**

## Completeness

<!-- BEGIN COMPLETENESS TABLE -->
| Locale | Language | Translated | Complete |
| ------ | -------- | ---------- | -------- |
| `en-US` | English (source) | 2779 / 2779 | 100% |
| `it-IT` | Italian — Italiano | 2469 / 2779 | 88.8% |
| `zh-CN` | Chinese (Simplified) — 中文 | 1968 / 2779 | 70.8% |
| `tr-TR` | Turkish — Türkçe | 1876 / 2779 | 67.5% |
| `de-DE` | German — Deutsch | 896 / 2779 | 32.2% |
| `ru-RU` | Russian — Русский | 839 / 2779 | 30.1% |
| `fr-FR` | French — Français | 747 / 2779 | 26.8% |
| `es-ES` | Spanish — Español | 726 / 2779 | 26.1% |
| `pl-PL` | Polish — Polski | 677 / 2779 | 24.3% |
| `ar-SA` | Arabic — العربية | 663 / 2779 | 23.8% |
<!-- END COMPLETENESS TABLE -->

Anything that is not translated yet (`null`) shows up in English on the website, so an incomplete language never
breaks anything.

## How it works

1. You edit the file of your language in [`locales/`](locales/) and open a pull request.
2. An automated check makes sure placeholders and formatting are intact.
3. Once a maintainer merges it, a pull request with your changes is opened in the website's repository and goes
   live with the next deployment.

`locales/en-US.json` is the source language. It comes from the website and new texts are added automatically.
You are welcome to correct typos or wording in it, but do not add or remove entries and keep every `{placeholder}`.

## For maintainers

```sh
node scripts/validate.mjs          # the checks CI runs
node scripts/validate.mjs --fix    # repair formatting, key order and missing keys
node scripts/status.mjs            # print the completeness table
node scripts/status.mjs --write-readme
```

Plain Node 20 or newer, no `npm install` needed.

## License

[MIT](LICENSE). Translations are contributed under the same license.
