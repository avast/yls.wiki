# This is temporary flow until we have GithubActions release setup

1. Bump the version in `pyproject.toml` file
1. Write the changes to `CHANGELOG.md`
1. `git add .`
1. `git commit -m "Release v0.1.0"`
1. `git tag -a v0.1.0 -m "Release v0.1.0"`
1. `export PASS=???`
1. `poetry publish --dry-run --build --username __token__ --password $PASS`
1. `poetry publish --build --username __token__ --password $PASS`




We need two separate commits
1. release yls
1. release yls-yara + release pytest-yls + release VsCode extension

1. cd pytest-yls && poetry update yls
1. git add .
1. poetry publish --dry-run --build --username __token__ --password $PASS
1. poetry publish --build --username __token__ --password $PASS
1. cd plugins/yls-yara && poetry update yls
1. poetry publish --dry-run --build --username __token__ --password $PASS
1. poetry publish --build --username __token__ --password $PASS
1. git commit -m "Release plugins v1.1.0"


