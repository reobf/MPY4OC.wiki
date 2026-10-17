# MPY4OC tkinter Guide

`tkinter` is built into the MPY processors: an OC computer fitted with an MPY CPU or APU can `import tkinter` as it is, without MPYOS, a floppy install or a local Tcl/Tk. It implements the commonly used part of CPython's `tkinter` with the same API and semantics; widgets, layout and input live on the server, the picture is drawn by the client, and a dedicated server needs no desktop environment.

## Starting from a bare init.py

1. Craft a Tk display: an **OC tier-1 screen + a vanilla String**, shapeless.
2. Fit the OC case with an MPY CPU, RAM, the MPYOS BIOS and a hard disk, power it, and connect the Tk display to the same OC network. tkinter itself needs neither an OC graphics card nor a keyboard.
3. Put the `/init.py` below in the root of the hard disk, boot the computer and right-click the Tk display.

```python
import tkinter as tk

root = tk.Tk()
root.title('My console')
root.geometry('320x240')
count = tk.StringVar(value='0')
tk.Label(root, text='Hello, MPY4OC').pack(pady=8)
tk.Label(root, textvariable=count).pack()

def increment():
    count.set(str(int(count.get()) + 1))

tk.Button(root, text='Count +1', command=increment).pack(pady=8)
root.mainloop()
```

Without a display, `import tkinter` still succeeds and `Tk()` raises `OSError`. `mainloop()` handles signals per game tick and yields the VM. Split long jobs into small batches continued with `after(ms, callback)`; a long loop inside a callback delays the event handling of the same application.

MPYOS's `/bin/tkinter/tkedit.py` is a usable text editor (see "The tkedit editor" below). `/bin/tkinter/` also holds the examples `tkdemo.py` (buttons and an entry), `tkdesktop.py` (desktop, windows and the taskbar), `tkttk.py` (ttk widgets), `tkimage.py` (`tkimage path` shows a picture, without an argument a generated gradient), `tklog.py` (a list log), `tklayout.py`, `tkcanvas.py` and `tktext.py` (an editor and a read-only log). `tkdemo.py` fits a single display; the windows of `tklog.py`, `tklayout.py`, `tkcanvas.py` and `tktext.py`, with their title bars and the taskbar, need a 2×2 display group (see "Joining displays and resolution" below), and they say so with an error when the display is too small. Applications use a plain `import tkinter`.

## Choosing a display

```python
screens = component.list('tk_display')  # address -> component type
root = tk.Tk(screenName='full address or a unique prefix')
other = tk.Toplevel(root, screen='another display address')  # a new root window on another display
print(root.winfo_screen())
```

The programs of one computer share its displays: each program's `Tk()` is a window on the desktop (see "Desktop and windows" below). Without an address, the display this computer already has windows on is used first; otherwise the first one, in address order, that is not held by another **running** computer; when every display is held by other computers, `OSError('no free tk display: every one is in use')` is raised. A display is released on its own when the computer holding it shuts down, reboots or disconnects (the picture is cleared and the players' interfaces closed), as with OC's screens; a display that missed that message (its chunk was not loaded at the time, say) does no harm: it remembers which run of which computer held it, and a computer that has rebooted since no longer counts as holding it. The check and the claim happen in one step, so programs started at the same moment on two computers never both get the same display. With an address, the window opens on that display: one this computer already uses gets another window, one another computer uses is taken over (all windows of that computer's programs are closed and their session tokens become invalid). A prefix matching several displays, or a target not on the network, raises `OSError`. `Toplevel(root)` opens another window on the same display; with `screen=` pointing at another display it opens a new root window there.

Everyone watching the same display shares the widget contents, focus, cursor and selection, and the player who acted last owns the drag selection. The player's interface shows the whole desktop, with no title bar and no close button of its own: Esc closes your interface and the program keeps running. The × on a window's title bar is what sends `WM_DELETE_WINDOW` to the program, which destroys that window by default (a program can take it over with `root.protocol('WM_DELETE_WINDOW', function)`, to ask for confirmation first, say). When a program releases a display (`destroy()`, the command ending) it closes only its own windows; once the last program is gone the screen is empty and every viewer's interface closes with it. `quit()` leaves the event loop; `destroy()` closes this program's windows and deletes its widgets and images, and it does not raise when the screen has been removed or taken over by another computer, it still cleans up the local state.

In MPYOS, every command run straight from the shell destroys the tkinter windows it opened when it ends (returning normally, raising, or returning after `quit()`); windows of other programs on the same display are not affected. This matches CPython, where windows close when the process exits.

**Programs and threads**: every command run in the shell is a "program", and the threads it starts (`threading`, `_thread`), its coroutines (`asyncio`, `micropython.schedule`), its tkinter windows, its `event.listen`/`event.timer` callbacks and its `os` current directory belong to it, those started by its child threads too. When the command ends the shell winds it up the way a process exit would: first it waits for its non-daemon threads to finish (as CPython does; the screen says so, and Ctrl+C stops the waiting: at that point its threads do not get the Ctrl+C, the shell keeps it), then it stops its remaining threads and coroutines, closes its windows and removes its event callbacks. So a thread started inside `python program.py` does not go on running in MPYOS after the program ends. Daemon status works as in CPython: a new thread defaults to the status of the thread that creates it (a thread started directly by a background command counts as non-daemon), and threads started with `_thread.start_new_thread` are daemons and never make the shell wait. Stopping is cooperative: a stopped thread or coroutine receives `SystemExit` at its next "wait point" (`finally` runs as usual); the wait points are `time.sleep`, `computer.pullSignal` (and `event.pull` and terminal reads built on it), the locks and `join` of `threading`, tkinter's `mainloop`/`update` and every round of an `asyncio` event loop. A wait point is also a standstill: a waiting thread takes no instruction budget, and when every thread of a computer is waiting the VM skips the tick altogether (an asynchronous CPU lets the machine sleep until the earliest deadline), going on only when a signal arrives, a deadline is due or someone wakes it; stopping and Ctrl+C wake a waiting thread at once. `asyncio` works as in CPython 3.12: the event loop runs in the thread that called `asyncio.run()` (one per thread); when the program is stopped, `asyncio.run()` receives `SystemExit`, closing the loop cancels the remaining tasks as CPython does, each coroutine receives `CancelledError` at the `await` it is parked on (one in `await asyncio.sleep(...)` gets it at once), and after the cleanup the `SystemExit` goes on propagating. `SystemExit` is delivered once; a `finally` may wait or `await` again to clean up; only a cleanup that takes more than 2 seconds (or swallows the `SystemExit` and carries on) gets it again at its next wait point. A thread that only computes and never reaches a wait point cannot be stopped until it hits one.

**Running in the background**: the 14 bundled tkinter commands (`tkaemon`, `tkcanvas`, `tkdemo`, `tkdesktop`, `tkedit`, `tkexplorer`, `tkimage`, `tklayout`, `tklog`, `tkprogress`, `tkscroll`, `tktaskmgr`, `tktext`, `tkttk`) run in the background by default: typing `tkdesktop` or `tkedit notes.txt` returns the prompt at once and the window stays open until the program ends on its own (its window closed, `destroy()`). An explicit `&` still starts just one background job. Other commands go to the background with a trailing `&`; running a script directly with `python /bin/tkinter/tkdesktop.py` keeps it in the foreground. Each program manages only its own windows and events: a foreground command ending does not close a background program's windows; widgets created without a parent and `Toplevel()` land on their own program's root window; clicks and timers of one program's window run only in that program's event loop. While a background program has a window open, the next `Tk()` opens another window on the same display.

- `jobs` lists the background commands still running; `kill number` (or `kill %number`) stops one: its windows close, and its threads and coroutines end at their next wait point (the code after `mainloop()` does not run).
- A background command cannot read the keyboard (keyboard input stays with the shell, reading the terminal raises, and the key callbacks of `event.listen` get nothing either), and it cannot draw a full-screen interface on the terminal; what it `print`s and its errors are shown together the next time the prompt appears (the latest 256 pieces are kept, with a note of how many earlier ones were dropped), and when it ends `[number] done ...` is shown (with the error, if it failed). When a background command starts another background command, that `[number]` line goes into its own output too.
- A background command keeps the working directory it was started with (`os.getcwd()` and relative paths included); a `cd` in the shell afterwards does not affect it, and its own `cd` or `os.chdir` changes only its own. A foreground command's `os.chdir` likewise lasts only for that command.
- While background commands are running, the first `exit`/`reboot` only warns; typing it again stops them (giving them a second for their `finally`) and powers off.
- The shell waiting for input does not take tkinter events (`computer.pullSignal` skips them while this computer has tkinter windows, leaving them to tkinter).

`sh.run_command(name, args)` and `sh.spawn(name, args)` both accept a command name or a script path. A bare command name is searched for in `/bin`, `/bin/tkinter`, `/usr/bin`, `/home/bin` and the current working directory, in that order; in each directory the exact file name is tried first, and when it does not exist and no `.py` / `.mpy` was written, those two suffixes are tried in turn. A path containing `/` resolves directly against the calling program's cwd, for example `sh.spawn('../apps/viewer.py', ['notes.txt'])`; absolute paths work too. `sh.cwd` stays in step with this program's `os.getcwd()`; `os.chdir()` or `sh.run_command('cd', ['dir'])` changes only this program. `spawn`'s `cwd=` sets the child's starting directory, a relative value resolving against the caller's cwd, and the script path is then looked up against the child's cwd.

`os.environ['PATH']` is the colon-separated search path (default `/bin:/bin/tkinter:/usr/bin:/home/bin:.`); `sh.path` is a compatibility entry to the same variable, and a change through either is used at once by command lookup, `which` and Tab. Deleting or emptying PATH disables the bare-name search; built-in commands, `./` and absolute paths still work. `sh.command_path(name)` returns the absolute path found or `None`; `sh.find_command(name)` returns the source text or the raw bytes of a `.mpy`. When the shell runs a script it injects `args`, `tty` and `sh`, an absolute `__file__` and `__name__='__main__'`. A nested `run_command` belongs to the calling program; `spawn` creates an independent background program.

The environment interface is in the `os` module: `os.getenv(key, default=None)`, and `os.environ` with reading, writing, deleting, iteration, `keys/values/items/get/update/setdefault/pop/popitem/clear/copy` and `dict(os.environ)`. Keys and values are strings, keys are case-sensitive, and an empty key, a key containing `=` or a NUL character cannot be written. The environment belongs to the in-game OC computer and never reads the Java/Windows host that runs Minecraft; a bare program that did not start MPYOS begins with an empty environment. `putenv/unsetenv/environb` are not implemented; change variables through the mapping. The environment is restored with the VM's save.

When the shell starts a foreground command or `spawn`s one, the caller's environment is copied, and the program's threads share that copy; a child's changes do not affect the parent. A nested `sh.run_command` shares the caller's environment. A background job keeps the environment it was started with, and variables the parent changes later do not reach it; when a program exits, its environment is released once its threads have finished cleaning up. To set the interactive shell's initial PATH, set it in `/init.py` before calling `shell.run`; a change in the Python REPL affects only that REPL program and the children it starts afterwards.

```python
import os

os.environ['PATH'] = '/home/apps:/bin:/bin/tkinter:/usr/bin:/home/bin:.'
os.environ['APP_MODE'] = 'demo'
print(os.getenv('APP_MODE', 'normal'))
job = sh.spawn('viewer', ['notes.txt'])
```

With this in a script run straight by the shell, `viewer` and its threads can read `APP_MODE`, and other independently running programs are not affected.

Background programs are managed by the standard library's `_process`; the shell and `subprocess` use the same runtime layer. tkinter commands declare their background default with a first line of `#!/usr/bin/env pythonw`.

The tkinter commands live in `/bin/tkinter/`, which is on the default PATH, so bare command names and Tab completion work; a custom PATH has to include that directory itself.

### The standard process launch API

Application code need not depend on `sh` at all: use `os.getcwd()`, `os.chdir()` and `os.path.abspath()` for paths, `os.environ` / `os.getenv()` for the environment, and `sys.argv` for the arguments. `sys.argv` is a real list whose item 0 is the script's absolute path, followed by the user's arguments; modifying it, reassigning it, `from sys import argv` and `getattr/setattr` all go through the current program. A program's child threads share its argv; another program has a list of its own. argv, cwd, the environment and background programs are saved with the VM.

```python
import os
import sys
import subprocess

print(sys.argv[1:])
child = subprocess.Popen(['pythonw', 'viewer.py', 'notes.txt'], cwd='/home')
print(child.pid)
# poll() returns None while running; wait() blocks until it exits.
result = subprocess.run([sys.executable, '/home/check.py'], check=True)
print(result.returncode)
```

- `Popen(args, cwd=None, env=None)` returns at once, and the child keeps running after the launcher exits; `run` / `call` / `check_call` wait for the child to exit. A string `args` is a single program name; several arguments must be passed as a list, since strings are not split by shell syntax.
- `cwd` is relative to the caller's cwd, and an explicit script path is relative to the new cwd; a bare command is searched for along the child's `env['PATH']`, trying the exact name, `.py` and `.mpy` in each directory. A name already ending in `.py` / `.mpy` gets no suffix added; once the file is found, a compile or run failure does not retry another candidate. Without `env` the parent's environment is copied; with it, the environment is replaced as a whole. Relative file names among the arguments are left as they are for the program to resolve.
- `python file` runs in the foreground; `pythonw file` runs in the background and cannot read the terminal. Both resolve the file argument exactly against the cwd, without searching PATH or adding an extension. Only a case-sensitive `.mpy` suffix loads compatible v6 bytecode (native code is rejected); every other file is always compiled as source, with no sniffing of the file header and no switch to the other format after a failure. Bytecode goes to the background with `pythonw` or `&`. tkinter source commands default to the background, while an explicit `python /bin/tkinter/tkedit.py` ignores the first-line background declaration. `pythonw ... &` still creates just one program. `pythonw` is defined here as the background launch entry; the program of that name in CPython on Windows merely means a console-less interpreter and makes no general promise that the shell returns at once.
- `Popen` supports `pid`, `poll()`, `wait(timeout=None)`, `returncode`, `terminate()`, `kill()`, `send_signal(9 or 15)`, the context manager, and a pipe-less `communicate()`. A normal exit is 0, `sys.exit(n)` returns n, an uncaught exception returns 1; terminate/kill give -15/-9. `pid` is the program number inside the VM; the shell's `jobs/kill` use a separate set of job numbers, and neither is a host PID.
- `run(..., check=True)` and `check_call` raise `CalledProcessError` on a nonzero exit; `wait(timeout=...)` raises `TimeoutExpired` on timeout and leaves the child running; `run/call` ask the child to stop when they time out. Exit cleanup is still cooperatively scheduled and may finish in a later tick. A missing file raises `FileNotFoundError` at creation and never registers a hidden job.
- All child programs share the OC computer's VM and imported modules; only program identity, argv, cwd, environment and owned resources are separate. A normal exit waits for non-daemon threads, then stops the remaining tasks and cleans up windows and callbacks; an independent child is not one of the parent's threads. `terminate/kill` are both cooperative stops and cannot force a pure computation loop without a wait or poll point to end.
- There are currently no stdin/stdout/stderr pipes or redirection, no `capture_output`, no `shell=True`, no native executables, no `-c/-m` and no platform-specific creation options; unsupported subprocess options raise `NotImplementedError` explicitly. Ordinary children inherit the terminal; `pythonw` uses the background terminal view. `CompletedProcess.stdout/stderr` are `None`. The injected `args/argv/sh/tty` remain available, and an application may also use only the standard modules.

The whole `os.spawn*` family is supported too, without `sh`:

```python
import os

code = os.spawnv(os.P_WAIT, '/home/check.py', ['check', 'notes.txt'])
pid = os.spawnlp(os.P_NOWAIT, 'python', 'python', '/home/app.py', 'notes.txt')
print(pid)
finished, status = os.waitpid(pid, 0)
print(os.waitstatus_to_exitcode(status))
```

| Function | Argument form | Searches PATH | Child environment |
|---|---|---|---|
| `spawnv(mode, path, argv)` | list / tuple | no | inherited copy |
| `spawnve(mode, path, argv, env)` | list / tuple | no | replaced by env |
| `spawnvp(mode, file, argv)` | list / tuple | yes | inherited copy |
| `spawnvpe(mode, file, argv, env)` | list / tuple | yes | replaced by env |
| `spawnl(mode, path, arg0, ...)` | separate arguments | no | inherited copy |
| `spawnle(mode, path, arg0, ..., env)` | separate arguments, env last | no | replaced by env |
| `spawnlp(mode, file, arg0, ...)` | separate arguments | yes | inherited copy |
| `spawnlpe(mode, file, arg0, ..., env)` | separate arguments, env last | yes | replaced by env |

- `P_WAIT` waits for the program and its exit cleanup and returns the exit code, even when it started `pythonw`. `P_NOWAIT` / `P_NOWAITO` return the independent child's virtual PID at once; the child uses MPYOS's background terminal view and cannot read the keyboard. Both modes register the program and an independent runner thread, never hanging the child on the parent's thread lifetime.
- `argv` must contain a non-empty `argv[0]`, the program name the caller supplies, which is not used to locate the file. When a script is run directly that value is kept, and `__file__` is the script's absolute path. When started through `python/pythonw`, the interpreter puts the target script's path into the script's `sys.argv[0]` by the usual rules, and only one program is created.
- Without `p`, the file name resolves exactly against the cwd, with no added extension and no PATH search. With `p`, the child environment's PATH is used, following MPYOS's shorthand of trying the exact name, `.py` and `.mpy` in each directory; a name containing `/` resolves directly against the cwd. Only `os.spawn*p*` follows these rules: an empty PATH entry means the cwd (including `PATH=''`), and a missing PATH uses `os.defpath` (`/bin:/bin/tkinter:/usr/bin`). The existing PATH rules of the shell and subprocess are unchanged.
- cwd, argv and the environment are copied at launch; the `e` variants need `env` to be a mapping of strings to strings. Argument type errors, NULs, bad variable names and bad modes raise before anything is created. When the executable script cannot be found or read, a child with exit code 127 is created, following Unix spawn semantics; an ordinary uncaught exception or a compile error gives 1. A normal exit code keeps its low 8 bits; termination is -9 / -15.
- `os.getpid()` / `os.getppid()` return the virtual program PID / parent PID; the interactive shell is 0, and the threads of one program share its PID. They also work for programs started by the shell or subprocess. `os.kill(pid, 0)` checks whether the identity exists, and `os.kill(pid, 9 or 15)` cooperatively stops that virtual program; PIDs differ from the shell's job numbers and never touch host processes.
- `os.waitpid(pid, 0)` waits and collects an exit status once; `pid=-1` waits for any direct child. `os.WNOHANG` does not wait and returns `(0, 0)` while the child is still running; with no child to wait for, or a status already collected, `ChildProcessError` is raised. The returned status is the Unix-encoded status, converted with `os.waitstatus_to_exitcode(status)`; it differs from the exit code `P_WAIT` returns directly.
- `waitpid` here collects only the children this program started with `os.spawn*`; `subprocess` children are still waited for with `Popen.wait()`. An uncollected exit record keeps only the parent PID and the status and survives a save; when the parent ends its records are cleared, and children still running move to parent PID 0 and are reaped automatically afterwards. While the root shell is alive the caller should collect the exit statuses, so records do not pile up.
- Process groups, `P_OVERLAY`, `P_DETACH` and other signals are not supported. Both `kill(9)` and `kill(15)` need the program to reach a wait or poll point; there is no host process isolation and no way to force a pure computation loop to stop.

References: [Python subprocess](https://docs.python.org/3/library/subprocess.html), [Python os.spawn](https://docs.python.org/3/library/os.html#os.spawnl), [Windows pythonw](https://docs.python.org/3/using/windows.html).

Any player can open the GUI and watch; only the players the computer holding the display allows to interact (its `computer.addUser` list, as with OC's screens and keyboards) can click, type and copy. Player-caused events are delivered through OC's `computer.checked_signal`, and each computer filters them by its own list.

## tkexplorer: the file browser

![tkexplorer showing /home](images/tk-explorer.png)

Run `tkexplorer [directory or file]`; it opens in the background by default and browses the current working directory when the argument is left out. Given a file, it opens the parent directory with that file selected; browsing does not change the shell's cwd.

A 16×16-pixel icon precedes each name: folders are the classic yellow folder, `.py` / `.pyw` the blue-and-yellow snake, `.lua` a blue icon with the Lua lettering, other files a dog-eared document. Extensions are matched regardless of case; each window reuses four PhotoImages, so refreshing and paging allocate no new images.

The browser hides the tree expansion arrows and their 16-pixel placeholder, and the icons start 2 pixels from the cell's left edge. Row icons are sampled nearest-neighbour, keeping their pixel edges when the GUI is enlarged; photos on ordinary Labels/Buttons are still sampled smoothly.

- `<` / `>` go back and forward, `Up` goes to the parent; the address bar accepts an absolute path or one relative to the directory being browsed. `Refresh` rereads the directory and rescans the mounted disks; the root shows `/mnt`.
- Outside the root, the first entry of the list is `..`; double-clicking it, Enter or Open goes to the parent with the directory just left selected. It is unaffected by hidden files, filtering, sorting and paging, is not counted among the files, and cannot be renamed or deleted; the root does not show it.
- Directories come before files; clicking Name toggles the name order. The file type and size are shown; Hidden shows hidden files, Filter / Apply filters by name. Each page holds at most 100 entries, Prev / Next turn the pages, and refreshing and sorting keep the selected file.
- Double-click or Open enters a directory; a file is handed to a separate background `tkedit`. Python files are never executed; the text format and size limits are tkedit's. Closing the browser does not close editors already opened.
- File + / Folder + create an empty file or folder, Rename renames, Delete permanently deletes a file or an empty folder after confirmation. An existing target of the same name is never overwritten; non-empty directories are not deleted recursively. Mount points cannot be renamed or deleted, and the editing buttons are disabled in read-only directories.
- Shortcuts: in the file list, Enter opens, Backspace goes up, F2 renames, Delete deletes; F5 refreshes, Ctrl+L selects the address bar. A full disk, a path that no longer exists or a disconnected disk shows an error; after the disk is reattached, Refresh works again.

There is no copy/cut/paste, no recursive delete, no drag and drop and no file-type associations. The interface text is English.

## Terminal interrupts

While a foreground program runs on an OC terminal, Ctrl+C raises `KeyboardInterrupt` at the cooperative points: `time.sleep` (including `sleep(0)`), event waits, explicit yields, thread joins and lock waits, the idle waits of tkinter / asyncio (a waiting thread is woken at once). A plain Ctrl+C does not interrupt a computation loop with no cooperative point at all; Ctrl+Alt+C additionally checks at the VM's loop back-jumps, function/method calls and execution resumption, and can break `while True: pass`.

The interrupt goes to the main thread of the current foreground program; a nested foreground child program takes precedence, and background programs and their children never take the terminal's interrupt. Worker threads of the same program do not receive it on its behalf. The exception can be caught with `except KeyboardInterrupt`, and `finally` runs normally; one key press delivers one interrupt, and the repeat events of a held key do not interrupt the cleanup again and again. Uncaught, the foreground program returns 130 and its threads are stopped cooperatively. The REPL shows `KeyboardInterrupt` and goes on accepting input.

Ctrl+Alt+C is still a Python exception, not a forced kill: user code that catches it can go on, a long Java/component call has to return first, and during `machine.disable_irq()` the check is delayed until IRQs are enabled again. A pending interrupt is saved with the VM and cleared when the program ends. Inside a tkinter editing widget, Ctrl+C still copies; the two interrupt shortcuts come from the OC terminal keyboard.

## tktaskmgr: the program and ops monitor

Type `tktaskmgr` in the shell; it opens in the background by default. Every second it refreshes PID, command line, ops/s, Share %, thread count, state and total ops; click a column heading to sort, and again to reverse. Refreshing keeps the selection; on a narrow screen a horizontal scrollbar at the bottom reaches the remaining columns, and below the list the selected entry's parent PID, foreground/background and exact total are shown.

Select a program and click **End process** to ask that program and its threads to stop and to release its windows and callbacks. Its state becomes Stopping and it leaves the list once the cleanup is complete; independent child programs keep running. The End button is disabled for PID 0 (shell/system) and for the task manager itself, which exits through its window's close button. Stopping is still cooperative: the wait points (sleep, locks, tkinter updates, event waits) respond, a waiting thread is woken at once, and a pure computation loop without a wait point stays at Stopping.

- ops are the bytecode instructions the VM actually dispatched: the program's main flow, its child threads, the asyncio work of the same program and embedded Python callbacks, added up. Instructions that raise, and calls retried after a suspension, count too. Work inside Java components and waiting time are not converted into ops.
- `ops/s` is the instruction increase between two samples divided by the increase of `computer.uptime()`. `Share %` is this program's ops over the whole VM's ops in the same period: a share of instruction execution, **not real server CPU usage or TPS time**. The task manager's own refreshing counts as well.
- The PID 0 Shell / system row holds the root flow and the threads that belong to no independent program. Active means the program is alive, waiting programs included; Stopping means a stop was requested; Finishing means it is winding up.
- The first sample shows `--`, later ones the rate. Instructions of programs that exited during the sampling period still count toward the VM total, so the shares of the current rows may add up to less than 100%. Totals are restored with a save; the VM counter entries of exited programs are cleaned up, and the history keeps only integer totals, no thread or application objects.

Scripts can read the diagnostic snapshot too (an MPYOS extension, not a CPython API):

```python
import _process

data = _process.snapshot()
print(data['total_ops'])
for process in data['processes']:
    print(process['pid'], process['command'], process['ops'], process['threads'])
```

The snapshot is a standalone dictionary; it neither resets the counters nor exposes mutable job objects. `_process.ProcessMonitor().sample(computer.uptime())` samples incrementally; keep the same monitor instance for later samples, and the windows do not reset one another's counts.

## tkaemon: the AE crafting CPU monitor

`tkaemon [ME component address or a unique prefix]` starts in the background by default and works on a single Tk display. An OC Adapter must touch AE's ME Controller or an ME Interface and be connected to the OC computer. The component is chosen at the top, the CPU on the `CPUs` page. The `Tasks` page opens by default: each item / fluid has a card with a native ItemIcon / FluidIcon, its name, amount and a segmented status bar, green for D~ (about how much completed while watching), orange for A (being crafted) and grey for W (waiting to be crafted). Fluid amounts are in mB; card amounts are abbreviated as k/M/G, and clicking a card shows the amount of the current filter at the bottom (All is the remainder, Done~ the approximate completed amount).

The filters are All / Crafting / Waiting / Done~ / Stored. One item can have waiting, crafting and completed amounts at the same time, so it can appear under several filters. Stored shows the CPU's current stock on its own and does not count as completed. The number of cards follows the available height, at most 8 per page; `<` / `>` or the mouse wheel turn the pages; refreshing keeps the current page and the selected item and reuses the widgets. The watch history keeps at most 512 kinds and says so when exceeded; the overall progress still counts every list.

**D~ is an estimate, not a completion record from AE**: when an item's Active + Pending amount drops, the decrease is accumulated; Pending turning into Active adds nothing completed, and a merged job raising the pending amount does not erase completions already seen. Items are told apart by name, metadata and the available NBT/tag; fluids are separate from items of the same name. An idle CPU may mean finished or cancelled, so it shows `Idle: finished or cancelled` and clears the previous job's cards, without padding the unfinished part out as a success. Switching CPUs, Rescan, a failed Active/Pending read, a disconnection or a different final output seen restart the counting. OC offers neither job IDs nor an atomic snapshot of any CPU, so a job for the same product cancelled and restarted during a sampling gap cannot be told apart reliably, and opening the monitor midway does not recover earlier completions.

The selected CPU is read once a second; the others are checked at most 4 at a time, in rotation. CPU userdata is reused; after building, dismantling or regrouping CPUs, click `Rescan` to update the CPU list. Component changes are discovered every 5 seconds; after a disconnection the old data is cleared and the connection retried, and the counting restarts once reconnected; without an AE network the window stays open and explains the connection. It is a read-only monitor: it neither requests nor cancels crafting.

The data comes from the current dependency, [NetworkControl of OpenComputers 1.12.64-GTNH](https://github.com/GTNewHorizons/OpenComputers/blob/1.12.64-GTNH/src/main/scala/li/cil/oc/integration/appeng/NetworkControl.scala): `getCpus`, and a CPU's `isBusy/activeItems/pendingItems/storedItems/finalOutput`. Progress follows AE's own algorithm (`CraftingCPUCluster.prepareStepCount`: the remainder is the sum of the ACTIVE and PENDING lists, the starting point is that sum when the job began, a merged job adds its increase to the starting point, and products sent back to the network are subtracted): OC's `activeItems`/`pendingItems` use the same `getModernListOfItem`, so remainder = the sum of the two lists, the starting point = the first sum seen, a rising remainder adds the increase to the starting point, and the interface marks the progress since watching began as **~percent seen**. OC does not expose AE's `getStartItemCount`, so opened midway it can only count from that moment. `finalOutput` is used only to show the crafting target, and it needs a Crafting Monitor in the CPU multiblock; its amount is "the final product not yet delivered", which only decreases when the product goes back to the network (it stays 1 for the whole job of a single product), so it cannot serve as progress. Switching CPUs, rescanning, or seeing idle/error restarts the count; Idle cannot tell finished from cancelled. When the lists cannot be read, an indeterminate busy bar is shown with the reason the API returned.

`python /bin/tkinter/tkaemon.py` runs it in the foreground.

## Native item and fluid icons (an MPY4OC extension)

`tk.ItemIcon` and `tk.FluidIcon` are extensions of this mod for any tkinter program; the client draws the game's own item icons and Forge's fluid textures with their tint, through the same drawing path for the GUI and the block surfaces.

```python
import tkinter as tk

root = tk.Tk()
item = tk.ItemIcon(root, item={'name': 'minecraft:iron_ingot', 'damage': 0}, width=32, height=32)
item.pack(side=tk.LEFT)
fluid = tk.FluidIcon(root, fluid={'name': 'water'}, width=32, height=32)
fluid.pack(side=tk.LEFT)
root.mainloop()
```

The description table can be an item/fluid table as OC returns it. ItemIcon uses `name`, `damage` (default 0, 0..65535) and an optional `nbt` (an SNBT compound string); FluidIcon uses only `name`. Amounts, labels and OC's compressed `tag` field play no part in drawing the icon; show amounts with a Label if needed. `configure(item=None)` / `configure(fluid=None)` clear the icon; `width/height` are the content pixels, default 24, the icon stays square inside the content area, and the usual layout, background, border, anchor and mouse bindings all work. An invalid resource or a client-side rendering failure shows the missing icon; no actual inventory is read or changed.

A name may be at most 256 UTF-8 bytes; an item's NBT at most 4096 UTF-8 bytes with a nesting depth of 16; the icon descriptions of a whole widget tree have a 64 KiB budget. Exceeding a limit or a malformed description raises and leaves the existing icon in place. Widget descriptions and display records are saved with the world.

## Desktop and windows

The display is the desktop: its colour belongs to the display (component method `setBackground(colour)`, dark grey by default) and no widget can be placed on it. Every program's `Tk()` on this computer is a window on the desktop, and `Toplevel()` opens another; the title bar has the minimize –, maximize ⧠ and close × buttons on the right, and the windows of several programs overlap and switch on the same desktop:

```python
root = tk.Tk()
root.title('Main window')
root.geometry('240x160+10+10')   # WxH+X+Y, X/Y being the top-left corner of the window including the title bar
top = tk.Toplevel(root)
top.title('Settings')
top.geometry('200x120+20+10')
top.minsize(120, 60)             # the lower limit when a player drags the border (maxsize is the upper one)
tk.Button(top, text='OK', command=top.destroy).pack()
top.protocol('WM_DELETE_WINDOW', lambda: print('× clicked'))   # unset, × simply destroys
```

- **What players can do**:
  - Drag the title bar to move a window; click anywhere on a window to raise it to the top.
  - Drag a window's edge or corner to resize it. The grabbable range is the 1-pixel border plus 3 pixels outside it; within 12 pixels of a corner both directions change at once. There is no mouse-pointer change, a highlight shows it instead: when the mouse rests somewhere draggable, that edge (near a corner, a stretch of each of the two edges) lights up blue and stays lit while dragging; a maximized window and directions that cannot be resized do not light up.
  - – minimizes, ⧠ maximizes (filling the area above the taskbar, the button becomes ⧉, and clicking again restores); double-clicking the title bar maximizes or restores too. A maximized window can be neither dragged nor resized.
  - × sends `WM_DELETE_WINDOW` to the window's program; a root window `destroy()`s the whole program's windows by default, a Toplevel closes only itself.
  - Clicks on title bars, borders, buttons and the taskbar never trigger a program's bound events.
- **Taskbar**: while the display has windows (shown or minimized), an 18-pixel taskbar appears at the bottom with one button per window (of every program; with many windows the buttons narrow down to 8 pixels, and windows that still do not fit have no taskbar button and so no minimize button). The current window's button is blue, minimized ones are dimmed. Clicking a button restores and raises a minimized window, minimizes the current window, and raises any other. The desktop's working area is above the taskbar, and the Y of `geometry('-X-Y')` counts from the taskbar's top edge.
- **API** (the same for root windows and Toplevels, as in Tk):
  - Position and size: `geometry('WxH')`, `'+X+Y'`, `'-X-Y'` (the distance from the right end of the title bar to the screen's right edge, and from the window's bottom to the taskbar's top; set while the window is hidden, it still counts against the taskbar as shown); reading it gives `'WxH+X+Y'`.
  - State: `state()` returns or sets `'normal'`, `'iconic'` (minimized), `'withdrawn'` (hidden, not on the taskbar) or `'zoomed'` (maximized); `iconify()`, `withdraw()`, `deiconify()` (show, raise and give it the keyboard focus); `attributes('-zoomed', 1)` is the same as `state('zoomed')`. Only a window a player could restore (resizable in both directions, with a maximize button) is maximized; otherwise `state('zoomed')` just shows it.
  - Size limits: `resizable(width, height)` decides whether players can resize in each direction, and the maximize button exists only when both can; `minsize(width, height)` and `maxsize(width, height)` limit the content area, applying to `geometry` and the natural size alike, and `maxsize()` returns the display size by default.
  - Others: `title()`, `protocol()`, `lift()`/`tkraise()`, `lower()`, `focus_set()` (raise and restore that window's last focus), `winfo_toplevel()`. Tk's `attributes` of other platforms (`-topmost`, `-alpha` and so on) may be written and do nothing.
  - `winfo_x()/winfo_y()` are the same as geometry's X/Y (title bar included), `winfo_rootx()/winfo_rooty()` are the content area's top-left corner; `winfo_screenwidth()/winfo_screenheight()` are the display's resolution. Ordinary widgets have `lift()`/`lower()` too, changing the stacking order among siblings (the reference widget must belong to the same root window).
- **Size**: a window holding only child widgets sizes itself to its content; an empty window defaults to 200×200, as in Tk. After `geometry('WxH')` or a player's border drag the size is fixed, and `geometry('')` returns to sizing by content. Widgets in the window that `pack(fill=..., expand=True)` grow and shrink with it. Windows cannot be `pack/grid/place`d; their position comes from `geometry` alone, and new windows are staggered from the top-left corner.
- **The `<Configure>` event**: any widget can `bind('<Configure>', function)`, called when the widget's size changes, with `event.width`/`event.height` the new size and `event.x`/`event.y` its position in its parent. A widget receives its current size once when first bound (not when re-bound or unbound and bound again, unless the size changed); a window shown again after being hidden receives it once more. Unlike Tk: it fires only on size changes (not on moves) and only to the widget bound (Tk also sends a child's Configure to the bindings of its window). The common use is a Canvas filling a window and redrawing at the new size.
- **Focus**: keyboard focus follows the clicked window, each window remembers its last focused widget; Tab cycles only within the current window; with nothing focused, keys go to the topmost window; after minimizing the current window, the next window becomes current and its focus is restored. Bound events go to the widget first, then to its window, as Tk's bindtags do. While another program's window is on top, `focus_set()` only records the focus of its own window without taking the keyboard or raising the window (like Tk's `focus` without `-force`); `focus_get()` returns only this program's widgets.
- **Between programs**: a program can only operate its own widgets, windows and images; calling with another program's widget id raises. A new window is on top, so a newly started program gets the keyboard at once.
- **Limits**: windows always stay on the desktop; dragging, resizing or `geometry` clamp a window into the screen, the title bar is never dragged under the taskbar, and at least 24 pixels of title bar remain grabbable. A title bar has to fit its buttons plus 24 pixels, so even a very narrow window can be dragged. Destroying a widget destroys the Toplevels whose master is it (or one of its children). A display holds at most 32 windows (all programs together), and all windows share the display's widget and drawing budget (see "Input, world surfaces and limits"): a program's call that exceeds it raises; an excess caused by a player's action first drops the content of the bottommost window (the taskbar is always kept). Dragging and resizing update per game tick (20 times a second), and dragging a window with heavy content costs more bandwidth.
- The windows on one display all belong to the same computer; another computer calling `Tk()` with this display's address takes over the whole display.

MPYOS's `/bin/tkinter/tkdesktop.py` is an example: its own window has buttons that open new windows, plus a window with a counter, one that cannot be resized, and a chart window whose Canvas redraws with the window size.

## Joining displays and resolution

![A canvas spanning a 2×2 group of Tk displays](images/tk-joined-display.png)

Tk displays in the same plane facing the same way can be joined into one large screen with a wrench, up to 8×8 blocks. Wrenches from OC, GregTech (ore dictionary `craftingToolWrench`: the wrench and charged LV/MV/HV electric wrenches; a toolbox with the wrench slot selected counts too) and those registered with OC by BuildCraft, AE2, EnderIO, CoFH, IC2 and others all work. Other GT tools such as hammers and saws (including GT++ and Detrav tools) are not wrenches.

- **Joining**: with a wrench in hand, right-click the front of a display near one of its edges (within 30% of the edge) to merge the neighbouring display (or the group it belongs to). The result must be a rectangle: join A and B into AB, C and D into CD, then click the bottom edge of AB to get 2×2. The group clicked keeps its programs, component address and picture; the programs of the merged group are disconnected, its picture cleared and its component hidden from computers.
- **Splitting**: sneak + wrench right-click on any block of the group splits the whole group back into 1×1. Breaking any block of the group also splits the rest. After a split the main display keeps its programs, and the resolution returns to the single-block maximum.
- **Visual hints**: holding a wrench and looking at a display, a white frame marks the current group; aiming at an edge, a green frame shows the range after joining and a red line means that edge cannot be joined (no display next to it, a different facing, a non-rectangular shape or more than 8×8); sneaking, a red frame and grid show the group about to be split.
- Right-clicking any block of a group opens the same GUI, and the picture on the world surface covers the whole group (keeping the canvas aspect ratio, with a 1/16-block margin).
- Changing the joining, splitting and resolution needs permission: anyone may when no program is on the display; with a program on it, only a player that computer allows to interact.

Each display provides 320 pixels in each direction: a single block is at most 320×320, 2×1 at most 640×320, 8×8 at most 2560×2560; the minimum is 64×64. The display's resolution defaults to that maximum and returns to the new group's maximum after joining, splitting or breaking a block. A program's `root.geometry()` only changes its own window's size; `winfo_screenwidth()` and `winfo_screenheight()` are the display's resolution. To change the resolution:

- **Sneak + right-click with an empty hand** on the display for the resolution dialog (ModularUI2): type width and height and press Enter or click elsewhere to apply, or click the `320×240` / "max" buttons.
- OC component: `getResolution()`, `setResolution(width, height)`, `getMaxResolution()`.

A setting beyond the limits raises.

## Widgets and layout

| API | Supported |
| --- | --- |
| `Frame` | container, background, padding |
| `LabelFrame` | a container with a title on its border: `text`, the 12 `labelanchor`s, or `labelwidget` with one of its own children as the title (Tk also allows a sibling, this does not) |
| `Label` | single/multi-line text, `textvariable`, anchor, wrapping; for static text |
| `Message` | explanatory text that wraps on its own |
| `Button` | mouse/keyboard activation, `command`, `invoke()`, disabled state |
| `Entry` | single-line Unicode editing, selection, clipboard, `textvariable`, readonly/disabled, `show` (masking), `justify`, input validation (see "Entry display and validation" below) |
| `Spinbox` | an Entry with up/down arrows: stepping by `from_`/`to`/`increment` or `values`, `wrap`, `format`, `command`, see below |
| `Checkbutton` / `Radiobutton` | variable binding, command callbacks, select/deselect |
| `Scale` | horizontal/vertical slider, range, step, variable and command callback |
| `Listbox` | bulk insert/delete, selection modes, rendering of the visible rows, two-way scrolling |
| `Scrollbar` | horizontal/vertical, `command` connected to the `xview/yview` of Listbox, Text, Entry and Canvas |
| `Canvas` | lines, polygons, rectangles, ovals, text, images; coordinates, tags, stacking and mouse bindings; `scrollregion` scrolling, see below. A filled polygon may self-intersect at most 128 times, 512 in total per screen (the client's triangulation cost grows with self-intersections) |
| `Text` | multi-line editing, tag styles, marks, undo/redo, search and read-only logs, see below |
| `ttk.Progressbar` | determinate/indeterminate, horizontal/vertical, `value`/`maximum`/`length`/`variable`, `step()`, `start()`/`stop()`, see below |
| `tkinter.ttk` | Button, Checkbutton, Radiobutton, Label, Frame, Labelframe, Notebook, Entry, Spinbox, Combobox, Treeview, Scale, Scrollbar, Progressbar, Separator, Sizegrip and `ttk.Style`, see "ttk" below |

**Path names**: widgets have Tk path names numbered as CPython numbers them: `str(widget)` is something like `.!frame.!label2`, `name=` names one yourself, `nametowidget()` finds a widget by path name, and `children` is the dictionary from names to child widgets.

**Borders**: the classic widgets accept `relief` (`flat`, `raised`, `sunken`, `groove`, `ridge`, `solid`, or the constants such as `tk.SUNKEN`) and `borderwidth` (`bd`), with Tk 8.6's defaults: Button raised, Entry, Listbox, Text and Scrollbar sunken, the rest flat (`Label(bd=2)` without `relief` shows no border). The light and dark border colours are derived from the background colour as Tk draws them on X11; a held button is drawn sunken. `padx`/`pady` are the distance from the border to the content, in a Frame the distance from the children to the border.

`StringVar`, `IntVar`, `DoubleVar` and `BooleanVar` are supported. Variables and their widgets stay in sync on the Python and Java sides; there is no full Tcl variable system.

`pack` supports side/fill/expand/anchor/padding, `grid` supports row/column weights, spans, sticky, minsize/pad, and `place` supports absolute and relative positions, with the corresponding forget/remove, propagation switches and layout queries. Do not mix `pack` and `grid` in the same container; separate layouts with child Frames. `place` may coexist with them.

The root window and Toplevels are windows on the desktop, and `geometry('WxH+X+Y')` sets their size and position (see "Desktop and windows"); the display's resolution is in "Joining displays and resolution". The width and height of Entry, Label, Listbox and Text follow their character/line semantics; Frame/Canvas sizes are pixels. The font is fixed to OC's unifont: ASCII is usually 8×16, CJK usually 16×16; Tk font selection and the theme system are not supported. Images are described below.

`bind` supports only the events listed in the implementation, such as `<Button-1>`, `<ButtonRelease-1>`, `<Double-Button-1>` (`<Double-1>`), `<Motion>`, `<B1-Motion>`, `<MouseWheel>`, `<Key>`, `<Return>`, `<Tab>`, the arrow keys `<Up>`/`<Down>`/`<Left>`/`<Right>`, paging `<Prior>`/`<Next>`, `<<ListboxSelect>>` and `<Configure>` (see "Desktop and windows" above); it is not the full Tk event matcher. With `add='+'` several functions can be bound to one event, called in binding order; when one returns `'break'` the rest are not called, and when one raises the error is reported and the rest run as usual; `bind` returns each one's funcid, and `unbind(event, funcid)` removes just that one (an unknown funcid raises TclError). A key with a binding of its own (such as `<Return>`, `<Up>`) triggers only that one, and `<Key>` only otherwise; the two never fire together. Unknown options or unsupported operations may raise; arbitrary desktop Tk applications cannot be run as they are.

- **Double-click**: a second press within 500 ms and 4 pixels on the same widget is delivered as `<Double-Button-1>` instead of `<Button-1>` wherever that is bound (Tk picks the more specific pattern the same way); a third press counts as a single click again, and a right or other button (Shift, Ctrl and Alt excepted) pressed in between also cancels the double-click. A button's `command` runs on every single click, so twice on a double-click (as in Tk). A Canvas item's `tag_bind` supports it too.
- **Custom virtual events**: `bind('<<name>>', function)` binds any `<<...>>`, and `event_generate('<<name>>', x=..., ...)` immediately calls the bindings of the widget and of its window (Toplevel or root) in turn, stopping when a callback returns `'break'`; `when='tail'` (as well as `'head'` and `'mark'`) calls them after the events already queued instead. `event_generate` can also trigger bound ordinary events such as `<Button-1>`; key events get `keysym` and `char` filled in (`'\r'` for `<Return>`), and `event_generate('<Key>', keysym='Up')` prefers the `<Up>` binding just like a real key. Fields that only mean something in Tk, such as `rootx`, `time` and `serial`, are accepted and ignored.
- **Keyboard focus**: a widget with `takefocus=0` is skipped by Tab, and clicking a Button, Scale and the like does not take the focus either (a click on an Entry, Text or Listbox still focuses it, as Tk's class bindings do); such a click still hands the keyboard to the clicked window, so keys do not stay in another window. From a `takefocus=0` widget focused by a click, Tab moves on to the widget after it. `takefocus=1` lets widgets that normally take no keyboard, such as Label, Frame and Canvas, join the Tab order and be `focus_set()`, for a Canvas driven by the arrow keys, say; a Toplevel itself is not a Tab stop. `''` restores the default. Tk's callback form is not supported.
- **Variable tracing**: `var.trace_add('write'|'read'|..., callback)`, `trace_remove`, `trace_info`, and the old `trace_variable`/`trace` (mode letters `r`, `w`, `u`, `a`), `trace_vdelete`, `trace_vinfo`, with Tk's callback arguments `(variable name, '', 'write')`. As in Tk: the newest trace is called first; both forms keep their traces in one list, and `trace_info` lists those added the old way too; `trace_remove` removes only with exactly the mode it was added with; the traces of a variable do not fire again while one of its callbacks runs; a failing callback is reported and the other traces and the widgets' `command` run as usual.
- Others: `register(function)` returns a name (visible in `root._commands`), `after_idle`, `focus()` (an alias of `focus_set`), `focus_get()` (the widget with the keyboard focus on this display, None if none), `winfo_class()`, Scrollbar's `identify`/`delta`/`fraction`, Scale's `coords`.

## Entry display and validation

```python
pw = tk.Entry(root, show='*')                        # shown (and copied out) as *, get() is still the text
num = ttk.Entry(root, justify=tk.RIGHT, validate='key',
                validatecommand=(root.register(lambda p: p.isdigit() or p == ''), '%P'),
                invalidcommand=lambda: print('digits only'))
```

- **show**: every character is drawn as its first character; a copy or cut of the selection is the mask too (as in Tk), and an Entry with `show` jumps straight to the ends on Ctrl+left/right (there are no "words"). **justify**: `left`/`center`/`right` (abbreviations such as `'c'` work); text that fits is placed accordingly, text that does not scrolls as if left-aligned.
- **validate**: `none` (default), `key`, `focus`, `focusin`, `focusout`, `all`; `validatecommand` (`vcmd`) may be a function (called without arguments), or `(a name from register, '%P', ...)`, or `'name %P'`; the substitutions are `%d` (1 insert, 0 delete, -1 other), `%i`, `%P`, `%s`, `%S`, `%v`, `%V`, `%W`, and `%%` is `%`. It returns True/False (or a Tcl boolean such as `'yes'`, `'0'`); when it fails the change is not applied and `invalidcommand` (`invcmd`) is called. Return values and error rules follow Tk 8.6:
  - Classic Entry/Spinbox: when the function raises or returns a non-boolean, the change is not applied and `validate` becomes `none`; a new value from `textvariable` or a Spinbox step runs a `forced` validation, the value changes anyway, and on failure `validate` becomes `none` (without calling `invalidcommand`); changing this Entry's content from inside the validation function stops validation too.
  - ttk Entry/Spinbox/Combobox: values set through the variable or `set()` are not validated; an error sets `validate` to `none` and raises TclError (such as `expected boolean value but got "None"`); the results of focus validation and `validate()` are kept in the `invalid` state; changing the content inside the validation function only makes that change not apply.
- A player's edit on the display is validated first too: the typed text goes to the program first and the change is made once the program answers (later keys queue up behind it), so the program has to be running its event loop; without validation the change is made at once as before. Typing over a selection is validated as two steps, "delete the selection" and "insert", as in Tk.

## Spinbox and Combobox

```python
s = tk.Spinbox(root, from_=0, to=10, increment=0.5, wrap=True, command=lambda: print(s.get()))
t = ttk.Spinbox(root, values=('low', 'medium', 'high'))
c = ttk.Combobox(root, values=('red', 'green', 'blue'), state='readonly')
c.bind('<<ComboboxSelected>>', lambda e: print(c.get()))
```

- **Spinbox**: two arrows on the right; a click or the up/down keys step (the ttk one answers the wheel too); holding an arrow steps once, without Tk's auto-repeat. The stepping rules come in a classic and a ttk flavour, matching Tk 8.6 as measured: the classic one shows `from_` (formatted) from the start when it has `from_`/`to`, steps on mouse release and does not take the keyboard focus, its `format` accepts only Tk's `%<width>.<precision>f` form, its default format follows the range and step (0 to 1 in steps of 0.1 shows `0.3`), and it has `invoke('buttonup')` and `identify` (`buttonup`/`buttondown`/`entry`); the ttk one starts empty, steps on press, takes the focus and selects all after a step, its `format` is any Tcl format (one f/e/g/d/s conversion), stepping goes through `<<Increment>>`/`<<Decrement>>` which a program can bind and stop with `'break'`, and it has `set()`. Both call `command` after every step (even at the end, when nothing changed), and `textvariable` follows.
- **Combobox** (ttk): clicking the arrow on the right or pressing Down opens the drop-down list (with `readonly`, a click anywhere opens it); the list sits above all windows and the taskbar, below the box (above it when there is no room below), at most `height` rows (default 10), with a scrollbar and wheel support beyond that. While open, the highlight follows the mouse, a click or Return selects, up/down move, Tab selects and moves to the next widget; a click outside (which is not passed to another widget) or Esc closes it (Esc then closes only the list, not the interface). Selecting puts the value into the box, selects it all and sends `<<ComboboxSelected>>`; the mouse wheel over a closed box switches straight to the previous/next value. `postcommand` is called before opening (and may change `values`). `current()` returns the index of the current value in `values` (-1 when not in it), `current(i)`, `set(value)`; `cget('values')` returns a tuple, and `values` may also be a Tcl list string such as `'x y {a b}'`.

## Treeview

![A ttk Treeview with an open folder](images/tk-treeview.png)

```python
tree = ttk.Treeview(root, columns=('size',), height=6)
tree.heading('#0', text='Name')
tree.heading('size', text='Size', command=lambda: print('sort'))
tree.column('size', width=60, anchor='e', stretch=False)
bin_ = tree.insert('', 'end', text='bin', open=True)
tree.insert(bin_, 'end', text='tkedit.py', values=('31 KB',), tags=('big',))
tree.tag_configure('big', foreground='red')
tree.bind('<<TreeviewSelect>>', lambda e: print(tree.selection()))
```

- Methods and return values follow CPython 3.12 + Tk 8.6: `insert` (automatic ids `I001`, `I002`, ... in hexadecimal), `item`, `delete`, `detach`, `move`/`reattach`, `get_children`, `set_children`, `parent`, `index`, `next`, `prev`, `exists`, `focus`, `selection` with `selection_set/add/remove/toggle`, `column`, `heading`, `set`, `see`, `bbox`, `identify` (`region`/`row`/`column`/`element`), `tag_configure`, `tag_has`, `tag_bind`, `xview`/`yview`; the options `columns`, `displaycolumns`, `height` (rows), `selectmode` (`extended`/`browse`/`none`), `show` (`tree`, `headings`), `xscrollcommand`/`yscrollcommand`, `padding`. The error messages are the same too (`Item x not found`, `Cannot insert a as descendant of b`, `Invalid column index q` and so on).
- The look follows the default theme: a 19-pixel heading row, 20 pixels per row, 20 pixels of indent per level, a default column width of 200; when the widget widens or narrows, the columns stretch by Tk's algorithm (columns with `stretch` false stay, none goes below `minwidth`). A tag's `foreground` and `background` are drawn.
- A row's `insert(..., image=photo)` / `item(iid, image=photo)` accepts a PhotoImage object or name of the same window, drawn before the text in the tree column, following selection, scrolling and save restoration. 16×16 is recommended; larger images are clipped to the fixed row height and the column boundary, and they are not drawn when the tree column is hidden. `image=''` clears the icon; after an image is deleted, the rows that referenced it go on showing their text. The `image` of headings/tags, state image lists and fonts are not drawn yet.
- The MPY extension `showindicator=False` hides the expansion arrows and their placeholder, for flat file lists; the default True keeps the usual tree layout, and children stay indented either way. The option is saved with the world.
- Players: click a row to select it (in `extended`, Ctrl adds/removes and Shift selects from the focus item to this one in tree order, collapsed children included); click the ▸/▾ at the start of a row, or double-click, to expand/collapse; the arrow keys move and expand/collapse by Tk's rules, Return and space toggle, PageUp/PageDown page; the wheel scrolls one row; clicking a heading runs its `command`; dragging the separator between headings resizes columns. A selection change sends `<<TreeviewSelect>>` (queued; a program's own selection change sends it too), expanding and collapsing send `<<TreeviewOpen>>`/`<<TreeviewClose>>`.
- `tag_bind(tag, event, function)`: called when the event happens on a row with that tag (before the widget's own binding).

## Menus: Menu, Menubutton, OptionMenu

![A menu bar with a cascading submenu](images/tk-menus.png)

```python
menubar = tk.Menu(root)
filemenu = tk.Menu(menubar, tearoff=0)
filemenu.add_command(label='Open', accelerator='Ctrl+O', command=open_file, underline=0)
bold = tk.BooleanVar()
filemenu.add_checkbutton(label='Bold', variable=bold)
filemenu.add_separator()
filemenu.add_command(label='Quit', command=root.destroy)
menubar.add_cascade(label='File', menu=filemenu, underline=0)
root.config(menu=menubar)                     # the window's menu bar

popup = tk.Menu(root, tearoff=0)
popup.add_command(label='Copy')
popup.tk_popup(100, 80)                       # a popup menu from the program (display coordinates)

colour = tk.StringVar(value='red')
tk.OptionMenu(root, colour, 'red', 'green', 'blue').pack()
ttk.OptionMenu(root, colour, 'red', 'red', 'green', 'blue').pack()
```

- `Menu`'s methods and return values follow CPython 3.12 + Tk 8.6: `add`/`insert` and the typed `add_command`/`add_checkbutton`/`add_radiobutton`/`add_cascade`/`add_separator` (and `insert_*`), `delete`, `entrycget`, `entryconfigure` (`entryconfig`), `index`, `invoke`, `type`, `post`, `unpost`, `tk_popup`, `activate`, `yposition`, `xposition`; the menu options `tearoff`, `postcommand`, the colours (`background`, `foreground`, `activebackground`, `activeforeground`, `disabledforeground`, `selectcolor`) and so on. As in Tk, `tearoff=1` is the default: entry 0 is the tearoff dashed line, and command entries are numbered from 1. An index may be a number (past the last entry it means the last), `'end'`/`'last'`, `'active'`, `'none'`, `'@y'`, or a pattern matched against the labels (`'Op*'`). The error messages are Tk's (`bad menu entry index "x"`, `unknown option "-x"`, `bad menu entry type ...`).
- `invoke` follows Tk: a checkbutton entry toggles the variable between `onvalue`/`offvalue` (default `'1'`/`'0'`), a radiobutton entry sets the variable to `value`, then `command` is called and its return value returned; disabled, separator and cascade entries return `''`. Without a variable, a checkbutton entry uses its label and a radiobutton entry `selectedButton` as a global variable name (the value defaults to the label), and `root.getvar(name)`/`setvar` know only those names. The check marks (✓ / ●) follow the variable.
- Menu bar: `root.config(menu=menu)` (Toplevels too) adds a 20-pixel menu bar under the title bar; as in Tk, the heights of `geometry` and `winfo_height` exclude the menu bar, geometry's y is the top of the whole window, and adding or removing the menu bar keeps the window's top where it is while the content area moves. The menu bar is a single row, and entries that do not fit are not shown (Tk wraps them into several rows); a command entry in the menu bar runs on a single click.
- Players: click a menu bar entry to open its menu, and again to close it; while a menu is open, moving the mouse to another menu bar entry switches to that menu; resting on a cascade entry opens the next level on the right (on the left when there is no room); releasing on an entry runs it (the whole chain of menus closes first, then the program's command is called), and pressing and dragging onto an entry before releasing works too; pressing outside any menu closes them all, and that press is not passed to the program. Keyboard: F10 opens the first menu of the current window's menu bar, up/down move (skipping separators and disabled entries), right opens a cascade or moves to the next menu bar entry, left closes a level or moves to the previous one, Return/space run, Esc closes a level, and an underlined letter (`underline`) runs that entry. An open menu holds the mouse and keyboard, and the program does not get those events; a menu bound to `<<MenuSelect>>` receives it when the highlight changes.
- `Menubutton` (classic) / `ttk.Menubutton`: pressing pops up its `menu` below (`direction`: `above`/`below`/`left`/`right`/`flush`; above when there is no room below), holding and dragging onto an entry runs it on release, and another click closes it; the classic one with `indicatoron=1` draws a small raised bar on the right, the ttk one always has a down arrow; while the menu is open the classic one draws its raised relief as sunken and the ttk one is `pressed`. `OptionMenu` (classic: command entries, the variable's initial value is not set) and `ttk.OptionMenu` (radiobutton entries, sets the default, `set_menu` rebuilds) are written as in CPython.
- Differences from Tk: a program's `post` runs `postcommand` before showing (as Tk); a player opening a menu with a `postcommand` sees it first and `postcommand` runs shortly after, its changes to the entries updating afterwards. Clicking the tearoff dashed line does not tear the menu off into a new window; `font`, `image`, `bitmap`, `compound`, `columnbreak` and `hidemargin` are only recorded; a menu entry's label is a single line.

## Panedwindow and LabeledScale

```python
panes = ttk.Panedwindow(root, orient='horizontal')        # ttk defaults to vertical
panes.add(ttk.Frame(panes, width=80, height=60))
panes.add(ttk.Frame(panes), weight=1)                     # the extra width goes to this one
panes.pack(fill='both', expand=True)
panes.sashpos(0, 120)

classic = tk.PanedWindow(root, showhandle=True, sashrelief='raised')   # the classic one defaults to horizontal
classic.add(tk.Label(classic, text='left'), minsize=40)
classic.add(tk.Label(classic, text='right'), stretch='always')

ttk.LabeledScale(root, from_=0, to=10).pack(fill='x')   # the value label follows the slider
```

- Methods and return values follow CPython 3.12 + Tk 8.6: ttk's `add`, `insert` (the position is an index, `'end'` or a pane; an existing pane is moved), `forget`, `panes`, `pane` (only `weight`), `sashpos`, `identify` (the sash number or `''`); the classic one's `add` (`after`, `before`, `width`, `height`, `minsize`, `padx`, `pady`, `sticky`, `stretch`, `hide`), `forget`/`remove`, `panes`, `panecget`, `paneconfigure`, `sash_coord`, `sash_place`, `sash_mark`, `identify` (`(number, 'sash' or 'handle')` or `''`), `proxy_*`. A pane may be a child of the panedwindow or one of its siblings (Tk allows that). The error messages are Tk's (`Slave index 5 out of bounds`, `sash index 3 out of range`, `... already added`, `-weight must be nonnegative`, `bad stretch ...` and so on).
- Sizes follow Tk's algorithm: ttk first lays the panes out at their requested sizes, shares the surplus or shortfall by `weight` (the remainder goes 1 each from the front), and the last pane runs to the end; dragging a sash or `sashpos` pushes the neighbouring sashes along, after which the panes request their new sizes. The ttk sash width comes from the theme's `Sash` style (default 5 pixels, clam 6). The classic `stretch` panes share the surplus (or shortfall) in proportion to their current sizes, never below `minsize`; `sash_place` sets the panes' `width`/`height` (as in Tk).
- Players: drag a sash (or the classic handle) to resize the panes; a sash lights up blue when the mouse rests on it (the default theme's sash is otherwise an invisible gap). The classic `opaqueresize=0` also moves directly, without drawing a proxy line.
- `ttk.LabeledScale(master, variable=None, from_=0, to=10, compound='top')` as in CPython: the label shows the current value and follows the slider; `value` reads and writes the variable, and a value out of range reverts to the last valid one.
- Two more things also follow Tk: `update_idletasks()` runs the callbacks queued with `after_idle` (the redraw after a theme change among them) while `after()` timers still wait for `update()`/`mainloop()`; a ttk Scale does not change the variable to the clamped value (it only clamps when drawing), and after `label['text'] = 5`, `cget('text')` returns 5 rather than `'5'`.

## Dialogs: messagebox, simpledialog, filedialog

```python
from tkinter import messagebox, simpledialog, filedialog
if messagebox.askyesno('Quit', 'Save first?', parent=root):
    name = simpledialog.askstring('Save', 'File name?', initialvalue='notes.txt', parent=root)
path = filedialog.askopenfilename(title='Open', filetypes=[('Text', '*.txt'), ('All', '*')])
```

- The functions, classes and return values follow CPython 3.12: `messagebox`'s `showinfo`/`showwarning`/`showerror` (returning `'ok'`), `askquestion` (`'yes'`/`'no'`), `askokcancel`, `askyesno`, `askretrycancel` (true/false), `askyesnocancel` (`None` on cancel) and `Message` (`type`, `icon`, `default`, `detail`, with Tk's error messages); `simpledialog`'s `askstring`/`askinteger`/`askfloat` (`initialvalue`, `minvalue`, `maxvalue`, `show`, `None` on cancel, and Tk's warning on a bad value before letting you retry), `Dialog` (`body`/`buttonbox`/`validate`/`apply`), `SimpleDialog`; `filedialog`'s `askopenfilename`, `askopenfilenames`, `asksaveasfilename`, `askopenfile`, `askopenfiles`, `asksaveasfile`, `askdirectory` (on cancel `askopenfilename`/`askdirectory` return `()` and `asksaveasfilename` returns `''`, as in Tk 8.6), `Open`/`SaveAs`/`Directory`, and the old `FileDialog`/`LoadFileDialog`/`SaveFileDialog`; `commondialog.Dialog`.
- The look is Tk 8.6's on X11: a message box is an icon, the message, the detail and a row of buttons, the default button holds the keyboard (Return presses it), and closing the box equals the cancel entry; a file dialog has "Directory:" at the top (opening a menu of the parent directories) and an Up button, a list of folders (with `/`) and files in the middle, and "File name:", "Files of type:" and Open/Save, Cancel below. Double-click a folder to enter it, a file to select it; a folder typed into the name enters it, a pattern such as `*.py` filters; opening a missing file or saving over an existing one prompts as Tk does; `defaultextension` is appended to a name without an extension. The files come from the `os` module's file system (as installed by MPYOS); without a file system the file dialogs raise `RuntimeError`.
- Dialogs are modal (as in Tk): a dialog is a transient of its parent window (no taskbar button, always above the parent, minimized and restored with it), centred on the parent; it holds this program's grab, so clicks and keys in the program's other windows do nothing meanwhile (a click raises the dialog), while window borders (dragging, closing) still work; other programs are not affected. When the dialog closes, the grab and the keyboard return to where they were (as Tk's RestoreFocusGrab), so after a message box opened from a dialog closes, the dialog is still modal.
- The standard dialogs are constrained to the display's usable size; the directory and file-type menus of the file dialog scale with the space, and Open/Save, Cancel and Up are fully visible even on a single display.
- Related base methods: `wait_window`, `wait_variable`, `wait_visibility` (windows show at once, nothing to wait for), `grab_set`/`grab_set_global`/`grab_release`/`grab_current`/`grab_status`, `transient(master)` (really effective, see above), `winfo_viewable`, `iconname`, `bell` (the display has no bell, it does nothing), `winfo_vrootwidth` and the like; `update_idletasks()` runs the `after_idle` callbacks; the classic Button's `default`, the `justify` of Label and others, Message's `aspect` and the `exportselection` of Listbox/Entry are only recorded; `Toplevel(class_=...)` sets `winfo_class`; the constants of CPython's `tkinter.constants` (`YES`, `NO`, `SEL_FIRST` and so on) are all there.
- Differences from Tk: Esc closes the display's interface and does not cancel the dialog (use Cancel or the close box); `bind('<Escape>', ...)` may be written, and only `event_generate('<Escape>')` triggers it. The message box icons are coloured letter squares (i, ?, !, x), not Tk's bitmaps; there is one font; the file list does not show names starting with `.` (Tk's default) and there is no "show hidden files" switch; `SaveFileDialog` asks about overwriting with `messagebox.askyesno`.

## Canvas scrolling

```python
c = tk.Canvas(root, width=280, height=180, scrollregion=(0, 0, 1200, 600))
ys = tk.Scrollbar(root, orient=tk.VERTICAL, command=c.yview)
xs = tk.Scrollbar(root, orient=tk.HORIZONTAL, command=c.xview)
c.configure(xscrollcommand=xs.set, yscrollcommand=ys.set)

def clicked(event):                      # event.x/y are window coordinates
    x, y = c.canvasx(event.x), c.canvasy(event.y)   # converted to canvas coordinates
c.bind('<Button-1>', clicked)
```

- As in Tk: `scrollregion=(x1, y1, x2, y2)` is the range the scrollbars cover (`''` for none); `xview()/yview()` return the visible fraction, `xview_moveto(fraction)`, `xview_scroll(n, 'units'|'pages')`; a unit defaults to 1/10 of the window (`xscrollincrement`/`yscrollincrement` make it a fixed number of pixels, and the view aligns to multiples of it), a page is 9/10; `confine` (on by default) keeps the view inside the scrollregion. The border is part of the view: at origin 0, canvas coordinate 0 is under the border, and after `moveto(0)` the scrollregion's edge sits exactly inside the border.
- Item coordinates, `coords()` and `bbox()` are always canvas coordinates; an event's `x/y` are window coordinates, converted with `canvasx/canvasy`.
- A Canvas with a scrollregion scrolls up and down with the mouse wheel (one unit per notch); when the program binds `<MouseWheel>` on the Canvas, one of its items or its window (Toplevel or root), it no longer scrolls on its own, to avoid scrolling twice. After the Canvas resizes, the view is re-constrained by confine (as in Tk).
- The constants `tk.MOVETO`, `tk.SCROLL`, `tk.UNITS` and `tk.PAGES` are available.
- Items outside the view are not sent to the client, so scrolling a large canvas transfers only the visible part. The canvas coordinate range is still ±32768.

## Progress bars

```python
from tkinter import ttk
value = tk.DoubleVar(value=30)
bar = ttk.Progressbar(root, length=280, maximum=100, variable=value)   # determinate
spin = ttk.Progressbar(root, length=280, mode='indeterminate')        # indeterminate
spin.start(50)        # step() at once, then every 50 ms; a second start() while running does nothing
spin.stop()           # stop, value returns to 0 (with a variable attached, the variable's value is kept)
bar.step(10)          # add 10; determinate mode wraps at maximum (back to 0 at 100, as in Tk)
```

- `mode='determinate'` fills by `value/maximum` (bottom to top when vertical); `'indeterminate'` is a block moving back and forth, one trip per `maximum` added to `value` (no wrapping, it just accumulates).
- Options: `orient`, `length`, `mode`, `maximum`, `value`, `variable`; the colours are `background` (the trough) and `foreground` (the bar). The rest of ttk is in the next section.

## ttk

![ttk widgets in the clam theme](images/tk-ttk-themes.png)

```python
import tkinter as tk
from tkinter import ttk            # import tkinter.ttk and from tkinter.ttk import * work too

style = ttk.Style()
style.configure('Accent.TButton', foreground='white', background='#4a6984')
style.map('Accent.TButton', background=[('active', '#5a7d9c')])   # when the mouse is over it
style.theme_use('clam')
b = ttk.Button(root, text='OK', style='Accent.TButton')
b.state(['disabled'])              # returns ('!disabled',), to restore: b.state(('!disabled',))
ttk.Separator(root).pack(fill=tk.X)
ttk.Frame(root, padding='3 3 12 12')
```

- **Widgets**: Button, Checkbutton, Radiobutton, Label, Frame, Entry, Scale, Scrollbar and Progressbar are the classic widgets with the ttk part added (Spinbox and Combobox are subclasses of ttk.Entry, see "Spinbox and Combobox" above; Treeview see "Treeview" above), `isinstance(ttk.Button(), tkinter.Button)` holds, and classic options such as `bg=` and `fg=` still work. New widgets: Separator (a 2-pixel engraved line, `orient` horizontal/vertical, stretched with `fill`) and Sizegrip (a 15×15 grip placed in a Toplevel; dragging it is dragging the window's bottom-right corner; it does nothing on the desktop, in a maximized window or in one that cannot be resized. Only a left-button drag goes to the window manager; the right button, the wheel and mouse motion go to the program as usual). `from tkinter.ttk import *` imports by `__all__` and does not override tkinter's `Widget`.
- **Common ttk parts**: `style=`, `class_=` (given at creation, returned by `winfo_class()`, defaulting to a class name such as `TButton`), `cursor=`, `takefocus` (unset, `cget` returns `'ttk::takefocus'` for Button, Checkbutton, Radiobutton, Entry and Scale and `''` for the rest, as in Tk), `identify(x, y)` (the element name at that point, such as `label`, `thumb`, `uparrow`, `pbar`, `textarea`).
- **States**: `state()` returns the current state tuple, `state(['disabled', '!focus'])` sets and returns the states that undo it, `instate(states, callback, *args)`, as in Tk 8.6 (the tuple is in Tk's bit order; the state names are `active`, `disabled`, `focus`, `pressed`, `selected`, `background`, `alternate`, `invalid`, `readonly`, `hover`, `reserved1` to `reserved3`, `user1` to `user3`). `disabled` and `readonly` (Entry) really disable or make read-only, and `invoke()` also respects the disabled state; `focus`, `pressed` and `background` (the widget's window is not the current one) reflect the widget's real situation; `selected` follows the value of a Checkbutton/Radiobutton, and `state(['selected'])` changes only the state, not the variable nor the other radiobuttons of the group (as in Tk; the next variable change takes over again); `hover` (the mouse over the widget) and a button's `active` come from the server by mouse position; `alternate`, `invalid`, `user1` to `user3` and the like are set by the program and only affect the style-driven look. As in Tk, `state()` does not change the `state` option; `configure(state=...)` sets one of disabled, readonly and active and clears the other two (`normal` or any other value clears all). Frame, Separator, Progressbar and Scrollbar have no `state` option, as in Tk, and their disabled state is only recorded (a disabled Frame does not disable the widgets inside). A ttk Checkbutton/Radiobutton without a `variable` starts in the `alternate` (tri-state) state and leaves it once a variable is set.
- **padding**: `padding=5`, `'3 3 12 12'` or a tuple are all accepted and apply to the left, top, right and bottom sides (missing sides are filled by Tk's rule: right like left, bottom like top, top like left), and `cget('padding')` returns the tuple as given. The classic widgets have no such option (`unknown option "-padding"`); use `padx`/`pady`. A ttk.Label has a 1-pixel border of its own as in Tk, `padding` goes inside it, and that border is drawn when `relief` is set.
- **Scale**: ttk's defaults, range 0 to 1.0, continuous values, horizontal, length 100, no value shown; the `value=` option (the variable wins when `variable=` is given too), `set()` calls `command` at once (disabled, it does nothing; `value=` does not call it), `get(x, y)` (the value at that point), and changing `from`/`to` sends `<<RangeChanged>>`.
- **Labelframe** (also LabelFrame): the title's position, size and border follow Tk's ttk::labelframe (default theme), unlike the classic LabelFrame: the title is 8 pixels from the outer edge, a character's height is reserved even without text, and `padding` goes inside the border.
- **Notebook**: the tabs are at the top and the selected page's content sits below in a 1-pixel raised border (the default theme's look, with the selected tab joined to the page). The return values and error messages of `add`, `insert`, `forget`, `hide`, `select`, `tab`, `tabs`, `index` and `identify` are CPython 3.12 + Tk 8.6's, and a tab can be given as an index, the page widget or its path name, `'current'`, `'@x,y'` or `'end'` (accepted only by `index` and `insert`); which page is selected follows Tk too: the first tab added is selected automatically (a disabled one is not, a hidden one is shown), and when the selected page is hidden, disabled, moved away or destroyed the first usable one after it is selected, else the nearest before it. A change of the selected page sends `<<NotebookTabChanged>>`, queued as in Tk and delivered at the next `update`/event loop round. Players click tabs to switch pages; on a newly selected page the keyboard goes to the first widget reachable by Tab, else to the Notebook, and a Notebook holding the keyboard switches pages with left/right (skipping disabled tabs, wrapping at the ends). A page must be a child of the Notebook itself (Tk also allows other widgets under the Notebook's parent, this does not); a page packed/gridded/placed elsewhere or destroyed loses its tab. A tab's `image`, `compound` and `underline` are only recorded, not drawn; `enable_traversal()` can be called but Ctrl+Tab is not supported yet.
- **relief**: the `relief` of ttk.Label, ttk.Frame and ttk.Labelframe is drawn, and `cget('relief')` returns `''` when unset, as in Tk.
- **Recorded but not drawn yet**: Button's `compound`, `underline`, `default`; Label's `compound`, `underline`, `justify`, `font`; Entry's `font`, `exportselection`. They are stored and returned by `cget`.
- **ttk.Style**: `configure`, `map`, `lookup` (by state through the whole style chain `A.B.TButton` → `B.TButton` → `TButton` → `.` in the map first, then configure), `layout`, `element_create` (only `'from'`), `element_names`, `element_options`, `theme_create`, `theme_settings`, `theme_names`, `theme_use`, with CPython 3.12 + Tk 8.6's return values. The built-in themes default, clam, alt and classic carry Tk's own settings, layouts and elements in full (exported from Tk 8.6.14), so `lookup('TButton', 'padding')` is `'3 3'`, `layout('TButton')` is Tk's layout, and an unknown layout raises `Layout X not found`. As in Tk, style settings belong to the theme they were made in and are not seen after switching to another (child themes included); layouts and elements are looked up along the parent themes, and `layout(name, '')` sets an empty layout. Themes are kept per root window: a `Tk()` created after `root.destroy()` starts again from the four built-in themes. `theme_use` sends one `<<ThemeChanged>>` to every widget after the queued events (several switches in a row send one round).
- **Styles decide the look**: ttk widgets draw by their own style (`style=`, or the class name when unset, with the `Horizontal.`/`Vertical.` prefix for Scale, Scrollbar and Progressbar) in the current theme, taking colours, relief, border width, padding, anchor and the minimum button width (TButton's `width -9`), changing with the state: a button becomes `active` under the mouse (lighter in the default theme), its relief goes sunken when pressed, text turns grey when disabled, a selected checkbox is filled with `indicatorcolor`, and Notebook tabs, the selected rows and headings of Treeview, the bar and trough of Progressbar, the troughs of Scale and Scrollbar, and the `fieldbackground` and arrow colours of Entry/Combobox/Spinbox all come from the style. After `style.configure`/`map`/`theme_use`, everything is redrawn once the queued events are handled. `background`, `foreground`, `relief`, `padding` and the like set on the widget itself take precedence over the style. Colours may be `'#rgb'`, `'#rrggbb'` or Tk 8.6's colour names (case-insensitive, such as `'SteelBlue'`, `'grey50'`; forms with spaces such as `'alice blue'` are not recognized). Limits: there is one font and `font` is only recorded; the shapes of each theme's elements (clam's flat borders and gradients, alt's checkbox shape and so on) are not drawn separately, only the colours and reliefs change; the padding of Entry-like widgets does not follow the style (the classic size is kept), and the colour of selected text is fixed.
- **All widgets present**: every widget of CPython 3.12's `tkinter.ttk` is available (Menubutton and OptionMenu in "Menus" above, Panedwindow and LabeledScale above).

MPYOS's `/bin/tkinter/tkttk.py` is an example, a Notebook with four pages: `Widgets` has ttk buttons (counting single clicks, showing double-clicks at the top), check/radio buttons, a Scale and a Progressbar with variable tracing, separators and a window with a Sizegrip; `Borders` has the six reliefs, a ttk and a classic Labelframe, and a Canvas (`takefocus=1`) with a dot moved by the arrow keys; `Inputs` has a read-only Combobox, a Spinbox, a digits-only Entry, an Entry shown as `*` and a drop-down that switches themes; `Tree` is a folder Treeview with a scrollbar, sorted by size when the Size heading is clicked. The window title follows `<<NotebookTabChanged>>`, and it fits a single display.

## Images

![PhotoImages from PNG data, with transparency](images/tk-photoimage.png)

```python
cat = tk.PhotoImage(file='/home/cat.jpg', fit=(200, 150))   # read a file from the computer's disk, shrunk into a 200x150 box
tk.Label(root, image=cat).pack()                             # with an image, the image is shown and the text is not
canvas.create_image(10, 10, image=cat, anchor='nw')
dot = tk.PhotoImage(width=16, height=16)                     # a blank (transparent) image
dot.put('#ff0000', to=(4, 4, 12, 12))                        # fill a red block
```

- **Sources**: `file=` reads PNG, JPEG, GIF (the first frame only) and BMP (uncompressed only) from the OC file system. With MPYOS installed, paths are MPYOS's (mount points, the current directory after `cd`); on a bare machine the boot disk is read, and without a boot address the file system holding that file is searched for. The file is read and sent to the display in chunks as it goes, so the program never holds the whole file in memory. `data=` gives the file's content (bytes, or Tk's base64 text, which may contain newlines). `width=`/`height=` make a blank image. A file may be at most 1 MiB, the source image at most 16 million pixels and 16384 on a side; WebP and CMYK JPEG are not supported.
- **`fit=(width, height)`** (an MPY4OC extension, not in Tk): shrinks the image proportionally into the box, never enlarging; a box over 1024 counts as 1024. Large photos are subsampled while decoding and are never decoded in full. Without fit, an image may be at most 1024 pixels on a side, and a larger one raises with a hint to use fit. The result must also fit the display's remaining pixel budget (see below), and when it would not, the error comes before decoding.
- **Methods**: `width()`, `height()`, `put(colour, to=(x, y))` (the colour may be `'#rrggbb'`, several rows as `'{#.. #..} {#.. #..}'`, or a list of rows; `to=(x1, y1, x2, y2)` tiles the fill; going past the image raises), `get(x, y)`, `blank()`, `copy()`, `zoom(x, y)`, `subsample(x, y)`, `transparency_get/set`. A PNG's alpha channel is kept.
- **Names**: `str(img)` / `img.name` is the image name, usable in place of the object for `image=`; automatic names are unique across all displays. `PhotoImage(name='logo', ...)` replaces an old image of the same name (the old one is deleted).
- **Releasing**: this VM has no `__del__`, so call `img.delete()` on images no longer needed; a Label/Button/Canvas image item showing it goes blank (a Label/Button shows its text instead). When a program releases a display, all images on that display are deleted. Each display holds at most 64 images and 524,288 pixels in total (about 724×724), each at most 1024 on a side.
- **Display and saves**: images appear with the picture in the GUI and on the block surfaces; the pixels are sent to clients in blocks, a large image arrives in several parts within the bandwidth budget and its place is empty until then; a changed image keeps showing the old version until the new one arrives. On save, the pixels are not written into the chunk (photos would burst the chunk limit) but into `mpy4oc/tk-images/` under the world directory, only the changed images; they are deleted along with a broken block (a little later, so moving a block loses no image), and a copied display switches to a directory of its own.

## Text: tags, marks and undo

```python
text = tk.Text(root, width=36, height=8, wrap='word', undo=True, maxundo=100)
bar = tk.Scrollbar(root, orient=tk.VERTICAL, command=text.yview)
text.configure(yscrollcommand=bar.set)
bar.pack(side=tk.RIGHT, fill=tk.Y)
text.pack(fill=tk.BOTH, expand=True)
text.insert('end', 'Click here\nEdit this text')
text.tag_add('link', '1.0', '1.end')
text.tag_configure('link', foreground='blue', underline=True)
text.tag_bind('link', '<Button-1>', lambda event: print('clicked'))
text.mark_set('bookmark', '2.0')
text.mark_gravity('bookmark', 'left')
text.edit_reset()
text.edit_modified(False)
body = text.get('1.0', 'end-1c')
```

A Text always keeps a trailing newline; an empty widget's `get('1.0', 'end')` returns `\n`. The body is usually taken with `end-1c`. Character positions count Unicode code points, non-BMP characters are never split, and they may differ from the UTF-16 indices of old Tcl/Tk.

| Feature | Supported interfaces and behaviour |
| --- | --- |
| Content and indices | `get/insert/delete/replace/index/compare/see`; `line.column`, `line.end`, `end`, mark names, `tag.first/last`, `@x,y`; plus/minus chars/indices/lines, linestart/lineend/wordstart/wordend; `display` line operations follow the real wrapping |
| Tags | `tag_add/remove/delete/names/ranges/nextrange/prevrange/raise/lower/configure/cget`; ranges move with edits and styles compose by priority; foreground, background, underline and overstrike are drawn. `sel` is a tag too, with adjustable priority; the default selection background is #c3c3c3 |
| Tag events | `tag_bind/tag_unbind`; tag callbacks run before the widget's in priority order from low to high, and returning `'break'` stops the dispatch; mouse, keyboard and enter/leave events are supported |
| Marks | `mark_set/unset/names/gravity/next/previous`; left/right gravity decides which side a mark follows when text is inserted at it, and `current` follows the mouse |
| Undo | enabled with `undo=True`; `edit_undo/redo/separator/reset/modified`; `autoseparators` groups automatically and `maxundo` limits the number of groups (0 means no group limit, the memory limit still applies). Ctrl+Z undoes, Ctrl+Y or Ctrl+Shift+Z redoes |
| Queries | `search` (forward/backward, case, regexp, stopindex, IntVar count), `count` (characters/logical lines/display lines/pixels), `dump` (text/mark/tagon/tagoff, with a callback), `bbox/dlineinfo` |
| Notifications and state | `<<Modified>>` fires when the modified flag changes, and undoing back to the clean point restores the flag; `<<Selection>>` reports the player's selection changes. Content, tags, marks, the undo/redo history, the viewport and callbacks are restored with a save |

Consecutive typing is grouped by default; call `edit_separator()` when a state should be undoable on its own. After opening another document, `edit_reset()` clears the old history and `edit_modified(False)` marks it unmodified; saving a file need not clear the history. Tag and mark operations themselves do not enter the text undo history.

`wrap` may be char/word/none. With `state=DISABLED` the text can be selected, copied and scrolled, but neither the user nor Python can change the content. To append to a read-only log, set NORMAL for a moment, insert, `see('end')`, then set DISABLED again.

Compatibility and limits:

- The game's fixed font metrics are used. Fonts, spacing1/2/3, tabs/tabstyle, justify, margins, offset, elide and such options are recorded and queryable but do not change the display; a Tab is always expanded to tab stops 8 ASCII characters wide, and elide hides nothing. Pixel coordinates are computed from this implementation's font and differ from an OS Tk's.
- Embedded images, embedded windows and peers are not supported; there is no Tcl interpreter. `regexp=True` uses Java regular expressions, so common expressions work but Tcl-only syntax is not guaranteed. Searching is also protected by a fixed work limit, and an expression that backtracks too much raises `Text search work limit exceeded` rather than blocking the server.
- Each Text holds at most 256 tags (sel included), 8,192 ranges and 1,024 custom marks; each display line composes at most 16 style runs, and style changes beyond that are merged or dropped. Complex highlighting should avoid many alternating styles on one line.
- The undo history holds at most 1,048,576 code points and 16,384 edit records; beyond that the oldest group is dropped, and a single group over the limit clears the history. Undo also checks the current content and the shared budget of the Texts on the same display, keeping the body and the history when it fails.
- The drawing budget covers the underlying body, the style overlay, underlines/overstrikes and the cursor, with bytes estimated after Tab expansion; only the visible content is sent. The content and whole-screen budgets are below.

## The tkedit editor

![tkedit editing notes.txt](images/tk-tkedit.png)

Run `tkedit [file]` in the MPYOS shell (the file may be a relative path; a missing one is created on save). The editor opens a maximized window on the Tk display this computer uses (⧠ restores it to three quarters of the display), and dialogs open in the middle of the editor window. tkedit always runs in the background (the same as `tkedit [file] &`): the prompt returns at once, the editor stays open, and opening another one opens another window on the same display (see "running in the background" under "Choosing a display" above).

- **Toolbar**: `New`, `Open`, `Save`, `Save as`, `Find`, `Wrap` (cycling word → character → none; without wrapping a horizontal scrollbar appears). All interface text is English.
- **Shortcuts**: Ctrl+S save, Ctrl+Shift+S save as, Ctrl+O open, Ctrl+N new, Ctrl+Q quit, Ctrl+F find, F3 / Shift+F3 next / previous, Ctrl+H replace, Ctrl+G go to line; Ctrl+A select all, Ctrl+C / X / V copy, cut, paste (the system clipboard). Esc closes the display's interface; the editor keeps running.
- **Find bar**: Return in the find box finds the next match (from the cursor onwards), `Prev` searches backwards (the match at the cursor counts), and at the end/start the search wraps around the whole text with a note in the status bar; `Replace` replaces the selected match and finds the next, `All` replaces every match at once; `Aa` ticked makes it case-sensitive.
- **Open / Save as**: lists the current directory (folders first); double-click a folder to enter it, `../` goes up (under `/`, `mnt/` is listed, where the other disks are mounted and rechecked every time the dialog opens), double-click a file or type a name in the box below (relative to the current directory, or absolute starting with `/`) and press `OK`; saving as over another existing file needs a second `OK` to overwrite. When a file cannot be opened or saved the reason is shown in the dialog, which stays open.
- **Unsaved changes**: New, Open and Quit (Ctrl+Q or the × on the editor window's title bar) ask `Save`, `Don't save` or `Cancel`. The status bar shows the file name on the left (with `*` when modified) and line:column on the right; clicking it goes to a line.
- **Files**: read and written as UTF-8 plain text. A file that is not UTF-8, contains control characters other than tabs and newlines, or exceeds the Text limits (262143 characters, 512 KB or 20000 lines) cannot be opened, and the content being edited, the cursor and the selection stay as they were. Saving an existing file writes `name.tkedit-tmp` in the same directory first and then renames it over the original, so a failure such as a full disk never leaves the original empty. Line endings: a file whose lines are mostly CRLF is written back with CRLF, otherwise LF; when a file mixes the two (or has lone CRs), the status bar notes on opening that saving will unify them. Ctrl+Z undoes, Ctrl+Y / Ctrl+Shift+Z redoes; opening another document clears the old history. There is no syntax highlighting for now.

## Input, world surfaces and limits

![A Tk display showing tkedit on its block face](images/tk-world-surface.png)

- The GUI supports mouse clicks/drag selection/wheel, the arrow keys, Home/End, Ctrl+A/C/X/V and so on; the middle button pastes the system clipboard. There is no IME; Chinese can be entered through the clipboard, and characters produced with AltGr (Windows) or Option (macOS) can be typed directly. In a Text, Tab inserts a tab and Ctrl+Tab / Shift+Tab move the focus.
- A paste is at most 4 KiB of UTF-8, never cut inside a Unicode code point; control characters (except newlines and tabs in a Text) are filtered out, and beyond a widget's budget only what fits is inserted. Copying a Text selection is at most 512 KiB.
- Each display holds at most 4096 widgets (all programs together), beyond which creation raises; depth 32; each Canvas at most 512 items and the whole tree at most 1024.
- Each display draws at most 8192 drawing records and 64 KB of text. When a program's call would leave something on the display that cannot be drawn, that call raises (`tk.TclError`: "the display is full"): the widget or window to be created is not created, and other changes stay (deleting things frees room). When a player enlarges a window and reveals more rows beyond the limit, the bottommost window's content is dropped first.
- Each Text holds at most 512 KiB of UTF-8, 262,144 code points and 20,000 logical lines (trailing newline included); the Texts on one display at most 2 MiB together. An over-limit change from Python is rejected as a whole (an exception); a player's paste inserts only what fits.
- The world surface is a live preview; mouse interaction happens in the GUI opened by right-clicking. `component.invoke(address, 'setSurfaceVisible', False)` hides only the world surface; the GUI and the program stay usable.
- The setting `general.Tk_Surface_Enabled` turns the surface display off, and `general.Tk_Surface_Distance` sets the farthest distance, 32 blocks by default (8 to 64). Each side's setting applies on its own.
- Surface textures use 512/256/128 pixels by distance (a display group multiplies by its longer side in blocks, at most 1024), updated at most every 2/4/10 ticks; a static picture is not redrawn. Each client subscribes to at most 32 surfaces, keeps the latest 16 textures, and updates at most two per frame. Without an FBO the world preview is skipped and the GUI still works.
- Surface synchronization has a 1 MiB burst budget per client, refilled by 16 KiB per tick; changes over the budget are merged before sending. GUI traffic (opening, increments, resynchronization, copy replies) has a separate budget of the same size, and sending pauses while a client reads slowly; over the budget, increments are merged before sending, opening the GUI says "the display is busy", and the replies of copy/cut are not sent and a cut deletes nothing.
- Each connection may open the GUI at most once per 10 ticks, and a client-requested full resynchronization at most once per 20 ticks. Each viewer sends at most 32 input packets and 8 KiB per tick; text-changing input (printable characters, backspace, delete, Return, Tab, paste, cut) is rate-limited by a token bucket, 4 per tick on average and at most 8 in a row, while navigation such as the arrow keys is not counted. Each connection may queue at most 64 Tk requests on the server (with 8 more reserved for close requests); the excess is dropped without affecting other players.

## Saves and upgrades

Python callbacks, variables and timers are saved with the VM snapshot; the Java widget tree, layout, input state and callback ids are saved with the display's NBT. To restore the interaction, the two states must come from the same consistent world save. Copying only the display's NBT does not copy the Python program running it. Another computer taking over a screen clears the old tree.

The VM snapshot embeds the bytecode of the loaded modules, and after restoring, the tkinter inside it goes on being used. A dedicated server saved and restarted keeps the counts and the typed input, and buttons, event bindings and variable links keep working without running init again. Snapshot compatibility covers only versions with the same `_tk` host interface, not arbitrary versions.

`import tkinter` loads the built-in library, and a `/lib/tkinter.py` on the disk does not override it. To let an application already running use a newer version of the built-in library, shut the OC computer down and start it again; merely reopening the player GUI, or saving and reloading, does not replace the old library in the snapshot.

The mod versions of the server and the clients must match: when the display protocol does not match, the Tk GUI cannot be used; a client without the Tk display block (v0.0.1p6-beta and earlier) cannot join a server running this mod (FML rejects it when synchronizing the block registry), whether or not tkinter is used. The server and all players need to update together.

## License

The license of the Tk reference material is in [`docs/licenses`](https://github.com/reobf/MPY4OC/tree/master/docs/licenses) and in the jar's `META-INF/LICENSE-Tk.txt`; the font is provided by OpenComputers.
