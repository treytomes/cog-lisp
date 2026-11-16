# cog-lisp: the project plan

What has been built, phase by phase, and what comes next. For what cog-lisp is
and how to use it, see the [README](README.md).

Development is **spec-driven**: each phase is broken into specification documents
under [`specs/`](specs/), every spec carries explicit **acceptance criteria**, and
each criterion is a headless script that prints `PASS`/`FAIL` (the `poc/answer.st`
pattern). Code follows the spec; when reality disagrees, the spec is corrected
first. See [`specs/README.md`](specs/README.md) for the workflow and index.

## Status

| Phase | Name | State |
|------:|------|-------|
| 0 | Foundation & feasibility | ✅ **done** |
| 1 | Reader & printer | ✅ **done** — [spec](specs/00-phase-1-reader-printer.md), 77/77 |
| 2 | Core data model | ✅ **done** — [spec](specs/01-phase-2-core-data-model.md), 49/49 |
| 3 | Compiler core | ✅ **done** — [spec](specs/02-phase-3-compiler-core.md), 31/31 |
| 4 | Runtime & primitives | ✅ **done** — [spec](specs/03-phase-4-runtime-primitives.md), 44/44 |
| 5 | REPL & image integration | ✅ **done** — [spec](specs/04-phase-5-repl-runner.md), 28/28 + 36/36 |
| 6 | Tail calls & optimization | ✅ **done** — [spec](specs/05-phase-6-optimization.md), 127/127, [benchmarks](bench/results.md) |
| 7 | Macros & derived forms | ✅ **done** — [spec](specs/06-phase-7-macros.md), 115/115 |
| 7.5 | Review & tooling | ✅ **done** — [spec](specs/07-phase-7.5-review-and-tooling.md), [review](specs/08-review-phases-1-7.md), [VS Code](vscode/README.md) |
| 7.6 | Smalltalk interop | ✅ **done** — [spec](specs/09-phase-7.6-smalltalk-interop.md), 82/82, [examples](examples/interop-send.lisp) |
| 7.7 | Conditions & restarts | ✅ **done** — [spec](specs/10-phase-7.7-conditions-restarts.md), 54/54, [examples](examples/restarts.lisp) |
| 7.8 | Strings, characters, vectors & hash tables | ✅ **done** — [spec](specs/11-phase-7.8-native-data.md), 58/58, [examples](examples/tiny-reader.lisp) |
| 7.9 | Self-hosting groundwork | ✅ **done** — [spec](specs/12-phase-7.9-self-hosting-groundwork.md), 46/46, LISP unit tests ([`lib/test.lisp`](lib/test.lisp)); all suites 948/948 |
| 8 | Self-hosting (meta-circular) | ✅ **done** — [spec](specs/13-phase-8-self-hosting.md); 8.1 tests in LISP, 8.2 reader and 8.3 compiler in LISP, 8.4 the compiler compiles itself to a fixpoint, 8.5 the LISP reader and compiler are the ones in use, 8.6 it writes bytecode itself, compiling 2.1× faster than Phase 7.9 ([`lib/compiler/`](lib/compiler/), examples [read-yourself](examples/read-yourself.lisp), [compile-yourself](examples/compile-yourself.lisp), [extend-the-compiler](examples/extend-the-compiler.lisp), [bootstrap](examples/bootstrap.lisp), [sealed-compiler](examples/sealed-compiler.lisp)) done; all suites 2506/2506, with either compiler |
| 8.9 | CI/CD, and running on Linux | ✅ **done** — [spec](specs/14-phase-8.9-ci-cd.md); every push tested on Linux (both compilers) and Windows; a `v*` tag publishes Linux and Windows bundles and the `.vsix` |
| 9 | Finishing the language: seeded builds, the numeric tower, hygienic macros | ✅ **done** — [spec](specs/15-phase-9-language.md); 9.1 seeded builds, 9.2 the numeric tower, 9.3 hygienic macros (examples [seeded-build](examples/seeded-build.lisp), [numbers](examples/numbers.lisp), [new-number-type](examples/new-number-type.lisp), [syntax-rules](examples/syntax-rules.lisp), [shadowing](examples/shadowing.lisp)) |
| 10 | Knowing the language: documentation, the built-ins reference, hover help, the manual, a language server | ✅ **done** — [spec](specs/16-phase-10-documentation-and-editor.md); 10.1 documentation in the image, 10.2 [the reference](docs/builtins.md), 10.3 hover help offline, 10.4 [the manual](docs/manual/README.md), 10.5 a language server served by the image ([`lib/lsp.lisp`](lib/lsp.lisp)), 10.6 [the site](https://treytomes.github.io/cog-lisp/) on GitHub Pages, 10.7 [a skill for agents](.agents/skills/cog-lisp/SKILL.md); all suites 1875/1875 (Windows), 1878/1878 (Linux) |
| — | From reviewing a real project: start-up, `require`, `format`, coverage, JSON, HTTP(S), list built-ins, `parameterize`, the spell checker, the source formatter | ✅ **done** — [below](#next-from-reviewing-a-real-project-2026-11-09); released as v0.3.0 and v0.4.0; all suites 2917/2917 (Windows) |
| 11 | A world of its own: the pure LISP image, then networking and graphics from LISP | ⬜ [spec](specs/33-phase-11-pure-image.md) accepted in outline |

Phase 0 is proven, not just planned: [`poc/answer.st`](poc/answer.st) builds
three `CompiledMethod`s directly from Opal IR — a constant, a two-argument add,
and a branching `max` — runs them, disassembles the branch to real SistaV1
bytecode, and JIT-hammers one. 6/6 checks pass. The backend the rest of the
project targets is validated against the live image.

## The phases

### Phase 0 — Foundation & feasibility ✅
Stand up the VM and image; prove the compile-to-`CompiledMethod` pathway end to
end (build-from-IR, execute, arguments, sends, branching, JIT). **Done.**

### Phase 1 — Reader & printer
Turn source text into LISP data and back.
- A tokenizer and an s-expression reader producing an AST of LISP values.
- Support atoms (symbols, integers, floats, strings, characters), lists, dotted
  pairs, `quote`/quasiquote reader macros, comments, and nesting.
- A printer (`write`/`print` semantics) that round-trips.
- *Acceptance:* read-then-print is identity over a corpus of forms.

### Phase 2 — Core data model
The objects the language manipulates.
- Cons cells, interned symbols, the canonical `nil` / `t`, numbers (mapped onto
  Smalltalk's numeric classes), strings, characters.
- The environment model (lexical frames) that Phases 3–4 compile against.
- *Acceptance:* constructor/accessor laws (`car (cons a b) = a`, interning
  identity, etc.) hold.

### Phase 3 — Compiler core
The heart of the project: s-expression → Opal IR → `CompiledMethod`.
- Self-evaluating atoms, variable references, and function application (compiled
  as Smalltalk sends).
- Special forms: `quote`, `if`, `lambda`, `let`, `define`/`defun`,
  `begin`/`progn`, `set!`.
- A LISP function is a compiled method (or closure); calls are real sends, so
  they JIT.
- *Acceptance:* each form compiles to expected bytecode and evaluates to the
  expected value; `if` emits a conditional jump (as in the POC).

### Phase 4 — Runtime & primitives
Make it a usable language.
- Primitives: arithmetic, comparison, list ops (`cons`/`car`/`cdr`/`list`),
  predicates, basic I/O — bound as Smalltalk sends or primitive methods.
- Lexical closures with proper capture (mapping to Smalltalk `BlockClosure`s or
  copied temps).
- Proper argument arity, variadics, and recursion.
- *Acceptance:* a suite of small LISP programs (factorial, map, fold, closures)
  produce correct results.

### Phase 5 — REPL & image integration
The "image-based" payoff.
- An interactive REPL (in the GUI Playground and headless).
- Definitions persist in the image; `save` / reopen restores the full LISP
  session.
- Tooling: inspect and disassemble compiled LISP functions from Smalltalk.
- *Acceptance:* define a function, save the image, reopen, call it — it runs.

### Phase 6 — Optimization & native depth
Go deeper into the VM where it pays.
- Tail-call handling; drop to `EncoderForSistaV1` for exact bytecode control
  where IRBuilder's abstraction is limiting.
- Benchmarks vs. a tree-walking baseline to quantify the JIT win.
- Explore Sista/adaptive-optimization territory (research, optional).
- *Acceptance:* measured speedup over an interpreter baseline; tail-recursive
  loops run in constant stack.

### Phase 7 — Macros & derived forms
- `define-macro` (non-hygienic, with `gensym`), quasiquote, internal `define`,
  and the standard derived forms (`cond`, `and`/`or`, `let*`, named `let`, `do`,
  …) written in cog-lisp itself. An optional `lib/cl.lisp` adds Common Lisp
  names for working through *ANSI Common Lisp*.
- `lib/core.lisp` is loaded into `cog-lisp.image` by the build; the CL
  library was then loaded with `(load "lib/cl.lisp")` (today `(require 'cl)`,
  from any folder: [specs/18-library-path.md](specs/18-library-path.md)). Its known
  gaps: `nil` and `()` are **true** (only `#f` is false), so test a list with
  `null` or `consp`, not plain `if` (issue #1, deferred:
  [specs/24-cl-issues.md](specs/24-cl-issues.md)); variables and functions share one
  namespace, and there is no `#'f` (write `f`); no `loop`, keywords, multiple values, `&optional` or
  `&key`. (`format` was missing then; it is built in since
  [specs/19-format.md](specs/19-format.md).)
- *Acceptance:* see the [Phase 7 spec](specs/06-phase-7-macros.md).

### Phase 7.5 — Review & tooling
A consolidation phase before self-hosting, with no new language features.
- **Review of Phases 1–7:** a full review of the first seven phases (specs, code,
  tests, build, and the Pharo findings in CLAUDE.md) to see what we would do
  better with what we know now. Each finding is fixed now, planned for a named
  phase, or kept with a reason, in `specs/08-review-phases-1-7.md`.
- **VS Code integration:** a local extension (`vscode/`, installed from a
  `.vsix`) with syntax highlighting, bracket handling, run file, a REPL in the
  integrated terminal, and send-form-to-REPL. Plus a plan for a language server
  served by the image itself: hover with procedure source, completion from the
  globals, diagnostics, macro expansion.
- *Acceptance:* see the [Phase 7.5 spec](specs/07-phase-7.5-review-and-tooling.md).

### Before Phase 8 (in this order; each numbered when specified)
Phase 8 rewrites the reader and compiler in cog-lisp, and today that code could
not be written: LISP cannot look inside a string, keep a table, build an Opal
node, or raise and catch an error. These come first (decided 2026-11-03):
- **Smalltalk interop** — ✅ done as Phase 7.6 ([spec](specs/09-phase-7.6-smalltalk-interop.md)): `[coll add: x]`, `(send d at:put: k v)`, `(smalltalk Dictionary)`. Call Smalltalk from LISP (send messages
  to Smalltalk objects, reach classes and globals) and LISP from Smalltalk (a
  LISP procedure usable as a block, which must drive its own tail calls; review
  R-18). The way into the rest of the image, into the subsystems Phase 11 may keep
  or reimplement, and Phase 8's "LISP-level interface to the Opal IR".
- **Conditions and restarts** — ✅ done as Phase 7.7 ([spec](specs/10-phase-7.7-conditions-restarts.md)): `guard`, `with-exception-handler`, `restart-case`, and a break loop at the console REPL. A LISP-level error system: `error`, condition
  objects, handlers, and restarts, with host errors mapped to conditions (review
  R-2, C-18). Before the primitives below, so they signal proper conditions.
- **Native strings, characters, vectors and hash tables** — ✅ done as Phase 7.8 ([spec](specs/11-phase-7.8-native-data.md)), with string ports and `read`: what a reader and a
  compiler written in LISP need (`string-ref`, `substring`, `string->symbol`,
  `string->number`, `char->integer`, character predicates, string building,
  vectors, hash tables), as **native primitives** in cog-lisp's runtime rather
  than LISP names over Smalltalk objects: the world stays readable in LISP
  (Phase 11), and the fixpoint check is simpler without host objects in the loop.
- **Self-hosting groundwork** — ✅ done as Phase 7.9 ([spec](specs/12-phase-7.9-self-hosting-groundwork.md)), with unit tests written in cog-lisp (`lib/test.lisp`, `tests/lisp/`): the review findings marked *plan → self-hosting*
  (`specs/08-review-phases-1-7.md`): calls nested ~20 deep (C-5), lambdas with
  more than 15 parameters (C-4), cycle-safe `equal?` and printing (R-4), string
  escapes for control characters (R-20), `load` relative to the loading file and
  program arguments (R-22), and the compiler's special-form dispatch and
  template parsing (C-18).

### Phase 8 — Self-hosting (meta-circular)
[Spec accepted](specs/13-phase-8-self-hosting.md). It starts by moving the
language-behavior tests from Smalltalk to LISP (owner, 2026-11-04), so the
self-hosted reader and compiler are checked against the same tests. Step 8.1
(tests in LISP) and step 8.2 (the reader in LISP, matching the Smalltalk reader
on every input and every `.lisp` file in the repository) are done, and so is step
8.3: the compiler in LISP, which compiles every form in `lib/` and `examples/`
to the same bytecode as the Smalltalk compiler; and step 8.4: compiled by
itself, twice, it still makes the same methods (a fixpoint); and step 8.5: eval,
load, the REPL and the runner now use the reader and compiler written in
cog-lisp (the Smalltalk ones retired in Phase 9 step 9.1); and step
8.6: it writes bytecode itself instead of going through Opal, and compiles
2.1× faster than Phase 7.9.
Reimplement cog-lisp **in cog-lisp**: rewrite the reader and the compiler — the
latter emitting the same `CompiledMethod`s through a LISP-level interface to the
Opal IR — in the language itself, bootstrapped by the Smalltalk-hosted
implementation of Phases 1–4 (and macros from Phase 7).
- The Smalltalk-hosted compiler compiles the cog-lisp-written compiler once; from
  then on the system compiles its own source.
- **Compile speed to 2×** (accepted at 1.3× in Phase 7.9, owner 2026-11-04): a
  compiler written in LISP can emit IR or bytecode directly instead of going
  through Opal's AST, semantic analysis and code generation, which take three
  quarters of compile time today.
- This is the real proof the language is complete: it can express its own
  front end and code generator.
- *Acceptance:* the self-hosted reader and compiler reproduce the Smalltalk-hosted
  implementation's output on the Phase 1–4 corpora, **and** the compiler compiles
  itself to a fixpoint (the compiler built by stage 2 produces byte-identical
  output to the one built by stage 3).

### Phase 8.9 — CI/CD, and running on Linux ✅
[Spec](specs/14-phase-8.9-ci-cd.md). cog-lisp runs on Linux as well as Windows (the
console and stdin layer reads through libc there), and GitHub Actions tests and
releases it, on Linux runners with a Windows job beside them. The plan before the
spec, for the record, was a pipeline on a Windows runner:
- **On every push and pull request:** bootstrap Pharo (cached), then
  `tests\run-all.bat` and the VS Code extension's `npm test`.
- **On a tagged release:** build `cog-lisp.image` (with its `.changes`) and the
  extension's `cog-lisp.vsix`, and attach them to the GitHub release, so cog-lisp
  can be tried without building anything.

### Phase 9 — Finishing the language
[Spec](specs/15-phase-9-language.md), accepted. Three steps, each with LISP tests
and examples:
- **9.1 Seeded builds** (done): an image is built from an earlier cog-lisp image
  (the v0.1.2 release, pinned like Pharo), not the stock Pharo image. The
  Smalltalk reader and compiler retired, with `COGLISP_COMPILER`; a lost seed is
  rebuilt from its tagged source (`scripts/rebuild-seed.sh`, run by CI).
- **9.2 The numeric tower** (done; R7RS 6.2): exact rationals with read syntax (`1/3`),
  exactness, `#e #i #x #o #b`, `+inf.0`/`+nan.0`, and the numeric procedures
  (review R-11, R-21). Open to new kinds of number, so complex numbers can come
  as a library at any time (owner, 2026-11-04).
- **9.3 Hygienic macros** (done): `syntax-rules`, `define-syntax`, `let-syntax`,
  `letrec-syntax`, by renaming; special-form names can be shadowed, and a macro's
  free names mean what they meant where it was defined (review C-14).
  `define-macro` stays.
- **9.4 Generalized `set!`** (done; issue #5): `(set! (car x) 'n)` assigns
  through `(setter car)`, as SRFI 17 specifies, for the built-in getters and for
  setters a program adds with `(set! (setter f) g)`; `setf` in `lib/cl.lisp`.
  Also `getter-with-setter`, `defsetf`, and setters for `first`, `second`,
  `third`, `rest`, `nth`, `aref` and `gethash`. The built-in getters' setters
  are chosen at compile time, so `(set! (car p) v)` costs about what `set-car!` does
  (within 1.5x, down from 20x).

### Phase 10 — Knowing the language
[Spec](specs/16-phase-10-documentation-and-editor.md), done (2026-11-06). Makes cog-lisp
knowable, by a reader and by the editor, from documentation kept with each
definition in the image (owner ideas of 2026-11-04, moved ahead of the pure
image on 2026-11-05):
- **10.1 Documentation in the image**: every primitive, special form and core
  form documented where it is defined; `(documentation 'name)`; a test fails
  when a built-in has none.
- **10.2 The reference of the built-ins**: `docs/builtins.md`, generated from
  the image and checked against it.
- **10.3 Hover help, offline**: the VS Code extension shows each built-in's call
  form and description, and completes its name, from generated data.
- **10.4 The user manual**: `docs/manual/`, generated from the examples (their
  comments, code and checked output) and a chapter list.
- **10.5 A language server**, `lib/lsp.lisp`, served by the image over stdio
  and started by the extension: hover over the program's own definitions,
  completion, go to definition, diagnostics as you type (a compile error at its
  innermost form), and *cog-lisp: Expand Macro*.
- **10.6 The documentation on the web**: GitHub Pages, GitHub's own Jekyll build
  of `docs/`, built and link-checked by CI on every push and published by each
  release, at <https://treytomes.github.io/cog-lisp/>.
- **10.7 A skill for agents**: `.agents/skills/cog-lisp/`, a Bionic (LM Studio)
  skill for small local models: how to run and fix programs, the traps from
  other Lisps (each one checked), checked examples and a terse reference, all
  generated; rebuilt by each release and attached as `cog-lisp-skill-VERSION.zip`.
  `tools/skill-eval.js` measures it against a model.

### Next: from reviewing a real project (2026-11-09)
Reviewing `lisp-expert`, a separate project of cog-lisp programs (an expert
system, `format`, a weather REPL), found bugs and gaps that are not its own:
- [**Starting anywhere**](specs/17-startup-anywhere.md) (done): a second run
  on the same image, a read-only install, or a read-only current folder each
  fail at start-up today.
- [**`require` and `*env*`**](specs/18-library-path.md) (done): load cog-lisp's
  own libraries from any folder, through a library path kept in a global
  environment.
- [**`format`**](specs/19-format.md) (done): `lisp-expert`'s version, finished
  and built in.
- [**Code coverage**](specs/20-coverage.md) (done): a compiler option that
  reports the procedures and branches a test run never reached.
- [**lisp-expert's libraries**](specs/22-lisp-expert-libraries.md) (done): R7RS's
  and SRFI 1's list procedures built in; `datetime` and `pretty` to `require`.
- [**What reviewing lisp-expert's code found**](specs/23-lisp-expert-review.md)
  (done): SRFI 1's `any`, `every`, `find`, `filter-map`, `append-map`,
  `alist-delete`; `string-prefix?`; `parameterize`; ISO dates; and lisp-expert
  moved onto them, with its bugs fixed.
- [**Common Lisp issues**](specs/24-cl-issues.md) (done): #2, #3, #4, #6; #1
  documented and deferred.
- [**cog-lisp's names in the spell checker**](specs/25-vscode-spelling.md) (done,
  issue #7): a word list for Code Spell Checker, registered by the extension.
- [**A source formatter**](specs/26-formatter.md) (done, issue #8): `format-source`,
  Format Document in VS Code, and `tools/format.lisp`.
- [**HTTP(S) and JSON**](specs/21-https-and-json.md) (done): `json-read` and
  `json-write`; `http-request` and `http-get` over the system's curl, with
  certificates always checked: an early slice of Phase 11.6.
- [**Libraries and namespaces**](specs/27-namespaces.md) (done): `(library name
  (export ...))`; `require` with `only`, `except`, `rename` and `prefix`,
  imports per file; private names; full names (`cl:remove`) everywhere; the
  built-in libraries sealed, and a warning when a program redefines a built-in.
  Asked for by the console library's short names.
- [**A console library**](specs/29-console.md) (accepted, next): styled text,
  rules, tables, panels and prompts, in the manner of Spectre.Console.
- [**A full-screen library**](specs/32-tui.md) (accepted, after the console): `(require
  'tui)`, windows, views, layout, focus, the mouse and an event loop on the
  console's core, in the manner of Terminal.Gui v2.
- [**Agents' tools: an MCP server**](specs/35-mcp-server.md) (done): the
  language server's answers as MCP tools, run by the image for VS Code, Claude
  Code and Bionic, and the agent skill taught to use them.
- [**Agents' tools: a console driver**](specs/36-console-driver.md) (done):
  `tools/console_driver.py` runs a program in a real console and types at it
  from a script, so an agent can test prompts and REPLs as a person meets them;
  the skill's `console.md` teaches it.

### Next: from the review of November 2026
[Spec](specs/37-review-2026-11.md), proposed 2026-11-15: a code review found
three defects (a check runs a file's macros and changes the image; a catch-all
`guard` swallows Interrupt; a parameter's binding is shared by every process),
three measured costs (`let` as a closure, `vector-ref` not inlined, tail calls
allocating), and 78 of R7RS's 320 names unbound (`define-record-type`,
`case-lambda`, many-list `map` among them). Four steps: the defects, speed, the
standard, the smaller findings.

### Deferred: to pick up
Work a spec put off, so it is not lost among the specs. Each item's id is the
one in its spec's "Later" section; a suite (`tests/lisp/deferred.lisp`,
[specs/35-mcp-server.md](specs/35-mcp-server.md) R-23) keeps this list and the
specs in step. When an item is picked up, it names the spec that took it; when
the owner drops one, it says why.

| Id | What | From | Consider it when |
|----|------|------|------------------|
| L-35.1 | An MCP server hosted by a running image (the development image first), over Streamable HTTP, with evaluation and inspection tools | [specs/35-mcp-server.md](specs/35-mcp-server.md) §10 | the agent work of the north star begins, or an agent first needs to evaluate in the image; after spec 35 is built and used |
| L-37.1 | Bytevectors, `#u8(...)`, the binary ports and UTF-8 conversions (22 R7RS names) | [specs/37-review-2026-11.md](specs/37-review-2026-11.md) §8 | a program needs binary data: networking from LISP (Phase 11.6) |
| L-37.2 | `cond-expand`, `include`, `environment`, `interaction-environment`, `#!fold-case` | [specs/37-review-2026-11.md](specs/37-review-2026-11.md) §8 | a portable R7RS library is first wanted as it stands |
| L-36.1 | Run the console scenario (`tests/console/repl.txt`) in CI on both runners | [specs/36-console-driver.md](specs/36-console-driver.md) §6 | **Done 2026-11-14**, in spec 36 (R-7) |
| L-36.2 | An Enter typed after a key answer (`confirm`) is left in the input; on Linux it is glued to the next line | [specs/36-console-driver.md](specs/36-console-driver.md) §6 | **Done 2026-11-14**, in spec 36 (`rawOn` keeps `ICRNL` and `OPOST`) |

### Phase 11 — A world of its own
[Spec](specs/33-phase-11-pure-image.md), accepted in outline; a long phase, each
step specified in detail before it starts (owner, 2026-11-04). The VM always
needs a small Smalltalk-shaped kernel; "pure" means no stock image at run or
build time, only the Pharo subsystems the world needs, and a world a user meets
in LISP.
- **11.1 The runtime in LISP**: `define-class` and `define-method`, and cog-lisp's
  runtime moved from Smalltalk to `lib/runtime/`, so no Smalltalk compiler is
  needed to build an image, and the world can read and change its own runtime.
- **11.2 The audit**: every Pharo package kept, reimplemented in LISP, or removed,
  measured statically and by running everything, and signed off by the owner
  before anything goes. Networking and graphics stay.
- **11.3 The pure image**: built from the seed by unloading what the audit
  removes; an image that builds its successor to a fixpoint.
- **11.4 Our own VM executables**: a spike building `pharo-vm` at the pinned
  commit in CI, kept only if it builds reliably (`--headless` by default).
- **11.5 The LISP-visible world**: describe, inspect, apropos, who-calls, edit, and
  LISP backtraces instead of Smalltalk ones.
- **11.6 Networking from LISP** and **11.7 Graphics from LISP**, specified when
  reached.

### Later: an expert system in cog-lisp (owner idea, 2026-11-03)
Begun, as a separate project of its own: `~/projects/lisp-expert`, a rule-based
expert system and an Open-Meteo weather client written in cog-lisp, whose review
drove the steps under "Next" above. The idea as first written:
- **Forward chaining**, NRules/CLIPS style: facts in a working memory, rules that
  fire when their conditions match, matched efficiently with a Rete network.
- **Backward chaining**, Prolog style: goals proved from rules and facts by
  unification and backtracking search (the approach of *ANSI Common Lisp*'s
  chapter on inference).
- Rules written with macros, and the knowledge base kept in the image.
