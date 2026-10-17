# Web Server Card

The Web Server Card lets in-game Python programs accept outside HTTP(S) requests: a browser, `curl` or another program connects to a port on the Minecraft server, and the computer holding the card handles the request. The component is named `webserver`, the item ID is `mpy4oc:web_card`, and the recipe is an OC card base plus redstone. It needs no internet card and does not change what the internet card does for outgoing requests.

All cards share one port on the server. Each card has its own ID and password, and requests log in with HTTP Basic: the user name is the card's ID and the password is the card's password. The gateway checks the account first and then hands the request to the program registered on that card for the URL path, so different cards can each register paths such as `/` or `/api`.

## The card's ID and password

```python
card = component.webserver
card.start('factory01', 'mypassword')   # register the ID and start serving
user, password = card.getCredentials()
print(card.status())                     # id, active, error, port, tls
card.stop()                              # stop serving; the ID and password stay on the card
card.start()                             # start again with the saved ID and password
```

- An ID has 1–64 English letters, digits, `_`, `.` or `-`; a password has 1–256 characters and no NUL.
- IDs are first come, first served. If another card already holds the ID, `start()` fails with `ID 'factory01' is already in use`; the card that is online keeps it.
- The ID and the **plain-text password** are saved with the card, and any program that can call the component can read the password back with `getCredentials()`.
- `stop()`, shutting down the computer that started the service, removing the card or unloading the chunk all end the service, together with pending requests and connections; the ID and password stay on the card.
- A card that was serving registers its ID again after the world loads. If the ID is taken by then, `status()['error']` says so; call `start()` again once the conflict is resolved.
- Network connections and pending requests are not saved. After loading, the service program registers its URL paths again; old requests are not replayed, and WebSocket clients have to reconnect.
- When a service program ends, its paths and connections are released; the card's ID stays valid for other service programs on the same computer. Only `card.stop()` ends the whole card's service.

## Server configuration

The server owner sets these in the `web` category of the Forge config file; restart the server after changing them:

| Option | Default | Effect |
| --- | --- | --- |
| `Port` | `8080` | The port all cards share; `0` picks a free port, `-1` turns Web Server Cards off |
| `Bind` | `127.0.0.1` | The listening address. By default only connections from the server machine itself are accepted; `0.0.0.0` accepts other machines |
| `KeyStore` | empty | A PKCS12 file with the certificate and private key; when set, the port uses HTTPS/WSS |
| `KeyStorePassword` | empty | The password of the PKCS12 file |
| `Uwsgi` | `false` | Also accept the uwsgi protocol on the same port, see "Nginx in front" below |

The port opens when the first card starts serving. HTTP Basic sends the password as plain text, so use HTTPS for anything reachable from outside: either configure a PKCS12 certificate here or put the port behind a reverse proxy that provides TLS. The card's password and the PKCS12 file's password are unrelated. Client certificates, automatic certificates, cookies and web login sessions are not supported.

## WSGI applications

Save this as `/home/server.py` and run it in the background with `pythonw /home/server.py`:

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

To test on the server machine: `curl -u factory01:mypassword http://127.0.0.1:8080/`.

`webserver` implements the common parts of WSGI (PEP 3333): `environ`, `start_response(status, headers, exc_info=None)`, an iterable of bytes as the response, the `write()` function that `start_response` returns, `close()` on the iterator, `wsgi.input` and `wsgi.errors`; response headers may repeat, such as several `Set-Cookie`. `REMOTE_USER` is the card ID used to log in and `AUTH_TYPE` is `Basic`; the password never reaches the application as `HTTP_AUTHORIZATION`.

`webserver.serve_wsgi(application, path='/api')` handles only `/api` and the paths below it. When registered paths overlap, the longest prefix wins, and paths are split only at `/`. For `/api/items`, `SCRIPT_NAME` is `/api` and `PATH_INFO` is `/items`. `QUERY_STRING` is passed as it arrived; following the WSGI convention, `PATH_INFO` holds the percent-decoded bytes of the URL as a latin-1 string.

The response is sent in one piece after the application has returned all of it, so it cannot stream, for example as Server-Sent Events. Frameworks such as Flask or Django rely on CPython features this VM lacks and will not run as they are. If the application raises an exception, the client gets HTTP 500 and the exception text is kept in `Server.last_error`.

To run your own loop, create `server = webserver.Server(application, path='/api')`, call `server.handle_request()` repeatedly (it returns `False` when no request is waiting), and call `server.close()` when done. `serve_forever()` sleeps between requests without spending ops, and both Ctrl+C and the end of the program stop it.

## CGI scripts

A CGI script is a Python file on an OC disk; each request starts a new MPYOS process to run it, with its own PID, cwd and environment variables, and its ops counted as usual.

`/home/hello.py`:

```python
import os

print('Content-Type: text/plain; charset=utf-8')
print()
print('User:', os.getenv('REMOTE_USER'))
print('Method:', os.getenv('REQUEST_METHOD'))
```

The service program `/home/cgi_server.py`:

```python
import webserver

component.webserver.start('factory01', 'mypassword')
webserver.serve_cgi('/home/hello.py', path='/cgi')
```

Start it with `pythonw /home/cgi_server.py` and open `/cgi`. The script's cwd is its own directory; `os.environ` holds the CGI request variables, `GATEWAY_INTERFACE=CGI/1.1` and `SCRIPT_FILENAME`, separate from the service program's environment.

Inside the script, `sys.stdin`, `sys.stdout`, `sys.stderr` and their `.buffer`, as well as `print()` and `input()`, all belong to this request and do not affect other programs: read the request body with `sys.stdin.read()` or `sys.stdin.buffer.read()`, and write a binary response with `sys.stdout.buffer.write(data)`.

Write the response headers first, then an empty line, then the body. `Status:`, `Content-Type:`, `Location:` and repeated headers are supported; `Location` without `Status` returns 302. A service runs only the one script it registered and never treats the URL as a path on disk; there is no `cgi-bin` directory scanning, NPH, FastCGI or CGI-internal redirect.

A script that fails or exits with a non-zero status returns 500. If the client disconnects or the request times out, a script that is still running is stopped. One CGI service handles one request at a time.

## WebSocket / WSS

The same port accepts WebSocket upgrades, which become WSS when TLS is configured. The upgrade also needs a Basic login, and the path must be registered for WebSocket, which `serve_websocket` does.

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

`recv(timeout=None)` returns `str` or `bytes`, raises `TimeoutError` on timeout and `OSError` once the connection is closed; `send()` takes `str` or `bytes`; `close()` closes the connection. Each connection is handled by its own thread in the service program, and `connection.environ` holds the logged-in ID and the request details. Fragmentation, Ping/Pong and the closing handshake are handled for you, and idle connections are pinged regularly.

A browser's `new WebSocket()` cannot set an `Authorization` header, so a WebSocket on a web page relies on the page having logged in over same-origin HTTP first, or on a front proxy doing the login; clients that can set headers connect directly. An upgrade request with an `Origin` must match the `Host` and scheme the gateway sees, so a reverse proxy has to keep both. Message compression, subprotocol negotiation, an ASGI adapter and a WebSocket client library are not available.

When several players publish pages on the same server, browsers treat every page under the same address and port as one origin; to keep them apart, proxy each one under its own subdomain.

## Nginx in front

The simplest setup is a plain HTTP reverse proxy (`proxy_pass`). Alternatively, set `Uwsgi=true` in the config so the same port also accepts the uwsgi protocol:

```nginx
location / {
    include uwsgi_params;
    uwsgi_param HTTP_AUTHORIZATION $http_authorization;
    uwsgi_pass 127.0.0.1:8080;
}
```

Requests must include `REQUEST_URI`. The account is still checked from `HTTP_AUTHORIZATION: Basic ...`, and a `REMOTE_USER` set by the proxy is not trusted. The front server provides TLS to the internet. Only modifier 0 requests are supported, not the management, RPC, caching or clustering protocols of the uWSGI software. `WSGI` is Python's application interface, `uwsgi` is a transport protocol and `uWSGI` is a server program; the first two are provided here, and uWSGI need not be installed.

## Limits

- At most 256 connections for the whole server; each card has at most 16 paths, 16 HTTP requests waiting to be handled and 16 WebSocket connections.
- Request bodies are at most 256 KiB, responses at most 1 MiB, response headers at most 64 and 16 KiB in total; CGI standard output is at most 1 MiB and standard error at most 64 KiB.
- A request waits about 30 seconds at most before a 504. Each connection carries one request; keep-alive and HTTP/2 are not supported.
- WebSocket messages are at most 64 KiB, with up to 16 messages queued in each direction; a full queue closes the connection.

References: [PEP 3333](https://peps.python.org/pep-3333/), [CGI/1.1](https://www.rfc-editor.org/rfc/rfc3875.html), [the uwsgi protocol](https://uwsgi-docs.readthedocs.io/en/latest/Protocol.html), [HTTP Basic](https://www.rfc-editor.org/rfc/rfc7617.html).

## The AE storage web page

The bundled `/usr/share/examples/web_ae.py` turns an AE network into a web page: inventory with history charts, crafting orders, and the tasks on the crafting CPUs, which can be canceled. The page is in English.

Preparation: install a Web Server Card in the computer and connect it to an AE controller or ME interface with an OC adapter. In MPYOS, set the card's ID and password first (`component.webserver.start('factory01', 'mypassword')`), then run:

```text
pythonw /usr/share/examples/web_ae.py
```

Open `http://server-address:8080/ae/` in a browser and log in with the card's ID and password. If the computer sees several AE interfaces, add the full address of the component to use: `pythonw /usr/share/examples/web_ae.py component-address`.

### Inventory

- A grid shows items, fluids and their amounts; search by name or registry name, filter by type, sort, and let it refresh every two seconds, or untick Auto refresh and refresh by hand. Amounts are exact decimal numbers, with no loss of precision however large they get.
- Up to 256 non-zero entries are listed per type, while the totals at the top include everything; the page says so when the limit is reached.
- Click a tile to see its history chart, and open Exact sample values for the exact numbers. The example program samples every 5 seconds, keeps the last 120 points (about 10 minutes) for up to 512 resources, and keeps sampling while nobody has the page open. A failed reading leaves a gap instead of drawing a zero. History is saved with the world but cleared when the example program restarts. In your own service, `aestorage.Inventory(interval=5, history_points=120)` changes this: the interval is at least 2 seconds and 2–120 points are kept.
- Items with the same name but different NBT are shown separately when OC reports the NBT; variants that OC reports without full NBT and with the same display name are counted together.
- When AE is disconnected or a read fails, the page keeps the last data, marks it stale, and continues refreshing once the connection is back. Several interfaces on the same AE network are not merged, to avoid counting twice.

### Crafting orders

- **Craft an item** opens the crafting panel: search for an encoded recipe, select it, enter an amount, check it with **Review order**, and only **Confirm and submit** places the order. Craftable items with zero stock can be chosen too. The amount is extra output to craft, not a stock level to top up to, and fluids are in mB. Each order is 1–1,000,000, with at most 8 orders in progress. AE picks the CPU; the page does not work out missing ingredients, so AE decides whether the order can run.
- The recipe list holds up to 512 entries and is reused for 15 seconds; a selection has to be submitted within 60 seconds, after which Reload recipes is needed.
- Retrying the same confirmation on a shaky connection is safe and never places the order twice.
- **Web orders** lists the orders placed through this page and their state: Calculating, Crafting, Completed, Failed, Canceled and so on, with AE's message for errors such as missing materials. Closing the page does not cancel submitted orders. An order in progress can be canceled with **Cancel**, which affects only that order; an order that is still being calculated is canceled once AE has finished calculating, so keep the example program running meanwhile. Work already done is not refunded.
- After loading the world or restarting the example program, orders that were in progress can no longer be tracked and are hidden from the list; the CPU list shows what is really running.

### Crafting CPUs

- **Network crafting CPUs** refreshes every two seconds and lists every CPU on the AE network, including tasks submitted from terminals, Lua or other programs: name, busy or idle, storage and co-processors, 64 per page.
- Open a CPU to see its final output, the items In progress, the items Pending and the CPU's internal storage; each group lists up to 128 kinds and the totals include all of them. Without a crafting monitor the final output may be unavailable.
- **Cancel CPU task** cancels the task on that CPU, whoever submitted it, after a confirmation that shows the task ID. If the task has finished or the CPU has moved on to another task, the cancellation is refused, so a new task is never canceled by mistake. Anyone who logs in with this card can cancel tasks across the network.

### Item textures

With **Load textures from Huiji Wiki CDN** ticked, the browser loads item and fluid icons from the GTNH Huiji Wiki image servers (data set GTNH 2.9.0-RC-1) and keeps the fluid icon index in the browser for 7 days; Refresh icon index updates it by hand. Unticked, the page contacts no outside address, and it starts unticked every time it opens. The game server itself downloads no images. Missing pictures show a placeholder, and items with NBT show the icon of the base item.

### The page's API

All the JSON endpoints the page uses are under `/ae/api/`, use the same Basic login, and can be called by other programs:

- `GET storage` and `GET history/{id}`: the inventory snapshot and one item's history.
- `GET craftables` returns the recipes and a `token`; `POST orders/prepare` with `{"recipe": "recipe ID", "amount": "amount"}` only creates a confirmation; `POST orders/{id}` with `{}` places the order; `GET orders` lists orders; `POST orders/{id}/cancel` with `{}` cancels an order.
- `GET cpus`, `GET cpus/page/{page}` and `GET cpus/detail/{index}` return the CPU list and details, with indexes from 0; `POST cpus/cancel/{index}` with `{"job": "task ID", "address": "network address"}` cancels a task, using the two values from the details.
- Writes need `Content-Type: application/json` and `X-AE-Token: <token>`, with the token taken from the data the endpoints above return, and a body of at most 4096 bytes; a request with an `Origin` must match the `Host` and scheme, and cross-origin access is not allowed.

### AE crafting extensions for Python programs

On an MPY computer, OC's AE crafting API has two additions, which the page uses for canceling:

- The crafting status that `request()` returns has `cancel()`, which cancels only that order: it returns `True` on success; `(False, 'computing')` while AE is still calculating, so call it again once the calculation is done; and `(False, reason)` when the order has finished or cannot be canceled, for example `(False, 'done')`.
- The CPU objects from `getCpus()` have `getJobId()` and `cancelJob(job_id)`. `getJobId()` returns the ID of the current task, or `None` when idle; `cancelJob(job_id)` cancels and returns `True` only while the CPU is still working on that task, and returns `(False, reason)` otherwise.
