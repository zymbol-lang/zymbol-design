# Web services — answering over HTTP, and asking with everything it has

> **Status: decided on 2026-12-25, for v0.0.13.** The author approved the shape
> (D-04, D-05, D-12, D-13 of the plan of v0.0.13): a module `std/web` with
> `listen`, `next` and `reply`, and a `net::request` that gives the status and
> the headers besides the body. What was left open —D-20 to D-24 here— was
> decided with the recommendation, as the author asked for the whole plan.

## 1. What is missing

A Zymbol program can ask a web service for something and cannot be one. And
what it asks comes back without its status or its headers: `net::get` gives the
body, or a `##Network` for anything that is not a 2xx, so the answer a service
puts in the body of a 404 or a 422 —which is where it says what was wrong— is
lost, and there is no `PUT`, `PATCH` or `DELETE` at all.

## 2. What was already decided

- **One thread, no callbacks** (`PROCESSES.md` § 2). The host does not call the
  program: a table of routes with functions in it is out. The program asks for
  the next request, with a limit of time, as it asks a process for what it said.
- **A server is a name**, as a connection of `std/db` and a process of `std/proc`.
- **Bounded waits**: `next` waits at most what it is told, and `0` only looks.
- **The effect is `net`**: `--deny net` refuses the program before it runs.
- **The browser cannot listen**; the import is refused there with that reason.
- **No HTTPS of its own**: a certificate, its renewal and TLS are the work of the
  proxy in front (Caddy, nginx), which every such service has.

## 3. `std/web`

```text
<# std/web => w

answer(r) {
    parts = r.path $/ '/'
    ? r.method == "GET" && parts$# == 3 && parts[2] == "customers" {
        <~ (200, ("customer " parts[3]))
    }
    <~ (404, ("there is no " r.path))
}

port = w::listen("api", "127.0.0.1", 8080)
? port$! { >> "cannot listen: " port ¶ }
@ {
    r = w::next("api", 1000)
    ? r == ##_ { @> }              // nobody asked in this second
    (status, body) = answer(r)
    w::reply("api", r, status, body)
}
```

| Function | Returns | Soft error `##Network` |
|---|---|---|
| `listen(name, address, port)` | the port, an Int; `0` asks the system for a free one | it cannot listen there, or the name is taken |
| `next(name, ms)` | the next request, or `##_` when none came within `ms` | no server has that name |
| `reply(name, r, status, text[, headers])` | `##_` | the request was answered already |
| `reply_json(name, r, status, text[, headers])` | the same, as `application/json` | the same |
| `reply_bytes(name, r, status, bytes[, headers])` | the same, as `application/octet-stream` | the same |
| `body_bytes(name, r)` | the body as it came, bytes | the request was answered already |
| `close(name)` | `##_`, and the name is free | no server has that name |

### D-20 — What a request is

A dictionary, `#(id, method, path, query, headers, body, target, client)`:

- `path` is text, decoded: `/caf%C3%A9` is `/café`. `query` is a dictionary of
  texts, decoded too; of a name written twice, the last one, as in a JSON object.
- `target` is what came, undecoded, for who needs to tell `%2F` from `/` or to
  read a repeated name.
- `headers` is a dictionary, the names in lower case (HTTP does not tell cases
  apart, and a dictionary does); one written twice is joined with `, `, which is
  HTTP's own rule.
- `client` is the address that asked. Behind a proxy it is the proxy's.
- `id` is what `reply` finds the request by.

*Discarded*: a type of its own, for one module in every engine; an Array of pairs
for the headers, as the ones a program sends: right for writing them, and a loop
to read one.

### D-21 — Text or bytes

**`body` is text, and the bytes are there for who asks.** The body of nearly every
request is JSON or a form, and `net::get` gives text. A body that is not UTF-8 is a
soft `##IO` *in the place of the body* —what `io::read` gives for such a file— and
`w::body_bytes` gives any body as it came. `reply` and `reply_json` send text, in
UTF-8, and `reply_bytes` sends bytes: the pairs `std/io` already has.

*Discarded*: bytes always, as `std/proc`. A program that forgot `tx::from_utf8` would
work with `customer` and break with `café`, and nothing would say so.

### D-22 — What the server answers by itself

What is not a request the program can answer never reaches it (D-12):

| | When |
|---|---|
| 400 | it is not HTTP, or it says two things: two lengths, a length and `chunked`, a header without `:`, a path that is not UTF-8 once decoded |
| 408 | it did not finish arriving: 10 s for the headers, 30 s without a byte of the body |
| 413 | a body of more than 16 MiB |
| 431 | headers of more than 16 KiB |
| 501 | a transfer coding other than `chunked` |
| 503 | there is no memory for the body, or 100,000 connections are open; the server is closing |
| 505 | another version of HTTP |

It speaks HTTP/1.1 and 1.0, keeps the connection open between requests, and does
not follow a request it refused with another from the same connection. It is
written here: what it has to understand is small, and what it refuses has to be
ours to decide. `mio`, which `crossterm` already brings, only says which of the
sockets has something (2026-12-28; until then, each connection had a thread).

**100,000 connections** (2026-12-28; it was 256, with no reason written down), or
as many as the process may have descriptors for, less 256 for the rest of the
program: the server raises the process's own limit up to what the administrator
allows. A connection that asks for nothing costs less than a KiB and no thread. What
the clients send is asked of the memory guard: a body of more than 64 KiB always,
and anything once 16 MiB are on their way. The number does not bound how long a
client waits: the program answers one request at a time.

### D-23 — What is an error

Outside the program, a soft `##Network`, a value. A mistake of the program, an
error: a wrong type is `##Type`; a port, a wait or a status out of range (200 to
599) is `##Range`, and so is a header with a line break in it, which would let
who wrote the text write headers of their own. `Content-Length`,
`Transfer-Encoding` and `Connection` are the server's, and giving one is refused.

**The client that leaves is not an error.** `reply` hands the answer over and does
not wait for it to arrive; there is nothing the program could do.

**Every request taken has to be answered.** One that is not waits, and so does its
client. When the server closes —`close`, or the end of the program— what was
answered finishes going out, for a second at most, and the rest get a 503.

## 4. `net::request`

```text
<# std/net => net

r = net::request("PUT", url, [("Content-Type", "application/json")], text, 5)
? r$! { >> "no answer: " r ¶ }
_{ >> r.status " " r.headers["content-type"] ¶ r.body ¶ }
```

`request(method, url[, headers[, body[, seconds]]])` gives `#(status, headers, body)`, and
`request_bytes` is the same with bytes both ways.

### D-24 — What it gives, and when it fails

- **Any answer is an answer**, whatever its status: a 404 has a body. A soft
  `##Network` means that nobody answered.
- `headers` and `body` are as in § 3: names in lower case, and a body that is not
  UTF-8 is a `##IO` in its place, with `request_bytes` for the ones that are not text.
- It follows redirections, as `net::get` does, and the limit of time is the same.
- `GET` and `HEAD` carry no body: a browser refuses to send it, and so do all.
- In a browser, a page only sees the headers the service lets it see (CORS).

`net::get`, `post`, `post_json` and `head` do not change: a 2xx or a failure, which
is what a program that only wants the body needs.

## 5. How it is held

- `zymbol-cli/tests/cli_web.rs`: a client of sockets against a service in each
  engine — every row of § 3's tables, what is refused, two requests on a
  connection, a body in pieces, an answer that goes out though the program ended.
- `corpus/stdlib/stdlib_web.zy`, a service that starts its own client with
  `std/proc`; ZyDDT, a cell for each soft error and each refusal.
- `cli_net_request.rs` and `web/tests/test_net.mjs`: `net::request` against the same
  answers in the four engines.
