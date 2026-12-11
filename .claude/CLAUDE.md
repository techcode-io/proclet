# proclet

Public Python 3.12+ library (`uv` + `poe` tasks), published on PyPI as `proclet`.
Code in `src/proclet/`: `process.py` (`Command`, process types, `ProcessObserver`),
`bind.py` (`Bind`), `env.py` (`EnvCmd`, `PathCmd`), `errors.py` (exceptions),
`redirect.py` (redirect types, `strip_redirect`). Private modules (`_io.py`, `_platform.py`,
`_streams.py`) use plain names, no leading underscore. `__init__.py` re-exports the public
API with `__all__` - `proclet` is the only import path users should rely on. `py.typed` ships.
No runtime dependencies - keep it that way.

## Commands
- `uv run poe test` - run full test suite (`pytest tests`, `asyncio_mode = "auto"`)
- `uv run poe lint` - `ruff check src/proclet`, then checks the whole project is formatted as `fmt` leaves it
  (`ruff check --select I`, `ruff format --check`, README examples included), then
  `ty check src/proclet` (`python-platform = "all"`)
- `uv run poe fmt` - `ruff check --select I --fix` + `ruff format`
- `uv run poe env:configure` - install pre-commit hooks (ruff, LF line endings, gitlint)
- Lint only covers `src/proclet`; ruff run over `scripts/` or `tests/` reports a few
  warnings that CI ignores.
- `ruff format` also formats Python code blocks inside `README.md`.

## Docs site
- VitePress site in `docs/` (own `package.json`/`package-lock.json`, Node only needed for
  docs). `uv run poe docs:install` (`npm ci`), `docs:dev`, `docs:build`.
- `docs/reference/api.md` is generated (gitignored) by `poe docs:api` (`scripts/api_docs.py`,
  griffe2md): it adds `{#proclet.X}` heading anchors, unlinks non-proclet refs and renders
  type aliases itself. A new name in `__all__` must go in its `CONFIG["members"]` (or be a
  `type` alias with a docstring), else the script fails.
- Guide pages in `docs/guide/` are the only copy of the how-tos: the README's Usage section
  just links to their sections (`.../guide/<page>#<heading-slug>`), so renaming a guide
  heading means updating that link.
- Recipes in `docs/recipes/` each solve one problem (titled like the search query), stdlib
  version first, then `proclet`; list new ones in `recipes/index.md` and the sidebar.
- Custom theme in `docs/.vitepress/theme/` (extends the default): tokens in `custom.css`
  (teal = stdout/data flow and brand, amber = stderr/warnings only), fonts self-hosted via
  Fontsource (Schibsted Grotesk, IBM Plex Mono), Vitesse code theme. The home page hero
  slots in `HeroPipeline.vue` (animated SVG, off under reduced motion) and
  `InstallCommand.vue`; `docs/index.md` holds the subprocess-vs-proclet comparison (README's
  Motivation example, verbatim) and the capabilities list. `vitepress preview` caches the
  build: restart it after rebuilding.
- `docs/package.json` overrides `vite` to 6.4.x: VitePress 1.6.4 requires vite 5, whose
  dev server has security advisories only fixed in vite 6.4.4+. Bump the override for new
  vite 6 patches; drop it once on a VitePress release built on a patched vite (2.x).
- `.github/workflows/docs.yml` builds on PRs (VitePress fails on dead links) and deploys
  `main` to GitHub Pages (`base: "/proclet/"`).

## Tests
- Tests must run on POSIX and Windows: spawn `tests/portable.py` helpers (`py(...)`, `cat()`,
  `echo()`, `sleep()`...), never POSIX tools (`sh`, `cat`, `head`...).
- Mark POSIX-only behaviour (`user`/`group`/niceness) with `posix_only` / `skipif(win32)`.
- Unit tests of platform branches (`_platform.*`) monkeypatch `sys.platform` either way
  (`"win32"` or `"linux"`), never rely on the host OS.
- Env tests: a child Python with an empty env still sees `LC_CTYPE`/`__CF_USER_TEXT_ENCODING`
  on macOS, so assert on a sentinel var and spawn with `MINIMAL_ENV` (Windows needs `SYSTEMROOT`).

## Environment
- `uv run ...` fails with "Operation not permitted" under the default Claude sandbox (it
  needs `~/.cache/uv`) - rerun with the sandbox disabled.

## Commits
- gitlint enforces a title prefix: `build|ci|docs|feat|fix|perf|refactor|test|chore|release`,
  5-80 chars, body optional.
- This is a public repo: describe the library on its own terms.

## CI and release
- `.github/workflows/ci.yml`: push to `main` + PRs, three chained jobs (`needs`): `lint` (ubuntu,
  `uv sync --locked` + `uv run poe lint`), `test` (matrix ubuntu/windows x Python
  3.12 to 3.15, macOS only on 3.12 and 3.15 as its runners are scarce,
  `uv sync --locked` + `uv run poe test`) and `build` (ubuntu/3.12, `uv build`, uploads the `dist` artifact).
  A new push to a PR cancels its in-flight run. Keep `uv.lock` committed and in sync.
- Trusted actions (`actions/*`, `techcode-io/github-actions/*`) are pinned by major tag
  (`actions/checkout@v7`, `techcode-io/github-actions/setup-uv@setup-uv/v1`). Other
  third-party actions stay pinned by commit SHA with the version in a trailing comment
  (`pypa/gh-action-pypi-publish@<sha> # v1.14.3`); bump both together.
- Releases are cut by manually dispatching two workflows on `main`, each running a
  `poe` task of `scripts/release.py` (runs `git`, `uv` and `gh` through `proclet` itself):
  1. `pre-release.yml` (input: `X.Y.Z`) runs `release:pre`: refuses an empty
     `## [Unreleased]` changelog section, moves its entries under `## [X.Y.Z] - <today>`,
     updates the compare links, sets the version with `uv version` (keeps `uv.lock` in
     sync, which `uv sync --locked` needs) and opens a PR from `feat/pre-release-vX.Y.Z`.
     Merge it before going on.
  2. `release.yml` (input: next version, `X.Y.Z-dev`) runs CI (`ci.yml` through
     `workflow_call`, its `build` job uploads the `dist` artifact), `release` tags the
     project version, pushes the tag and creates the GitHub release from the version's
     changelog entries (refuses a dev version or a missing entry), publishes `dist` via PyPI
     trusted publishing (OIDC, GitHub environment `pypi`, no API token; the job must stay
     in `release.yml`, the publisher is bound to that file), then `release:post` opens a PR
     from `feat/post-release-vX.Y.Z-dev` setting the next version. Merge it too.
- `pyproject.toml`'s `version` is `X.Y.Z.dev0` between releases (`uv version` normalizes
  `-dev`).
- PRs opened with the workflow `GITHUB_TOKEN` don't trigger `ci.yml`; `release.yml` runs
  CI itself before publishing.
- `CHANGELOG.md` (Keep a Changelog): add user-facing changes under `## [Unreleased]` as
  they land; the release script stamps the version and date.

## Design
- Framework-agnostic: no logging setup, no CLI framework imports, no exits. Errors are
  exceptions (`CommandNotFound` at construction or spawn, `ErrorReturnCode`,
  `TimeoutException`); callers decide whether they're fatal.
- `Bind` is a base for typed per-binary wrappers. It only holds the context shared by every
  operation (`env`, `cwd`, `user`/`group`/`extra_groups`, `nice`, observers) in a template
  built once by the constructor. Subclasses call `super().__init__("<binary>")`, set default
  context with the public setters, and build each operation with `self._command(*args)`, a fresh `Command` copied from the
  template, then either return it (caller configures/runs/pipes it) or run it and return a
  processed result. Per-operation settings (args, redirects, timeout, exit codes, running)
  never go on `Bind`, so nothing leaks between operations - don't add them back, nor an
  overridable factory that could preset them; share them through a private helper.
- `user`/`group`/`extra_groups` pass straight to `subprocess.Popen`/
  `asyncio.create_subprocess_exec`. `extra_groups`: `None` keeps the parent's groups, `[]`
  drops them; never default it to `[]` - `setgroups` fails for non-root. They are POSIX
  only: their setters raise `ValueError` (via `_platform.require_os`) where `os` lacks the call.
- `search_path` restricts binary lookup to given directories instead of `PATH` (ignored
  when `cmd_path` is a `Path`).
- `nice(...)` uses a `preexec_fn` built by `_platform.low_priority_hook`: everything is resolved
  before the fork so the hook only makes plain syscalls; the Linux idle IO class is best
  effort (skipped off Linux / unknown machines). Windows has no `preexec_fn`: there
  `_platform.priority_creationflags` maps the niceness to a priority class via `creationflags`.
- `pipeline`/`apipeline` connect stages with raw OS pipes (binary safe, no decoding).
  Thread/task forwarding is only used for Python-facing ends (callables, `StringIO`,
  queues, strings).

## Code style
- `Command` pairs sync/async implementations (`exec`/`aexec`, `pipe`/`apipe`,
  `pipeline`/`apipeline`) in one class, sharing small private static helpers between the
  two paths - follow this pattern for new dual-mode features.
- The asyncio counterpart of a sync method takes the same name with an `a` prefix
  (`_finish`/`_afinish`, `_start_io`/`_astart_io`), never a `_threads`/`_tasks` suffix.
  The prefix means "asyncio side", not "coroutine": `_ahandle_stdin` and
  `_areap_in_background` are plain `def`s returning tasks - don't turn them into
  `async def`. Helpers named `_start_*`/`_handle_*` start their thread/task.
- Private functions/methods use a single leading underscore (`_foo`), not double
  (`__foo`). Existing instance attributes still use `self.__x`; don't spread that to new
  methods.
- Google-style docstrings (`Args:` / `Returns:` / `Raises:`).
