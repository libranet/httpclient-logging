[![Testing](https://img.shields.io/github/actions/workflow/status/libranet/httpclient-logging/testing.yaml?branch=main&longCache=true&style=flat-square&label=tests&logo=GitHub%20Actions&logoColor=fff%22)](https://github.com/libranet/httpclient-logging/actions/workflows/testing.yaml)
[![Linting](https://img.shields.io/github/actions/workflow/status/libranet/httpclient-logging/linting.yaml?branch=main&longCache=true&style=flat-square&label=linting&logo=GitHub%20Actions&logoColor=fff%22)](https://github.com/libranet/httpclient-logging/actions/workflows/linting.yaml)
[![Read the Docs](https://readthedocs.org/projects/httpclient-logging/badge/?version=latest)](https://httpclient-logging.readthedocs.io/en/latest/)
[![Codecov](https://codecov.io/gh/libranet/httpclient-logging/branch/main/graph/badge.svg?token=LYGLIDTNVX)](https://codecov.io/gh/libranet/httpclient-logging)
[![PyPi Package](https://img.shields.io/pypi/v/httpclient-logging?color=%2334D058&label=pypi%20package)](https://pypi.org/project/httpclient-logging/)
[![MIT License](https://img.shields.io/badge/license-MIT-blue.svg)](https://github.com/libranet/httpclient-logging/blob/main/docs/license.md)

## Installation

Install via pip:

```bash
> pip install httpclient-logging
```

Install via uv:

```bash
> uv add httpclient-logging
```

Install via poetry:

```bash
> poetry add httpclient-logging
```

## Usage

Nothing to import or call: once installed, the package configures itself at the start of every Python process.
It sets `http.client.HTTPConnection.debuglevel` to `1` and replaces the `print`-calls in `http.client` with
`logging.getLogger("http.client").debug(...)`.

The request and response headers that `http.client` (and therefore `urllib`, `requests`, `urllib3`, ...) normally
prints to stdout now go to the `http.client` logger at `DEBUG` level. Configure logging as usual to see them:

```python
import logging

logging.basicConfig(level=logging.DEBUG)
logging.getLogger("http.client").setLevel(logging.DEBUG)
```

To turn it off again in a running process, call `httpclient_logging.patch.undo()`.

## Registered sitecustomize-entrypoint

The `httpclient_logging.patch:configure`-function is registered as a `sitecustomize`-entrypoint in our
`pyproject.toml`:

```toml
[project.entry-points."sitecustomize"]
httpclient_logging = "httpclient_logging.patch:configure"
```

Sitecustomize and all its registered entrypoints will be executed at the start of *every* python-process.
For more information, please see [sitecustomize-entrypoints](https://pypi.org/project/sitecustomize-entrypoints/)

## Compatibility

[![Python Version](https://img.shields.io/pypi/pyversions/httpclient-logging?:alt:PyPI-PythonVersion)](https://pypi.org/project/httpclient-logging/)
[![PyPI - Implementation](https://img.shields.io/pypi/implementation/httpclient-logging?:alt:PyPI-Implementation)](https://pypi.org/project/httpclient-logging/)

`httpclient-logging` requires Python 3.8+ and is tested on CPython 3.9 to 3.14.

## Notable dependencies

- [sitecustomize-entrypoints](https://pypi.org/project/sitecustomize-entrypoints/)
