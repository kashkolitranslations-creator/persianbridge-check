# PersianBridge Translation Check

Catch a renamed field before a translated message reaches users. For example, a Persian invoice may look correct while `%(amount).2f` has become `%(fee).2f`. The application still supplies `amount`, so rendering the message can fail.

This free GitHub Action checks one bilingual CSV, gettext PO or pair of JSON files per step. It compares supported placeholders and finds missing or extra JSON keys. It runs on the workflow runner with no model, account token or translation service required.

[Try the inherited-warning example](#compare-with-a-previous-version) · [Report a public integration](https://github.com/kashkolitranslations-creator/persianbridge-ai/issues/new?template=integration.md) · [See the audit](https://kashkolitranslations-creator.github.io/persianbridge-ai/impact.html)

## Quick start

[Copy a complete workflow](examples/translation-check.yml) · [Check the same files locally](https://github.com/kashkolitranslations-creator/persianbridge-ai/blob/main/docs/START.md) · [راهنمای فارسی](https://github.com/kashkolitranslations-creator/persianbridge-ai/blob/main/README.fa.md)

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
      - uses: kashkolitranslations-creator/persianbridge-check@v1.1.1
        with:
          source: locale/en.json
          target: locale/fa.json
```

For a bilingual CSV or a PO catalogue, replace the last step with one of these steps.

```yaml
      - uses: kashkolitranslations-creator/persianbridge-check@v1.1.1
        with:
          target: locale/messages.po
      - uses: kashkolitranslations-creator/persianbridge-check@v1.1.1
        with:
          target: locale/bilingual.csv
```

## Inputs and results

| Input | When to use it | Example |
| --- | --- | --- |
| `target` | Always required. A UTF-8 file under the workspace root. | `locale/fa.json` |
| `source` | Required for paired JSON only. Omit for CSV and PO. | `locale/en.json` |

For v1.1.0, optional inputs include `baseline` for the previous target, `baseline-source` for the matching previous JSON reference, and `gnu-digits` for translated GNU gettext integers. Use `gnu-digits: 'true'` only for PO files where the runtime accepts local digit flags. See the [format limits](https://github.com/kashkolitranslations-creator/persianbridge-ai/blob/main/docs/CATALOG.md#localised-integer-digits-in-gnu-gettext).

JSON uses nested objects with string leaves. CSV requires unique headers including `source` and `target`. PO supports translated singular entries and plural forms, with counts of fuzzy, untranslated and obsolete entries skipped. Check plural conventions for your locale. Use files up to 5 MB.

Since v1.1.1, the checker also detects missing or extra anonymous brace fields (`{}`). Literal empty objects and semantic argument order require human review. The checker reports numbered findings and totals. It exits 0 for no findings on eligible rows, 1 for review findings and 2 for a setup or input problem. Both nonzero outcomes fail the step. It leaves the files unchanged. A pass cannot establish meaning, factual accuracy or suitability for publication.

## Compare with a previous version

Version 1.1.0 supports an optional `baseline` input. The original v1.0.0 release runs full checks only. Pin a reviewed commit containing the new inputs when using this mode. Use a trusted previous snapshot and a different path for the proposed translation. For paired JSON also give `baseline-source` for the earlier reference. All paths must be inside the workspace.

For example, running with `target: examples/review-current.csv` and `baseline: examples/review-base.csv` reports one existing warning without failing. Substituting `examples/review-regression.csv` replaces it with a different warning, so the step fails. Exit code 2 still fails on invalid inputs. Rerun without a baseline to see whether the entire catalogue is clear. See the [comparison guide](https://github.com/kashkolitranslations-creator/persianbridge-ai/blob/main/docs/CATALOG.md#compare-with-a-previous-version).

## Try it

To test without adding any third-party action to your workflow, clone this repository and run these commands from its root. These commands use a checked-out copy of the underlying checker and Python 3.10 or newer.

```sh
git clone https://github.com/kashkolitranslations-creator/persianbridge-ai.git checker
git -C checker checkout --detach afab924b74f88fa555752f14f227142aaf610f48
python checker/catalog.py examples/review-current.csv --baseline examples/review-base.csv
python checker/catalog.py examples/review-regression.csv --baseline examples/review-base.csv
```

The first comparison passes and the second fails with a new placeholder warning. No example data leaves your machine. Try a copy of your own public file after checking the behaviour.

[Matching CSV](https://github.com/kashkolitranslations-creator/persianbridge-check/blob/main/examples/precision.csv) should pass. [Changed CSV](https://github.com/kashkolitranslations-creator/persianbridge-check/blob/main/examples/precision-mismatch.csv) should report `row 1: placeholder_mismatch`. The [integration workflow](https://github.com/kashkolitranslations-creator/persianbridge-check/actions/workflows/check.yml) tests all three formats and expects deliberately broken examples to fail.

## How it runs

Use Linux with Bash and Python 3.10 or newer. The composite action pins [PersianBridge AI](https://github.com/kashkolitranslations-creator/persianbridge-ai/tree/afab924b74f88fa555752f14f227142aaf610f48) by full commit. CSV and JSON need only Python. For PO files the runner downloads a hash-checked polib wheel into a temporary directory. Use reviewed commit SHAs for production workflows and keep sensitive translations and file names out of public repositories and logs.

Read the [format limits](https://github.com/kashkolitranslations-creator/persianbridge-ai/blob/afab924b74f88fa555752f14f227142aaf610f48/docs/CATALOG.md). Report issues with fictional examples only. Released under the MIT licence.
