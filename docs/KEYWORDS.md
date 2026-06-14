# Mom — Keyword Design

> The complete keyword set for Mom: the 36 reserved words shipped in the
> stage-0 lexer, the new keywords this design adds, contextual keywords that
> stay out of the reserved set, and — just as important — the keywords Mom
> deliberately rejects. Companion to `docs/LANGUAGE_DESIGN_PLAN.md` and
> `docs/syntax.md`.

---

## 1. Design principles for keywords

1. **Plain English over jargon.** A keyword should be guessable by someone
   who has never read the manual: `receive`, `spawn`, `region` — not
   `yield*`, `covariant`, `friend`.
2. **One keyword, one meaning.** No `static` (C++ has 5 meanings). If a word
   would need overloading, split it or make it contextual.
3. **Small total.** Target ≤ 45 reserved words at 1.0 (Go has 25, Python 35,
   Rust 53, C++ 97). Every addition must displace real boilerplate.
4. **Contextual where possible.** Words that only mean something in one
   position (`state` inside `actor`) are *not* reserved globally, so user
   code can still name a variable `state`.
5. **Reserve early, ship late.** Words we may want later are reserved now so
   adding them is never a breaking change.

---

## 2. Shipped keywords (36 — reserved in the stage-0 lexer today)

### Declarations
| Keyword | Meaning | Example |
|---|---|---|
| `fn` | function | `fn add(a: Int, b: Int) -> Int:` |
| `let` | immutable binding | `let name = "alice"` |
| `mut` | mutability modifier | `let mut count = 0` / `&mut T` |
| `const` | compile-time constant | `const MAX: Int = 1024` |
| `struct` | nominal product type | `struct Point: x: Int, y: Int` |
| `enum` | sum type | `enum Shape: Circle(Float)  Rect(Float, Float)` |
| `trait` | behavior interface | `trait Display: fn show(self) -> String` |
| `impl` | attach methods / implement trait | `impl Display for Point:` |
| `type` | type alias | `type Id = Int` |
| `actor` | isolated stateful process | `actor Counter: state count: Int` |
| `module` | named module | `module geometry:` |
| `pub` | export from module | `pub fn area(...)` |

### Control flow
| Keyword | Meaning | Example |
|---|---|---|
| `if` / `else` | conditional (expression-valued) | `let x = if ok: 1 else: 0` |
| `match` | pattern match | `match msg: Inc => ...` |
| `while` | conditional loop | `while !done:` |
| `for` / `in` | iteration | `for x in items:` |
| `break` / `continue` | loop control | `break` |
| `return` | early exit | `return Err(e)` |
| `defer` | run at scope exit | `defer file.close()` |

### Concurrency
| Keyword | Meaning | Example |
|---|---|---|
| `async` / `await` | asynchronous fn / suspension point | `let r = await fetch(url)` |
| `spawn` | start a scoped task | `spawn worker(ch)` |
| `receive` | actor message handler block | `receive: Inc => ...` |
| `supervise` | supervision tree node | `supervise one_for_one: ...` |

### Modules & FFI
| Keyword | Meaning | Example |
|---|---|---|
| `import` / `from` | bring module/items into scope | `from std.io import read_file` |
| `use` | scoped alias | `use geometry as geo` |
| `as` | rename / cast | `import http as h` |
| `extern` | foreign interface block | `extern c: fn puts(s: *Char) -> Int` |
| `unsafe` | escape hatch block (audited by lint) | `unsafe: puts(p)` |

### Values & misc
| Keyword | Meaning |
|---|---|
| `true` / `false` | boolean literals |
| `self` | receiver in methods / actors |
| `comptime` | compile-time evaluation block (sandboxed) |
| `where` | generic bounds clause |

---

## 3. New keywords (added by the design plan)

Seven additions, each tied to a pillar in `LANGUAGE_DESIGN_PLAN.md`:

| Keyword | Pillar | Meaning | Example |
|---|---|---|---|
| `region` | Memory (P2) | arena scope — everything allocated inside dies together, O(1) free | `region req:`<br>`    let parsed = parse(body)` |
| `pure` | Security (P3) | fn declares *no effects* — compiler verifies it cannot touch fs/net/env/ffi; the strongest API promise | `pure fn hash(data: [Byte]) -> Int:` |
| `uses` | Security (P3) | fn/module declares its effect set explicitly; compiler errors if actual effects exceed it (the in-language mirror of `allow = [...]` in `mom.toml`) | `fn fetch(url: String) -> Result[String, NetErr] uses net:` |
| `test` | Tooling (P7) | first-class test declaration — `mom test` discovers it, no framework import | `test "empty list sums to zero":`<br>`    assert sum([]) == 0` |
| `bench` | Performance (P4) | first-class benchmark, tracked for regression by `mom bench` | `bench "fib 30":`<br>`    fib(30)` |
| `scope` | Concurrency (P5) | structured-concurrency boundary — all tasks spawned inside must finish (or be cancelled) before exit | `scope:`<br>`    spawn fetch(a)`<br>`    spawn fetch(b)` |
| `loop` | Learnability (P1) | infinite loop, exits via `break` — replaces the `while true:` idiom and lets `break value` return a value | `let n = loop:`<br>`    if ready(): break count` |

**Why `uses` and not an attribute?** Effects are part of a function's
contract, exactly like its return type. Contracts live in signatures, not in
`#[...]` metadata bolted above them. Reading `uses net` in a diff is a
security review event; an attribute is scenery.

**Why `test`/`bench` as keywords?** Zero-import testing is the single
biggest "time to first test" win (compare: Rust needs `#[test]`, Python
needs a framework convention, Go needs `_test.go` + `testing.T`). The
compiler strips them from release binaries; no dead weight.

---

## 4. Contextual keywords (meaningful in position, never reserved)

User code can freely use these as identifiers:

| Word | Only meaningful... | Example |
|---|---|---|
| `state` | inside `actor` body | `actor Counter: state count: Int` |
| `one_for_one`, `one_for_all`, `rest_for_one` | inside `supervise` | restart policies (Erlang-proven names) |
| `c` | after `extern` | `extern c:` |
| `net`, `fs`, `exec`, `env`, `ffi` | after `uses` / in `allow = [...]` | effect names are an open, versionable namespace — new effects must never break user identifiers |
| `allow` | in `mom.toml` manifest only | capability grant — not a language keyword at all |

This is the mechanism that keeps the reserved count low: domain vocabulary
stays contextual, structure stays reserved.

---

## 5. Reserved-for-future (rejected for now, parked so adding is non-breaking)

| Word | Possible future | Why not now |
|---|---|---|
| `yield` | generators / iterators-as-coroutines | `Iterator` trait covers the use cases; coroutines are post-1.0 research |
| `dyn` | explicit dynamic dispatch marker | monomorphization is the default; revisit if trait objects land |
| `macro` | syntactic macros | deliberately rejected by design plan — `comptime` instead; reserved purely as a tombstone |
| `borrow` / `move` | explicit ownership-mode override at call sites | only needed if ownership-mode inference (Pillar 1) proves insufficient |
| `linear` | linear/affine type annotations | research track |
| `effect` | user-defined effects | effect set is compiler-defined for now; open namespace later |

---

## 6. Deliberately rejected keywords (and what to use instead)

| Rejected | Found in | Mom's answer |
|---|---|---|
| `null` / `nil` / `None`-keyword | Java, Go, Python | `Option[T]` — `None` is an enum variant, not a keyword |
| `try` / `catch` / `throw` / `finally` | Java, C++, JS | `Result[T,E]` + `?` + `defer` |
| `class` / `extends` / `super` / `virtual` / `abstract` | OOP family | `struct` + `enum` + `trait` + `impl` — composition, no inheritance hierarchy |
| `goto` | C | structured control flow only |
| `static` | C/C++/Java (5 meanings) | `const` for constants, modules for namespacing — each meaning gets its own word |
| `var` | Go, JS, Swift | one binding keyword: `let` (+ `mut` modifier) — not two |
| `do` | Ruby, Haskell, JS | indentation blocks make it noise |
| `new` | Java, C++ | construction is a literal `Point { x: 1, y: 2 }` or a plain fn — allocation is never invisible syntax |
| `friend` / `internal` / `protected` | C++/C# | two visibilities only: private (default) and `pub` |
| `volatile` / `register` / `inline` | C | optimizer's job, not vocabulary |

---

## 7. Final count and comparison

| | Mom 1.0 (this design) | Go | Python | Rust | Java | C++ |
|---|---|---|---|---|---|---|
| Reserved keywords | **43** (36 shipped + 7 new) | 25 | 35 | 53 | 67 | ~97 |
| Error-handling keywords | 0 (types do it) | 0 | 4 | 0 | 4 | 3 |
| OOP-hierarchy keywords | 0 | 0 | 1 | 0 | 7 | 9 |
| Concurrency keywords | 6 | 4 (go, chan, select…) | 2 | 2 | 2 | 1 |
| Security/effect keywords | **2 (`pure`, `uses`)** | 0 | 0 | 0 | 0 | 0 |

Mom spends its keyword budget where no other language does — memory regions,
structured concurrency, and effects — and pays for it by refusing the
inheritance and exception vocabularies entirely.

---

## 8. Rollout

| Sprint (see design plan §6) | Keyword work |
|---|---|
| W2–3 (P-1) | `loop` (trivial lexer/parser addition alongside list codegen) |
| W4 (P-2) | `scope` lands with structured concurrency; `supervise` policies become contextual |
| W5–7 (P-3) | `region` promoted from stage-0 block form into stage-1 grammar; `test` keyword (compiler needs it for its own suite) |
| W8 (P-4) | `bench` with `mom bench` regression tracking |
| W9–11 (P-5/6) | `pure` and `uses` land with the effect-inference pass |
| Immediately | Reserve all §5 future words in the lexer (one-line change, prevents breakage forever) |

---

*Document version 1.0 — June 2026.*
