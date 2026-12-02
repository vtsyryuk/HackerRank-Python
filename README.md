[![CI](https://github.com/vtsyryuk/HackerRank-Python/actions/workflows/pythonpackage.yml/badge.svg?branch=master)](https://github.com/vtsyryuk/HackerRank-Python/actions/workflows/pythonpackage.yml)

## Development

Python 3.15 and [uv](https://docs.astral.sh/uv/getting-started/installation/) are required.
`uv` can install the Python version specified in `.python-version` automatically.
Install the project and its locked development dependencies, then run the checks:

```sh
uv sync --locked
uv run --locked ruff check .
uv run --locked ruff format --check .
uv run --locked pytest
uv build
```

Run `uv run ruff format .` to format the code and `uv lock` when updating
dependencies. Commit `uv.lock` with dependency changes.

## SonarCloud

See [the SonarCloud setup guide](.github/SONARCLOUD.md) for analysis, coverage, activation and quality-gate behavior.
