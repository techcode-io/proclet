# Input and output

Redirect stdout and stderr anywhere and feed stdin from any source.

## Capture output

```python
from proclet import Command, ErrorReturnCode

head = Command("git").args("log", "-1", "--format=%H").output()
print(head.stdout.strip())

diff = Command("git").args("diff", "--quiet").ok_exit_codes(0, 1).output()
print("dirty" if diff.exit_code == 1 else "clean")

try:
    Command("git").args("checkout", "missing-branch").output()
except ErrorReturnCode as err:
    print(err.stderr)
```

- `output()` runs the command, waits for it and returns a `ProcessOutput`: `stdout` and `stderr` decoded as UTF-8 (invalid bytes replaced), and the `exit_code`. `aoutput()` is its `asyncio` counterpart.
- It runs a copy of the command: stdout and stderr redirects set on it are ignored, and it stays unchanged for the next run. Stdin, timeout, exit codes, env... apply as with `exec()`.
- A failure raises `ErrorReturnCode` with the captured stderr in `stderr` and in its message.
- Both streams are kept in memory: for large or binary output, use a redirect below.

## Redirect and stream output

```python
import logging
from io import BytesIO
from pathlib import Path
from proclet import Command, strip_redirect

log = logging.getLogger(__name__)

raw = BytesIO()
Command("git").args("show", "HEAD:logo.png").stdout(raw).exec()

Command("make").args("build").stdout(Path("build.log")).stderr(
    strip_redirect(log.warning)
).exec()
```

- `stdout(...)` and `stderr(...)` accept a `Path` (truncated, then written), a file object (text or binary, including `StringIO`/`BytesIO`) or a callable.
- A callable receives each decoded line as it is produced, newline included: `strip_redirect(...)` wraps one to drop it, which suits loggers.
- Lines arriving late, all at once? The command is [buffering its output](/recipes/stream-output-to-logger#lines-arrive-late-or-all-at-once).
- `inherit()` wires stdin, stdout and stderr to the current process; `inherit_out()` only stdout and stderr, and `inherit_out(if_unset=True)` only the ones not redirected yet.

## Feed stdin

```python
import threading
from queue import Queue
from proclet import Command

Command("sort").stdin("pear\napple\n").inherit_out().exec()

with open("data.csv", "rb") as source:
    Command("wc").args("-l").stdin(source).inherit_out().exec()

lines: Queue[bytes | str | None] = Queue()


def produce() -> None:
    for number in range(3):
        lines.put(f"event {number}\n")
    lines.put(None)  # closes the command's stdin


threading.Thread(target=produce).start()
Command("cat").stdin(lines).inherit_out().exec()
```

- `stdin(...)` accepts a `str` (encoded as UTF-8) or `bytes` payload, or a file object: one with a real file descriptor is handed to the child as is, others (`StringIO`/`BytesIO`) are read and fed.
- A queue streams items as they come and closes stdin when it yields `None`: a `queue.Queue` with `exec()`, an `asyncio.Queue` with `aexec()`.
