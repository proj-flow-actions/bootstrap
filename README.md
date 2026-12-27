# Bootstrap

Prepares a runner for a [Project Flow](https://github.com/mzdun/proj-flow) project:
optionally checks out the code, sets up Python (and CMake, if asked), restores
the `.venv` cache and runs `python ./.flow/flow.py bootstrap`.

## Usage

```yaml
steps:
  - uses: proj-flow-actions/bootstrap@v1
    with:
      checkout: true
```

The action expects `.flow/flow.py` in the working directory. Either check out
the repository beforehand, or set `checkout: true`.

### With a specific CMake

```yaml
steps:
  - uses: proj-flow-actions/bootstrap@v1
    with:
      checkout: true
      python-version: "3.12"
      cmake-version: "^4.20.0"
      cache-prefix: venv-cmake<CMAKE>
```

## Inputs

| Name | Default | Description |
| ---- | ------- | ----------- |
| `python-version` | from `.python-version` | Version range or exact version of Python or PyPy, in SemVer range syntax. Passed to [`actions/setup-python`](https://github.com/actions/setup-python). |
| `cmake-version` | *(none)* | Version range or exact version of CMake, e.g. `3.28.3`, `~3.28.0`, `^3.25.0` or `latest`. When set, CMake (and Ninja) are installed with [`lukka/get-cmake`](https://github.com/lukka/get-cmake). When unset, the runner's own CMake is left as is. |
| `cache-prefix` | `flow-venv` | Prefix of the `.venv` cache key. The tokens `<PYTHON>` and `<CMAKE>` are replaced with the `major.minor.patch` versions of the installed Python and CMake. `<CMAKE>` uses the CMake from `cmake-version`, or the runner's own, and fails the step when no CMake is available. |
| `checkout` | `false` | Whether to check out the repository with [`actions/checkout`](https://github.com/actions/checkout). |
| `submodules` | `false` | Used with `checkout`: `true` to check out submodules, `recursive` to check them out recursively. |

## Outputs

| Name | Description |
| ---- | ----------- |
| `python-version` | The installed Python or PyPy version. |
| `python-path` | The absolute path to the Python or PyPy executable. |
| `cmake-path` | The path to the installed CMake executable; empty when `cmake-version` was not set. |
| `cache-prefix` | The cache prefix after `<PYTHON>` and `<CMAKE>` were replaced. |
| `cache-hit` | Whether the virtual environment was restored from an exact cache key match. |

## Caching

The `.venv` directory is cached under the key

```text
<cache-prefix>-<runner OS>-<runner arch>-py<Python version>-<hash of the requirements>
```

so environments are never shared between operating systems, architectures
or Python versions. The last part is a common hash of `.flow/flow.py` and, if
the project has one, `.flow/requirements.txt`. When either of them changes, the
newest cache with the same prefix, OS, architecture and Python version is
restored and the bootstrap step brings it up to date.

## Versioning

Releases follow [SemVer](https://semver.org/). Besides the exact `vX.Y.Z`
tags, the floating `vX` and `vX.Y` tags always point to the latest matching
release, so `@v1` picks up new features and fixes without breaking changes.
