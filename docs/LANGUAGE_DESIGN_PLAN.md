# Mom — Intelligent Language Design Plan

> The master design document for evolving Mom into the most developer-friendly
> systems language: **Python's learnability, Rust's safety, C's speed, and a
> security model none of them have.**
>
> Grounded in the actual state of this repository (v0.3.0: stage-0 Rust
> toolchain, native C backend with structs/strings/enums, borrow checker,
> channels/actors, self-hosted stage-1 subset). Extends — does not replace —
> `docs/PHASES.md`.

---

## 1. Positioning in one paragraph

Every mainstream language forces a trade. Mom's bet is that the trade is
historical accident, not law: a language can be **easy** (indentation syntax,
full type inference, three-step memory model), **safe** (no GC, yet no
use-after-free, no data races, no nulls), **fast** (native binaries via C/LLVM,
zero hidden allocations), and **secure** (capability-based imports,
deny-by-default I/O, sandboxed build scripts) at the same time — if each pillar
is designed in from day one instead of bolted on.

---

## 2. Where existing languages fail — the gap analysis

| Language | What it got right | The gap Mom exploits |
|---|---|---|
| **Python** | Learnability, readability, REPL | 30–100× slower than native; GIL throttles concurrency; no compile-time safety; deployment needs an interpreter |
| **JavaScript / TS** | Ubiquity, fast iteration | Heavy runtime; `node_modules` supply-chain attacks (event-stream, ua-parser); types erased at runtime |
| **C / C++** | Speed, control | 70% of CVEs in large C/C++ codebases are memory-safety bugs (Microsoft/Chrome data); 40+ years of footgun accumulation |
| **Rust** | Memory safety without GC | Steepest learning curve in industry surveys; lifetimes/`Pin`/async leak complexity; slow compiles; `unsafe` + `build.rs` run arbitrary code at build time |
| **Go** | Fast compiles, easy concurrency | GC pauses + larger RSS; nil pointers kept; error handling boilerplate; weak type expressiveness (no sum types) |
| **Java / C#** | Ecosystem, tooling | JVM/CLR startup + memory floor makes them wrong for CLI, serverless, embedded |
| **Zig** | Simplicity, comptime, C interop | Safety is opt-in at build mode level — UB still reachable in release builds |
| **Swift** | Ergonomics, value types | ARC overhead + retain cycles; ecosystem effectively Apple-gated |

**Cross-cutting gaps no mainstream language has closed:**

1. **Security is not a language feature anywhere.** Every language lets any
   transitive dependency open sockets, read `~/.ssh`, and exfiltrate during
   build or run. Package managers audit *after* the fact.
2. **Error messages assume you already know the language.** Only Rust and Elm
   treat diagnostics as a teaching surface, and neither makes them
   machine-actionable by default.
3. **The learning curve is a cliff, not a ramp.** Rust demands ownership
   mastery before "Hello, world" grows a `String` field. There is no language
   where safety concepts arrive *gradually, only when the code needs them*.
4. **Build-time code execution is unsandboxed everywhere** (`build.rs`,
   `setup.py`, npm postinstall) — the #1 supply-chain attack vector.
5. **Concurrency bugs are still runtime bugs** in Go/Java/Python. Only
   Rust/Pony prove data-race freedom statically, at high ergonomic cost.

---

## 3. The seven design pillars

### Pillar 1 — Progressive disclosure: the language grows with the programmer

Mom is learnable in **levels**, and code at every level is valid, idiomatic,
and fast. No feature at level N requires understanding level N+1.

```
Level 0  — scripts:      fn, let, if, while, for, print        (hour one)
Level 1  — data:         structs, enums, match, Option/Result  (day one)
Level 2  — abstraction:  traits, generics, modules, |>         (week one)
Level 3  — performance:  &T / &mut T borrows, regions          (when profiling says so)
Level 4  — systems:      unsafe, extern c, comptime, no-std    (experts only)
```

**Innovation — value-semantics-by-default with escape analysis:** at Levels
0–2 the programmer never writes a borrow. Parameters are passed by
compiler-chosen mode (borrow if read-only, move if consumed) inferred from
usage — like Swift's calling convention inference, but with the inferred
signature *visible* via `mom explain fn`. Borrows become *explicit* only when
the programmer wants to override the inference or share mutable state. The
existing stage-0 borrow checker (`src/borrow.rs`) already enforces the rules;
this plan adds the inference layer on top so beginners never trip on it.

### Pillar 2 — Memory: regions + ownership, no GC, no ceremony

Already the headline guarantee in `docs/memory.md`; this plan sharpens it:

- **Three allocation domains** (stack / region arenas / global heap) stay.
- **Region blocks** (`region req { ... }`) are the *recommended* answer for
  request/frame/batch lifetimes: O(1) bulk free, zero fragmentation,
  cache-friendly bump allocation. This is Mom's answer to both GC pauses
  *and* Rust lifetime puzzles — most lifetimes collapse into "dies with the
  region."
- **Lifetime inference, never lifetime syntax.** Mom will not add named
  lifetime parameters. Functions whose borrows can't be inferred get a
  compile error with a suggested restructure (return-by-value, region, or
  index). This caps expressiveness deliberately — the 5% of programs that
  need `&'a mut` graphs should use indices/arenas, which is what experienced
  Rust programmers do anyway.
- **Escape analysis promotes heap→stack/region automatically** in the
  MIR pass, so naïve Level-0 code gets systems-grade allocation behavior.

**Target:** idiomatic Mom within 1.2× of hand-written C on memory footprint;
zero GC pauses by construction.

### Pillar 3 — Capability-based security: the differentiator

No mainstream compiled language has this. Mom makes it core:

**3a. Effects are tracked per module and per package.** The compiler computes
the effect set of every function (`net`, `fs:read`, `fs:write`, `exec`,
`env`, `unsafe`, `ffi`). Effects propagate transitively.

**3b. Dependencies declare and are granted capabilities in `mom.toml`:**

```toml
[dependencies]
json      = "1.2"                       # pure — no capabilities, none granted
http-client = { version = "0.9", allow = ["net"] }
left-pad  = "2.0"                       # if it tries fs/net → compile error
```

A package whose code exercises an ungranted capability **fails to compile**
into your binary. The audit happens at link time, not in a postmortem.

**3c. Build-time code is sandboxed.** `comptime` blocks and build scripts run
in a deterministic sandbox: no network, no filesystem outside the package
dir, bounded time/memory. This kills the `build.rs`/postinstall attack class.

**3d. Supply chain integrity by construction:**
- Content-addressed packages (hash = identity), signed publishes, transparent
  log at `pkg.mom-lang.org` (Phase 7).
- `mom.lock` records hashes; builds are reproducible bit-for-bit.
- `mom pkg audit` (already planned in Phase 7) checks CVE DB *and* diffs
  capability requests between versions — a patch release that suddenly wants
  `net` is flagged loudly.

**3e. Runtime hardening for free:** no nulls, bounds-checked slices
(check elided by the optimizer where provable), integer overflow traps in
debug / explicit wrapping ops in release, UTF-8 valid strings by type.

### Pillar 4 — Performance: predictable first, peak second

"What you write is what executes" (existing philosophy doc) becomes
enforceable policy:

- **No hidden allocations**: any implicit heap allocation is a `performance`
  lint (`mom lint` category already exists). `print(a + b)` on strings shows
  exactly one allocation in `mom explain alloc`.
- **Two-backend strategy** (keeps current architecture):
  - **C backend** (shipped) = fast debug builds + universal portability +
    bootstrap independence (Phase 4.3: C compiler is the only requirement).
  - **LLVM backend** (Phase 5) = release optimization, PGO, LTO, SIMD.
- **Monomorphized generics** (Phase 4.2) — zero-cost abstraction, target
  already set: generic `fib` ≤ 5% of monotyped.
- **Compile-speed budget as CI gate:** clean build of the compiler ≤ 10 s,
  incremental single-file change ≤ 300 ms, on the reference machine. Compile
  speed regressions fail CI exactly like correctness regressions. (This is
  the lesson from Go's discipline and Rust's regret.)
- **`mom bench` with regression tracking** in-repo, so "extremely fast"
  stays measured, not asserted: fib(40) ≤ 1.1× GCC `-O2` (tightens existing
  2× Phase-1 target), startup < 1 ms, hello-world binary < 100 KB stripped.

### Pillar 5 — Concurrency: actors + structured tasks, data-race-free

Builds directly on shipped Phase 3 (channels, actors, cancel tokens):

- **Isolation is the safety mechanism, not locks.** Actor state is reachable
  only by its actor; messages are `move` or deeply-immutable. The
  concurrency checker (compiler middle-end, already in architecture doc)
  rejects sharing `&mut` across `spawn` — data-race freedom without Rust's
  `Send`/`Sync` trait gymnastics.
- **Structured concurrency:** `spawn` is scoped — tasks cannot outlive their
  scope, so no leaked goroutines, and cancellation (existing `Cancel` token)
  propagates down the tree automatically.
- **Supervision trees** (Phase 3.2) bring Erlang's "let it crash" resilience
  to a native-code language — a genuine first at this performance tier.
- **Work-stealing executor** (Phase 3.1b) with async I/O; `async fn` colors
  are mitigated: sync code can call async via implicit block-on at top level,
  and the lint warns rather than the type system forbidding.

### Pillar 6 — Errors and diagnostics as a teaching surface

- **Every diagnostic ships with a fix-it** that `mom fix` can apply, and a
  prose explanation via `mom explain E0123` — written for someone seeing the
  concept for the first time.
- **Diagnostics are dual-format:** human text + structured JSON
  (`--error-format=json`) so IDEs, CI bots, and AI coding agents act on them
  without regex scraping. (Design for the 2026 reality: half the code is
  written with an agent in the loop.)
- **Error handling in the language:** `Result[T, E]` + `?` (shipped) stays
  the only mechanism. No exceptions, no panics across FFI, `panic` =
  unrecoverable bug by definition. Error values get ergonomics instead:
  `match` with payloads, `|>` pipelines that short-circuit on `Err`.

### Pillar 7 — Tooling is the language

One binary, zero configuration, everything built in (most already planned in
Phase 5; this elevates it to a pillar with a completeness bar):

```
mom new | build | run | test | bench | fmt | lint | fix | doc
mom pkg add|audit|publish      mom explain <error|fn|alloc>
mom lsp                        mom repl
```

- `mom fmt` has **no options** — one canonical style, deterministic (gofmt
  lesson; deliverable already in Phase 8).
- `mom doc` renders doc comments with **runnable, tested examples** —
  every example in docs is a test (Rust's best idea, adopted wholesale).
- `mom repl` keeps the interpreter (stage-0 heritage) alive forever as the
  learning/experiment surface even after native compilation dominates.
- LSP server is a compiler mode, not a reimplementation — single source of
  truth for semantics.

---

## 4. Surface language: what stays, what sharpens

The existing syntax (indentation blocks, `fn main():`, `match`, `|>`) is the
right call — it reads like Python, types like Rust. Decisions locked by this
plan:

| Decision | Rationale |
|---|---|
| Indentation blocks, no braces/semicolons | Single biggest learnability win; already implemented |
| Full local type inference, mandatory signatures on `pub fn` | Inference for flow, signatures as documentation/API contract |
| No null — `Option[T]` only | The billion-dollar mistake stays dead |
| No exceptions — `Result` + `?` | One error model, visible in types |
| No inheritance — structs + enums + traits | Composition only; kills the OOP taxonomy trap |
| No macros-on-syntax — `comptime` evaluation only | Zig's lesson: compile-time *execution* of plain Mom beats a second macro language; sandboxed per Pillar 3c |
| No operator overloading except via core traits (`Add`, `Eq`, `Ord`, `Display`) | Readability over cleverness |
| `pub` explicit, private default | Capability thinking at the API level |
| One way to do each thing | When two forms compete, the linter deprecates one |

**Innovation — `mom explain` as a language feature:** any construct can be
interrogated (`mom explain fn process` → inferred ownership modes, effect
set, allocation count; `mom explain region req` → what dies when). The
compiler's knowledge is the IDE's and the learner's, on demand.

---

## 5. Execution roadmap (extends `docs/PHASES.md`)

The phase numbering and timeline in `docs/PHASES.md` remain authoritative for
delivery. This plan adds the pillar work as tracks woven into those phases:

| PHASES.md milestone | Additions from this plan |
|---|---|
| **v0.3.1 (now)** — packaging fix | Ship as planned; no scope additions |
| **Phase 3.1** — native lists + async runtime | Escape-analysis pass scaffold in MIR; structured `spawn` scoping rule in concurrency checker |
| **Phase 3.2** — supervision trees | Cancellation propagation down task trees; actor isolation enforcement (`&mut` across spawn = error) |
| **Phase 4** — full self-host + monomorphization | Ownership-mode inference (Pillar 1) lands here — stage-1 compiler is its first consumer; JSON diagnostics format |
| **Phase 5** — LLVM backend | PGO/LTO/SIMD; compile-speed CI gates; bounds-check elision pass; `mom explain alloc` |
| **Phase 6** — full stdlib | Effect annotations on every std module (`std::net` ⇒ `net`, `std::core` ⇒ pure) — the capability system's foundation |
| **Phase 7** — package ecosystem | **Capability grants in `mom.toml` + link-time enforcement (Pillar 3b) — flagship feature of the registry launch**; sandboxed comptime; signed, content-addressed packages; capability-diff in `mom pkg audit` |
| **Phase 8** — 1.0 | `mom explain` complete; fix-it coverage ≥ 90% of diagnostics; security response team as planned |

New work that has no current phase — proposed as **Phase 6.5 — Security
Model** (between stdlib and ecosystem, since enforcement needs both):

| Deliverable | Acceptance |
|---|---|
| Effect inference pass over HIR | Every fn gets a computed effect set; visible in `mom explain` |
| Effect propagation across module/package boundaries | Transitive closure correct on multi-crate workspace test |
| `allow = [...]` enforcement at link time | Ungranted capability in dep ⇒ compile error naming the call path |
| Comptime sandbox | comptime block attempting fs/net outside package dir ⇒ deterministic failure; CI test |
| Reproducible builds | Same source + lockfile ⇒ bit-identical binary on two machines |

---

## 6. Three-month execution schedule (June 10 → September 10, 2026)

The PHASES.md timeline runs to 2027. This compresses it to a 12-week sprint
plan with explicit scope cuts. The deliverable on September 10 is
**Mom v0.9 beta**: self-hosted, native, capability-secured, with the C
backend as the sole backend. What doesn't fit is *deferred, not diluted* —
see the cut line below.

### Week-by-week phases

| Sprint | Dates | Phase | Deliverables (acceptance in parentheses) |
|---|---|---|---|
| **W1** | Jun 10–16 | **P-0: Ship v0.3.1** | Release the runtime-locate fix already on this branch (`fix/runtime-locate`); `.deb`/`.rpm`/tarball install → `mom build` works on a clean machine (CI install-matrix green) |
| **W2–3** | Jun 17–30 | **P-1: Native lists + async** (= PHASES 3.1) | List codegen to C (`push/pop/index/for-in` native tests green); work-stealing executor MVP; `async fn`/`await` run on it (echo server example) |
| **W4** | Jul 1–7 | **P-2: Structured concurrency** (= PHASES 3.2) | Scoped `spawn` (task cannot outlive scope — checker test); `Cancel` propagates down task tree; supervisor restart policies (`one_for_one` demo) |
| **W5–7** | Jul 8–28 | **P-3: Full self-host** (= PHASES 4) | Stage-1 widening: structs, enums, generics, modules in `compiler/src/main.mom`; monomorphization (generic `fib` ≤ 5% overhead); **triple fixed point** (stage-1-built-by-stage-1 ≡ stage-0 output); `mom bootstrap` needs only a C compiler |
| **W8** | Jul 29–Aug 4 | **P-4: Diagnostics & tooling** | JSON diagnostics (`--error-format=json`); `mom fix` applies fix-its for top-20 errors; `mom explain <error>` for every shipped diagnostic; `mom fmt` deterministic |
| **W9–10** | Aug 5–18 | **P-5: Stdlib core + effects** (= PHASES 6 P1/P2 + 6.5 MVP) | Native `Vec`, `HashMap`, owned `String`, `Iterator` (collect/map/filter); `std::io` files+stdio native; **effect inference pass** — every fn gets `net`/`fs`/`exec`/`unsafe` set, visible in `mom explain fn` |
| **W11** | Aug 19–25 | **P-6: Capability enforcement** (= 6.5) | `allow = [...]` in `mom.toml` enforced at link time (ungranted capability ⇒ compile error naming the call path); git/path dependencies with lockfile hashes; `mom pkg audit` diffs capabilities between versions |
| **W12** | Aug 26–Sep 10 | **P-7: Hardening + v0.9 beta** | Benchmark suite in CI (fib, binary-trees, JSON-parse vs C); compile-speed gate (incremental ≤ 300 ms); docs site from `mom doc`; tag **v0.9.0-beta**, announce |

### The cut line (deferred past September 10)

| Deferred | Why it's safe to defer |
|---|---|
| LLVM backend (PHASES 5) | C backend already hits ≤ 2× GCC; release-grade peak perf is a post-beta optimization, and the `Backend` trait keeps the door open |
| Public registry `pkg.mom-lang.org` (PHASES 7) | Git + path deps with hash lockfile cover beta users; registry is infrastructure, not language |
| Comptime sandbox | Mom has no `build.rs` equivalent shipping yet, so the attack surface doesn't exist until comptime lands — sequence it with comptime itself |
| IDE plugins in marketplaces, LTS/editions, embedded targets (PHASES 8) | 1.0-stable concerns; `mom lsp` over stdio is enough for beta |
| Ownership-mode inference (Pillar 1, Level 3 auto-borrows) | Explicit `&`/`&mut` (already shipped) is acceptable for beta; inference is ergonomics, not capability |

### Weekly operating rules

- **Friday demo or it didn't happen**: each sprint ends with a runnable
  example checked into `examples/` and a green CI tag.
- **The 142+ existing tests never break**; every sprint adds its own.
- **Slip policy**: if a sprint slips > 3 days, cut scope inside the sprint
  (move the item below the cut line), never compress the next sprint.
- **W5–7 (self-host) is the critical path** — if the triple fixed point is
  in danger by Jul 21, drop P-4 (W8) entirely and re-point it at self-host;
  JSON diagnostics move past the cut line.

---

## 7. Success metrics (measured, not vibed)

| Pillar | Metric | Target |
|---|---|---|
| Learnability | New programmer → working CLI tool with structs/enums/Result | < 1 day, validated by user testing |
| Learnability | Concepts required before first useful program | 5 (fn, let, if, loop, print) |
| Speed | fib(40), binary-trees, JSON-parse vs GCC `-O2` C | ≤ 1.1× (LLVM backend) |
| Memory | RSS vs equivalent C program | ≤ 1.2× |
| Memory | GC pause time | 0 by construction |
| Compile speed | Incremental single-file rebuild | ≤ 300 ms |
| Deploy | Hello-world stripped binary; startup | < 100 KB; < 1 ms |
| Security | Transitive dep can exfiltrate without manifest grant | Impossible at compile time |
| Security | Build-time code can touch network | Impossible (sandbox) |
| Safety | Memory-safety CVE class in safe code | 0 by construction |
| DX | Diagnostics with machine-applicable fix | ≥ 90% |

---

## 8. Risks and honest constraints

- **Capability tracking has a precision ceiling.** FFI and `unsafe` are
  effect-opaque; they get the `unsafe`+`ffi` effects and the audit story is
  "you granted it, you own it." That is still strictly better than every
  competitor's "everything is granted implicitly."
- **Ownership-mode inference can produce action-at-a-distance errors.**
  Mitigation: inference is per-function-signature only (never cross-module),
  and `mom explain fn` shows the result. If it proves confusing in practice,
  fall back to explicit-but-simple annotations — the region model still
  carries the learnability load.
- **Two backends = double maintenance.** Accepted: the C backend is also the
  bootstrap path (Phase 4.3) and the portability story; it is load-bearing,
  not vestigial.
- **Ecosystem cold-start is the real moat problem.** The security model is
  the wedge: "the only registry where adding a dependency can't steal your
  keys" is a reason to start a new project in Mom. Pair with first-class C
  FFI so existing libraries are reachable on day one.
- **Scope discipline:** anything not serving a pillar gets cut. The
  cancellation criteria in `docs/risks.md` stay in force.

---

*Document version 1.0 — June 2026. Companion to `docs/PHASES.md` (delivery
schedule), `docs/philosophy.md` (principles), and the per-area design docs
under `docs/`.*
