# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.2.1] - 2026-12-26

### Fixed

- `exec()`, `output()`, `pipe()` and `pipeline()` no longer read forwarded output (callables,
  `StringIO`/`BytesIO`) one byte at a time, which made large outputs very slow.

## [0.2.0] - 2026-12-10

### Added

- `Command.output()` and `Command.aoutput()` run the command and return its captured stdout,
  stderr and exit code as a `ProcessOutput`, without setting up a `StringIO`.
- `ErrorReturnCode.stderr` holds the captured stderr when raised by `output()`/`aoutput()`,
  and the message includes it.

## [0.1.2] - 2026-11-27

### Added

- Documentation site at <https://techcode-io.github.io/proclet/>: guides, recipes, migration
  guides from `sh` and plumbum, and an API reference generated from the docstrings.
- Docstrings for the public type aliases (`Process`, `RedirectIn`, `RedirectOut`...).
- `Command.copy()` without argument returns an independent duplicate of the command, without
  looking the binary up again.

## [0.1.1] - 2026-11-26

### Added

- Support for Python 3.14 and 3.15.

## [0.1.0] - 2026-11-03

First public release.

### Added

- `Command`: a chainable, fully typed builder to configure and run an external command.
- `exec()`/`aexec()` to run a command synchronously or with `asyncio`, waiting for it or
  leaving it in the background.
- `pipe()`/`pipeline()` and their `apipe()`/`apipeline()` counterparts, chaining commands
  with raw OS pipes, safe for binary payloads.
- Output redirects to a `Path`, a file object (`StringIO`/`BytesIO` included) or a
  callable receiving each line, with `strip_redirect()` to feed loggers.
- Input from a `str` or `bytes` payload, a file object, a `queue.Queue` or an
  `asyncio.Queue`.
- `timeout()` and `ok_exit_codes()`, enforced with `TimeoutException` and
  `ErrorReturnCode`; `CommandNotFound` for a missing binary.
- `EnvCmd` and `PathCmd` to build a command's environment and `PATH` from the current
  ones, and `search_path` to look a binary up in given directories.
- `user()`, `group()` and `extra_groups()` to drop privileges (POSIX only).
- `nice()` to lower the CPU priority, with the idle IO class on Linux and a priority
  class on Windows.
- `Bind`, a base for typed per-binary wrappers whose operations each run in an
  isolated `Command`.
- `ProcessObserver` to be notified of every process spawn and exit.
- Support for Python 3.12 and 3.13 on Linux, macOS and Windows, with no runtime
  dependency.

[Unreleased]: https://github.com/techcode-io/proclet/compare/0.2.1...HEAD
[0.2.1]: https://github.com/techcode-io/proclet/compare/0.2.0...0.2.1
[0.2.0]: https://github.com/techcode-io/proclet/compare/0.1.2...0.2.0
[0.1.2]: https://github.com/techcode-io/proclet/compare/0.1.1...0.1.2
[0.1.1]: https://github.com/techcode-io/proclet/compare/0.1.0...0.1.1
[0.1.0]: https://github.com/techcode-io/proclet/releases/tag/0.1.0
