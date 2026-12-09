# Getting started

## Install

`proclet` requires Python 3.12 or newer, on Linux, macOS or Windows, and has no runtime dependency.

::: code-group

```bash [pip]
pip install proclet
```

```bash [uv]
uv add proclet
```

```bash [poetry]
poetry add proclet
```

```bash [pdm]
pdm add proclet
```

```bash [pipenv]
pipenv install proclet
```

:::

## First commands

```python
import asyncio
from proclet import Command

# Run a command and capture its output.
head = Command("git").args("rev-parse", "HEAD").timeout(10).output()
print(head.stdout.strip())

# Chain commands through raw OS pipes, no shell involved.
Command("git").args("log", "--format=%an").pipe(
    Command("sort").args("-u").inherit_out()
)

# Run the same configuration with asyncio.
asyncio.run(Command("git").args("fetch", "--all").inherit_out().aexec())
```

- A failing command raises `ErrorReturnCode`, a missing binary `CommandNotFound` and an
  elapsed timeout `TimeoutException`.
- The next pages of this guide cover each feature in detail.
