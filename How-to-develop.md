## How to develop

Install YLS in development mode with all necessary dependencies.

```bash
poetry install
```

### Tests

You can run tests with the following command:

```bash
poetry run pytest
```

### Code style

YLS uses [black](https://github.com/psf/black) to format and check yls source code. In
order to format the code accordingly you can use prepared `poetry run poe format`.