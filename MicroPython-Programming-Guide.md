*[中文](MicroPython-编程指南) · English*

# Writing Python In-Game — A Getting-Started Guide

For players who **already know a bit of Python / MicroPython**. This skips the language
basics and covers just two things: **how this differs from the Python you already know**,
and **how to drive the components in the game** (screens, keyboards, machinery, AE2
networks, and so on).

---

## 1. Overview

What runs in the game is a **MicroPython implemented purely in Java**. The bytecode format
is compatible with standard MicroPython and the core language is almost the same, but it
runs inside a controlled sandbox, designed specifically to be "saveable and rate-limited
per tick".

The parts you can treat as ordinary Python: integers (including arbitrary-precision big
integers), floats, the full set of string methods, list/dict/set/tuple, functions/closures/
classes/inheritance/decorators, generators (`yield`/`send`/`yield from`), exceptions,
`with`, comprehensions, f-strings, `exec`/`eval`, `isinstance`/`sorted`/`enumerate`/
`zip`/`map`/`filter`, and so on.

Three key differences to keep in mind up front:

1. **There is no real operating system layer**: files, screens, keyboards and machinery are
   not part of the Python standard library; you reach **game components** through the
   injected global objects `component` and `computer` (see section 3).
2. **Rate-limited per tick**: your script can only execute a fixed number of instructions
   per game tick (see section 5). An infinite loop will not freeze the server, but spinning
   idly will get you throttled. You need to actively **yield**.
3. **Saveable at any moment**: the entire running state can be frozen into the save file
   and resumes in place after loading a save. This means you don't have to worry about
   losing progress when you quit the game, but it also means some things (see section 6)
   behave differently from ordinary Python.

---

## 2. A checklist of differences from ordinary Python

### Available, but worth noting

- **Both the `import` statement and dynamic imports via `__import__("x")` work**. Dynamic
  import is a first-class function: you can store it in a variable, use it in a loop, and
  select a module by variable name: `m = __import__(name)`.
- **`exec` / `eval`** are available. There are also the non-standard **`exec_sandbox` /
  `eval_sandbox`**: reads fall through to the outermost globals, writes stay local (the
  shell's per-command isolation is implemented on top of this). Plain `exec` has the
  standard isolation semantics.
- **The full set of set operations**: difference `a - b`, intersection `a & b`, union
  `a | b`, symmetric difference `a ^ b` are all supported (they return a new set and do
  not modify the original).
- **Generator expressions can be passed straight to built-in functions**:
  `",".join(str(x) for x in xs)`, `sum(x*2 for x in xs)`, `sorted(x for x in xs)`,
  `set(...)` all work; no need to convert to a list first.
- **`bool` is not a subclass of `int`**, `range` compares by identity, and dict/set are
  **insertion-ordered**. These match MicroPython (not standard CPython).
- **Slicing is fully available**: reading (including strides, `xs[::2]`/`xs[::-1]`),
  assignment (`xs[a:b] = [...]`, length may change; strided assignment requires equal
  lengths), and deletion (`del xs[a:b]`); `range` can be sliced too (returning a new range).
- **`property` is complete**: `@x.setter` / `@x.deleter` / `property(fget, fset, fdel)` are
  all supported.
- **Function attributes are readable and writable**: `f.attr = x` and `f.__name__` both
  work (functools.wraps relies on this).
- **`bytes.join` is available**: `b",".join([b"a", b"bc"])` (items may be bytes or
  bytearray).
- **`list.sort(key=..., reverse=...)` supports keyword arguments just like `sorted`**;
  sequence repetition works in both directions (`[0] * 3` and `3 * [0]`); `x in range(...)`
  is an O(1) arithmetic test, and `x in b"abc"` supports both int membership and substrings.
- **An uncaught `SystemExit` at the top level is a clean exit** (the same as standard
  Python): it is not treated as an error and prints no traceback; inside a thread it only
  ends that thread (`_thread.exit()` is implemented exactly this way).

### Not available

- **`frozenset`, `memoryview`** (no need to implement them).
- Networking, preemptive threads, hyperbolic/special math functions.

### Added built-ins / types

- **`callable(x)`**, **`id(x)`**, **`hash(x)`**, **`__import__(name, ...)`**.
- **`bytearray`**: a mutable byte sequence backed by a Java array. Constructors:
  `bytearray()` / `bytearray(n)` / `bytearray(b"..")` / `bytearray([65,66])` /
  `bytearray(i for i in range(4))` / `bytearray("AB","utf-8")`; mutable indexing
  `ba[0]=90`, slicing, `del ba[i]`, `append`/`extend`/`pop`/`clear`/`copy`/`decode`/`hex`;
  `== ` can compare across types with `bytes`.

### Available standard library modules

```
_thread    argparse   asyncio    binascii   cmath      collections csv       datetime
deflate    fnmatch    functools  gc         glob       hashlib    heapq      io
itertools  json       logging    machine    math       micropython operator  os
pathlib    pickle     PIL        posixpath  queue      random     re         shutil
statistics struct     subprocess sys        threading  time       tkinter    traceback
```

Most modules provide common MicroPython interfaces. **`functools`** provides
`reduce`/`partial`/`lru_cache` (with `cache_info`/
`cache_clear`)/`wraps`/`cmp_to_key`. **`os`** has a complete filesystem under mpyos (see
the "Working with files" section).

**`queue`, `csv`, `operator` and `statistics`** are available without installation.
`re` supports `findall/finditer/split/fullmatch/subn`, common flags, named groups
and replacement callbacks. `min/max` accept generators and `key/default`;
`all/any` short-circuit. Custom iterators and files are consumed on demand, with
their Python instructions included in the ops budget. These are practical subsets;
see [Common standard library guide](Common-Standard-Library) for examples, snapshot
behavior and unsupported APIs.

**File utilities**: `pathlib/fnmatch/glob/shutil` and frozen `posixpath` use
the virtual filesystem. `Path` objects work with `open()` and `os`; relative
paths use the program cwd. Recursive globbing, streaming copies, cross-disk
moves and snapshot restore are supported. Existing disks need the `/lib` update
described under "Upgrading an existing disk" in the README, then an OC reboot. See the
[common library guide](Common-Standard-Library) for permissions, links, Path
dictionary keys and other compatibility limits.

**`PIL`** is a frozen Pillow-compatible subset: `Image`, `ImageTk`, `ImageDraw`,
`ImageColor`, `ImageOps`, `ImageEnhance`, `ImageFilter`, `ImageChops`, `ImageStat` and
`ImageFont`. It handles L/RGB/RGBA images, crop/resize, drawing, filters, statistics,
text and in-place Tk image updates without installing Pillow. Pixel buffers and font
bytes count towards VM memory and survive snapshots; paths use standard `open()` and the MPYOS cwd.
Limits: 524288 pixels per image, 1024 per side, 1 MiB per encoded file; VM memory limits
may be lower. Fonts use Java's headless renderer with no extra Java library; default
fonts and TTF/OTF loading are supported, but metrics and glyph edges can differ from
Pillow/FreeType. Animation, metadata and advanced modes are not implemented.
Curve edges and filter/resampling rounding may also differ from Pillow. See the
[PIL guide](PIL-Guide) for the complete scope and examples.

**`json`** supports `loads`/`dumps` and the file interfaces `load`/`dump`. Parsing,
output formatting and error locations match CPython.
`JSONDecodeError` exposes `msg`, `doc`, `pos`, `lineno` and `colno`. Options include
`indent`, `separators`, `sort_keys`, `ensure_ascii`, `skipkeys`, `allow_nan`,
`check_circular`, and decoding's `strict`. The `default`, `object_hook` and
`object_pairs_hook` callbacks are supported; the last preserves duplicate keys and
their order. Custom `cls` encoders/decoders and `parse_float`/`parse_int`/`parse_constant`
callbacks are unsupported and raise `TypeError`. Byte input is decoded as UTF-8.
Nesting is limited to 256 levels; deeper input raises `RecursionError`.
`dump` builds the full output string before writing; it is not streaming.

**`io.StringIO` / `io.BytesIO`** provide reading, writing, line iteration, `seek`,
`tell`, `truncate`, `getvalue` and context managers. Appends accumulate in chunks.
`BytesIO` supports offsets relative to the current position or end; `StringIO`
accepts only zero offsets for these relative seeks. **`random`** is a deterministic
xorshift64 generator whose state is saved with the VM snapshot. It is not CPython's
Mersenne Twister and is not a cryptographic generator.

**`logging`, `datetime`, `argparse`, `itertools` and `collections.Counter/defaultdict`** are
frozen as well and survive snapshots; log and help output follow the current MPYOS job.
`datetime`'s civil time defaults to UTC, independent of `time`'s uptime clock. See the
[common standard library guide](Common-Standard-Library) for scope and examples.

**`_thread`** is MicroPython's low-level thread interface (`start_new_thread` /
`allocate_lock` / `LockType` / `get_ident` / `exit` / `stack_size`), which makes it easy to
bring existing MicroPython code over. It is not a separate mechanism from `threading` —
`_thread` is just a thin layer on top of `threading`, both share the same thread pool, and
they can be mixed. The behaviour matches upstream: `get_ident()` returns each thread's own
real ident; an uncaught exception in a thread prints the official-format
`Unhandled exception in thread started by ...` plus a traceback, takes down only that
thread, and leaves the others alone; `stack_size()` returns the old value per the official
contract (the value is recorded but has no actual effect — threads here do not have
separate stacks). Of the official `tests/thread` suite, 32 of 33 tests pass (the remaining
one requires a real stdin, which upstream likewise skips on ports that don't support it).

**`machine`** only provides the parts that can be given real semantics: `disable_irq()` /
`enable_irq(state)`. In this VM the "interrupt" *is* the scheduler itself, so the semantics
are exact — while IRQs are disabled, only the thread/main program that disabled them runs,
everything else gives way, and the `state` token can be nested. You can use it to build a
hard critical section across threads (heavier than a `Lock`; use it with care: while
interrupts are off, even coroutines and other threads' timers stop advancing). Anything
that cannot be given real semantics — pins, timers, reset and the like — is simply absent
rather than faked.

**`micropython`** provides `schedule(func, arg)`, which queues a callback to run at the
next scheduling point rather than immediately — handy when you want to hand work off to the
event loop from anywhere. As upstream, the **queue holds at most 8 entries**; when it is
full it raises `RuntimeError: schedule queue full` (which gives you backpressure when
production outruns consumption). `heap_lock` / `heap_unlock` / `mem_info` exist but **do
nothing**: this VM runs on Java, and there is no interpreter heap to lock.

A few deserve a section of their own.

#### `asyncio` and `threading` — CPython 3.12's own

`asyncio` is CPython 3.12's asyncio without the I/O: the event loop, `Task`/`Future`,
cancellation, `gather` / `wait` / `wait_for` / `timeout`, `Lock` / `Event` / `Condition` /
`Semaphore` / `Queue`, `to_thread` / `run_in_executor`, `call_soon_threadsafe` /
`run_coroutine_threadsafe`, all with CPython's semantics, so write the code as you would for
CPython. A few notes:

- `asyncio.run(coro)` runs the event loop **in the calling thread** (at most one per thread;
  the main program and each thread may run one of their own, independently). When it
  returns, the tasks still pending are cancelled: each receives a `CancelledError` where it
  was suspended, and `except` / `finally` get their chance to clean up. Calling `run()` from
  inside a coroutine is a `RuntimeError`, as in CPython.
- **Not there**: streams (`open_connection` / `start_server`), subprocesses, `TaskGroup` and
  `Barrier` (no `ExceptionGroup`), `contextvars` (`context=` is accepted and ignored). For
  the network, use MPYOS's `requests` / `socket`.
- An event loop with nothing to do (waiting for a timer, or for another thread to hand it
  work) **stands still** and spends no instruction; `call_soon_threadsafe` /
  `run_coroutine_threadsafe` wake it.

`threading` is CPython 3.12's as well: `Thread` (named `Thread-N (target)`, daemon status
inherited, `join(timeout)`), `Lock` / `RLock` / `Condition` / `Event` / `Semaphore` /
`BoundedSemaphore` / `Barrier` / `Timer`, with CPython's error messages. Waiting for a lock,
a `join` or a sleep is a real wait: the thread stands still, holds no budget, and goes on
when released, due or woken.

#### Threads or coroutines — which should you use? Stackful vs stackless

From a scheduling standpoint the two are the same thing; the difference is **where you can
suspend from**:

**`threading` threads are "stackful"**: the entire call stack is saved, so you can suspend
inside an ordinary function at **any nesting depth**. This works:

```python
import threading, time

def deep():
    time.sleep(0.5)        # sleep right inside a plain function: the whole thread suspends, other threads keep running
def middle(): deep()
def worker(): middle()

threading.Thread(target=worker).start()
```

Three levels of ordinary functions, `worker → middle → deep`; when `deep` sleeps, **the
whole stack is preserved as-is**, and when its turn comes round it continues from that line.
You do not have to change a function's signature just because it "might suspend".

**`asyncio` coroutines are "stackless"**: only an `await` inside an `async def` is a
suspension point. The ability to suspend **does not propagate through ordinary functions** —
if you want deeply nested code to suspend, every layer between it and the coroutine must be
an `async def`, and every layer must `await`. This is what is usually called "function
colouring":

```python
async def deep():      # every layer must be async
    await asyncio.sleep(0.5)
async def middle(): await deep()      # every layer must await
async def worker(): await middle()
```

Which to pick:

- To put **existing synchronous code** (library functions, business logic with layers of
  calls) into the background — use `threading`; no need to rework the call chain.
- To write an **explicit concurrency flow**, where you want "where it can suspend" to be
  visible at a glance in the code — use `asyncio`; `await` is that marker.
- The two can be mixed: a thread can start its own `run()`, and a coroutine can use
  `to_thread`.

> A small trap: if you write `await` inside an ordinary function, the MicroPython compiler
> **does not report an error** (CPython raises `SyntaxError`); it quietly turns that function
> into a generator, so calling it just gives you a generator object and the code inside never
> runs. So don't count on the compiler to catch this for you — remember that "`await` is only
> valid inside `async def`".

A simple case:

```python
import asyncio

async def worker(n):
    await asyncio.sleep(0.5)
    return n * 2

async def main():
    results = await asyncio.gather(worker(1), worker(2), worker(3))
    print(results)          # [2, 4, 6]

asyncio.run(main())
```

#### `pickle` — a private format, not interchangeable with CPython

Standard MicroPython has no `pickle` at all; this one is provided additionally by this
project. But note:

- **Its byte format is private** (underneath it is a Java binary writer, **not** CPython's
  pickle opcode stream; the protocol version is deliberately set to the invalid value -1 so
  that CPython cannot misread it). So **what it dumps cannot be fed to real CPython pickle,
  and vice versa** — it is only self-consistent inside this VM; don't use it to exchange data
  with external programs.
- **What can be pickled**: `None`, `bool`, `int`, `float`, `complex`, `str`, `bytes`,
  `tuple`, `list`, `dict`, `set`, `range`, and namedtuple. **Shared and circular references**
  are correctly restored via back-references.
- **What cannot be pickled**: functions, classes, generators. To save "live execution state",
  use a VM snapshot (the save file), not pickle.
- The API is just `dumps(obj)` / `loads(data)`.

```python
import pickle
blob = pickle.dumps({"hp": 20, "pos": (1, 2, 3)})
data = pickle.loads(blob)
```

---

## 3. Driving game components

This is the biggest difference from ordinary Python, and it is what you actually want to do.
There are two injected global objects, **usable directly without importing**: `component` and
`computer`.

### component: accessing external devices

```python
# 1) List the addresses of components of a given type
for addr in component.list("filesystem"):
    print(addr)

# 2) "Primary component" shorthand: component.<type> gives you a proxy for the first component of that type
gpu = component.gpu
gpu.set(1, 1, "Hello")            # call its methods directly
w, h = gpu.getResolution()

# 3) Get a proxy by address
disk = component.proxy("hdd-1")   # or any address from component.list
disk.makeDirectory("/data")

# 4) Direct invoke(address, method name, args...)
component.invoke("hdd-1", "exists", "/init.py")

# 5) Exploring: which methods does a component have
component.methods("hdd-1")        # list of method names
component.doc("hdd-1", "read")    # docstring of a given method
```

**Arguments are just ordinary Python values**: numbers, strings, booleans. For parameters
that need a Lua table, **pass a dict or list directly** — it is converted to a Lua table
automatically:

```python
me = component.me_interface
items = me.getItemsInNetwork({"name": "minecraft:iron_ingot"})   # dict = Lua table
```

**Return values**: mostly ordinary values/lists/dicts. If a method returns an iterable OC
"userdata" (AE2's `getItemsInNetwork`, for example), you get a wrapper object, and you can
**just `for`-iterate over it**:

```python
for stack in items:          # lazy iteration: only one item is converted to a Python object at a time
    print(stack)
```

This is **lazy** — each pass through the loop converts and processes exactly one element,
rather than pulling the whole network into memory at once. So even if the AE2 network holds
thousands of item types, peak memory is a single item, and you can `break` out early at any
time (elements that are never consumed are never converted).

If you really do want a complete Python list (to call `len()`, sort, or iterate multiple
times), use `.to_list()` to pull everything in one go (**use with care on large networks: it
converts every item into a Python object and takes memory**); there is also `.count()` if you
just want to ask for the total first, and `.getAll()` to get the raw table.

```python
n = items.count()            # check the size first
all_items = items.to_list()  # pull everything at once (use with care on large networks)
```

### computer: the machine itself

```python
computer.uptime()          # seconds since boot (use this for timeouts, not time; see below)
computer.address()         # this machine's address
computer.beep(1000, 0.2)   # make a beep
computer.pullSignal(1)     # wait for a signal, blocking at most 1 second (keyboard/timers etc. are all signals)
computer.pushSignal("my_event", 1, 2)
computer.shutdown(True)    # True = reboot
computer.ops()             # how much instruction budget is left this tick (see section 5)
```

### Working with files: the `os` module

mpyos fits the standard `os` module with a filesystem API; just `import os` and use it — you
never have to touch the low-level `component.filesystem`. Relative paths are resolved against
`os`'s own working directory, and `/mnt/<disk name>/...` is routed automatically to other
mounted disks.

```python
import os

os.getcwd()                       # current working directory
os.chdir("/data")                 # change directory
os.listdir("/")                   # directory contents (bare names, no slashes)
os.mkdir("/data")                 # create a directory (OSError if it already exists)
os.makedirs("/a/b/c", exist_ok=True)  # create each level
os.rmdir("/data")                 # remove an [empty] directory
os.remove("/data/x.txt")          # remove a [file] (use rmdir for directories)
os.rename("/a.txt", "/b.txt")     # rename/move
st = os.stat("/data/x.txt")       # (mode, ..., size, atime, mtime, ctime)
                                  # mode: 0x4000 directory / 0x8000 file; times are in seconds
os.statvfs("/")                   # space info (1-byte blocks: total/free/...)

# os.path is here too
os.path.join("/data", "logs", "a.log")   # POSIX semantics: a later absolute segment resets the path
os.path.exists(p) / isdir(p) / isfile(p) / getsize(p)
os.path.dirname(p) / basename(p) / split(p) / splitext(p) / abspath(p)
```

Two deliberate **tightenings** that match CPython: `os.remove` only removes files, never
directories; `os.rmdir` only removes empty directories. This blocks OC's low-level `remove`
from deleting recursively — recursive deletion is the shell `rm`'s job, not `os`'s.

`os.urandom` / `os.uname` are still the originals (from the frozen module) and have not been
overridden.

### Reading and writing files: the built-in `open()`, and `input()`

The standard `open()` is there too and works as in CPython; paths resolve against `os`'s
working directory and the `/mnt/<disk name>/` mount points just the same:

```python
with open('/home/notes.txt', 'w', encoding='utf-8') as f:
    f.write('first line\n')
with open('/home/notes.txt') as f:          # text mode, UTF-8
    for line in f:
        print(line.rstrip())
with open('/home/photo.png', 'rb') as f:   # binary mode
    data = f.read()
```

- The modes are `r`, `w` and `a`, each optionally with `b`. `+` (read and write) and `x`
  (exclusive creation) are not supported and raise `io.UnsupportedOperation`.
- Text mode is UTF-8 only (leave `encoding` out or pass `utf-8`); `errors` accepts `strict`,
  `ignore` and `replace`; the `newline` values mean what they mean in CPython: by default
  `\r\n` and `\r` are read as `\n`, and nothing is translated on writing.
- Available: `read` / `readline` / `readlines` / iteration by line, `write` / `writelines`,
  `seek` / `tell` (in text mode only back to a position `tell()` gave you), `close` and
  `with`. Writes go straight to the disk; there is no need to `flush()`.
- There is no `__del__`: `close()` files you no longer need (or use `with`). Files a
  program leaves open are closed when the program ends.
- `io.open` is the same function; `io.StringIO` and `io.BytesIO` exist as well.

`input(prompt)` reads one line from the terminal, as in CPython: Return ends it and the
newline is not part of the result; Ctrl+D raises `EOFError` and Ctrl+C raises
`KeyboardInterrupt`. A background job (started with `&`) cannot read the terminal, and the
call raises `OSError`.

### Networking: `requests` / `urllib` / `socket`

Install OC's **internet card** and mpyos can go online. All three libraries are **bundled by
default** — they will `import` fine even with no card installed; it is only at the moment you
actually send a request that `OSError("no internet card installed")` is raised. So a script
can put `import requests` at the top of the file as usual, and use try/except to determine
whether a card is present.

```python
import requests

r = requests.get("https://example.com/api", params={"q": "苦力怕"})
print(r.status_code, r.reason, r.ok)   # 200 OK True
print(r.headers.get("content-type"))   # header names are case-insensitive
print(r.text)                          # decoded per charset; r.content is bytes
data = r.json()

requests.post("https://h/x", json={"a": 1})          # sets Content-Type automatically
requests.post("https://h/x", data={"a": "1 2"})      # form-encoded
requests.get(url, headers={"X-Token": "..."}, timeout=10)

# Don't read a large file into memory all at once:
with requests.get(url, stream=True) as r:
    for chunk in r.iter_content(4096):
        ...
```

`urllib` is the standard library's version, where `urlopen` returns a file-like object:

```python
from urllib.request import urlopen
from urllib.parse import urlencode, urlparse, urljoin, quote
import urllib.error

try:
    with urlopen("https://example.com/") as f:
        print(f.status, f.getheader("content-type"))
        print(f.read(100))
except urllib.error.HTTPError as e:
    print("HTTP", e.code, e.msg)
```

`urllib.parse` is **pure Python** and touches no components, so you can use it to build URLs
even without a network card.

Raw TCP goes through `socket` (only `SOCK_STREAM`; OC's card does not support UDP):

```python
import socket

s = socket.create_connection(("example.com", 80), timeout=5)
s.sendall(b"GET / HTTP/1.0\r\nHost: example.com\r\n\r\n")
print(s.recv(1024))
s.close()
```

A few OC limitations you **must** know about:

- **Non-2xx responses have no body**. OC's underlying implementation discards the body of an
  error response outright, so on a 404/500 you still get `r.status_code` / `r.reason` /
  `r.headers`, but `r.content` is always `b""`. If you want an exception, call
  `r.raise_for_status()`.
- **A timeout is mandatory**. `requests` defaults to 30 seconds (in-game time) rather than
  CPython's "wait forever" — otherwise one dead server could hang the computer indefinitely.
  While waiting, it yields per tick, and time during which the chunk is not loaded does not
  count.
- **HTTP / TCP can be turned off by server configuration**, in which case you get a
  `requests.ConnectionError` or an `OSError`, with a message from OC such as "http requests
  are unavailable".
- `socket.send()` **may write only part of the data** (just like a real socket), so you have
  to loop; `sendall()` already does the looping for you.

There is a ready-made `wget` on the command line:

```
wget https://example.com/data.json
wget https://example.com/x.bin /mnt/a1b/x.bin
```

---

## 4. Multiple return values from components

OC's methods were originally designed for Lua and often return **several values** at once.
The bridging layer's rules are:

| Method returns | What you get |
|---|---|
| Several values | A Python **tuple**, which you can unpack directly |
| Exactly one value | **That value itself** (not a 1-element tuple) |
| Nothing | `None` |

```python
ch, fg, bg = gpu.get(1, 1)          # 3 values → unpack
w, h = gpu.getResolution()          # 2 values → unpack
addr = computer.address()           # 1 value → it's just the string; don't write addr, = ...
#ch, fg = gpu.get(1, 1)             # you can't discard values like in Lua  ValueError: too many values to unpack
#ch, fg, bg, more = gpu.get(1, 1)   # missing values are not padded with None like in Lua  ValueError: not enough values to unpack
nothing = computer.beep(1000, 0.2)  # this gives you None
```

**Lua's failure convention**: many methods return **two values** `(None, "error message")` on
failure, and only one on success. So to be strict you have to check first:

```python
r = fs.open("/nope", "r")
if isinstance(r, tuple):            # failure: (None, error message)
    handle, err = r
else:
    handle = r                      # success: a single handle
```

**The other kind of failure: raising an exception**. The above covers a method "returning a
failure value normally"; separately, a component may report an error directly, in which case
a **standard Python exception** is raised, classified by cause (matching how OpenComputers
classifies the same kinds of errors), so you can catch it precisely:

| Cause of failure | Exception | Typical message |
|---|---|---|
| Bad argument | `ValueError` | the component's message, defaulting to `bad argument` |
| Index out of bounds | `IndexError` | `index out of bounds` |
| No such method | `AttributeError` | `no such method` |
| Operation not supported | `NotImplementedError` | `unsupported operation` |
| File does not exist | `OSError` | `file not found` |
| Permission denied | `OSError` | `access denied` |
| Read/write failure | `OSError` | the component's message, defaulting to `i/o error` |
| Anything else | `RuntimeError` | the component's message, defaulting to `unknown error` |

```python
try:
    component.invoke(addr, "someMethod", 1, 2)
except OSError as e:        # file / permission / IO
    print("IO failed:", e)
except ValueError as e:     # bad argument
    print("bad argument:", e)
```

In Lua, some of these two categories are "return `nil, reason`". Python has no such idiom;
the equivalent is exceptions — so we raise uniformly, but **split by type**, instead of
mashing everything into a single error.

> **Calling too often is not an error**: when a component's per-tick call budget is exceeded,
> the system automatically defers the call to the next safe opportunity and retries it, and
> the script never notices (consistent with OpenOS).

### `lua()`: the lazy way, unpacking Lua-style

If checking as above is too much trouble, or you are not sure how many values a method
returns, wrap it in the special built-in `lua()` — when unpacking, **missing values are
filled in with `None` and extra ones are dropped**, so a count mismatch never raises:

```python
a, b, c = lua(gpu.get(1, 1))        # 3 values → fine
a, b, c = lua(computer.address())   # single value → a=address, b=c=None
a, b, c = lua(comp.noret())         # no return → all None
a, b    = lua(gpu.get(1, 1))        # 3 values unpacked into 2 → the 3rd is dropped
```

`lua()`'s leniency applies only to values it has wrapped; what lua returns is a special
tuple. Unpacking an ordinary tuple with the wrong count **still raises**.

---

## 5. Example: screen and keyboard

The screen goes through the GPU component and the keyboard through signals. The one thing
relevant to ordinary Python is that GPU methods often **return several values at once** (see
the "Multiple return values from components" section); just unpack them directly.

```python
gpu = component.gpu
gpu.setForeground(0xFFFFFF)
gpu.set(1, 1, "white text")

# Many GPU methods return several values at once; just unpack
w, h = gpu.getResolution()
ch, fg, bg = gpu.get(1, 1)
```

Keyboard events arrive as signals. The `key_down` signal is a 4-field tuple:

```python
sig = computer.pullSignal(5)      # wait at most 5 seconds
if sig is not None:
    name = sig[0]
    if name == "key_down":
        _, kb_addr, char, code = sig   # 4-tuple: name, keyboard address, character code, scan code
        if char == 9:                  # Tab
            ...
```

If you are writing command scripts in MPYOS's shell, the system also injects the more
convenient `tty` / `sh` / `args` (`tty.print(...)`, `sh.fs.read_file(...)`, and `args` for
command-line arguments), so you don't have to touch the GPU yourself.

---

## 6. Per-tick rate limiting: you have to yield

Your script only executes a fixed number of instructions per game tick (this budget is called
ops, and by CPU tier it is **500 / 2000 / 16000 instructions per tick**). **Unused budget
accumulates** (up to **10 times** the per-tick amount), so when idle you are encouraged to
yield rather than spin — once you have banked enough, you can burst and run for a long time.

### How this tick's ops are divided

The total budget for a tick (this tick's amount plus what has been banked, capped at 10x) is
divided inside the VM like this:

- **When there are no runnable background tasks**: the whole budget goes to the main program
  (your main script).
- **When there are runnable background tasks**: it is **split evenly by seats** — each of the
  n runnable tasks takes one seat, and the main program also takes only **one seat** (n+1
  seats in total). The main program no longer has any privilege: with two busy threads
  running, your main script gets only about a third. Whatever a task does not use spills over
  to the main program to continue using; sleeping tasks do not occupy a seat.
- **What counts as a seat**: each thread is one seat; an `asyncio` event loop runs in the
  thread that called `asyncio.run()`, and its coroutines together are that seat. **A waiting
  thread holds no seat**: a sleep, a lock, a signal wait or an idle event loop is a wait, and
  a wait spends no instruction at all; when every thread of a computer is waiting, the VM
  skips the tick entirely and the allowance still goes into the bank.
- **While the main program runs `asyncio.run(coro)`**: the coroutines run on the main
  program's own seat; whenever the loop is idle (waiting for a timer, or for another thread
  to hand it work with `call_soon_threadsafe`) the main program stands still and the whole
  budget goes to the other threads.

To check how much is left:

- `computer.ops()` — the **total** remaining for this step of this tick (including the bank).
- `computer.ops_share()` — the remaining amount of **the current share** (the main program's
  share, or the share allotted to a given coroutine; with no async running the two are equal).
- The command line has an `ops` command to look at it directly.

### The key point: don't spin, yield

**A bare `while True: pass` will burn ops continuously and be throttled hard.** When you need
to wait for something, use `computer.pullSignal(timeout)` or `time.sleep(...)` — they yield
the rest of the tick, letting the unused ops accumulate in the bank so that you can run
longer next time.

```python
import time
while True:
    do_one_step()
    time.sleep(0.05)      # yield this tick; it doesn't really sleep the full time, it's a cooperative yield
```

**Use `computer.uptime()` for timing**; don't rely on the absolute value of `time.time()` —
the game clock and the real-world clock are not the same thing:

```python
deadline = computer.uptime() + 3      # 3 seconds from now
while computer.uptime() < deadline:
    time.sleep(0.05)
```

### Compilation is transparent to you

Source code is compiled to `.mpy` on the computer before it runs. The compiler is built into
the mod: there is nothing to install, and it does not affect how you write Python.

### Two kinds of CPU: synchronous vs asynchronous

The mpy processor has two execution models, corresponding to four items (CPU and APU each
come in synchronous and asynchronous versions, in 3 tiers each):

- **Synchronous CPU / APU**: the VM runs entirely on the **main server thread**. The benefit
  is that every component call has **zero latency** (it executes directly, without waiting for
  the next tick), and that **execution is guaranteed every tick** — choose this for scripts
  that are timing-sensitive and have to do work every tick (real-time displays, control logic
  with precise timing). The cost is that all computation consumes main-thread tick time.
- **Asynchronous CPU / APU**: the VM runs on OC's **compute thread** and only returns to the
  main thread when it hits a **non-direct component call**. The benefit is that **pure
  computation does not occupy the main thread**, easing the load on server TPS; it suits
  scripts that "compute a lot, call components rarely, and are not strict about timing". The
  cost is that a non-direct call has a round-trip latency of up to one tick (the same as
  vanilla Lua: each tick digests a limited number of non-direct calls, more at higher tiers).

The Python code for the two is **exactly the same**; the ops budget, the bank, and yielding
via `pullSignal`/`sleep` all apply equally — the only difference is which CPU item is
installed.

**You do not have to do anything for the asynchronous case**: which component methods must
run back on the main thread is determined automatically by the system (it checks the method's
`direct` flag on each call), and whether you use `component.invoke`,
`component.proxy(addr).method()`, `component.<type>.method()`, or make the call from inside a
coroutine, it is all handled correctly. Asynchrony only affects **speed**, not **how you
write code**. **Most scripts should just use the synchronous version**; it is only worth
switching to the asynchronous one when you have a computation-heavy background script that
you don't want to slow the server down. The APU versions come with a built-in graphics card
(saving a GPU slot); the asynchronous APU is especially good value, because graphics card
calls (`gpu.set` and friends) are direct and therefore run right on the compute thread with
no round trip.

---

## 7. Save-file caveats

The entire VM state is stored in the save file and fully restored when the save is loaded:
variables, the call stack, generators, coroutines, and the `component` proxies and wrapped
Values you obtained from components — **all of it is frozen, and after loading a save it
continues in place from the moment you saved**, rather than starting over.

This brings one thing to keep in mind when writing scripts: **do not assume your script runs
from the beginning**. If you want some initialization to happen exactly once, on the "genuine
first startup", you have to determine that yourself (for example by leaving a marker file on
disk), because loading a save will not re-run it — it picks up from where it was suspended.
Conversely, this also means you don't have to worry about losing progress when you quit the
game: a long task that was half-finished will run to completion after the save is loaded.

**Time is "frozen with the save" too**, and no timer counts the time you were offline:

- `time.sleep` / `time.ticks_ms` / `time.time` run off the **server tick clock**
  (`computer.uptime`), which does not advance while saved, while the chunk is unloaded, or
  while the server is down;
- `asyncio.sleep`, the timeouts in `threading` and Tk's `after` run off that same clock, and
  likewise do not advance while saved.

So if `time.sleep(5)` is half done when you save and quit, and you come back an hour later, it
will finish the remaining part — it will neither wake up immediately nor wait any extra.
**Do not** try to use sleep to measure real-world time.

---

## 8. A complete small example

A script that shows a clock on screen and quits when you press Q. It brings together primary
components, unpacking multiple return values, a signal loop, and yielding:

```python
gpu = component.gpu
w, h = gpu.getResolution()
gpu.setForeground(0x00FF00)

running = True
while running:
    # Draw the current uptime
    text = "uptime: {:.1f}s   (press Q to quit)".format(computer.uptime())
    gpu.set(1, 1, text + " " * (w - len(text)))

    # Wait for a signal, at most 1 second; we yield meanwhile, so ops accumulate
    sig = computer.pullSignal(1)
    if sig is not None and sig[0] == "key_down":
        _, _, char, code, *_ = sig      # trailing *_ : the signal may carry a player name
        if char == ord("q") or char == ord("Q"):
            running = False

gpu.set(1, 2, "bye")
```
