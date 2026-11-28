# Contributing

Thanks for your interest in improving the Finance AI Quality Benchmark. Contributions of all sizes are welcome: new test cases, bug fixes, documentation and new model providers.

## Getting started

```bash
git clone https://github.com/pars1905/finance-ai-quality-benchmark
cd finance-ai-quality-benchmark
python -m pip install -e .
python -m unittest discover -s tests -v
node --test web/tests/valuation.test.mjs
```

No API keys are needed to run the tests or the baseline control.

## Good first contributions

- **New test cases.** Add a question with its source facts, exact source IDs and a reference answer. For cases based on real filings, record the filing URL, accession number, table location, period and units, as in `finance_benchmark/data/real_filings_v1.json`.
- **Hard cases.** Wrong period, missing evidence, unit mix-ups, inflation-adjusted comparatives, and correct numbers with wrong reasoning.
- **Providers.** Support for more model APIs in `finance_benchmark/__main__.py`.
- **Docs.** Clearer examples, translations, or a walkthrough of a real evaluation run.

## Rules for data

- Never commit confidential, employer or client data.
- Use only public, licensed sources and cite them exactly.
- Keep synthetic and real-filing datasets separate so results are never mixed.
- Never commit API keys or `results/` output.

## Pull requests

1. Open an issue first for larger changes, so we can agree on the approach.
2. Keep each pull request focused on one change.
3. Add or update tests; CI must pass.
4. Describe what you changed and how you checked it.

By contributing, you agree that your contributions are licensed under the MIT License.
