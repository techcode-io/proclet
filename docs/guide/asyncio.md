# Async execution

Run the same commands from `asyncio` code.

## Run commands with asyncio

```python
import asyncio
from proclet import Command


async def uptimes(hosts: list[str]) -> dict[str, str]:
    ssh = Command("ssh").timeout(10)
    results = await asyncio.gather(
        *(ssh.copy().args(host, "uptime").aoutput() for host in hosts)
    )
    return {host: result.stdout.strip() for host, result in zip(hosts, results)}


print(asyncio.run(uptimes(["alpha", "beta", "gamma"])))
```

- Every way of running a command has an `asyncio` counterpart prefixed with `a`: `aexec()`, `aoutput()`, `apipe()` and `apipeline()`. They return what their sync twin does, with an `asyncio.subprocess.Process` in place of a `subprocess.Popen`.
- The configuration is shared: the same `Command` runs with either.
- `ssh` is looked up on `PATH` once; `copy()` gives each host its own command with the shared
  settings, so their args don't overwrite each other.
