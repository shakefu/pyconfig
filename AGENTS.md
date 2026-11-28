# pyconfig

Python singleton configuration module with a CLI and optional etcd-backed
settings. See [README.md](README.md) for user-facing behavior and examples.

## Layout

- `pyconfig/__init__.py` — `Config` and etcd singletons; loads `pyconfig`
  entry points, then `localconfig`.
- `pyconfig/scripts.py` — `pyconfig` CLI (`pyconfig.scripts:main`).
- `test/` — pytest suite. `test/ssl/` certs are not used by any test.
- `test1/`, `test2/` — fixture packages exposing `pyconfig` entry points; not
  installed by `uv sync`.
- `localconfig.py` — root fixture `Config.load()` imports from `sys.path`;
  `test_localconfig_py_actually_works` depends on it.
- `script/docs` — no-op stub the CI docs job calls.

## Required

- Install both hook stages: `prek install -t pre-commit -t commit-msg`.
- Use conventional commits; commitlint checks them and semantic-release
  derives versions and release notes from them on `main`.
- Keep `uv.lock` in sync with `pyproject.toml` (`uv lock`); the `uv-lock` hook
  and CI enforce it.
- Support Python 3.10-3.13; CI tests and lints the whole range.

## Commands

```bash
uv sync --locked --all-extras --dev   # add --group etcd for etcd3
uv run pytest                         # coverage via pyproject addopts
prek run --all-files                  # lint gate CI runs
```

`test/test_etcd.py` skips the whole module unless `etcd3` is installed and
`PYCONFIG_ETCD_HOSTS` is set; `test/test_etcd_client.py` uses a fake `etcd3`.

## Key libraries

- `pytool` — `pytool.lang.Namespace` and `pytool.json.from_json`.
- `etcd3` (`etcd` dependency group) — etcd v3 client; `protobuf` stays
  `<3.21` because `etcd3` 0.12 breaks on protobuf 4+.

## Maintaining this index

- Update the affected `AGENTS.md` files in the same change when files or
  directories are added, removed, or repurposed, or when code changes make
  an index entry stale.
- Keep indexes brief: record semantic entry points and non-obvious
  constraints; link to existing documentation instead of duplicating it.
- Add a directory index only when it provides useful navigation beyond its
  parent; omit generated, vendored, and fixture trees.
- Do not add `CLAUDE.md` files; Claude Code reads `AGENTS.md` natively, and
  a `CLAUDE.md` anywhere in the tree stops every `AGENTS.md` from loading.
