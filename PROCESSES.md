# Processes — starting another program and talking to it

> **Status: phase 1 built on 2026-12-25, for v0.0.13; phase 2, the terminal, is
> not.** Written 2026-12-07 for DIS-ZYE-005 as a proposal. The author took option
> A in all eight decisions, P-1 … P-8, on 2026-12-08 (§ 6). What the building
> had to settle is in § 7.

## 1. What is missing

Zymbol can start another program in exactly two ways, and both run it **to the
end**:

| Form | Runs | Gives back | Effect (`--deny`) |
|---|---|---|---|
| `<\ cmd \>` | a system command, through the shell | its whole output, once it has exited | `shell` |
| `</ app.zy />` | a Zymbol program | what it printed, once it has exited | `sub` |

Neither lets the program **talk to** what it started while it runs, and neither
gives it a terminal. Three things need exactly that, and all three are written
today in another language or not at all:

1. **The terminal tests.** `ZyEdit/hypotheses/keys/check.py` and
   `cursor/check.py`, and `zyquality/tui/`'s pty driver. Each one starts a
   Zymbol program on a pseudo-terminal, gives the terminal a size, writes a key,
   waits a bounded time for what the program draws, and writes the next key.
   They are Python because nothing in Zymbol can do any of the four
   (DIS-ZYE-005; GAP-GOL-009 said the same in 2026-09 and was closed by
   `--keys`, which by design does not touch the real terminal path).
2. **ZyEdit's stage 4: a client of `zymbol lsp`.** It needs a process that stays
   alive, a stdin to write requests to and a stdout to read answers from, with a
   time limit. It does not need a terminal.
3. **ZyEdit's stage 5: a terminal panel.** It needs a shell on a pseudo-terminal,
   resized when the panel is, fed the user's keys and read without freezing the
   editor.

The capability is the same in all three. Only the terminal is optional.

## 2. Constraints that are already decided

These are not choices this document gets to make. They come from premises and
from earlier decisions, and a proposal that breaks one is refused
(`HOW_TO_CHANGE_ZYMBOL.md`).

- **One thread, no callbacks.** A Zymbol program runs one statement after
  another. `<<|?` already shows how it waits for something without blocking:
  it asks, and gets "nothing yet" back at once. A process has to be asked the
  same way, not given a handler.
- **Bounded waits.** Nothing that waits for another program may wait forever
  unless asked to, because `--timeout` is the only other way out and it ends the
  whole run.
- **The effect is visible before anything runs.** `zymbol check --effects`
  lists what a program can reach, and `--deny` refuses it before the first
  statement (G1). A process is an effect in the same sense.
- **Bytes are a String of `Char` `0x00`–`0xFF`** (D-22). Text is whatever
  `tx::from_utf8` makes of them (D-29). What comes out of a terminal is bytes,
  and a read can stop in the middle of a UTF-8 sequence. It cannot be handed over
  as text without deciding what happens to the half character.
- **Errors are soft where the cause is outside the program.** A process that
  cannot be started, or one that has already exited, is a `##IO` the program can
  test with `$!`, as `io::read` and `net::get` are.
- **The browser has no processes.** The playground cannot start one. A module
  it cannot have is refused there, as `std/db` is.

## 3. The decisions

### P-1 — A symbol or a module?

The rubric the author confirmed in v0.0.7 decides most of it. A flow of the
running process itself, anonymous and ambient, is a symbol: `>>`, `<<`, `<<|`,
`><`, `<\ \>`. A named operation on an addressed resource, with arguments and a
value back, is a module: `io::read(path)`, `net::get(url)`, `db::query(name, sql)`.

A child process is addressed: it has a command, arguments, a name the program
gives it, and several operations (start, write, read, wait, end). That is
`std/db`'s shape, not `<<`'s.

| | Example | For | Against |
|---|---|---|---|
| **A — module `std/proc`** *(recommended)* | `p::start("lsp", "zymbol", ["lsp"])` | the rubric; five or six functions are a module, not a mark; `std/db` already solved the handle (P-2) | none known |
| B — symbols | `<\| "zymbol lsp" \|>` and friends | — | needs four or five new marks for one capability (SYMBOLS.md § 17, rules 1 and 5), and named arguments do not fit a mark |
| C — nothing | — | no new surface | the tests stay in Python, and stages 4 and 5 of ZyEdit cannot be written |

### P-2 — What a process is, as a value

`std/db` has no connection value. The **name is the handle**: a `String` the
program chooses at `connect`, and every other call takes that name
(`DESIGN_STD_DB.md` § 2). The same model fits here, and it is the only one that
needs no new type.

| | Example | For | Against |
|---|---|---|---|
| **A — a name the program chooses** *(recommended)* | `p::start("sh", "bash", [])` … `p::write("sh", "ls¶")` | as `std/db`; no new type; a name reads well in a log or an error (`process 'sh' has exited`) | two parts of a program can pick the same name, and that has to be an error (`##IO`, `process 'sh' is already running`) |
| B — an Int handle, as a file descriptor | `h = p::start("bash", [])` | nothing to choose | an Int is also a number: `h + 1` is a valid handle to nothing |
| C — a new type `##Proc` | `h#?` is `##Proc` | the clearest value | a new type for one module, in every engine, in `#?`, in the formatter, in the messages |

### P-3 — How a program reads without freezing

| | Example | For | Against |
|---|---|---|---|
| **A — a read with a time limit, `""` when nothing came** *(recommended)* | `out = p::read("lsp", 200)` | the `<<\|?` model: ask and get an answer; `0` polls, a number waits at most that long | "nothing yet" and "the process exited" must be told apart: `p::alive(name)` or `p::wait` |
| B — read blocks until something comes | `out = p::read("lsp")` | the simplest call | a program that waits for an answer that never comes waits forever, which § 2 forbids |
| C — a soft error on timeout | `out$!` is `##Timeout` | the error says why | a timeout is not a failure here: a terminal that has drawn everything is silent, and a loop that polls would test `$!` on every turn |

With A, ZyEdit's main loop stays a single loop. It polls the keyboard with
`<<|?` and the process with `p::read(name, 0)`, and redraws when either gave
something. No concurrency is added to the language.

### P-4 — Bytes or text

| | For | Against |
|---|---|---|
| **A — bytes, as `io::read_bytes`** *(recommended)* | a read can end in the middle of a character, and bytes are exact; the program joins them and calls `tx::from_utf8` when it has a whole line or a whole message | one more step for the common case |
| B — text, with a half character kept back until the next read | the common case reads well | the module decides what to do with what is not UTF-8, which D-29 decided belongs to `tx::from_utf8` |
| C — both, `read` and `read_bytes` | each caller picks | two forms of one thing; the text one still needs B's rule |

### P-5 — Which effect it is

| | For | Against |
|---|---|---|
| **A — `shell`** *(recommended)* | starting a process is what `<\ \>` already does; a user who runs with `--deny shell` expects nothing external to run, and a new effect would let `std/proc` through that refusal | `--effects` cannot tell the two forms apart (the `file:line` it prints does) |
| B — a new effect `proc` | each form has its own name | `--deny shell` stops meaning "runs no other program", which is what it has meant since G1 |

### P-6 — The terminal, and where

The pseudo-terminal is what the tests and stage 5 need, and stage 4 does not.
It is also the part that differs by platform (Unix `openpty`, Windows ConPTY).

| | For | Against |
|---|---|---|
| **A — two phases: pipes first, terminal second** *(recommended)* | phase 1 (`start`, `write`, `read`, `close_input`, `wait`, `stop`) is the same everywhere and unblocks stage 4; phase 2 adds `p::start_tty(name, cmd, args, rows, cols)` and `p::resize(name, rows, cols)`, and unblocks the tests and stage 5 | the tests wait for phase 2 |
| B — both at once | one release | the ConPTY half delays the half that is portable |
| C — terminal on Unix only | the tests run on Linux | Windows is a supported platform (the `.msi`), and a module that half works there is a trap |

### P-7 — When a process ends

| | For | Against |
|---|---|---|
| **A — with the program, always** *(recommended)* | what `--timeout` already does for `<\ \>` (G3); nothing outlives the run by accident; `p::stop(name)` ends one earlier, and `p::wait(name, ms)` gives its exit status | a program cannot leave a daemon running behind it, and it should not be able to without saying so |
| B — left running unless stopped | a launcher could be written | the first program that forgets `stop` leaves processes behind |

### P-8 — What the process writes to its error output

Added 2026-12-08, on reading P-1 … P-7 against stage 4: none of them says what
becomes of the child's stderr, and `zymbol lsp` writes its log there. Every
default that asks nothing of the program breaks one of the three uses:

| | Example | For | Against |
|---|---|---|---|
| **A — a third stream, read like the first** *(recommended)* | `log = p::read_err("lsp", 0)` | nothing is lost and nothing is mixed; the program reads it when it wants to, or never | one more function |
| B — inherited | the child writes to the program's own terminal | nothing to build | inside `>>\|` it draws over the screen |
| C — merged into stdout | `p::read` returns both | one stream | the LSP's framed answers are corrupted by its log |
| D — discarded | — | nothing to build | a failing child cannot say why |

With A the host reads the error output into a buffer of its own, so a child
that writes a lot of it never stops on a full pipe whether the program reads it
or not.

## 4. What phase 1 looks like

ZyEdit's stage 4 asks `zymbol lsp` for one thing. A message of the protocol is a
header with its length, an empty line and the body; this reads until a body is
there, and gives up when the process closes its output or 50 reads bring
nothing more:

```text
<# std/proc => p
<# std/text => tx

r = p::start("lsp", "zymbol", ["lsp"])
? r$! { >> "cannot start zymbol lsp: " r ¶ }

body = "\{\"jsonrpc\":\"2.0\",\"id\":1,\"method\":\"initialize\",\"params\":\{\"capabilities\":\{\}\}\}"
size = body$#
p::write("lsp", "Content-Length: {size}\r\n\r\n{body}")
answer = ""
@ _tries:1..50 {
    part = p::read("lsp", 100)
    ? part$! { @! }
    answer = answer part
    ? answer$? "\r\n\r\n\{" { @! }
}
>> tx::from_utf8(answer) ¶
p::stop("lsp")
```

The functions of phase 1:

| Function | Returns | Soft error |
|---|---|---|
| `start(name, cmd, args)` | `Unit` | `##IO`: cannot start, or `name` is taken |
| `write(name, bytes)` | `Unit` | `##IO`: not running, or its input is closed |
| `read(name, ms)` | bytes, `""` if nothing came within `ms` | `##IO`: not running and nothing left to read |
| `read_err(name, ms)` | the same, from its error output (P-8) | the same |
| `close_input(name)` | `Unit` | `##IO`: not running |
| `wait(name, ms)` | its exit status, or `##_` if still running after `ms` | `##IO`: unknown name |
| `stop(name)` | `Unit`, and the name is free again | `##IO`: unknown name |

**Nothing waits on the child.** § 2 bounds every wait, and that holds for
writing too: a child that does not read its input fills the pipe, and a
`p::write` that waited for room would wait forever. The host queues what is
written and a thread of its own feeds the pipe; another drains stdout and
stderr into buffers that `read` and `read_err` empty. Those threads are the
host's, as the terminal's reader is: the program still runs one statement
after another, and the language has no threads. A queue that grows without
bound is the cost to measure (§ 5).

## 5. How it would be held

- **Acceptance, phase 2:** `ZyEdit/hypotheses/keys/check.py` rewritten in Zymbol,
  giving the same verdict as the Python one. That is what DIS-ZYE-005 asks for.
- **Acceptance, phase 1:** a corpus program that starts `zymbol` on a
  sub-program, talks to it over pipes, and gets the same output in both Rust
  engines; the browser engines are excused with that reason (`corpus.toml`).
- `zymbol check --effects` reports every `p::start` under the effect P-5
  chooses; a `reject/` case shows `--deny` refusing it before it runs.
- A ZyDDT cell for every soft error in § 4's table.
- `zyquality/cost/`: reading n chunks is linear in n (the joined buffer is the
  obvious place for a quadratic).

## 6. What the author decided

On 2026-12-08 the author took A in all eight decisions:

- a module `std/proc` (P-1);
- a process named by the program, as `std/db` names a connection (P-2);
- a read with a time limit that answers `""` when nothing came (P-3);
- bytes (P-4);
- counted as `shell` (P-5);
- pipes first and the terminal second (P-6);
- ended with the program (P-7);
- the error output as a third stream, `p::read_err` (P-8).

Phase 1 is built in v0.0.13, in the order `HOW_TO_CHANGE_ZYMBOL.md` sets:
the tree-walker first, then the VM; the two browser engines refuse the module
with that reason in `corpus.toml`.

## 7. What building phase 1 settled

On 2026-12-25, each with the option this document's own reasons point to:

- **A process that ended keeps its name until `stop`.** What it left unread and
  its status are still to be asked for; a name freed by itself would lose them.
  `start` on it says so: `… has ended and its name is still taken: proc::stop
  frees it`.
- **A read at the end is a `##IO`, not `""`.** `""` means "nothing yet", so a loop
  that reads until the end needs another answer to stop at.
- **The status of a process ended by a signal** is 128 and the signal's number, as
  a shell gives it: `wait` has one kind of answer.
- **`write` and `close_input` after the end** are `##IO`; closing twice is too.
- **Arguments are not read by a shell.** Who wants one starts it: `p::start("s",
  "sh", ["-c", …])`.
- **A mistake is an error, not a value**: a Char past `0xFF` and a negative wait are
  `##Range`, a wrong type is `##Type`.
- **Ending the program ends the processes** with what they started: at its last
  line, at an error, at `--timeout`, at SIGINT, SIGTERM and SIGHUP. A `kill -9` of
  the program cannot be answered, and leaves them.
- **At most 1024 at once**, a `##IO` past it.
- **On Windows each process is in a job object** (2026-12-26, the first time it
  ran there): the system ends the job with the program, however it ends, "End
  task" included. There are no signals, so a status is always the one the process
  gave: the `sh` of Git, ended by a TERM, gives 3840.
