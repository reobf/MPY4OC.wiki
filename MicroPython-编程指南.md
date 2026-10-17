*中文 · [English](MicroPython-Programming-Guide)*

# 在游戏里写 Python —— 上手指南

面向**已经会一点 Python / MicroPython** 的玩家。跳过语言基础,只讲两件事:
**这里和你熟悉的 Python 有什么不同**,以及**怎么操作游戏里的组件**(屏幕、键盘、
机械、AE2 网络……)。

---

## 一、概览

游戏里跑的是一个**纯 Java 实现的 MicroPython**。字节码格式和标准 MicroPython 兼容,
核心语言几乎一样,但它跑在一个受控的沙箱里,专为「可存档、按 tick 限速」设计。

你能当成普通 Python 用的部分:整数(含任意精度大整数)、浮点、字符串全套方法、
list/dict/set/tuple、函数/闭包/类/继承/装饰器、生成器(`yield`/`send`/`yield from`)、
异常、`with`、推导式、f-string、`exec`/`eval`、`isinstance`/`sorted`/`enumerate`/
`zip`/`map`/`filter` 等等。

三个关键的不同,先记住:

1. **没有真正的操作系统层**:文件、屏幕、键盘、机械都不是 Python 标准库,而是通过
   注入的全局对象 `component` 和 `computer` 去调**游戏组件**(见第三节)。
2. **按 tick 限速**:你的脚本每游戏 tick 只能跑固定条数的指令(见第五节)。死循环
   不会卡死服务器,但空转会被节流。要主动「让出」。
3. **随时存档**:整个运行状态能被冻结进存档,读档后从原地继续。这意味着你不用担心
   退出游戏丢进度,但也意味着有些东西(见第六节)行为和普通 Python 不同。

---

## 二、和普通 Python 的差异清单

### 能用但要注意的

- **`import` 语句和 `__import__("x")` 动态导入都可用**。动态导入是一等函数,能存变量、
  在循环里用、按变量名选模块:`m = __import__(name)`。
- **`exec` / `eval`** 可用。另有非标准的 **`exec_sandbox` / `eval_sandbox`**:读能穿透到
  最外层全局变量、写只留在本地(shell 每条命令的隔离依赖它实现)。普通 `exec` 是标准隔离语义。
- **集合运算齐全**:差集 `a - b`、交集 `a & b`、并集 `a | b`、对称差 `a ^ b` 都支持
  (返回新 set,不改原集)。
- **生成器表达式可直接传给内建函数**:`",".join(str(x) for x in xs)`、`sum(x*2 for x in xs)`、
  `sorted(x for x in xs)`、`set(...)` 都行,不用先转成列表。
- **`bool` 不是 `int` 的子类**,`range` 按身份比较,dict/set 是**插入序**。这些和
  MicroPython 一致(不是标准 CPython)。
- **切片全套可用**:读取(含带步长 `xs[::2]`/`xs[::-1]`)、赋值(`xs[a:b] = [...]`,可变长;
  带步长赋值需等长)、删除(`del xs[a:b]`);`range` 也能切片(返回新 range)。
- **`property` 完整**:`@x.setter` / `@x.deleter` / `property(fget, fset, fdel)` 都支持。
- **函数属性可读写**:`f.attr = x`、`f.__name__` 都行(functools.wraps 靠这个)。
- **`bytes.join` 可用**:`b",".join([b"a", b"bc"])`(条目可以是 bytes 或 bytearray)。
- **`list.sort(key=..., reverse=...)` 和 `sorted` 一样支持关键字参数**;序列重复两个方向
  都行(`[0] * 3` 和 `3 * [0]`);`x in range(...)` 是 O(1) 算术判断,`x in b"abc"` 支持
  int 成员和子串。
- **顶层没接住的 `SystemExit` 是干净退出**(和标准 Python 一样),不算错误、不打
  traceback;在线程里它只结束那个线程(`_thread.exit()` 就是这么实现的)。

### 没有的

- **`frozenset`、`memoryview`**(没有实现的必要)。
- 网络、抢占式线程、双曲/特殊数学函数。

### 新增的内建 / 类型

- **`callable(x)`**、**`id(x)`**、**`hash(x)`**、**`__import__(name, ...)`**。
- **`bytearray`**:可变字节序列,Java 数组后端。构造 `bytearray()` / `bytearray(n)` /
  `bytearray(b"..")` / `bytearray([65,66])` / `bytearray(i for i in range(4))` /
  `bytearray("AB","utf-8")`;可变索引 `ba[0]=90`、
  切片、`del ba[i]`、`append`/`extend`/`pop`/`clear`/`copy`/`decode`/`hex`;`== ` 能和 `bytes`
  跨类型比较。

### 可用的标准库模块

```
_thread    argparse   asyncio    binascii   cmath      collections csv       datetime
deflate    fnmatch    functools  gc         glob       hashlib    heapq      io
itertools  json       logging    machine    math       micropython operator  os
pathlib    pickle     PIL        posixpath  queue      random     re         shutil
statistics struct     subprocess sys        threading  time       tkinter    traceback
```

多数模块提供标准 MicroPython 的常用接口。**`functools`** 提供 `reduce`/`partial`/`lru_cache`
(带 `cache_info`/`cache_clear`)/`wraps`/`cmp_to_key`。**`os`** 在 mpyos 下有完整文件系统
(见「操作文件」一节)。

**`queue`、`csv`、`operator`、`statistics`** 可直接 import；`re` 支持
`findall/finditer/split/fullmatch/subn`、常用 flags、命名组、替换回调。
`min/max` 支持生成器和 `key/default`，`all/any` 按需短路；自定义迭代器和文件
逐项读取，相关 Python 指令计入 ops，不会在循环开始前提前读完整个文件。
队列阻塞和存档、CSV 文件示例、各模块未支持的接口见 [常用标准库](常用标准库)。

**文件操作**：`pathlib/fnmatch/glob/shutil` 和冻结的 `posixpath`。
`Path` 可直接传给 `open()` 和 `os` 文件接口；路径使用进程 cwd 和 OC 挂载盘。
支持递归通配符、流式复制、跨盘移动和存档恢复。已有硬盘按 README 的
「升级已有硬盘」更新 `/lib` 后重启；权限、符号链接、Path 字典键等边界见
[常用标准库](常用标准库)。

**`PIL`** 提供冻结的 Pillow 子集：`Image`、`ImageTk`、`ImageDraw`、`ImageColor`、
`ImageOps`、`ImageEnhance`、`ImageFilter`、`ImageChops`、`ImageStat`、`ImageFont`。
支持 L/RGB/RGBA 内存图片、裁剪缩放、绘图、滤镜、统计、文字及 Tk 图片原地更新。
无需安装 Pillow；像素缓冲和字体字节计入 VM 内存并随存档恢复，文件路径走标准 `open()`。
每张最多 524288 像素、每边最多 1024、编码文件最多 1 MiB。字体采用 Java 无头引擎，
无需额外 Java 库，支持默认字体和 TTF/OTF，字距和边缘允许与 Pillow 不同；动画、元数据和
高级模式暂不支持。完整范围和示例见 [PIL 使用说明](PIL-使用说明)。

**`json`** 支持 `loads`/`dumps` 和文件接口 `load`/`dump`。解析、输出格式和错误位置
与 CPython 相同；`JSONDecodeError` 提供 `msg`、`doc`、`pos`、`lineno`、`colno`。
可用选项包括 `indent`、`separators`、`sort_keys`、`ensure_ascii`、`skipkeys`、`allow_nan`、
`check_circular` 和解码的 `strict`；支持 `default`、`object_hook`、`object_pairs_hook`
回调，后者保留重复键和原始顺序。`cls` 自定义编码器/解码器、`parse_float`、`parse_int`、
`parse_constant` 暂不支持，会抛 `TypeError`；字节输入按 UTF-8 解码。嵌套深度
限制为 256，超限抛 `RecursionError`。`dump` 会先生成完整字符串再写入，不是流式编码。

**`io.StringIO` / `io.BytesIO`** 支持读写、行迭代、`seek`、`tell`、`truncate`、`getvalue`
和 `with`。尾部连续写入按分片缓存；`BytesIO` 支持相对当前位置或末尾的偏移，`StringIO`
的相对定位只接受零偏移。**`random`** 是确定性的 xorshift64 生成器，状态随 VM 存档恢复；
它不是 CPython 的 Mersenne Twister，也不用于密码学。

**`logging`、`datetime`、`argparse`、`itertools` 和 `collections.Counter/defaultdict`** 也在冻结库里，
支持存档恢复；日志和帮助输出跟随 MPYOS 当前任务。`datetime` 的民用时间默认 UTC，
和 `time` 的 uptime 计时无关。范围和示例见 [常用标准库](常用标准库)。

**`_thread`** 是 MicroPython 那套低层线程接口(`start_new_thread` / `allocate_lock` /
`LockType` / `get_ident` / `exit` / `stack_size`),方便你把现成的 MicroPython 代码搬进来。
它和 `threading` 不是两套东西——`_thread` 就是 `threading` 上面薄薄一层,两边共用同一个
线程池,可以混着用。行为对齐官方:`get_ident()` 每个线程返回自己的真实 ident;线程里
没接住的异常会打印官方格式的 `Unhandled exception in thread started by ...` 加 traceback,
只带走这个线程,不影响别人;`stack_size()` 按官方契约返回旧值(值被记录但没有实际效果,
这里的线程没有独立的栈)。官方 `tests/thread` 套件 33 个测试通过 32 个(剩下 1 个需要
真实 stdin,官方在不支持的端口上同样跳过)。

**`machine`** 只提供能给出真实语义的部分:`disable_irq()` / `enable_irq(state)`。在这个
VM 里"中断"就是调度器本身,所以语义是精确的——IRQ 关闭期间,只有关中断的那个线程/
主程序在跑,其它全部让路,`state` 令牌可以嵌套。用它可以做跨线程的硬临界区(比
`Lock` 更重,慎用:关中断期间连协程和别的线程的计时器都不走)。引脚、定时器、复位
这类给不了真语义的东西一概没有,不伪造。

**`micropython`** 提供 `schedule(函数, 参数)`,把一个回调排到下一个调度点执行,而不是
立刻执行——想把工作从任意地方交给事件循环时很方便。和官方一样,**排队上限 8 个**,
排满了会抛 `RuntimeError: schedule queue full`(生产快过消费时靠它背压)。`heap_lock` /
`heap_unlock` / `mem_info` 存在但**什么也不做**:这个虚拟机跑在 Java 上,没有可以锁的
解释器堆。

下面几个值得单独说清楚。

#### `asyncio` 和 `threading` —— 就是 CPython 3.12 的那一套

`asyncio` 是 CPython 3.12 的 asyncio 去掉 I/O:事件循环、`Task`/`Future`、取消、`gather` /
`wait` / `wait_for` / `timeout`、`Lock` / `Event` / `Condition` / `Semaphore` / `Queue`、
`to_thread` / `run_in_executor`、`call_soon_threadsafe` / `run_coroutine_threadsafe`,语义都按
CPython 来,代码照 CPython 的写法写就行。几点说明:

- `asyncio.run(coro)` 在**调用它的线程里**跑事件循环(每个线程最多一个;主程序和各线程可以
  各开一个,互不相干)。它返回时取消还没跑完的任务:每个任务在挂起处收到 `CancelledError`,
  `except` / `finally` 有机会收尾。协程里面再调 `run()` 是 `RuntimeError`,和 CPython 一样。
- **没有的东西**:流(`open_connection` / `start_server`)、子进程、`TaskGroup` 和
  `Barrier`(没有 `ExceptionGroup`)、`contextvars`(`context=` 参数接受但忽略)。联网用
  MPYOS 的 `requests` / `socket`。
- 事件循环没事可做时(等定时器,或等别的线程交活)就**停摆**,一条指令也不花;
  `call_soon_threadsafe` / `run_coroutine_threadsafe` 会把它叫醒。

`threading` 也是 CPython 3.12 的:`Thread`(`Thread-N (目标函数名)` 命名、守护属性继承、
`join(timeout)`)、`Lock` / `RLock` / `Condition` / `Event` / `Semaphore` /
`BoundedSemaphore` / `Barrier` / `Timer`,报错文字和 CPython 相同。等锁、`join`、睡眠都是
真正的等待:线程停摆,不占预算,被释放、到期或被叫醒才继续。

#### 线程和协程,该用哪个?——有栈 vs 无栈

两者调度上是一回事,差别在**你能从哪里挂起**:

**`threading` 的线程是「有栈」的**:整条调用栈都会被保存,所以你可以在**任意嵌套深度**
的普通函数里挂起。下面这样是可以的:

```python
import threading, time

def deep():
    time.sleep(0.5)        # 普通函数里直接睡,整个线程挂起,别的线程照跑
def middle(): deep()
def worker(): middle()

threading.Thread(target=worker).start()
```

`worker → middle → deep` 三层普通函数,`deep` 里一睡,**整条栈原样保留**,轮到它时从
那一行继续。你不需要为了"可能会挂起"去改函数签名。

**`asyncio` 的协程是「无栈」的**:只有 `async def` 里的 `await` 才是挂起点。挂起能力
**不会穿透普通函数**——想让深层代码挂起,从它到协程之间的每一层都得是 `async def`,
每一层都得写 `await`。这就是常说的「函数染色」:

```python
async def deep():      # 每一层都必须 async
    await asyncio.sleep(0.5)
async def middle(): await deep()      # 每一层都必须 await
async def worker(): await middle()
```

选哪个:

- 要把**现成的同步代码**(库函数、层层调用的业务逻辑)放进后台跑 —— 用 `threading`,
  不用改造调用链。
- 要写**明确的并发流程**,希望"哪里会挂起"在代码里一眼看得见 —— 用 `asyncio`,
  `await` 就是标记。
- 两者可以混用:线程里可以再开 `run()`,协程里可以 `to_thread`。

> 小陷阱:在普通函数里写 `await`,MicroPython 编译器**不报错**(CPython 会报
> `SyntaxError`),它会把这个函数悄悄变成生成器,于是调用它只会拿到一个生成器对象、
> 里面的代码根本没执行。所以别指望编译器帮你抓这个错——记住"`await` 只在 `async def`
> 里有效"。

简单场景:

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

#### `pickle` —— 私有格式,和 CPython 不通用

标准 MicroPython 根本没有 `pickle`,这是本项目额外提供的。但要注意:

- **它的字节格式是私有的**(底层是 Java 的二进制写入器,**不是** CPython 的
  pickle opcode 流,协议版本故意设为非法值-1以免CPython误读)。所以**它 dump 出来的东西喂不进真正的 CPython pickle,反之亦然**——
  只在本 VM 内部自洽,别拿去和外部程序交换。
- **能 pickle 的**:`None`、`bool`、`int`、`float`、`complex`、`str`、`bytes`、`tuple`、
  `list`、`dict`、`set`、`range`,以及 namedtuple。**共享/循环引用**会通过反向引用正确还原。
- **不能 pickle 的**:函数、类、生成器。要保存「活的执行状态」用 VM 快照(存档),不是 pickle。
- API 就 `dumps(obj)` / `loads(data)`。

```python
import pickle
blob = pickle.dumps({"hp": 20, "pos": (1, 2, 3)})
data = pickle.loads(blob)
```

---

## 三、操作游戏组件

这是和普通 Python 最大的不同,也是你真正想做的事。有两个注入的全局对象,**不用 import,
直接用**:`component` 和 `computer`。

### component:访问外部设备

```python
# 1) 列出某类组件的地址
for addr in component.list("filesystem"):
    print(addr)

# 2) "主组件"简写:component.<类型> 直接给你第一个该类组件的代理
gpu = component.gpu
gpu.set(1, 1, "Hello")            # 直接调它的方法
w, h = gpu.getResolution()

# 3) 按地址拿代理
disk = component.proxy("hdd-1")   # 或 component.list 里的某个地址
disk.makeDirectory("/data")

# 4) 直接 invoke(地址, 方法名, 参数...)
component.invoke("hdd-1", "exists", "/init.py")

# 5) 探索:某组件有哪些方法
component.methods("hdd-1")        # 方法名列表
component.doc("hdd-1", "read")    # 某方法的文档字符串
```

**传参就是普通 Python 值**:数字、字符串、布尔。需要 Lua table 的参数**直接传 dict 或
list**——会自动转成 Lua 的 table:

```python
me = component.me_interface
items = me.getItemsInNetwork({"name": "minecraft:iron_ingot"})   # dict = Lua table
```

**返回值**:多数是普通值/列表/字典。如果某个方法返回可迭代的 OC「userdata」
(比如 AE2 的 `getItemsInNetwork`),你拿到一个包装对象,**直接 `for` 迭代它就行**:

```python
for stack in items:          # 惰性迭代:一次只把一个物品转成 Python 对象
    print(stack)
```

这是**惰性**的——每次循环只转换并处理一个元素,不会把整个网络一次性拉进内存。所以哪怕
AE2 网络里有几千种物品,峰值内存也只是一个,而且可以随时 `break` 提前退出(没消费的
元素根本不会被转换)。

如果你确实想要一个完整的 Python 列表(比如要 `len()`、排序、多次遍历),用 `.to_list()`
一次性拉全(**大网络慎用,会把所有物品都转成 Python 对象占内存**);另外 `.count()`
可以先问问总数,`.getAll()` 拿原始 table。

```python
n = items.count()            # 先看规模
all_items = items.to_list()  # 一次性拉全(大网络慎用)
```

### computer:机器自身

```python
computer.uptime()          # 开机秒数(用它做超时,别用 time,见下)
computer.address()         # 本机地址
computer.beep(1000, 0.2)   # 响一声
computer.pullSignal(1)     # 等一个信号,最多阻塞 1 秒(键盘/定时器等都是信号)
computer.pushSignal("my_event", 1, 2)
computer.shutdown(True)    # True = 重启
computer.ops()             # 本 tick 还剩多少条指令预算(见第五节)
```

### 操作文件:`os` 模块

mpyos 给标准 `os` 装了一套文件系统 API,直接 `import os` 就能用——不用碰底层的
`component.filesystem`。相对路径按 `os` 自己的工作目录解析,`/mnt/<盘名>/...` 自动路由到
挂载的其它磁盘。

```python
import os

os.getcwd()                       # 当前工作目录
os.chdir("/data")                 # 切换目录
os.listdir("/")                   # 目录内容(名字裸返回,不带斜杠)
os.mkdir("/data")                 # 建目录(已存在会报 OSError)
os.makedirs("/a/b/c", exist_ok=True)  # 逐级建
os.rmdir("/data")                 # 删【空】目录
os.remove("/data/x.txt")          # 删【文件】(目录用 rmdir)
os.rename("/a.txt", "/b.txt")     # 改名/移动
st = os.stat("/data/x.txt")       # (mode, ..., size, atime, mtime, ctime)
                                  # mode: 0x4000 目录 / 0x8000 文件;时间是秒
os.statvfs("/")                   # 空间信息(1 字节块:总量/剩余...)

# os.path 也在
os.path.join("/data", "logs", "a.log")   # POSIX 语义:后面的绝对段会重置
os.path.exists(p) / isdir(p) / isfile(p) / getsize(p)
os.path.dirname(p) / basename(p) / split(p) / splitext(p) / abspath(p)
```

两个和 CPython 一致的**严格化**(有意为之):`os.remove` 只删文件、不删目录;`os.rmdir` 只删
空目录。这样挡住了 OC 底层 `remove` 的递归删除——想递归删是 shell `rm` 的事,不是 `os` 的。

`os.urandom` / `os.uname` 仍是原来的(来自冻结模块),没被覆盖。

### 读写文件:内建 `open()`,以及 `input()`

标准的 `open()` 也在,用法和 CPython 一样,路径同样按 `os` 的工作目录和 `/mnt/<盘名>/` 挂载点解析:

```python
with open('/home/notes.txt', 'w', encoding='utf-8') as f:
    f.write('第一行\n')
with open('/home/notes.txt') as f:          # 文本模式,UTF-8
    for line in f:
        print(line.rstrip())
with open('/home/photo.png', 'rb') as f:   # 二进制模式
    data = f.read()
```

- 模式是 `r`、`w`、`a`,各自可以加 `b`。`+`(读写)和 `x`(独占新建)不支持,会抛
  `io.UnsupportedOperation`。
- 文本模式只有 UTF-8(`encoding` 不写或写 `utf-8`);`errors` 支持 `strict`、`ignore`、
  `replace`;`newline` 的几种写法和 CPython 一致:默认读入时把 `\r\n` 和 `\r` 都当成
  `\n`,写出时不改。
- 有 `read` / `readline` / `readlines` / 按行迭代、`write` / `writelines`、`seek` / `tell`
  (文本模式只能回到 `tell()` 给出的位置)、`close` 和 `with`。写入直接落到磁盘,不用
  `flush()`。
- 没有 `__del__`:不用的文件要 `close()`(或者用 `with`)。程序结束时它没关的文件会一并关掉。
- `io.open` 就是同一个函数;`io.StringIO`、`io.BytesIO` 也有。

`input(prompt)` 从终端读一行,和 CPython 一样回车结束、返回值不含换行:Ctrl+D 抛
`EOFError`,Ctrl+C 抛 `KeyboardInterrupt`。后台任务(用 `&` 启动的)不能读终端,调用它
会抛 `OSError`。

### 联网:`requests` / `urllib` / `socket`

装上 OC 的**因特网卡**,mpyos 就能上网。三套库都是**默认自带**的——没插卡也 `import` 得进来,
只是真正去发请求的那一刻抛 `OSError("no internet card installed")`。所以脚本可以照常
`import requests` 写在文件头,是否有卡用 try/except 判断就行。

```python
import requests

r = requests.get("https://example.com/api", params={"q": "苦力怕"})
print(r.status_code, r.reason, r.ok)   # 200 OK True
print(r.headers.get("content-type"))   # 头名不区分大小写
print(r.text)                          # 按 charset 解码;r.content 是 bytes
data = r.json()

requests.post("https://h/x", json={"a": 1})          # 自动带 Content-Type
requests.post("https://h/x", data={"a": "1 2"})      # 表单编码
requests.get(url, headers={"X-Token": "..."}, timeout=10)

# 大文件别一次读进内存:
with requests.get(url, stream=True) as r:
    for chunk in r.iter_content(4096):
        ...
```

`urllib` 是标准库那一套,`urlopen` 返回类文件对象:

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

`urllib.parse` 是**纯 Python**、不碰组件,没有网卡也能正常用来拼 URL。

裸 TCP 走 `socket`(只有 `SOCK_STREAM`,OC 的卡不支持 UDP):

```python
import socket

s = socket.create_connection(("example.com", 80), timeout=5)
s.sendall(b"GET / HTTP/1.0\r\nHost: example.com\r\n\r\n")
print(s.recv(1024))
s.close()
```

几个**必须知道**的 OC 限制:

- **非 2xx 响应没有正文**。OC 底层直接丢掉了错误响应的 body,所以 404/500 时
  `r.status_code` / `r.reason` / `r.headers` 都在,但 `r.content` 恒为 `b""`。想要异常就调
  `r.raise_for_status()`。
- **超时是必须的**。`requests` 默认 30 秒(游戏内时间),而不是 CPython 的"永远等"——不然
  一台服务器挂了就能把电脑吊死。等待期间是按 tick 让出的,区块没加载的时间不计入。
- **HTTP / TCP 可以被服务器配置关掉**,那时抛 `requests.ConnectionError` 或 `OSError`,消息
  是 OC 给的 "http requests are unavailable" 之类。
- `socket.send()` **可能只写进去一部分**(和真 socket 一样),要循环写;`sendall()` 已经替你
  循环好了。

命令行有现成的 `wget`:

```
wget https://example.com/data.json
wget https://example.com/x.bin /mnt/a1b/x.bin
```

---

## 四、组件多值返回

OC 的方法本来是适配 Lua的,经常一次返回**多个值**。桥接层的规则是:

| 方法返回 | 你拿到 |
|---|---|
| 多个值 | 一个 python **tuple**,你可以直接解包 |
| 恰好一个值 | 就是**那个值本身**(不是 1 个元素的 tuple) |
| 没有返回 | `None` |

```python
ch, fg, bg = gpu.get(1, 1)          # 3 个值 → 解包
w, h = gpu.getResolution()          # 2 个值 → 解包
addr = computer.address()           # 1 个值 → 就是字符串,别写 addr, = ...
#ch, fg = gpu.get(1, 1)             # 你不能像lua一样丢弃参数 ValueError: too many values to unpack
#ch, fg, bg, more = gpu.get(1, 1)   # 不会像lua一样为不存在的值填充None ValueError: not enough values to unpack
nothing = computer.beep(1000, 0.2)  # 这样会拿到None
```

**Lua 的失败惯例**:很多方法失败时返回**两个值** `(None, "错误信息")`,成功只返回一个。
所以严格写要先判断:

```python
r = fs.open("/nope", "r")
if isinstance(r, tuple):            # 失败:(None, 错误信息)
    handle, err = r
else:
    handle = r                      # 成功:单个句柄
```

**另一类失败:抛异常**。上面说的是方法「正常返回一个失败值」;还有一类是组件直接
报错,这时会抛出**标准 Python 异常**,按原因分类(和 OpenComputers 对同类错误的
分类一致),可以精确捕获:

| 失败原因 | 异常 | 典型消息 |
|---|---|---|
| 参数不对 | `ValueError` | 组件消息,缺省 `bad argument` |
| 下标越界 | `IndexError` | `index out of bounds` |
| 没这个方法 | `AttributeError` | `no such method` |
| 不支持此操作 | `NotImplementedError` | `unsupported operation` |
| 文件不存在 | `OSError` | `file not found` |
| 没有权限 | `OSError` | `access denied` |
| 读写失败 | `OSError` | 组件消息,缺省 `i/o error` |
| 其它 | `RuntimeError` | 组件消息,缺省 `unknown error` |

```python
try:
    component.invoke(addr, "someMethod", 1, 2)
except OSError as e:        # 文件 / 权限 / IO
    print("IO 失败:", e)
except ValueError as e:     # 参数写错
    print("参数错:", e)
```

在 Lua 里这两类里的一部分是「返回 `nil, 原因`」,Python 没有这种惯用法,对应物就是
异常——所以我们统一抛出,但**按类型分开**,而不是全都糊成一种错误。

> **调用太频繁不会报错**:超出组件的每 tick 调用预算时,系统会自动把这次调用挪到
> 下一个安全时机重试,脚本感觉不到(与 OpenOS 一致)。

### `lua()`:懒人写法,按 Lua 风格解包

嫌上面判断麻烦、或不确定方法返回几个值时,用内建特殊 `lua()` 包一层——解包时**缺的补
`None`、多的丢掉**,永远不会因个数不匹配报错:

```python
a, b, c = lua(gpu.get(1, 1))        # 3 值 → 正常
a, b, c = lua(computer.address())   # 单值 → a=地址, b=c=None
a, b, c = lua(comp.noret())         # 无返回 → 全 None
a, b    = lua(gpu.get(1, 1))        # 3 值解 2 个 → 第 3 个丢掉
```

`lua()` 的宽松只作用于它包过的值,lua返回的是一个特殊的tuple;普通 tuple 解包个数不对**照样报错**。

---

## 五、举例:屏幕和键盘

屏幕靠 GPU 组件,键盘靠信号。和普通 Python 有关的一点是 GPU 方法常常**一次返回多个值**
(见「组件多值返回」一节),直接解包即可。

```python
gpu = component.gpu
gpu.setForeground(0xFFFFFF)
gpu.set(1, 1, "white text")

# 很多 GPU 方法一次返回多个值,直接解包
w, h = gpu.getResolution()
ch, fg, bg = gpu.get(1, 1)
```

键盘事件通过信号来。`key_down` 信号是 4 个字段的元组:

```python
sig = computer.pullSignal(5)      # 等最多 5 秒
if sig is not None:
    name = sig[0]
    if name == "key_down":
        _, kb_addr, char, code = sig   # 4 元组:名字, 键盘地址, 字符码, 扫描码
        if char == 9:                  # Tab
            ...
```

如果你在 MPYOS 的 shell 里写命令脚本,系统还会注入更方便的 `tty` / `sh` / `args`
(`tty.print(...)`、`sh.fs.read_file(...)`、`args` 是命令行参数),不用自己碰 GPU。

---

## 六、按 tick 限速:要主动让出

你的脚本每游戏 tick 只跑固定条数指令(这份预算叫 ops,按 CPU 档次
**500 / 2000 / 16000 条/tick**)。**没用完的会攒起来**(上限是每 tick 量的 **10 倍**),
所以空闲时鼓励主动让出而不是空转——攒够了之后能一次爆发跑很久。

### 这一 tick 的 ops 怎么分

一个 tick 拿到的总预算(当前 tick 的量 + 攒下的,封顶 10 倍)在 VM 里这样分配:

- **没有可运行的后台任务时**:整份预算全给主程序(你的主脚本)。
- **有可运行的后台任务时**:按**席位均分**——n 个可运行任务各占一席,主程序也只占
  **一席**(共 n+1 席)。主程序不再有特权:两个忙碌的线程在跑,你的主脚本就只拿
  约三分之一。任务没用完的部分会漏给主程序接着用;正在睡眠的任务不占席。
- **一席是什么**:每个线程各是一席;`asyncio` 的事件循环在调用 `asyncio.run()` 的那个
  线程里转,它的协程合起来就是那一席。**正在等待的线程不占席**——睡眠、等锁、等信号、
  空闲的事件循环都算等待,等待中一条指令也不花;一台电脑的线程全在等时,这一 tick 的
  VM 整个跳过,预算照样攒进银行。
- **主程序里 `asyncio.run(coro)` 时**:协程就是主程序这一席在跑;循环空闲(等定时器,
  或等别的线程 `call_soon_threadsafe` 交活)时主程序停摆,预算全给其他线程。

想查还剩多少:

- `computer.ops()` —— 本 tick 这一步的**总**剩余(含攒的)。
- `computer.ops_share()` —— **当前这一份**的剩余(主程序那份,或某个协程分到的那份;
  没跑 async 时两者相等)。
- 命令行有 `ops` 命令直接看。

### 关键:别空转,要让出

**纯 `while True: pass` 会一直烧 ops、被死死节流**。要等东西时,用
`computer.pullSignal(超时)` 或 `time.sleep(...)`——它们会把这一 tick 让出去,
让没用掉的 ops 攒进 bank,下次能跑更久。

```python
import time
while True:
    do_one_step()
    time.sleep(0.05)      # 让出这一 tick;不会真的睡满,是协作式让出
```

**计时用 `computer.uptime()`**,别依赖 `time.time()` 的绝对值——游戏时钟和现实时钟
不是一回事:

```python
deadline = computer.uptime() + 3      # 3 秒后
while computer.uptime() < deadline:
    time.sleep(0.05)
```

### 编译对你是透明的

源码在电脑上自动编译成 `.mpy` 再运行。编译器内置在模组里,不需要安装任何东西,
也不影响你怎么写 Python。

### 两种 CPU:同步 vs 异步

mpy 处理器有两个执行模型,对应四种物品(CPU / APU 各有同步、异步版,各 3 档):

- **同步 CPU / APU**:VM 全程跑在**主服务器线程**。好处是每个组件调用都是**零延迟**
  (直接执行,不用等下一 tick),而且**每 tick 保证执行**——对时序敏感、每 tick 都要
  干活的脚本(实时显示、精确计时的控制逻辑)选它。代价是计算全占用主线程 tick 时间。
- **异步 CPU / APU**:VM 跑在 OC 的**计算线程**,只在遇到**非 direct 组件调用**时才回主
  线程一次。好处是**纯计算不占用主线程**,减轻服务器 TPS 负担;适合"算得多、组件调用不
  频繁、时序要求不严"的脚本。代价是非 direct 调用有最多一个 tick 的往返延迟(和原版 Lua
  一样,每 tick 最多消化若干个非 direct 调用,档次越高越多)。

两者的 Python 代码**完全一样**,ops 预算、bank、`pullSignal`/`sleep` 让出这些都通用——
区别只在装的是哪种 CPU 物品。

**你不需要为异步做任何事**:哪些组件方法必须回主线程执行是系统自动判断的
(每次调用现查该方法的 `direct` 标记),不管你用 `component.invoke`、
`component.proxy(addr).方法()`、`component.<类型>.方法()`,还是在协程里调,
都会被正确处理。异步只影响**速度**,不影响**写法**。**大多数脚本用同步版就好**;只有当你有一个偏重计算、又不想
拖慢服务器的后台脚本时,才值得换异步版。APU 版额外自带显卡(省一个 GPU 槽);异步 APU 尤其
划算,因为显卡调用(`gpu.set` 等)是 direct 的,在计算线程上直接跑、不走往返。

---

## 七、存档相关的注意点

整个 VM 状态都会存进存档、读档时完整恢复:变量、调用栈、生成器、协程,以及你从组件
拿到的 `component` 代理和包装 Value——**全都被冻结,读档后从你存档那一刻原地继续**,
而不是重新开始。

这带来一个写脚本时要记住的点:**别假设脚本会从头跑**。如果你希望某段初始化只在「真正
第一次启动」时做一次,得自己判断(比如在磁盘上放个标记文件),因为读档不会重跑它——
它会从上次挂起的地方接着走。反过来,这也意味着你不用担心退出游戏丢进度:一个跑了一半
的长任务,读档后会接着跑完。

**时间也是"存档冻结"的**,所有计时都不数你不在线的时间:

- `time.sleep` / `time.ticks_ms` / `time.time` 走**服务器 tick 时钟**(`computer.uptime`),
  存档、区块卸载、关服期间它不走;
- `asyncio.sleep`、`threading` 的各种超时、Tk 的 `after` 也都走这同一个时钟,存档期间同样不走。

所以 `time.sleep(5)` 睡到一半存档退出、一小时后回来,它会继续睡完剩下的部分——
既不会立刻醒,也不会白白多等。**不要**试图用 sleep 计量真实世界的时间。

---

## 八、一个完整的小例子

一个在屏幕上显示时钟、按 Q 退出的脚本。集齐了:主组件、多值返回解包、
信号循环、让出:

```python
gpu = component.gpu
w, h = gpu.getResolution()
gpu.setForeground(0x00FF00)

running = True
while running:
    # 画当前开机时间
    text = "uptime: {:.1f}s   (press Q to quit)".format(computer.uptime())
    gpu.set(1, 1, text + " " * (w - len(text)))

    # 等信号,最多 1 秒;期间让出,ops 会攒起来
    sig = computer.pullSignal(1)
    if sig is not None and sig[0] == "key_down":
        _, _, char, code, *_ = sig      # 尾部留 *_ :信号可能带玩家名
        if char == ord("q") or char == ord("Q"):
            running = False

gpu.set(1, 2, "bye")
```
