# Memory limits — a program must not take its host down

> **Status: decided and built on 2026-12-15 (D-35), in v0.0.12.** The author asked
> what happens when a Zymbol program runs out of memory, chose a limit read live
> from the system over a fixed number, made the reserve and the swap the
> administrator's decision, and asked for a `std/mem` module so a program can
> decide what to do itself, and ruled it critical: it goes in v0.0.12, outside
> the version's theme (D-04), because one probe rebooted a machine.

## 1. What happened

Four programs, run on 2026-12-15 in both Rust engines. On the x86 development
machine each ran under `ulimit -v 2 GiB`; on a Raspberry Pi 4 (7.6 GiB of RAM,
2 GiB of swap, `vm.overcommit_memory = 0`) with no limit at all.

| Probe | Capped at 2 GiB | Uncapped, on the Pi |
|---|---|---|
| p1: `"x" $* 100000000000` | abort, exit 134 | abort, exit 134 |
| p2: `s = s $* 2` in `@ { }` | abort, exit 134 | killed by the kernel (137) after 30 s, with 149 MiB of RAM and 15 MiB of swap left |
| p3: `arr = arr$+ i` in `@ { }` | abort, exit 134 | **the machine rebooted** within two minutes, its swap at 0 |
| p5: `a = [a, a, a, a]` in `@ { }` | abort, exit 134 | not reached: the Pi was rebooting |

```zymbol
arr = []
i = 0
!? { @ { arr = arr$+ i
          i = i + 1 } } :! { >> "caught at " i ": " _err ¶ }
>> "after" ¶
```

What a failed allocation is **not**, in Rust: a hole. The allocation that fails
aborts the process; nothing writes past a buffer, nothing reads a null pointer.
What it **is**: an abort with Rust's words (`memory allocation of N bytes
failed`), that `!?` cannot catch, that runs no `:>`, and that leaves a core
dump. And when nothing caps the process, the system pays first: the program
grows into all the RAM and all the swap of the machine before anything stops
it, and on the Pi what stopped it was a reboot.

Two things were already right. The **stack** has had a limit since D7
(GLB-133): 10 000 active calls, then a `##Depth` that `!?` catches. And
**ranges are not values**: `a = 1..100000000000` is a semantic error, so no
range is ever materialized.

## 2. Why the limit is read, not written

A number written in a configuration — or computed once at start — is a guess:
the memory a program may use depends on what else runs on the machine at that
moment, and on what the system lets a process see. Measured the same day:

| Signal | x86, Debian desktop | Raspberry Pi kernel |
|---|---|---|
| `MemAvailable` | yes | yes |
| Pressure stall information (`/proc/pressure/memory`) | yes | **no**, not built in |
| cgroup v2 memory limit | yes (no limit set) | **no**, controller off |

Windows has no overcommit: its wall is the commit charge, not the free RAM. A
container's wall is its cgroup, not the machine's RAM. So the program reads
the system **while it grows**, and stops before the system is left with less
than a reserve.

## 3. The decisions

### M-1 — What is watched

The memory the system can still give, read live:

- **Linux**: `MemAvailable` from `/proc/meminfo`, plus — when the swap counts
  (M-4) — the free swap **on disk**, from `/proc/swaps`. A `/dev/zram*` device
  is not counted: zram is compressed RAM, and what it holds comes out of the
  same `MemAvailable` already counted. Counting it on the Raspberry Pi, whose
  only swap is zram, let a program take the system down to 31 MiB of RAM while
  the guard still saw 700 MiB free (2026-12-15); with zram excluded, `swap =
  true` there is the same as `false`, and says so by changing nothing.
  **When the swap does not count, what the system is paying with it is taken
  out.** Under pressure the kernel keeps `MemAvailable` up by writing the
  coldest pages of the whole machine to disk, so it stops falling well above
  zero — between 500 MiB and 1.4 GiB on one 15 GiB machine, from one hour to
  the next — and a reserve under where it stops is never reached: with the
  reserve at 0 a program took 6 GiB of disk swap and was still growing when a
  watchdog killed it (2026-12-16). Every reading therefore also reads how much
  swap on disk the *system* has in use, and the growth of it in the current
  spell is taken out of `MemAvailable`; a spell ends after a minute without
  growth. The swap of the whole system and not the program's own (`VmSwap`):
  the pages the kernel writes out are the coldest anywhere — beside an idle
  program holding 6 GiB it wrote out 4.8 GiB of *that* program's, and in
  another run neither's, only the desktop's — so the program's own count would
  have seen nothing, and the idle one would have been stopped in its place. A
  minute and not less because the kernel writes in batches, about 100 MiB at a
  time, as far apart as the growth is slow: with a window of two seconds the
  tree-walker, which grows slower than the VM, was reset between batches and
  pushed 2.9 GiB into the swap unstopped.
  The process's **own** wall (M-3) is the tightest of the cgroup v2 limits on
  the way up from its group — `memory.max − (memory.current − inactive_file)`,
  since the kernel reclaims inactive page cache before it kills anything —
  the **clean** part of it: a page written and not yet on disk (`file_dirty`,
  `file_writeback`) is inactive cache too, and cannot be reclaimed until the
  disk has it. A file of 256 MiB written and read straight back was all dirty;
  counted as room, the program grew into it and the kernel killed it, on
  GitHub's runners, in every sample (GLB-159). The credit is also never more
  than what `memory.current` holds besides the program's own resident memory —
  and
  of `ulimit -v` and `ulimit -d` (`RLIMIT_AS` against `VmSize`, `RLIMIT_DATA`
  against `VmData`). cgroup v1 is not read.
- **Windows**: `GlobalMemoryStatusEx` — the available physical memory, never
  more than the commit still available (`ullAvailPageFile`), which is the real
  wall; with the swap counted, the commit alone. A Job Object's per-process
  limit, when one is set, is the process's own wall, against its own commit.
- **macOS**: `kern.memorystatus_level` (the percentage of memory the kernel
  considers available) times `hw.memsize`; with the swap counted, plus the free
  part of `vm.swapusage`; with it not counted, less the swap the system pays in
  the current spell, as on Linux. macOS keeps that level up by compressing
  pages and growing a swap that has no cap: on GitHub's runners it never fell
  under a third of the memory while a program pushed 21.8 GB into the swap
  (GLB-160, 2026-12-18). And the kernel's own word is read too,
  `kern.memorystatus_vm_pressure_level`: a warning raises `##Memory`, critical
  pressure stops the program — jetsam killed programs with the level still
  high, when pages of text that compress well had filled the compressor. The
  author's option C of GLB-160. And that compressor is read as well: XNU counts
  it exhausted, and kills the process with the most memory compressed, once it
  holds 98 % of the pages it may (`vm.compressor_segment_pages_compressed`
  against 98 % of `vm.compressor_segment_pages_compressed_limit`, times
  `hw.pagesize`). On GitHub's runners the last readings before such a kill
  were 44 855 and 44 703 MiB of a limit of 45 806, with the level at 76 % and
  no pressure reported (2026-12-18). Its room is a wall of its own (M-3).
- Anywhere else, or if the reading fails: nothing is watched, `std/mem` raises
  `##IO`, and the program runs as before.

### M-2 — When it is read

**In the allocator, not in a thread.** A thread that looks every few
milliseconds arrives late: p1 asked for 100 GB in one request, and p3 went from
1 GiB to 2 GiB in one reallocation. Every thread counts the bytes it asks for;
every **16 MiB** of requests, and before any single request of 16 MiB or more,
the system is read again. A reading costs some microseconds; once per 16 MiB it
is lost in the noise of the allocations themselves. The count of bytes is the
one `zymbol run --count` already kept, in the same thread-local block, and the
reading is out of line: measured with callgrind on `zyquality/bench/`, the
allocator's part costs +0.5 % of the tree-walker's instructions and nothing
measurable in the VM's.

The reading must not allocate — it runs inside the allocator. It reads into a
buffer on the stack, through the operating system directly (`open`/`read` on
Unix, the Win32 call on Windows), with paths prepared once at start.

### M-3 — What happens, and when

Two lines, as D7 has a counter and a stack behind it:

| Line | Crossed when the system would be left with | What happens |
|---|---|---|
| soft | less than the **reserve** | the request is granted; the engine raises `##Memory` at the next call or turn of a loop, and `!?` catches it like any other error |
| hard | less than **half the reserve** | the request is refused: the process prints `error: out of memory: … — stopped` and exits with status 1 |

**With the swap counted** (M-4), the system's count includes the free swap,
and a third line watches the RAM alone: when it would fall under **half the
reserve**, a `##Memory` — never a stop, since the swap does count. The kernel
writes pages out more slowly than a program grows: on GitHub's runners (3 GiB
of swap on disk) the RAM fell to 50–150 MiB before the swap took any of it, and
on a Raspberry Pi with 4 GiB of swap on its card to 19–27 MiB; with this line
the same probes were caught with 375–423 MiB of RAM left (2026-12-18, the
author's option B).

**Where the system reports its own pressure** (macOS), a warning raises
`##Memory` whatever the count says, and critical pressure stops the program.

**Where the system caps its memory compressor** (macOS), the room the
compressor has left is a wall with the system's own band: under the reserve a
`##Memory`, under half of it the program stops. It is not the same count as
what is available: pages that compress well — a text of one letter, a buffer of
zeros — fill the compressor while the RAM looks three-quarters free, and the
kernel kills on it. `mem::available()` is never more than that room.

A limit set on **this process alone** — `max` (M-4), a cgroup, `ulimit`, a
Windows job — is a second wall with a band of its own: hard when less than
two readings' worth (32 MiB, never more than a quarter of the limit) would be
left, soft when less than an eighth of it over that margin would be — but never
a soft band narrower than four readings, nor wider than half the limit. The
margin is not optional (2026-12-17): it was 0, hard only when a request alone
would pass the wall, and inside a cgroup of 1 GiB small requests reached
`memory.max` between two readings — the guard reads every 16 MiB asked for,
and the kernel does not wait for the next one — and the kernel killed the
program with no message; the desktop said "an application was forcibly
stopped". The same code with only the margin added stopped cleanly instead,
four runs of four. Two readings, because what a program
occupies grows faster than what it asks for when its blocks are small: the
allocator rounds each up. And four readings of soft band, because one request
can be a large one, read when it is made: under `--max-memory 256MiB` the band
over the margin was 32 MiB, and cutting a text into lines asked for the 32 MiB
of its array of parts at once and jumped it into the hard line. Measuring it
against the system's reserve would stop every program at once under
`ulimit -v 2G` on a machine whose reserve is 1.5 GiB. The worse of the two
walls decides.

**A cgroup is the program's box, not the host.** It used to be read as the
system's wall, with the reserve taken out of it: inside `MemoryMax=256M` the
reserve's floor of 256 MiB left the program nothing, and an array was stopped
at 262 145 elements (2026-12-15). The reserve protects the host; inside a
cgroup the kernel already does, killing inside the group and never outside it.
So the cgroup is the program's own wall, and the reserve is measured against
the machine. The band's floor of two readings came out of the same
measurement: at `MemoryMax=128M` an eighth is 16 MiB, one reading's worth, and
blocks of 15 MiB jumped it into the hard line.

**A large request foresees the next one.** A collection or a text that grows
doubles its block — 1 GiB, then 2, then 4 — so one request jumps the whole band
between the lines, and waiting for it to cross the soft line meant meeting the
hard one (measured: `s = s $* 2` and `arr = arr$+ i` both did). A request of
16 MiB or more is taken for what it nearly always is, one step of a growth:
when **twice** it would not fit, the `##Memory` is raised now, with this step
granted and room left to catch it. Its message names that growth, not what
is left now — which is still over the line, and once read as a contradiction
(*"the system has 10 MiB left, under the reserve of 0 B"*):

```
##Memory(out of memory: the next step, 32 MiB more, would leave the system 0 B, under the reserve of 0 B)
```

**Where it is raised.** At a call and at a jump back to the top of a loop —
where `##Depth` is checked too, and where a program can go on growing without
end. Checking before every instruction of the VM cost 4–6 % of the instructions
of `zyquality/bench/` (callgrind); at calls and loop turns the cost is inside
the noise. And **inside one operation that builds many values from one
input**, every 1024 of them (`zymbol_common::memory::within`): `$/` and its
fused forms in the VM, and `io::read_lines`. Such an operation makes no call
and no loop turn until it ends, so a pending `##Memory` was never raised in
it: 256 MiB of text cut into seven million lines crossed the soft line and went
on to the hard one (2026-12-17). Now it gives up, drops what it built, and the
`##Memory` is caught.

Between the two there is room for a `:!` block to run — to print, to free, to
wait, to stop something else — and the reading is live, so after a `@~ 5000`
the next request sees what was freed meanwhile.

A growth whose size the engine knows in advance is checked **before** it is
made, and a growth that would cross the soft line raises `##Memory` without
allocating: `$*`, whose count can ask for any size at all (p1), and
`io::read` and `io::read_bytes`, which ask for a whole file at once — a file of
4 GiB under a limit of 1 GiB stopped with status 1 inside `!?` until they did
(2026-12-17). A file larger than the memory is read **by parts**
(`io::read_lines`, `io::read_bytes_at`, D-36): what one call holds is bounded by
its count. Every other
growth — a text that doubles (p2), a collection by `$+` (p3), many small values
(p5) — is met by the allocator, foreseeing the next doubling. The hard line is
left for what nobody can see coming: one instruction that grows past the wall by
itself, as the output of a `<\ \>` that never ends, or a native library.

**Several programs at once share nothing but the kernel.** Each reads the
same `MemAvailable` and the same swap, which already count what every other
process — Zymbol or not — has taken; sixteen programs growing together were
each stopped with the system 1.5 GiB above the reserve's line, and the same
sixteen pushed nothing into the swap. What one cannot see is another's
*next* step: eight programs doubling at the same moment each foresaw its own
doubling, were each granted it, and together took the system to 417–667 MiB
and 3.7–4.8 GiB of swap before the readings after caught up — every one of
them still ended in a caught `##Memory` (§ 4).

The soft line is crossed **whoever took the memory**: when another process
leaves the system without its reserve, the Zymbol program is stopped too.
Protecting the host is the point, and the program cannot know whether the other
process will give the memory back. The message says how much the system has
left and what the reserve is, so it does not read as the program's fault.

### M-4 — Who decides the numbers

**The administrator.** Defaults, then a file, then the user, each layer only
able to **tighten** what an administrator's file set:

```toml
# Linux and macOS: /etc/zymbol/zymbol.toml
# Windows:         %ProgramData%\Zymbol\zymbol.toml
[memory]
reserve     = "10%"      # of the RAM, or a size: "800MiB"
reserve_min = "256MiB"   # the reserve is never less than this
swap        = false      # true: free swap counts as available memory
max         = "4GiB"     # optional: no program may use more than this
```

| Layer | Where | May |
|---|---|---|
| defaults | built in | — reserve = max(256 MiB, 10 % of the RAM), no swap, no `max` |
| administrator | the file above | set anything |
| user | `~/.config/zymbol/zymbol.toml` (`$XDG_CONFIG_HOME`), `%APPDATA%\Zymbol\zymbol.toml` | set anything when there is no administrator's file; otherwise only tighten |
| environment | `ZYMBOL_MEMORY_RESERVE`, `ZYMBOL_MEMORY_RESERVE_MIN`, `ZYMBOL_MEMORY_SWAP`, `ZYMBOL_MEMORY_MAX` | the same as the user |
| command line | `zymbol run --max-memory SIZE` | the same as the user |

Tighter means: a larger reserve, a smaller `max`, the swap not counted. A
looser value under an administrator's file is not an error: it is ignored, and
the program runs with the administrator's value. A file that cannot be read
as this table says — an unknown key, a size with no unit Zymbol knows — stops
`zymbol` before anything runs, with status 2: a limit nobody can read is not a
limit.

What a file cannot do is bind a user who builds their own `zymbol`. The wall an
administrator controls is the cgroup (`MemoryMax=` in systemd, `--memory` in
Docker, a Job Object on Windows), and M-1 reads it: a Zymbol program inside one
stops with its own error before the kernel kills it.

**What a command run by the program inherits.** A command run with `<\ … \>`
is another process. It inherits `ulimit` and the cgroup, as every child does —
measured: `ulimit -v` inside it answers the parent's, and it runs in the
parent's scope — but not the reserve, `max` or `--max-memory`, which are this
process's own reading of the system. A command that grows without end meets
the kernel, not `##Memory`. A program that launches something heavy can ask
`m::available()` first, or run it under `ulimit -v`.

Sizes are written as a number of bytes or with `KiB`, `MiB`, `GiB` or `TiB`;
the reserve also as a percentage of the RAM.

### M-5 — `std/mem`

Four functions, every one in bytes, every one reading live:

| Function | Gives |
|---|---|
| `m::available()` | what the system can still give this program, counted as M-1 counts it — RAM, the swap on disk if it counts (and, if it does not, less what the system is paying with it), and the tightest of the cgroup, `ulimit` and `max` |
| `m::reserve()` | the reserve in force |
| `m::used()` | what this program occupies, as the system sees it (its resident set) |
| `m::total()` | the memory there is: the RAM (plus the swap on disk if it counts), never more than a cgroup's limit, `ulimit` or `max` |

`<\ "free -m" \>` does not replace it: `free` does not exist on Windows, and
its numbers know nothing of the reserve or of the swap the administrator
counted — a program that parsed them would decide with other numbers than the
ones it is stopped by.

Reading `std/mem` is an **effect**, `mem`, as `time` and `random` are: two runs
give two answers. `zymbol check --effects` lists it, `--deny mem` refuses it.
`##Memory` itself is no effect: any program can meet it.

In the browser, a page cannot read the system's memory
(`performance.memory` is Chrome's only, and deprecated), so the two web engines
raise `##IO` from every `std/mem` function. A JavaScript `RangeError` for a
text or a collection longer than the engine allows is reported as `##Memory`;
the browser protects the host by closing the tab.

```zymbol
<# std/mem => m

listo = #0
intentos = 0
@ listo == #0 && intentos < 3 {
    !? {
        resultado = procesar(datos)
        listo = #1
    } :! ##Memory {
        >> "sin memoria: " _err ¶
        >> "disponible " m::available() " · reserva " m::reserve() ¶
        <\ "pkill -f cache_temporal" \>
        @~ 5000
        intentos = intentos + 1
    }
}
```

## 4. What it does not cover

- **The hard line loses output.** The process exits from inside the
  allocator; what `>>` had not yet flushed is lost, as it is today in an abort.
  Flushing from there is not safe: the request may come from inside a write to
  the output, whose buffer is then already taken.
- **A command run with `<\ … \>`** is watched by `ulimit` and the cgroup it
  inherits, not by this guard (M-4).
- **Unbounded growth the engine cannot see in advance** (M-3) reaches the hard
  line, not `##Memory`: it stops cleanly, but it cannot be caught.
- **An operation that builds many values looks for a pending `##Memory` only
  where it was taught to** (M-3): `$/`, its fused forms and `io::read_lines`.
  Another one that builds a large collection from one input in a single step —
  `json::decode` of a huge text, a sort, a dictionary built at once — has not
  been audited, and may still meet the hard line instead; the way to cover it
  is the same one line in its loop.
- **cgroup v1** limits are not read.
- **A cgroup or a `max` smaller than 192 MiB** has a soft band narrower than
  four readings, and one smaller than 128 MiB narrower than two — what a thread
  may take between two readings: a growth can meet the hard line there instead
  of `##Memory`.
- **A growth slower than about 100 MiB of swap a minute** is not caught by
  the swap it costs (M-1): its spells end between the kernel's batches. Such a
  growth takes hours to fill a swap, and what ends it is the kernel's OOM
  killer, which kills the largest process — the one growing.
- **Several programs doubling at the same moment** each foresee only their
  own next step (M-3). Eight copies of `s = s $* 2` started together took a
  15 GiB machine to 417 MiB available and 4.8 GiB of swap; all eight were
  caught. On a Raspberry Pi, under the defaults, they took it to 33 MiB
  before a watchdog killed them (2026-12-16). A ledger shared between
  programs, in which each announced its next step, was built and measured
  that day and **ruled out by the author**: a file every program writes is a
  risk opened, not a control. The control stays in the configuration — a
  reserve the administrator raises on a machine that runs many programs at
  once — and in the guard; past them, the operating system does the rest.
- **With the reserve at 0** there is no band between the two lines, and a
  growth the engine does not foresee stops at the hard line (status 1) rather
  than in a `##Memory`: an administrator who sets it has asked for exactly
  that.
- **Windows** was run on GitHub's runners on 2026-12-18 and held everywhere,
  its Job Object included. It does not take out the swap the system pays: its
  wall is the commit charge, and there it was never needed.
- **macOS** did not hold on those runners (GLB-160): the reading of option C
  above is the answer, and is checked on the same runners. After option C the
  pressure warning caught the probes whose pages do not compress; the one of
  one-letter blocks was still killed, for the compressor's room, which is now
  read too. With it, on 2026-12-19, every macOS group held and the system
  killed no process: the probes were caught with 676–709 MiB of the
  compressor's room left, and with a reserve of 0 the guard stopped the
  program itself at the wall.

Corrected alongside: a value nested millions of levels deep —
`a = [a]` ten million times — overflowed the stack when it was released, in
both engines, with no memory pressure at all. It was GLB-154, and is
corrected: the contents of a collection release without recursion
(`zymbol_common::nest`). The executables `zymbol build` writes install the
guard since the same day (`zymbol_host::memory::Guarded`).

## 5. How it is held

- Unit tests in `zymbol-common` for the two lines, against a reading the test
  supplies, and for the layers of M-4.
- Unit tests in `zymbol-host` for reading `/proc/swaps` without zram and for a
  spell of swap growth (counted across batches, given back when pages return,
  over after a minute), and in
  `zymbol-common` for the band of a small wall and the message of a foreseen
  growth.
- `zymbol-cli/tests/cli_memory.rs` (11 tests): under `--max-memory 256MiB`, p1,
  p2, p3 and p5 end in a `##Memory` that `!?` catches, in both engines, and the
  program goes on; a command whose output passes the limit stops with Zymbol's
  words and status 1; a configuration nobody can read stops with status 2;
  `std/mem` reads the numbers in force.
- The corpus: `errors/catchable/memory_family.zy` — `:! ##Memory` is a family of
  its own, in all four engines; `stdlib/stdlib_mem.zy` — the four numbers, in
  the Rust engines, the browser's excused with this document as the reason.
- The probes of § 1, uncapped, on the Raspberry Pi — and on a workstation only
  at the author's request and beside a watchdog that kills the probes first. On 2026-12-15 they were run there against every setting that could
  weaken the guard: the defaults, `--max-memory` larger than the RAM, `ulimit -v`
  and `-d`, `swap = true` over zram, a reserve of 16 MiB, a reserve of 0, a
  reserve of 0 with the swap counted, four processes at once and two with no
  reserve. Every run ended in a caught `##Memory` or a clean stop; the Pi was
  never restarted.
- On 2026-12-16, at the author's request, on the workstation itself (15 GiB of
  RAM, 16 GiB of swap on an NVMe disk), with the probes and a watchdog that
  killed them if the system fell under 150 MiB available for 3 s or 512 MiB of
  free swap — a line in its log meaning the guard had failed. The defaults,
  both engines, the swap counted, a reserve of 0, `--max-memory 40GiB`, 8 and
  16 programs at once, a nesting of ten million levels: the kernel killed
  nothing and the machine was never restarted, but the watchdog fired in every
  run with the reserve at 0, which is how the swap the system pays (M-1) was
  found. With it, every run ends in a caught `##Memory` or a clean stop, the
  watchdog never fires, and the reserve-0 runs push 0.8–2.2 GiB into the swap
  where they pushed it all. Two controls were added: an idle program of 6 GiB
  beside a growing one (whose pages the kernel writes out), and eight
  programs doubling at once (§ 4). The probes, the watchdog and the runner are
  kept in `zyquality/stress/`, outside the gate and refused without
  `ZYQ_STRESS=yes`.
- Inside `systemd-run --user --scope -p MemoryMax=…` (96, 128, 256, 300 and
  512 MiB), which is safe on any machine because the cgroup is the cap:
  `arr$+` and blocks of 15 MiB end in a caught `##Memory` in both engines.
- On 2026-12-17, files of 64 MiB to 4 GiB, read whole, cut into lines and read
  as bytes, in cgroups of 1 and 3 GiB, under `--max-memory 1GiB` and against
  the system's wall: before, a whole read stopped with status 1 inside `!?`,
  and cutting lines inside a cgroup ended in the kernel's SIGKILL; after, every
  run ends in a caught `##Memory`, in both engines, and the kernel kills
  nothing. The same day the cursor of D-36 summed a column of a 4 GiB CSV inside
  a cgroup of 256 MiB with a peak of 11 MiB, in both engines, as Python summed
  it. The battery's groups `files` and `cgroup` (`zyquality/stress/`) keep those
  cases; `stdlib/stdlib_io_parts.zy` and `errors/runtime/io_parts_out_of_range.zy`
  hold the cursor in all four engines.
