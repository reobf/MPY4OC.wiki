# Web 服务卡

Web 服务卡让游戏内的 Python 程序接收外部的 HTTP(S) 请求：浏览器、`curl` 或其他程序访问 Minecraft 服务器上的一个端口，请求交给装着这张卡的电脑处理。组件名 `webserver`，物品 ID `mpy4oc:web_card`，合成：OC 卡基板 + 红石。它不需要因特网卡，也不影响因特网卡发出请求的功能。

所有卡共用服务器上的同一个端口。每张卡有自己的 ID 和密码，访问时用 HTTP Basic 登录：用户名是卡的 ID，密码是卡的密码。网关先核对账号，再按 URL 路径把请求交给这张卡上登记的程序，所以不同的卡可以各自登记 `/`、`/api` 这样的同名路径。

## 卡的 ID 与密码

```python
card = component.webserver
card.start('factory01', 'mypassword')   # 登记 ID，开始服务
user, password = card.getCredentials()
print(card.status())                     # id、active、error、port、tls
card.stop()                              # 结束服务，ID 和密码仍保存在卡上
card.start()                             # 用保存的 ID 和密码重新开始
```

- ID 由 1–64 个英文字母、数字、`_`、`.`、`-` 组成；密码 1–256 个字符，不能含 NUL。
- ID 先到先得。已被别的卡占用时 `start()` 报 `ID 'factory01' is already in use`，不会挤掉在线的那张卡。
- ID 和**明文密码**随卡存档；能调用这个组件的程序都能用 `getCredentials()` 读回密码。
- `stop()`、启动服务的电脑关机、拔卡或区块卸载都会结束服务，未完成的请求和连接随之结束；ID 和密码仍保存在卡上。
- 服务中的卡读档后自动重新登记 ID。若 ID 已被占用，`status()['error']` 写明原因，冲突解决后调用 `start()` 重试。
- 存档不保存网络连接和未完成的请求。读档后服务程序重新登记 URL 路径；旧请求不会重放，WebSocket 客户端需要重新连接。
- 服务程序结束时，它登记的路径和连接随之释放；卡的 ID 仍然有效，同一台电脑上的其他服务程序可以继续使用。只有 `card.stop()` 才结束整张卡的服务。

## 服务器配置

服主在 Forge 配置文件的 `web` 分类里设置，修改后重启服务器：

| 配置项 | 默认值 | 作用 |
| --- | --- | --- |
| `Port` | `8080` | 所有卡共用的端口；`0` 自动选一个空闲端口，`-1` 关闭 Web 服务卡 |
| `Bind` | `127.0.0.1` | 监听地址。默认只接受服务器本机的连接；`0.0.0.0` 接受其他机器的连接 |
| `KeyStore` | 空 | PKCS12 证书和私钥文件；设置后这个端口改用 HTTPS/WSS |
| `KeyStorePassword` | 空 | PKCS12 文件的密码 |
| `Uwsgi` | `false` | 同一端口也接受 uwsgi 协议，见下文「用 Nginx 反向代理」 |

端口在第一张卡开始服务时才打开。HTTP Basic 的密码以明文传输，对外开放时应使用 HTTPS：可以在这里配置 PKCS12 证书，也可以把端口放在提供 TLS 的反向代理后面。卡的密码和 PKCS12 文件的密码是两回事。不支持客户端证书、自动申请证书、Cookie 或网页登录会话。

## WSGI 应用

保存为 `/home/server.py`，用 `pythonw /home/server.py` 在后台运行：

```python
import webserver

component.webserver.start('factory01', 'mypassword')

def application(environ, start_response):
    name = environ['REMOTE_USER']
    body = ('Hello, ' + name + '\n').encode('utf-8')
    start_response('200 OK', [('Content-Type', 'text/plain; charset=utf-8')])
    return [body]

webserver.serve_wsgi(application)
```

在服务器本机测试：`curl -u factory01:mypassword http://127.0.0.1:8080/`。

`webserver` 实现了 WSGI（PEP 3333）的常用部分：`environ`、`start_response(status, headers, exc_info=None)`、返回 bytes 的可迭代对象、`start_response` 返回的 `write()`、迭代器的 `close()`、`wsgi.input` 和 `wsgi.errors`；可以有重复的响应头，例如多个 `Set-Cookie`。`REMOTE_USER` 是登录用的卡 ID，`AUTH_TYPE` 是 `Basic`；密码不会以 `HTTP_AUTHORIZATION` 交给应用。

`webserver.serve_wsgi(application, path='/api')` 只处理 `/api` 及其下的路径。登记的路径有重叠时取最长的前缀，并且只在 `/` 处切分。访问 `/api/items` 时 `SCRIPT_NAME` 是 `/api`，`PATH_INFO` 是 `/items`。`QUERY_STRING` 保持原样；`PATH_INFO` 按 WSGI 的约定，把百分号解码后的字节以 latin-1 字符串给出。

响应在应用返回全部内容后一次发送，不能边算边发，所以不适合 Server-Sent Events。Flask、Django 等框架依赖这里没有的 CPython 功能，不能直接运行。应用抛出异常时返回 HTTP 500，异常信息记在 `Server.last_error`。

想自己控制循环时，用 `server = webserver.Server(application, path='/api')` 创建服务，反复调用 `server.handle_request()`（没有请求时返回 `False`），用完调用 `server.close()`。`serve_forever()` 等请求时休眠、不耗 ops，Ctrl+C 和程序结束都能让它停下。

## CGI 脚本

CGI 脚本是 OC 硬盘上的 Python 文件，每个请求在 MPYOS 里启动一个新进程运行它，有自己的 PID、cwd 和环境变量，ops 照常计入。

`/home/hello.py`：

```python
import os

print('Content-Type: text/plain; charset=utf-8')
print()
print('User:', os.getenv('REMOTE_USER'))
print('Method:', os.getenv('REQUEST_METHOD'))
```

服务程序 `/home/cgi_server.py`：

```python
import webserver

component.webserver.start('factory01', 'mypassword')
webserver.serve_cgi('/home/hello.py', path='/cgi')
```

用 `pythonw /home/cgi_server.py` 启动后访问 `/cgi`。脚本的 cwd 是它所在的目录；`os.environ` 里有 CGI 请求变量、`GATEWAY_INTERFACE=CGI/1.1` 和 `SCRIPT_FILENAME`，与服务程序的环境互不影响。

脚本里的 `sys.stdin`、`sys.stdout`、`sys.stderr` 及其 `.buffer`，以及 `print()` 和 `input()`，都指向这次请求，不影响其他程序：读请求正文用 `sys.stdin.read()` 或 `sys.stdin.buffer.read()`，写二进制响应用 `sys.stdout.buffer.write(data)`。

输出先写响应头，空一行，再写正文。支持 `Status:`、`Content-Type:`、`Location:` 和重复的响应头；只有 `Location` 没有 `Status` 时按 302 返回。一个服务只运行登记的那一个脚本，不会把 URL 当成磁盘路径去找脚本；没有 `cgi-bin` 目录扫描、NPH、FastCGI 或 CGI 内部重定向。

脚本出错或以非零状态退出时返回 500。客户端断开或请求超时时，还在运行的脚本会被结束。一个 CGI 服务一次处理一个请求。

## WebSocket / WSS

同一个端口接受 WebSocket 升级，配置了 TLS 就是 WSS。升级前同样要通过 Basic 登录，路径必须以 WebSocket 方式登记，`serve_websocket` 会这样做。

```python
import webserver

component.webserver.start('factory01', 'mypassword')

def echo(connection):
    try:
        while True:
            connection.send(connection.recv())
    except OSError:
        pass

webserver.serve_websocket(echo, path='/events')
```

`recv(timeout=None)` 返回 `str` 或 `bytes`，超时抛 `TimeoutError`，连接关闭抛 `OSError`；`send()` 接受 `str` 或 `bytes`；`close()` 关闭连接。每个连接由服务程序里一个单独的线程处理，`connection.environ` 里有登录的 ID 和请求信息。分片、Ping/Pong 和关闭握手都自动处理，空闲连接会定期 Ping。

浏览器的 `new WebSocket()` 不能自己设置 `Authorization` 请求头，所以网页里的 WebSocket 要靠页面先完成同源的 HTTP 登录，或由前置代理负责登录；能设置请求头的客户端可以直接连接。带 `Origin` 的升级请求必须与网关看到的 `Host` 和协议一致，使用反向代理时要保留这两项。没有消息压缩、子协议协商、ASGI 适配或 WebSocket 客户端库。

多个玩家在同一服务器上发布网页时，浏览器把同一地址和端口下的页面视为同一来源；需要互相隔离时，用不同的子域名分别代理。

## 用 Nginx 反向代理

最简单的做法是 HTTP 反向代理（`proxy_pass`）。也可以在配置里打开 `Uwsgi=true`，让同一端口同时接受 uwsgi 协议：

```nginx
location / {
    include uwsgi_params;
    uwsgi_param HTTP_AUTHORIZATION $http_authorization;
    uwsgi_pass 127.0.0.1:8080;
}
```

请求必须带 `REQUEST_URI`。账号仍从 `HTTP_AUTHORIZATION: Basic ...` 核对，不信任代理给出的 `REMOTE_USER`。公网的 TLS 由前置服务器负责。只支持 modifier 0 的请求，不支持 uWSGI 软件的管理、RPC、缓存和集群协议。`WSGI` 是 Python 的应用接口，`uwsgi` 是一种传输协议，`uWSGI` 是一个服务器软件；这里提供前两者，不需要安装 uWSGI。

## 限制

- 整个服务器最多 256 个连接；每张卡最多 16 个路径、16 个等待处理的 HTTP 请求、16 个 WebSocket 连接。
- 请求正文最大 256 KiB，响应最大 1 MiB，响应头最多 64 个、共 16 KiB；CGI 的标准输出最大 1 MiB，标准错误最大 64 KiB。
- 一个请求最多等待约 30 秒，超时返回 504。每个连接只处理一个请求，不支持长连接和 HTTP/2。
- WebSocket 每条消息最大 64 KiB，收发各最多积压 16 条，积压满时关闭连接。

参考：[PEP 3333](https://peps.python.org/pep-3333/)、[CGI/1.1](https://www.rfc-editor.org/rfc/rfc3875.html)、[uwsgi 协议](https://uwsgi-docs.readthedocs.io/en/latest/Protocol.html)、[HTTP Basic](https://www.rfc-editor.org/rfc/rfc7617.html)。

## AE 库存网页

随附的 `/usr/share/examples/web_ae.py` 把 AE 网络做成一个网页：库存与历史曲线、下合成单、查看和取消合成 CPU 上的任务。网页界面是英文的。

准备：电脑装好 Web 服务卡，用 OC 适配器连接 AE 控制器或 ME 接口。在 MPYOS 里先设置卡的 ID 和密码（`component.webserver.start('factory01', 'mypassword')`），然后运行：

```text
pythonw /usr/share/examples/web_ae.py
```

浏览器打开 `http://服务器地址:8080/ae/`，用卡的 ID 和密码登录。电脑能看到多个 AE 接口时，在命令后面写上要用的组件完整地址：`pythonw /usr/share/examples/web_ae.py 组件地址`。

### 库存

- 网格显示物品和流体及数量，可以按名称或注册名搜索、按类型筛选和排序，每两秒自动刷新；取消 Auto refresh 后手动刷新。数量是精确的十进制数，再大也不丢精度。
- 每类最多列出 256 种非零库存，顶部的合计包含全部；达到上限时页面会提示。
- 点一个格子看它的历史曲线，展开 Exact sample values 看精确数值。示例程序每 5 秒采样一次，保存最近 120 个点（约 10 分钟），最多 512 种资源，没人打开网页时也照常采样。读取失败的点留空，不会画成零。历史随存档保存，重新启动示例程序会清空。自己写服务时可以用 `aestorage.Inventory(interval=5, history_points=120)` 调整，间隔至少 2 秒，点数 2–120。
- NBT 不同的同名物品，在 OC 提供 NBT 信息时分开显示；OC 不提供完整 NBT 且显示名相同的变体会合并计数。
- AE 断开或读取失败时，网页保留上次的数据并标为过期，恢复后继续刷新。几个接口属于同一个 AE 网络时不会自动合并，以免重复计数。

### 下合成单

- **Craft an item** 打开合成面板：搜索并选中已编码的配方，填数量，点 **Review order** 核对，再点 **Confirm and submit** 才真正下单。库存为零的可合成物品也能选。数量是要额外做出的产量，不是补到这个库存量；流体按 mB。每单 1–1,000,000，同时最多 8 个进行中的订单。由 AE 自动选择 CPU；网页不计算缺料，能否执行由 AE 决定。
- 配方列表最多 512 项，15 秒内重复打开使用缓存；选好后 60 秒内要提交，超时需要 Reload recipes。
- 网络不稳时可以放心重试同一个确认，不会重复下单。
- **Web orders** 列出通过这个网页下的订单及状态：Calculating、Crafting、Completed、Failed、Canceled 等，缺材料等错误显示 AE 给出的信息。关掉网页不会取消已提交的订单。进行中的订单可以 **Cancel**，只取消这一单；还在计算的订单会在 AE 算完后取消，这期间示例程序要保持运行。已经完成的加工不会退回。
- 读档或重启示例程序后，之前进行中的订单无法继续跟踪，会从列表里隐藏；以 CPU 列表为准。

### 合成 CPU

- **Network crafting CPUs** 每两秒刷新整个 AE 网络的 CPU 列表，包括终端、Lua 或其他程序提交的任务：名称、忙闲、容量和协处理器数，每页 64 个。
- 点开一个 CPU 查看最终产物、正在加工（In progress）、等待加工（Pending）和 CPU 内部存储；每组最多列出 128 种，合计包含全部。没有合成监视器时可能读不到最终产物。
- **Cancel CPU task** 取消这个 CPU 上的任务，不论是谁提交的；确认框里显示任务 ID。任务已经完成或换成了别的任务时拒绝取消，不会误取消新任务。登录这张卡的人都能取消全网的任务。

### 物品贴图

勾选 **Load textures from Huiji Wiki CDN** 后，浏览器从 GTNH 灰机 Wiki 的图片服务器加载物品和流体图标（数据集 GTNH 2.9.0-RC-1），流体图标索引在浏览器里缓存 7 天，可以用 Refresh icon index 手动更新。不勾选时网页不访问任何外部地址，每次打开页面默认不勾选。游戏服务器本身不下载图片。找不到图片时显示占位符；带 NBT 的物品只显示基础物品的图标。

### 网页接口

网页用到的 JSON 接口都在 `/ae/api/` 下，同样需要 Basic 登录，其他程序也可以调用：

- `GET storage`、`GET history/{id}`：库存快照和单项历史。
- `GET craftables` 返回配方和 `token`；`POST orders/prepare`，正文 `{"recipe": "配方ID", "amount": "数量"}`，只生成确认；`POST orders/{id}`，正文 `{}`，才真正下单；`GET orders` 查询订单；`POST orders/{id}/cancel`，正文 `{}`，取消订单。
- `GET cpus`、`GET cpus/page/{页号}`、`GET cpus/detail/{序号}`：CPU 列表和详情，序号从 0 开始；`POST cpus/cancel/{序号}`，正文 `{"job": "任务ID", "address": "网络地址"}`，取消任务，两个值取自详情。
- 写操作要带 `Content-Type: application/json` 和 `X-AE-Token: <token>`，token 取自上面接口返回的数据，正文最多 4096 字节；带 `Origin` 的请求必须与 `Host` 和协议同源，不开放跨域。

### 给 Python 程序的 AE 合成扩展

在 MPY 电脑上，OC 的 AE 合成接口多了两项，网页的取消功能就是用它们实现的：

- `request()` 返回的合成状态对象有 `cancel()`，只取消这一单：成功返回 `True`；AE 还在计算时返回 `(False, 'computing')`，等算完再调用；已经完成或无法取消时返回 `(False, 原因)`，例如 `(False, 'done')`。
- `getCpus()` 给出的 CPU 对象有 `getJobId()` 和 `cancelJob(job_id)`。`getJobId()` 返回当前任务的 ID，空闲时返回 `None`；`cancelJob(job_id)` 只在 CPU 上仍是这个任务时取消并返回 `True`，否则返回 `(False, 原因)`。
