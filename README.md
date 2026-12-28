# PersianBridge Translation Check

Catch a renamed field before a translated message reaches users. For example, a Persian invoice may look correct while `%(amount).2f` has become `%(fee).2f`. The application still supplies `amount`, so rendering the message can fail.

This free GitHub Action checks one bilingual CSV, gettext PO or pair of JSON files per step. It compares supported placeholders and finds missing or extra JSON keys. It runs on the workflow runner with no model, account token or translation service required.

## Quick start

Save this workflow as `.github/workflows/translations.yml` in a repository containing `locale/en.json` and `locale/fa.json`. Change the filenames to match your project.

```yaml
name: Check translations
on: [pull_request]
permissions:
  contents: read
jobs:
  translations:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          persist-credentials: false
      - uses: actions/setup-python@v5
        with:
          python-version: '3.12'
      - uses: kashkolitranslations-creator/persianbridge-check@v1.0.0
        with:
          source: locale/en.json
          target: locale/fa.json
```

For a bilingual CSV or a PO catalogue, replace the last step with one of these steps.

```yaml
      - uses: kashkolitranslations-creator/persianbridge-check@v1.0.0
        with:
          target: locale/messages.po
      - uses: kashkolitranslations-creator/persianbridge-check@v1.0.0
        with:
          target: locale/bilingual.csv
```

## Inputs and results

| Input | When to use it | Example |
| --- | --- | --- |
| `target` | Always required. A UTF-8 file under the workspace root. | `locale/fa.json` |
| `source` | Required for paired JSON only. Omit for CSV and PO. | `locale/en.json` |

JSON uses nested objects with string leaves. CSV requires unique headers including `source` and `target`. PO supports translated singular entries and plural forms, with counts of fuzzy, untranslated and obsolete entries skipped. Check plural conventions for your locale. Use files up to 5 MB.

The checker reports numbered findings and totals. It exits 0 for no findings on eligible rows, 1 for review findings and 2 for a setup or input problem. Both nonzero outcomes fail the step. It leaves the files unchanged. A pass cannot establish meaning, factual accuracy or suitability for publication.

## Try it

[Matching CSV](https://github.com/kashkolitranslations-creator/persianbridge-check/blob/main/examples/precision.csv) should pass. [Changed CSV](https://github.com/kashkolitranslations-creator/persianbridge-check/blob/main/examples/precision-mismatch.csv) should report `row 1: placeholder_mismatch`. The [integration workflow](https://github.com/kashkolitranslations-creator/persianbridge-check/actions/workflows/check.yml) tests all three formats and expects the two deliberately broken examples to fail.

## How it runs

Use Linux with Bash and Python 3.10 or newer. The composite action pins [PersianBridge AI](https://github.com/kashkolitranslations-creator/persianbridge-ai/tree/c37447918cde5002d9d72845a545c34c86887478) by full commit. CSV and JSON need only Python. For PO files the runner downloads a hash-checked polib wheel into a temporary directory. Use reviewed commit SHAs for production workflows and keep sensitive translations and file names out of public repositories and logs.

Read the [format limits](https://github.com/kashkolitranslations-creator/persianbridge-ai/blob/c37447918cde5002d9d72845a545c34c86887478/docs/CATALOG.md). Report issues with fictional examples only. Released under the MIT licence.
