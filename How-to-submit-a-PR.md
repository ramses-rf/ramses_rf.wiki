### Create a dev environment
First, download the repo, and set up a Python virtual environment:
```
> git clone https://github.com/zxdavb/ramses_rf
> cd ramses_rf
> cat pyproject.toml | grep requires-python
  requires-python = ">=3.11"  # e.g. @enum.verify(enum.EnumCheck)
> python3.13 -m venv venv
> source ./venv/bin/activate
```

Then, install all the dependencies:
```
> pip install -r requirements_dev.txt
...
```

Finally, install the pre-commit hooks, and confirm all tests pass:
```
> pre-commit install --install-hooks
pre-commit installed at .git/hooks/pre-commit
> pre-commit run -a
ruff.....................................................................Passed
ruff-format..............................................................Passed
codespell................................................................Passed
...
```