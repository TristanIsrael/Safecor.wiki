This page describes the quality process and the tests made for Safecor.

## Unit tests

The python source code is covered with unit tests. It includes the [library](https://github.com/TristanIsrael/Safecor/tree/main/python/lib) and part of the scripts in [safecor-core](https://github.com/TristanIsrael/Safecor/tree/main/setup/packages/safecor/safecor-core).

### Run the tests and verify quality

The tests can be ran in a python environment following this procedure (on Alpine Linux):

```
tests.sh

# Install python3 
apk add python3 py3-pip
python3 -m pip install --upgrade pip
python3 -m venv .venv

# Install dependencies
source .venv/bin/activate
cd python
python3 -m pip install -r requirements.txt
python3 -m pip install black ruff mypy coverage bandit pip-audit

# Format check            
black --check .
    
# Lint
ruff check .

# Type checking
mypy .

# Unit tests and calculate coverage
coverage run --omit="tests/*,*/tests/*" -m unittest discover -s tests -v
coverage report --fail-under=80
```

## Functional and non-regression tests

The [Tests app](https://github.com/TristanIsrael/Safecor/tree/main/python/tests) is designed to run all functional and non-regression tests on a fully compatible system.

### Run the tests

- Download the [ISO image](https://www.alefbet.net/github/safecor/iso/safecor-tests-x86_64.iso)
- Put it on a USB key using `Rufus` or `dd`
- Boot on the USB key