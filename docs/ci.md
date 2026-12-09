# Continuous integration

`ci.yml` validates Python 3.14.7 distributions on Ubuntu 24.04 and macOS 15 with
uv 0.12.8. Ubuntu builds a wheel from the sdist, checks metadata and licenses,
runs the full package tests against that wheel, checks strict Twine metadata,
and installs both distributions in separate clean environments. macOS downloads
the same wheel, loads the provider entry point, and checks that public asset
lookups and source preparation reject symlinks on the runner's filesystem.
PRs and pushes to main run Ruff in `quality.yml`. Manual validation and releases
also run Ruff in the package validation script.

On PRs, pushes, and releases, Ubuntu resolves the candidate's Toolframe
dependencies from PyPI and records their versions and SHA-256 hashes.
macOS and the latest-SDK check use those verified files. The minimum-SDK check
resolves compatible dependencies at the declared SDK floor. Standalone weekly
checks resolve the latest compatible stable releases at run time.
For the local commands, the validator writes the selection alongside
`build/release-dist` in `build/release-dist-selection`. Pass `--selection PATH`
to both commands to share it from another location.

`quality.yml` checks branch naming, Ruff lint and formatting, and Conventional
Commit messages and PR titles. Third-party Actions are pinned to commit IDs.
Dependabot groups Action version and security updates into compliant branches.

Run the same validation locally:

```sh
python3.14 scripts/validate_release.py --output build/release-dist
python3.14 scripts/validate_release.py --check-wheel build/release-dist
```

Use a new output directory for each run. Pass `--wheelhouse PATH` for explicit
prepublication dependency wheels. CI retains only successfully validated
wheel/sdist artifacts for 14 days. Browser qualification and installed Core
application acceptance remain separate checks; see [Contributing](../CONTRIBUTING.md).
