*[中文](MPYOS-用户手册) · English*

# mpyos User Manual

mpyos is a MicroPython operating system that runs on OpenComputers, provided by the MPY4OC mod.
Boot it from the system floppy, run `install` to put it on a hard drive in one step, and from then on run it from the hard drive.

---

## 1. Items

| Item | What it is |
|---|---|
| mpy CPU | A CPU that runs MicroPython |
| mpy BIOS (EEPROM) | An EEPROM that uses MicroPython |
| mpyos floppy | A floppy carrying the MPYOS system; needs an mpy CPU and the mpyos floppy to run |
| SFTP card | An SFTP/SSH server card that lets players reach an in-game computer terminal with a real SSH client; if the SSH client speaks SFTP, it can reach the disks too |

## 2. Building the machine

In the computer case: an **mpy CPU** + RAM + an **mpy BIOS** + a hard drive (empty, to install onto).
Peripherals: screen + keyboard (attached to the screen) + GPU + floppy drive (with the **mpyos floppy** in it).

> The mpy CPU is its own item; there is no architecture to switch. Plug it in and you are on the mpy architecture.

There are four CPUs (three tiers each). Pick based on what you need:

| Item (in-game name) | Runs on | Built-in GPU | When to use it |
|---|---|---|---|
| MPY CPU | Main thread | No | **The default choice.** Zero-latency component calls, guaranteed to run every tick |
| MPY APU | Main thread | Yes | Same as above, and it frees up a GPU slot |
| MPY Async CPU | Compute thread | No | Background scripts that compute a lot, call components rarely, and don't care about timing |
| MPY Async APU | Compute thread | Yes | Same as above plus a free GPU slot; GPU calls are direct, so they are actually very fast under async |

**Sync vs. async, the trade-off:** the sync CPUs make every component call immediate, which suits timing-sensitive work.
The async ones move computation onto the compute thread so it doesn't eat main-thread time (friendly to TPS), at the cost of non-direct
component calls waiting up to a tick for the round trip. The Python code is identical either way; only the CPU you installed differs.

## 3. First boot (LiveCD)

On power-on: the BIOS (EEPROM) finds no boot address → scans every disk → finds
`/init.py` on the floppy → enters the LiveCD. The screen shows:

```
mpyos ready.
boot device: <floppy address>
/ #
```

At this point the system is on a **read-only** floppy: you can look around and run commands, but you cannot write files (mkdir/touch and friends will report
`read-only filesystem`, which is expected).

## 4. Installing to a hard drive

```
/ # install
```

install will: find the first **empty, writable** hard drive → copy every LiveCD file over →
set that drive as the boot device (written into the EEPROM data area) → ask `reboot now? [Y/n]`, and reboot when you press Enter.

After the reboot, `boot device:` shows the hard drive's address — the system is now on the hard drive, and **you can pull the floppy out**.

You can also name a target: `install <filesystem address>` (look addresses up with
`component.list('filesystem')` inside `py`).

## 5. The shell and its commands

The prompt is `<current directory> # `. Up/down arrows walk the history, Ctrl+C cancels the current line.

**Built-ins:** `cd <dir>`, `exit`/`shutdown` (power off), `reboot`, `help`.

**/bin commands:**

| Command | Purpose |
|---|---|
| `ls [path]` | List a directory (directories get a trailing `/`) |
| `pwd` | Current directory |
| `cat <file...>` | Print file contents |
| `echo <word...>` | Echo back |
| `mkdir <dir...>` | Create directories |
| `rm <path...>` | Delete (directories are removed recursively) |
| `cp <src> <dst>` | Copy a file (copies into `dst` if it is a directory) |
| `mv <src> <dst>` | Move/rename |
| `touch <file...>` | Create empty files |
| `clear` | Clear the screen |
| `py` | Interactive Python (see §7) |
| `edit <file>` | Full-screen editor (see §6) |
| `install [address]` | Install the system (see §4) |

## 6. The edit editor

`edit /init.py` edits the system entry point directly; `edit /bin/hi.py` writes a new command.

| Key | Effect |
|---|---|
| Arrow keys / Home / End | Move the cursor |
| Typing | Insert |
| Backspace / Delete | Delete (backspace at the start of a line joins it to the previous one) |
| Enter | Split the line |
| **Ctrl+S** | Save |
| **Ctrl+Q** | Quit |

The status bar at the bottom shows the filename (`*` means unsaved), line and column, and hints. Multi-line paste works.

## 7. Interactive Python (python)

```
/ # python
>>> 1+1
2
>>> component.list('filesystem')
...
>>> computer.uptime()
...
>>> exit
```

It runs in the system's main namespace, so `component`, `computer`, `fs`, `event` and `term` are all available directly.
It is the tool of choice for poking at components and debugging (the equivalent of OpenOS's `lua` command).

### Looking up help for a component method

Type a component method in `python` without the parentheses and hit Enter, and it prints that method's help text — just like
in OpenOS, no need to go digging through documentation:

```
>>> component.filesystem.read
function [direct] -- read(handle:number, count:number):string -- Reads up to ...
```

The `[direct]` marker means this is a direct call: on an async CPU it has no round trip and is as fast as it gets.
You can also use `component.methods(address)` to list every method, and `component.doc(address, method)` to pull a single description.

## 8. Writing your own commands and programs (developer guide)

A new command is one file: `/bin/<name>.py`. While a command runs, it has:

- `args` — the argument list (strings)
- `tty` — the terminal (`tty.print(...)` / `tty.read(prompt)` / `tty.clear()`)
- `sh` — the shell (`sh.cwd` for the current directory, `sh.resolve(path)`, `sh.fs` for the current filesystem)
- `component` / `computer` — the OC component and computer APIs (globally available, **do not import them**)
- `import fs` / `import event` / `import term` — mpyos libraries

Example, `/bin/hi.py`:

```python
tty.print("hi, " + (args[0] if args else "world"))
```

**Things to know about Python on mpyos** (constraints from the VM and from OC; read this once before you write code):

1. `component` / `computer` are injected globals, **not importable** (importing them fails with a missing-module error).
2. `join` only takes lists, not generators: write `"".join([f(x) for x in xs])`.
3. There is no `bytes.join`: concatenate binary data with `+=`.
4. Functions defined inside `exec(src, ns)` cannot see `ns`; they only fall back to the main module's globals.
   (The shell's command protocol is designed around this, so writing commands is unaffected — but know about it when you use exec yourself.)
5. Time things with `computer.uptime()` (real server seconds); the `time` module's clock does not advance in-game.
   `time.sleep` works (it is wired up to yield tick by tick).
6. OC screens are **1-indexed**: the top-left corner is (1,1).
7. Key codes are LWJGL scan codes (Enter 0x1C, Backspace 0x0E, ...; the constants live in the `term` module).
8. Wait for events with `event.pull(timeout, name)` or `computer.pullSignal(timeout)` —
   they genuinely suspend instead of burning CPU.

### Want something to run in the background?

Two routes, both fine:

- `threading` — spin up a background thread and **write ordinary synchronous code inside it**. `time.sleep` and the like can stop
  wherever you want, even deep inside nested functions. Good for dropping existing code into the background.
- `asyncio` — coroutines (CPython 3.12's asyncio), with `async def` / `await` marking exactly where you suspend. Good for
  making a concurrent flow read clearly.

The same scheduler rotates both, and you can mix them. For the details and the trade-offs, see the section
"Threads or coroutines, which should I use?" in the MicroPython Programming Guide.

> Note: "thread" here does not mean an OS thread — it is cooperative switching inside a single in-game computer.
> There is no real parallelism, and switches only happen at suspension points. The upside is that shared data never gets
> modified halfway through; the downside is that a tight loop that never suspends will hog the CPU forever.

## 9. Working with the SFTP/SSH card

Once an SFTP card is in the case (see the SFTP card documentation):

- `sftp.start(user, password)` starts the SSH/SFTP service — **with no address given, it serves the boot device**
  - You can also write `sftp.start(user, password, fs_address)` to pick a specific disk
  - The address can go in any position (`start(address, user, password)` works just as well),
    because the address is self-identifying: whichever argument resolves to a filesystem component on the network is the address
  - The return value tells you which disk is actually being served: `Started, serving <address>`
- SFTP uploads and downloads mpyos files directly (handy for pushing up a command you just wrote)
- SSH terminal: `sftp.term()` forwards whichever physical screen the GPU is currently bound to —
  **typing remotely, the edit editor, and Ctrl+S/Q all work** (the key codes match the local ones).
- If you connect over SSH but haven't called `term()` yet, the terminal shows a hint telling you what to do; SFTP file transfer is unaffected.


## 10. Troubleshooting

| Symptom | Cause / fix |
|---|---|
| `mpy bios: no bootable medium` | No disk with `/init.py` is present; insert the mpyos floppy |
| A beep on boot, but nothing on screen | No screen (or a broken one). **The system is still running**: add a screen and it takes over and clears it automatically, no reboot needed |
| Nothing at all, not even a beep | No GPU. A GPU (or an APU) is mandatory; add one |
| `read-only filesystem` | You are writing files on the LiveCD; `install` to a hard drive first |
| `install: no empty writable disk` | The hard drive isn't empty or isn't installed; swap in an empty disk or name one with `install <address>` |
| Want to reinstall or change the boot device | In `py`, call `computer.setBootAddress()` to clear it, then reboot back into the LiveCD |
| A script raises `OSError: file not found` or similar | Failed component calls raise Python exceptions by category; see the table below |


### What a failed component call raises

A failing component method raises a **standard Python exception**, categorized by the reason for the failure (matching how
OpenComputers categorizes the same errors), so you can catch precisely:

| Reason for failure | Exception type | Typical message |
|---|---|---|
| Bad argument | `ValueError` | The component's own message, defaulting to `bad argument` |
| Index out of range | `IndexError` | `index out of bounds` |
| No such method | `AttributeError` | `no such method` |
| Component doesn't support this operation | `NotImplementedError` | `unsupported operation` |
| File doesn't exist | `OSError` | `file not found` |
| No permission | `OSError` | `access denied` |
| Read/write failure | `OSError` | The component's own message, defaulting to `i/o error` |
| Anything else | `RuntimeError` | The component's own message, defaulting to `unknown error` |

```python
try:
    component.invoke(fs, "open", "/nope")
except OSError as e:        # file / permission / I/O class of errors
    print("couldn't open:", e)
except ValueError as e:     # bad arguments
    print("bad argument:", e)
```

> Note: making **too many** calls and blowing the component budget is **not** an error. The system automatically defers the
> call to the next safe moment and retries it; the script never notices (same as OpenOS behaves).

### A single oversized allocation raises MemoryError

One-shot giant allocations like `[0] * 10**9` or `bytes(10**9)` are rejected **before** the allocation happens, raising
`MemoryError`. The limit scales with your RAM. This exists so a single statement can't eat all of memory.

## 11. Settings (changeable in-game)

Open **Mods → mpy4oc → Config**. Changes take effect immediately — no restart, and no hand-editing config files.

### Compiler backend (CompilerBackend)

Python source has to be compiled to `.mpy` bytecode before it can run. There are two compilers to choose from; the **default is `java`**:

| Value | Description |
|---|---|
| `java` (default) | The built-in pure-Java compiler. Needs no native binaries, **works on any platform**, and compiles inside the game process |
| `binary` | The bundled `mpy-cross` executable, invoked as a subprocess |

**Both produce the same bytecode** — compared byte for byte against MicroPython's official test suite (749/749
identical), so switching backends won't change how your scripts behave. It only changes who does the compiling.

A few implementation trade-offs, so they don't confuse you:

- **The binary is always extracted** to `mpy_binary/`, whichever backend is selected. You might switch to
  `binary` at any moment, and unpacking it only at that point would be too late.
- **You can play without a usable binary.** mpy-cross only ships x64 builds for Windows and Linux; on any other
  platform (macOS, ARM, ...) extraction fails, and the mod starts normally and falls back to the `java` backend.
- **Only a missing backend triggers the fallback.** If you select `binary` and this machine has no usable
  mpy-cross, the log warns once and switches to the Java backend. But **compile failures do not fall back** — if the
  selected compiler ran fine and simply rejected your code, that is a real error and you get it verbatim. Doing otherwise
  would let the other backend "rescue" a genuine syntax error, which just hides where the problem is.

### SFTP port (SFTP_Port)

`0` = pick a free port automatically, `-1` = disable SFTP, anything else = that specific port (default 2222).
