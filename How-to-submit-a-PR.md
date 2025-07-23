### Create a dev environment
First, download the repo, and set up a Python virtual environment:
```bash
> git clone https://github.com/zxdavb/ramses_rf

> cd ramses_rf

> cat pyproject.toml | grep requires-python
requires-python = ">=3.11"  # use this version of Python, or newer

> python3.13 -m venv venv

> source ./venv/bin/activate
```

Then, install all the dependencies:
```bash
> pip install -r requirements_dev.txt
Collecting...
```

Finally, install the pre-commit hooks, and confirm all tests pass:
```bash
> pre-commit install --install-hooks
pre-commit installed at .git/hooks/pre-commit

> pre-commit run -a
ruff.....................................................................Passed
ruff-format..............................................................Passed
codespell................................................................Passed
...
```

### Before submitting a PR
1. Check the pre-commit tests pass:
```bash
> pre-commit run -a
```

2. Check mypy tests pass:
```bash
> mypy
```

3. Check pytest tests pass:
```bash
> pytest tests
```

4. 
To fix import sorts flagged (but not fixed) by `ruff format`, run:
```bash
> ruff check --select I --fix
```

If all the above pass, then you can submit your PR!