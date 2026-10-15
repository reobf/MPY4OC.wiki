*中文 · [English](MPYOS-User-Manual)*

# mpyos 用户手册

mpyos 是运行在 OpenComputers 上的 MicroPython 操作系统,由 MPY4OC mod 提供。
从系统软盘启动,`install` 一键装进硬盘,之后从硬盘运行。

---

## 1. 物品


| 物品 | 获取方式 |
|---|---|
| mpy CPU处理器 | 运行MicroPython的CPU |
| mpy BIOS(EEPROM)| 使用MicroPython的EEPROM |
| mpyos 软盘| 装载MPYOS系统的软盘,需要配合mpy CPU和mpyos 软盘运行 |
| SFTP 卡| SFTP/SSH服务器卡,允许玩家使用真实的SSH客户端访问游戏中的电脑终端,如果SSH客户端支持SFTP也能访问磁盘 |

## 2. 装机

机箱里放:**mpy 处理器** + 内存条 + **mpy BIOS** + 硬盘(空的,用来装系统)。
外设:屏幕 + 键盘(贴屏幕)+ 显卡(gpu)+ 软驱(插 **mpyos 软盘**)。

> mpy 处理器是独立物品,不需要切换架构;插上就是 mpy 架构。

处理器有四种(各 3 档),按需要选:

| 物品(游戏内名称) | 执行位置 | 内置显卡 | 什么时候用 |
|---|---|---|---|
| MPY CPU | 主线程 | 无 | **默认选它**。组件调用零延迟,每 tick 保证执行 |
| MPY APU | 主线程 | 有 | 同上,且省一个显卡槽 |
| MPY 异步CPU | 计算线程 | 无 | 算得多、组件调用不频繁、时序不敏感的后台脚本 |
| MPY 异步APU | 计算线程 | 有 | 同上 + 省显卡槽;显卡调用是 direct,在异步下反而很快 |

**同步 vs 异步的取舍**:同步版每个组件调用都是即时的,适合对时序敏感的场合;
异步版把计算放到计算线程,不占服务器主线程时间(对 TPS 友好),代价是"非 direct"
的组件调用要等最多一个 tick 的往返。Python 代码两种完全一样,只看装的是哪种处理器。

## 3. 首次启动(LiveCD)

开机后:bios(eeprom)发现没有启动地址 → 扫描所有盘 → 找到软盘上的
`/init.py` → 进入 LiveCD。屏幕显示:

```
mpyos ready.
boot device: <软盘地址>
/ #
```

此时系统在**只读**软盘上:能看能跑命令,但不能写文件(mkdir/touch 等会报
`read-only filesystem`,这是正常的)。

## 4. 安装到硬盘

```
/ # install
```

install 会:找到第一块**空的、可写的**硬盘 → 把 LiveCD 全部文件拷过去 →
把该硬盘设为启动盘(写进 eeprom 数据区)→ 问 `reboot now? [Y/n]`,回车重启。

重启后 `boot device:` 显示硬盘地址——系统已在硬盘上,**软盘可以拔了**。

也可以指定目标:`install <文件系统地址>`(地址可用 `py` 里
`component.list('filesystem')` 查)。

## 5. shell 与命令

提示符 `<当前目录> # `。方向键上下翻历史,Ctrl+C 取消当前行。

**内建**:`cd <目录>`、`exit`/`shutdown`(关机)、`reboot`、`help`。

**/bin 命令**:

| 命令 | 用途 |
|---|---|
| `ls [路径]` | 列目录(目录带尾 `/`) |
| `pwd` | 当前目录 |
| `cat <文件...>` | 打印文件内容 |
| `echo <词...>` | 回显 |
| `mkdir <目录...>` | 建目录 |
| `rm <路径...>` | 删除(目录递归删) |
| `cp <源> <目标>` | 拷贝文件(目标是目录则拷入) |
| `mv <源> <目标>` | 移动/改名 |
| `touch <文件...>` | 建空文件 |
| `clear` | 清屏 |
| `py` | 交互式 Python(见 §7) |
| `edit <文件>` | 全屏编辑器(见 §6) |
| `install [地址]` | 安装系统(见 §4) |

## 6. 编辑器 edit

`edit /init.py` 直接改系统入口;`edit /bin/hi.py` 写新命令。

| 键 | 作用 |
|---|---|
| 方向键 / Home / End | 移动光标 |
| 打字 | 插入 |
| 退格 / Delete | 删除(行首退格并入上一行) |
| 回车 | 分行 |
| **Ctrl+S** | 保存 |
| **Ctrl+Q** | 退出 |

底部状态栏:文件名(`*` 表示未保存)、行列、提示。支持多行粘贴。

## 7. 交互式 Python(python)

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

作用于系统主命名空间,`component`、`computer`、`fs`、`event`、`term` 都能直接用。
是探索组件、调试的利器(等价 OpenOS 的 `lua` 命令)。

### 查组件方法的帮助

在 `python` 里直接敲一个组件方法(不加括号)回车,会打印它的帮助文本 —— 和 OpenOS 里
一样,不用去翻文档:

```
>>> component.filesystem.read
function [direct] -- read(handle:number, count:number):string -- Reads up to ...
```

`[direct]` 标记表示这是"直接调用"方法:在异步处理器上它零往返、最快。
也可以用 `component.methods(地址)` 列出全部方法、`component.doc(地址, 方法)` 取单条说明。

## 8. 写自己的命令 / 程序(开发指南)

新命令 = `/bin/<名字>.py` 一个文件。命令运行时可用:

- `args` —— 参数列表(字符串)
- `tty` —— 终端(`tty.print(...)` / `tty.read(提示符)` / `tty.clear()`)
- `sh` —— shell(`sh.cwd` 当前目录、`sh.resolve(路径)`、`sh.fs` 当前文件系统)
- `component` / `computer` —— OC 组件与计算机 API(全局可用,**不要 import**)
- `import fs` / `import event` / `import term` —— mpyos 库

例:`/bin/hi.py`

```python
tty.print("hi, " + (args[0] if args else "world"))
```

**mpyos Python 注意事项**(VM 与 OC 的约束,写代码前请读一遍):

1. `component` / `computer` 是注入的全局,**不能 `import`**(会报找不到模块)。
2. `join` 只接受列表,不接受生成器:用 `"".join([f(x) for x in xs])`。
3. 没有 `bytes.join`:二进制拼接用 `+=`。
4. `exec(src, ns)` 里定义的函数看不到 `ns`,只回落主模块全局。
   (shell 已按此设计命令协议,写命令不用管;自己玩 exec 时要知道。)
5. 计时用 `computer.uptime()`(真实服务器秒),`time` 模块的时钟在游戏内不走。
   `time.sleep` 可用(已接成逐 tick 让出)。
6. OC 屏幕 **1-indexed**:左上角是 (1,1)。
7. 键盘码是 LWJGL 扫描码(回车 0x1C、退格 0x0E……常量在 `term` 模块)。
8. 等事件用 `event.pull(超时, 名字)` 或 `computer.pullSignal(超时)`,
   它们真正挂起、不烧 CPU。

### 想让程序在后台跑?

两条路,都可以用:

- `threading` —— 起一个后台线程,**里面照常写同步代码**,`time.sleep` 之类想在哪停就在
  哪停,哪怕是在层层嵌套的函数深处。适合把现成的代码丢到后台。
- `asyncio` —— 协程(CPython 3.12 的 asyncio),用 `async def` / `await` 明确标出会挂起的
  地方。适合并发流程写得清清楚楚。

两者由同一个调度器轮转,可以混用。细节和取舍见《MicroPython 编程指南》的
「线程和协程,该用哪个?」一节。

> 注意:这里的"线程"不是操作系统线程,而是同一台游戏电脑内部的协作式切换 ——
> 没有真正的并行,切换只在挂起点发生。好处是共享数据不会被改到一半,
> 坏处是一段不挂起的死循环会一直占着 CPU。

## 9. 配合 SFTP/SSH 卡

机箱插 SFTP 卡后(见 SFTP 卡文档):

- `sftp.start(用户, 密码)` 开 SSH/SFTP 服务 —— **不填地址就服务启动盘**
  - 也可以写 `sftp.start(用户, 密码, fs地址)` 指定某块盘
  - 地址放在哪个位置都行(`start(地址, 用户, 密码)` 一样认),
    因为地址是可识别的:能在网络里解析成 filesystem 组件的那个参数就是地址
  - 返回值会告诉你实际服务的是哪块盘:`Started, serving <地址>`
- SFTP 直接上传/下载 mpyos 文件(比如把写好的命令传上去)
- SSH 终端:`sftp.term()` 转发 GPU 当前绑定的实体屏幕——
  **远程打字、edit 编辑器、Ctrl+S/Q 都可用**(键码与本地一致)。
- SSH 连上但还没 `term()` 时,终端会显示提示告诉你怎么做;SFTP 传文件不受影响。


## 10. 故障排查

| 现象 | 原因/处理 |
|---|---|
| `mpy bios: no bootable medium` | 没有插带 `/init.py` 的盘;插 mpyos 软盘 |
| 开机哔一声,屏幕没反应 | 缺屏幕(或屏幕坏了)。**系统仍在运行**:补上屏幕后会自动接管并清屏,不用重启 |
| 完全没反应、也不哔 | 缺 gpu。显卡/APU是必需的,补一张 |
| `read-only filesystem` | 在 LiveCD 上写文件;先 `install` 到硬盘 |
| `install: no empty writable disk` | 硬盘非空或没插;换空盘或 `install <地址>` 指定 |
| 想重装/换启动盘 | `py` 里 `computer.setBootAddress()` 清空后重启,回 LiveCD |
| 脚本报 `OSError: file not found` 之类 | 组件调用失败会按类型抛 Python 异常,见下表 |


### 组件调用失败时抛什么异常

组件方法失败会抛**标准 Python 异常**,按失败原因分类(与 OpenComputers 对同类错误的
分类一致),所以可以精确捕获:

| 失败原因 | 异常类型 | 典型消息 |
|---|---|---|
| 参数不对 | `ValueError` | 组件自己的消息,缺省 `bad argument` |
| 下标越界 | `IndexError` | `index out of bounds` |
| 没这个方法 | `AttributeError` | `no such method` |
| 该组件不支持此操作 | `NotImplementedError` | `unsupported operation` |
| 文件不存在 | `OSError` | `file not found` |
| 没有权限 | `OSError` | `access denied` |
| 读写失败 | `OSError` | 组件自己的消息,缺省 `i/o error` |
| 其它 | `RuntimeError` | 组件自己的消息,缺省 `unknown error` |

```python
try:
    component.invoke(fs, "open", "/nope")
except OSError as e:        # 文件/权限/IO 一类
    print("打不开:", e)
except ValueError as e:     # 参数写错了
    print("参数错:", e)
```

> 注意:调用**次数太多**超出组件预算**不会**报错。系统会自动把这次调用挪到下一个
> 安全时机重试,脚本感觉不到(和 OpenOS 的行为一样)。

### 单次分配太大会报 MemoryError

`[0] * 10**9`、`bytes(10**9)` 这种一次性巨型分配会在**分配之前**被拒绝,抛
`MemoryError`,上限跟着内存条大小走。这是为了防止一条语句就把内存吃光。

## 11. 设置(游戏内可改)

从 **Mods → mpy4oc → Config** 打开,改完立即生效,不用重启,也不用手动编辑配置文件。

### 编译后端(CompilerBackend)

Python 源码要先编译成 `.mpy` 字节码才能跑。有两个编译器可选,**默认 `java`**:

| 取值 | 说明 |
|---|---|
| `java`(默认) | 内置的纯 Java 编译器。不需要任何原生程序,**任何平台都能用**,而且在游戏进程内直接编译 |
| `binary` | 附带的 `mpy-cross` 可执行文件,以子进程方式调用 |

**两者产出的字节码是一样的**——对着 MicroPython 官方测试套件逐字节比对过(749/749
全部一致),所以换后端不会改变脚本的行为,只影响"谁来编译"。

几个实现上的取舍,免得你困惑:

- **二进制永远会被释放**到 `mpy_binary/`,不管当前选的是哪个后端。因为你随时可能切到
  `binary`,总不能到那时候再去解压。
- **没有可用二进制也能玩**。mpy-cross 只附带了 Windows / Linux 的 x64 版本;在别的
  平台(macOS、ARM……)提取会失败,这时 mod 照常启动,自动用 `java` 后端。
- **只有"后端不存在"才会自动退回**。如果你选了 `binary` 而这台机器没有可用的
  mpy-cross,日志会警告一次然后改用 Java 后端。但**编译失败不会退回**——选中的
  编译器跑起来了却拒绝你的代码,那就是真的报错,原样告诉你。不这么做的话,一个真实的
  语法错误会被另一个后端"救回来",反而让你看不出问题在哪。

### SFTP 端口(SFTP_Port)

`0` = 自动挑一个空闲端口,`-1` = 关闭 SFTP,其余为指定端口(默认 2222)。
