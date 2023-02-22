# This is temporary flow until we have GithubActions release setup

1. `git checkout master`
1. `git pull`
1. `export PASS=???`
1. Write the changes to `CHANGELOG.md`
1. Bump the version in `yls/version.py`, `pyproject.toml`, `pytest-yls/pyproject.toml`, `plugins/yls-yara/pyproject.toml`, `editors/vscode/package.json`
```bash
vim -p yls/version.py pyproject.toml pytest-yls/pyproject.toml plugins/yls-yara/pyproject.toml editors/vscode/package.json
```
1. `poetry publish --build --username __token__ --password $PASS`
1. Wait until new version of yls is published on the registry (this might take a few minutes). I usually run the following step until the yls is not updated to a correct (new) version
1. `cd pytest-yls && poetry update yls`
1. `poetry publish --build --username __token__ --password $PASS`
1. `cd plugins/yls-yara && poetry update yls`
1. `poetry publish --build --username __token__ --password $PASS`
1. `cd editors/vscode`
1. `yarn vsce package -o vscode-yls.vsix`
1. Publish the package via web intreface for vscode marketplace
1. `export TOKEN=???`
1. `yarn ovsx publish vscode-yls.vsix -p $TOKEN`
1. `git add .`
1. `git commit -m "Release plugins v0.1.0"`
1. `git tag -a v0.1.0 -m "Release v0.1.0"`
1. `git push origin master --tags`

NOTE: Sometimes to make sure that the build working I execute with `--dry-run` and then `rm -rf dist`
```bash
poetry publish --dry-run --build --username __token__ --password $PASS
```
