# Common Standard Library

These modules are frozen into the mod: `import` them directly, with no pip and no extra Java libraries. They follow CPython's common interfaces, and each section ends with what is not implemented. On an existing disk, the parts that rely on `/lib` (`os.path`, `pathlib`, `shutil` and so on) need the `/lib` update described under "Upgrading an existing disk" in the README, followed by a reboot.

## Builtins and iteration

- `min/max` accept generators, custom iterables, several positional arguments, `key=`, and `default=` with a single iterable; on ties the first element wins. Generators and key callbacks run under the ops budget and can be saved mid-way.
- `all/any` stop at the first element that decides the result and do not drain a generator.
- `next(iterator, default)` supports the default and custom `__next__`. `next(list)` raises TypeError; call `iter(list)` first.
- `iter` supports generators, existing iterators, `__iter__` and `iter(callable, sentinel)`. A `for` loop over a custom iterator calls `__next__` on demand, so a file is not read in full when the loop starts.
- Callable objects such as `operator.itemgetter` work as a `sorted` key, and `__iter__` can be written as a generator.
- Each step of a custom iterator counts towards ops as it actually runs.

## queue

`Queue(maxsize=0)`, `LifoQueue`, `PriorityQueue`, `SimpleQueue`, plus `Empty/Full`. The first three provide `put/get`, their non-blocking forms, timeouts, `qsize/empty/full` and `task_done/join`.

```python
import queue
import threading

jobs = queue.Queue(8)

def worker():
    while True:
        item = jobs.get()
        try:
            print('Work:', item)
        finally:
            jobs.task_done()

threading.Thread(target=worker, daemon=True).start()
jobs.put('inspect machines')
jobs.join()
```

Waiting uses `threading.Condition`: waits on an empty queue, a full queue or unfinished tasks park the thread instead of spinning. Timeouts follow the game clock; queue contents, locks and waiting threads come back with a VM snapshot. `SimpleQueue` has no task counting and does not promise the reentrancy guarantees of CPython's C implementation. There is no `shutdown/ShutDown`.

## csv

`reader/writer/DictReader/DictWriter` with delimiters, quoting, doubled quotes, escapechar, multi-line fields and `skipinitialspace/strict/lineterminator`; `QUOTE_MINIMAL/ALL/NONNUMERIC/NONE`. The `excel/excel-tab/unix` dialects, registering, looking up and removing dialects, and `field_size_limit()` (131072 characters by default) are available.

```python
import csv

with open('/home/items.csv', 'w', newline='') as file:
    writer = csv.DictWriter(file, ['name', 'amount'])
    writer.writeheader()
    writer.writerow({'name': 'Iron Ingot', 'amount': 64})

with open('/home/items.csv', newline='') as file:
    for row in csv.DictReader(file):
        print(row['name'], int(row['amount']))
```

Files go through the standard `open()`, and paths follow the program's cwd. Reading advances one line at a time and keeps fields that span lines; the reader, its line number and an unfinished record survive a snapshot. Fields are strings; only `QUOTE_NONNUMERIC` turns unquoted non-empty fields into floats.

There is no `Sniffer` and no `QUOTE_STRINGS/QUOTE_NOTNULL`; dialect objects are not CPython's read-only native type. Input must be lines of text, and `list(reader)` holds the whole result in memory.

## re

`compile/match/search/fullmatch/findall/finditer/split/sub/subn/escape/purge`, both as module functions and on compiled patterns. Flags `I/M/S/X/A/U`, `pos/endpos` for searching, Python named groups and named back-references, splitting with groups, replacement callbacks, and `\1` and `\g<name>` in replacements.

A match provides `group(*groups)`, `groups(default)`, `groupdict(default)`, `start/end/span`, `expand`, `m[group]`, and `re/string/pos/endpos/regs`. A compiled pattern provides `pattern/flags/groups/groupindex`. An invalid pattern raises `re.error` with `msg/pattern/pos/lineno/colno`; the wording and position may differ from CPython.

```python
import re

pattern = re.compile(r'(?P<name>\w+)=(?P<amount>\d+)')
for match in pattern.finditer('iron=64 copper=32'):
    print(match['name'], int(match['amount']))
```

Matching runs on Java's regular-expression engine and does not reproduce CPython in every detail. Only str is supported: no bytes patterns, LOCALE, DEBUG, scoped ASCII/UNICODE flags, conditional groups, or `lastindex/lastgroup` on matches; some advanced syntax, Unicode categories and character indexes follow the UTF-16 semantics of Java and the VM. A pattern can be up to 16384 UTF-16 units, and one match can look at characters up to two million times; exceeding the work or nesting limits raises RuntimeError. Up to 64 compiled patterns are cached; matches and scanning positions live in VM objects and can be saved.

## operator

Common arithmetic, comparison and bitwise functions, `contains/getitem/setitem/delitem`, `countOf/indexOf/index/length_hint/call`, and `itemgetter/attrgetter/methodcaller`. Getter and method-caller objects can be saved, and `attrgetter` accepts paths such as `child.name`.

```python
from operator import itemgetter

items = [{'name': 'Iron', 'amount': 64}, {'name': 'Copper', 'amount': 32}]
print(sorted(items, key=itemgetter('amount'), reverse=True))
```

The in-place functions support numbers; `iadd/imul/iconcat` on lists and the set operations keep the object's identity. Other type protocols are limited to what the VM implements, and not every CPython type behaves the same.

## statistics

`mean/fmean`, `median/median_low/median_high`, `mode/multimode`, `variance/pvariance/stdev/pstdev`, `geometric_mean/harmonic_mean/quantiles` and `StatisticsError`. Generators are accepted; `fmean/harmonic_mean` take weights and `quantiles` supports exclusive and inclusive.

```python
import statistics

samples = [12, 15, 13, 17, 14]
print(statistics.mean(samples), statistics.stdev(samples))
```

The numeric functions are for int and float: integer sums stay exact, float sums keep low-order compensation, and variance removes a common offset first. Decimal/Fraction, NormalDist, regression, correlation and KDE are not supported. The mode functions work on ordinary hashable objects. Extreme float overflow, non-finite numbers and hashing across numeric types are limited by the VM; do not use this for science that needs exact numerical agreement.

## pathlib and os.PathLike

`Path/PosixPath` work on MPYOS's virtual disks; `PurePath/PurePosixPath` only handle path strings and work without a disk. Paths are always POSIX style, whether the server runs on Windows or Linux.

```python
from pathlib import Path

directory = Path('reports')
directory.mkdir(parents=True, exist_ok=True)
file = directory / 'status.txt'
file.write_text('All machines ready\n')
print(file.read_text())
print(file.name, file.suffix, file.stat().st_size)
for script in Path('/home').rglob('*.py'):
    print(script)
```

- Pure paths support `/` joining, `joinpath`, `parts/parent/parents/name/stem/suffix/suffixes/root/anchor/drive`, changing the name and suffix, `relative_to/is_relative_to`, `match`, comparison and sorting. A pure path keeps `..`; only `resolve()` normalizes it by the virtual disk's actual rules.
- On disk: `cwd/home/expanduser/absolute/resolve`, existence and type checks, `stat/samefile/iterdir/glob/rglob`, reading and writing text and bytes, and `open/mkdir/touch/unlink/rmdir/rename`. `stat()` returns an indexable object with `st_mode/st_size/st_atime/st_mtime/st_ctime`.
- `os.fspath()` and `os.PathLike` work with the standard `open()`, `io.open()` and MPYOS's `os` file functions; relative paths follow the calling program's cwd. `os.fsencode/fsdecode` convert with UTF-8; the disk functions take str paths only, not bytes file names.
- `home/expanduser` read the program's `HOME`; there is no user account database, so `~user` is not expanded.

Limits: only the POSIX classes exist, with no Windows paths, symbolic links, permission changes, owners, URIs, or `replace/walk` and the rest of pathlib. The mode argument of `mkdir/touch` does not change permissions; `touch` creates a file or keeps it but cannot set an existing file's times, and `touch(exist_ok=False)` raises an error because OC has no atomic exclusive create. Files support r/w/a and UTF-8 text only; `x/+` are unavailable.

Ordinary Python objects in the VM do not yet have the full custom hashing protocol for dict and set, so **use `str(path)` as a dict or set key**; equality, ordering and saving of path objects themselves work.

## os.path / posixpath

The pure path functions are frozen in `posixpath`, and MPYOS installs the same module as `os.path`; `import ospath` still works. `join/split/splitext/splitdrive/basename/dirname/normpath/normcase/isabs`, `abspath/realpath/relpath/commonpath/commonprefix`, `expanduser/expandvars`, existence and type checks, size and time queries, and `samefile` are supported.

Results on relative paths match CPython: `normpath('a/../b')` returns `'b'`, `basename('a/b/')` returns `''`, and `dirname('a')` returns `''`; only `abspath/realpath` make paths absolute. `fs.normalize()` is MPYOS's own normalization with different semantics. Under MPYOS, `samefile` identifies a file by its disk address and its path on that disk, including several mount points of the same disk.

File errors include `FileNotFoundError/FileExistsError/IsADirectoryError/NotADirectoryError/PermissionError`, all subclasses of `OSError`; `IOError/EnvironmentError` are aliases of `OSError`. Failures for which OC gives no specific reason still raise plain `OSError`.

## fnmatch and glob

`fnmatch/fnmatchcase/filter/translate` support `*`, `?`, `[abc]`, `[a-z]` and `[!abc]`; matching is case-sensitive, runs in Python and counts towards ops. The regular expression from `translate` may not be identical to CPython's text, but it matches the same names. Only str is supported.

`glob/iglob/escape` support `root_dir`, `**` with `recursive=True`, and `include_hidden`. `iglob` advances one directory at a time and its position can be saved; the order depends on the virtual disk, so use `sorted()` when you need a stable order.

```python
import glob

for filename in glob.iglob('**/*.py', root_dir='/home', recursive=True):
    print(filename)
```

`glob` skips names starting with a dot unless the pattern starts with a dot or `include_hidden=True` is given. `Path.glob/rglob` include hidden files, and a trailing `**` selects directories only. `dir_fd` and `Path.glob(case_sensitive=False)` are not supported; `match(case_sensitive=False)` on pure paths works.

## shutil

`copyfileobj/copyfile/copy/copy2/copytree/move/rmtree/ignore_patterns`, plus `copymode/copystat` for compatibility.

```python
import shutil
from pathlib import Path

shutil.copyfile(Path('reports/status.txt'), '/mnt/backup/status.txt')
shutil.copytree('reports', 'reports-backup', ignore=shutil.ignore_patterns('*.tmp'))
shutil.move('reports-backup', '/mnt/backup/reports')
```

Copies read up to 64 KiB at a time, can pause on the ops budget and come back with a VM snapshot; files are opened with the standard `open()` and cleaned up when the program exits. Copying a file onto itself, including through another mount of the same disk, and copying or moving a directory into itself fail before anything is written. Moving across disks copies first and then removes the source.

`copytree` supports ignore, a custom copy_function, `dirs_exist_ok` and collecting errors from its children; `rmtree` supports `ignore_errors/onexc/onerror`, with None in the traceback slot of the old onerror. An exception raised by an error callback propagates to the caller.

OC has no Unix permissions, symbolic links or timestamp setting, so `copy/copy2` only guarantee contents and directory structure; `copymode/copystat` check the paths and return without copying such metadata. Archives, compression, `which/disk_usage/chown` and the rest of shutil are not available.

## collections.Counter / defaultdict

```python
from collections import Counter, defaultdict

counts = Counter(['iron', 'copper', 'iron'])
print(counts.most_common(2))
print(counts['missing'])
groups = defaultdict(list)
groups['ores'].append('iron')
```

`Counter` supports counting construction, `update/subtract/total/most_common/elements/copy`, keeping positive or negative counts, addition, subtraction, union, intersection and their in-place forms; ties keep first-seen order, and comparisons treat missing counts as zero. Like CPython, `fromkeys` refuses to work.

`defaultdict` supports the factory, copying, merging with dicts and changing the factory. Only `d[key]` on a missing key calls the factory, `get()` does not; the factory runs as ordinary Python frames, so it can wait, pause on the ops budget and be saved. Without a factory it raises `KeyError`.

## itertools

`count/cycle/repeat/chain/chain.from_iterable/islice/takewhile/dropwhile/filterfalse/compress/starmap/accumulate/pairwise/batched/zip_longest/tee/groupby/product/permutations/combinations/combinations_with_replacement`.

```python
from itertools import islice, count, batched

print(list(islice(count(10, 2), 4)))
for batch in batched(range(7), 3):
    print(batch)
```

Results are produced on demand and come back with a VM snapshot; the combinatoric functions store their input pools but never build all results up front. `cycle` keeps one round of its input; `tee` keeps only the items its copies have not all consumed, so copies far apart still use memory. `groupby` groups share the source iterator, and a group is invalid once the parent moves on. As in CPython, do not drive the same tee from several threads. `batched` also supports `strict=True`.

Counting arguments are meant for int and float; errors may not arrive at exactly the same moment as in CPython for custom numeric types or every iterator. Infinite inputs must be limited, for example with `islice`, before turning them into a list.

## datetime

`date/datetime/time/timedelta/tzinfo/timezone/UTC`: the Gregorian calendar and leap years, date and time arithmetic and comparison, ordinals, ISO weeks, reading and writing ISO formats, replace, fixed-offset time zones, timestamps, and common formatting and parsing.

```python
from datetime import datetime, timedelta, timezone

zone = timezone(timedelta(hours=8))
now = datetime.now(zone)
print(now.isoformat())
print((now + timedelta(minutes=5)).strftime('%Y-%m-%d %H:%M:%S'))
```

**Civil time defaults to UTC**: `now/today/fromtimestamp` without a tz argument return naive UTC objects, and naive `timestamp/astimezone` are read as UTC too. The date clock is the server's real UTC clock with millisecond resolution; objects and arithmetic keep microseconds. It is separate from the OC uptime clock that `time.time/monotonic/sleep` use.

Only fixed offsets exist: no IANA time zones, DST rules or host locale. `tzinfo` can be subclassed, but the generic `fromutc` only applies the offset and has no DST algorithm. `fold` is kept on objects and unused by fixed offsets. `isocalendar()` returns a plain tuple; some reprs and error messages differ from CPython. There is no `timetuple/utctimetuple` and no full pickle protocol. For dict and set keys, use ISO strings or plain numbers, because of the VM's custom hashing limits.

`strftime` supports `%Y %y %m %d %H %I %M %S %f %p %a %A %b %B %w %u %j %z %Z %G %V %%` with English month and weekday names. `strptime` supports `%Y %y %m %d %H %I %M %S %f %p %z %b %B %%`. Other directives raise an error; the host locale is never consulted.

## argparse

`ArgumentParser/Namespace/ArgumentError/ArgumentTypeError/FileType/BooleanOptionalAction`. By default it reads the current MPYOS program's `sys.argv[1:]`. Positional arguments, long and short options, combined short options, `--key=value`, `--`, unambiguous abbreviations, type/choices/default/required, `nargs`, the common store/append/extend/count actions, mutually exclusive groups, subcommands with aliases, `parse_known_args`, help, and SystemExit exit codes are supported.

```python
import argparse

parser = argparse.ArgumentParser(description='Report inventory')
parser.add_argument('file')
parser.add_argument('-n', '--limit', type=int, default=10)
options = parser.parse_args()
print(options.file, options.limit)
```

Help and errors go to the current job's terminal; a background program's output goes to its job output queue. `FileType` uses the standard `open()` on the virtual disk and follows the cwd; the `'-'` standard-stream shortcut is refused. Help layout and error messages may differ from CPython. Custom Action classes and formatters, parents, fromfile, conflict resolution, custom prefixes and intermixed parsing are not available. Complex combinations of variable-length positional arguments and subcommands may not distribute values exactly like CPython; use fixed-length positional arguments before a subcommand.

## logging

Levels, a hierarchy of named loggers with propagation, `LoggerAdapter/LogRecord/Formatter/Filter`, `StreamHandler/FileHandler/NullHandler`, `basicConfig(force=True)`, exception logging and shutdown.

```python
import logging

logging.basicConfig(filename='program.log', level=logging.INFO, format='%(asctime)s %(levelname)s %(message)s', force=True)
logging.info('Processed %s items', 64)
```

By default output goes to the current job's terminal, and a background job's output goes to its queue. File handlers can open lazily, and their path becomes an absolute virtual path from the program's cwd when the handler is created; files and locks come back with a VM snapshot and follow the standard `open()` cleanup rules. `StreamHandler.close()` does not close a stream the caller passed in.

The logger registry is **shared by the whole VM**; give each program its own logger names and remove or close its handlers when it ends. Reconfigure the root logger with `basicConfig(force=True)`. Dates are formatted in UTC, and `relativeCreated` uses the uptime clock. `%` and `{` styles and extra fields are supported; brace formatting handles plain fields, `!s/!r` and format specs, but not nested fields or attribute and index access. There are no `logging.config/handlers` subpackages, rotating or network handlers, or queue handlers. Caller stack lookup and stack_info/stacklevel are not available; the automatic pathname/lineno and thread and process fields stay empty rather than holding made-up values.

## API references

[pathlib](https://docs.python.org/3.12/library/pathlib.html), [fnmatch](https://docs.python.org/3.12/library/fnmatch.html), [glob](https://docs.python.org/3.12/library/glob.html), [shutil](https://docs.python.org/3.12/library/shutil.html), [collections](https://docs.python.org/3.12/library/collections.html), [itertools](https://docs.python.org/3.12/library/itertools.html), [datetime](https://docs.python.org/3.12/library/datetime.html), [argparse](https://docs.python.org/3.12/library/argparse.html), [logging](https://docs.python.org/3.12/library/logging.html).
