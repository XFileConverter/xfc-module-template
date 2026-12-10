# xfc-module-template

[Copier](https://copier.readthedocs.io) template for every XFileConverter module: core, manager,
entry points, converters, internal formats and libraries.

## Create a module

The easy way, from [xfc-dev](https://github.com/XFileConverter/xfc-dev) (renders, creates the
GitHub repo, pushes, applies the standard repo settings):

```sh
./xfcdev.py new-module converter pillow --description "Raster images via Pillow"
```

By hand:

```sh
copier copy gh:XFileConverter/xfc-module-template xfc-conv-pillow
```

| Kind | Asks for name | Module id | Repo |
|---|---|---|---|
| converter | `pillow` | `conv.pillow` | `xfc-conv-pillow` |
| format | `raster` | `fmt.raster` | `xfc-format-raster` |
| entrypoint | `cli` | `entry.cli` | `xfc-cli` |
| library | `imaging` | `lib.imaging` | `xfc-lib-imaging` |
| core | – | `xfc.core` | `xfc-core` |
| manager | – | `xfc.manager` | `xfc-manager` |

## What you get

- `pyproject.toml` with the `[tool.xfc]` manifest pre-filled for the kind
- `src/<package>/` layout, with `plugin.py` (converters) or `main.py` (entry points)
- smoke tests, ruff config, `.python-version`
- `.github/workflows/ci.yml` and `release.yml`, thin callers of the org's reusable workflows
- Dependabot for GitHub Actions and uv
- `.copier-answers.yml`, so the module can later take template changes with `copier update`

## Updating existing modules

When this template changes, run `copier update` in each module repo (or
`./xfcdev.py update-template --all`) and review the diff.

## Developing the template

Files under `template/` ending in `.jinja` are rendered; everything else is copied verbatim
(that's why the workflow files, which contain `${{ }}`, have no `.jinja` suffix).
CI renders every kind and validates, lints and tests the result.
