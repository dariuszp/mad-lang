# mad-lang — a small scripting language designed around one feature

*A design pitch, looking for feedback. Pre-v0.1.0; reading time ~15 minutes.*

mad-lang is a small dynamic scripting language for embedding inside
game engines and other interactive hosts. The syntax reads like Lua.
The **defining property** is one the off-the-shelf embedded scripting
languages don't ship with:

> Pause a running script mid-loop, mid-expression, mid-function-call.
> Write the entire suspended program to disk — variables, call stack,
> captured closures, the position inside the arithmetic expression that
> was halfway through. Close the host process. Open it tomorrow on a
> different machine. Resume from the exact next instruction.

The technique is older than mad-lang. Stackless Python, Smalltalk
and Lisp world images, Termite Scheme continuations, and the
Pluto/Eris patches for Lua all serialize execution state in various
forms. None of them is "ship a small Rust dependency into your game
and get this." The patch-based options (Pluto/Eris) carry
version-pinning cost and bit-rot; the runtime-bundled options aren't
embeddable into someone else's host on their terms. mad-lang's
contribution isn't inventing the technique — it's building a small
embeddable language *designed around* this property from day one,
instead of bolted on top of an existing one.

The interpreter is trampolined: every `step()` advances by one bounded
micro-step and returns to the host. The entire program state lives in
one Serde-derivable struct. `save()` is `bincode::serialize` of that
struct; `load()` is the inverse. A baseline fixture, exercising a
paused interpreter mid-`for`-loop with every value type in scope and a
live captured-env closure, is checked into CI; the build fails on any
drift in the round-trip property.

Everything else in the language is shaped by what this trick forces,
or by the audience. **Two audiences, in fact** — and conflating them
is one of the easier ways to misread the pitch below. The intended
*script-writer* is the ten-year-old learning to program, the level
designer extending a platform, the non-developer who'll never see
the spec. The intended *embedder* is the game designer or framework
author building the platform the script writer types into. Several
restrictive choices below (no shadowing, decimal-only, narrow
truthiness) serve the script writer's reading-comprehension ceiling,
not the embedder's preferences. Several non-restrictive choices
(records with `where` invariants, enums with exhaustive `match`, the
pipe operator) serve the embedder and rarely appear in script-writer
code. Two sub-surfaces of one language — don't conflate them.

What follows is each design choice, the alternatives that were
rejected, and the costs. Push back on any of them.

## What it looks like

```mad
function summer()
    let total = 0
    return function(xs)
        for x in xs do
            total = total + x
        end
        return total
    end
end

let sum = summer()
yield "print", sum([1, 2, 3])      // 6
yield "print", sum([10, 20])       // 36 — captured `total` persisted
```

A ten-year-old should be able to read a program out loud and explain
what it does. The first home is a Godot game where kids learn to
program by scripting robots, and where save-during-script is the
central UX requirement.

## The language, in concrete decisions

### Numbers are Decimal. Just Decimal.

There is one numeric type: 28-digit Decimal via `rust_decimal`. No
`float`. No `int` as a separate type. `2`, `2.0`, and `2.00` are the
same value. `0.1 + 0.2 == 0.3` is `true`. `5 / 2` is `2.5`, always.

What was rejected:

- **IEEE 754 floats.** Floats are a leaky abstraction the moment a
  script does `if amount == 0.30 then`. Ten-year-olds are not going to
  be taught to work around 754 rounding; the language just won't have
  the problem.
- **Separate `int` / `float` types.** Every primitive language has to
  teach the int/float boundary (is `5 / 2` equal to 2 or 2.5?). Picking
  one type and committing to it lets the answer to "what does division
  do" fit in one sentence.
- **Arbitrary-precision rationals.** Accurate; slow; `1/3` becomes a
  representation argument. 28 digits covers every pedagogical use case
  and most real money math. Cryptography is not the target.

Costs:

- Arithmetic is roughly **50–100× slower than IEEE `f64`** per
  operation. For scripts that yield every few statements (the
  intended robot-style use), the throughput hit is invisible — the
  game tick dominates by orders of magnitude. For scripts that
  grind through numeric inner loops — pathfinding over a non-trivial
  grid, procedural generation, image processing — it bites
  immediately and hard. mad-lang is **not the right place for
  numeric inner loops.** Do that work host-side and yield the
  result back.
- 28 digits is a hard ceiling. If you need more, `bigdecimal` is the
  next step up — but you probably don't.

### Truthiness: only `nil` and `false` are falsy

`0`, `""`, `[]`, `{}` are all truthy. `if 0 then` enters the branch.

What was rejected:

- **Python/JavaScript "empty is falsy."** Tempting. Operationally a
  trap: `if balance then` reads as "if there's a balance," but
  `balance = 0` silently falls into the `else`. Famous bug-magnet.
- **Strict-Boolean (Java, Rust).** Conditions must be `Bool`;
  `if balance != 0 then` everywhere. Safest, also verbose enough to be
  a tax in a language whose audience can barely type.

Several dynamic languages also overload `and` / `or` to return one of
their operands (`x or default` yields `default` when `x` is falsy).
mad-lang doesn't: `and` / `or` always return `Bool`. Default-on-nil
goes through `??`. A beginner reading `let name = name or "alice"` has
to know that `or` is doing two jobs at once — selection and Boolean
combination — and which one wins in which context. Splitting the jobs
into `??` and `or` removes the ambiguity. Vote.

Costs:

- `if items.length > 0 then` instead of `if items.length then`. Live
  with it.

### Shadowing is forbidden, regardless of scope

`let` cannot reintroduce a name that already exists in any enclosing
scope. Reassignment uses `=`, not `let`. Sibling scopes (two `do ... end`
blocks one after the other) can reuse names; nested scopes cannot.

One explicit exception: **stdlib names are shadowable.** A user can
write `let length = ...` to override the built-in `length`. The "no
shadowing" rule applies to user-declared bindings, not to the
prelude — the prelude doesn't camp on your namespace.

```mad
let i = 0
do
    let i = 5     // compile error: 'i' already in scope
    i = 5         // ok — updates the outer i
end
```

What was rejected:

- **Rust-style shadowing.** Powerful for type-changing rebinds
  (`let x = parse(x)?`). The most common shadowing accident in a kids'
  script is `let counter = counter + 1` inside a loop where reassignment
  was meant — and Rust catches that via the type system, which mad-lang
  doesn't have. So the language has to.
- **Implicit declaration (no `let`).** Saves a keyword.
  Costs you "did you mean to declare or assign?" diagnostics; every
  misspelled variable name silently becomes a new variable.

There's no `const` and no `let mut`. Every binding is reassignable. The
robot-script use case is mutation-heavy (counters, accumulators); the
cost of `mut` everywhere outweighed the rare unintended-rename catch.
The shadowing ban closes the worst mutation accident; the rest is
acceptable.

Costs:

- Renaming variables across nested scopes requires picking new names.
- "But I want a fresh `x` in this block" — write a new scope or use a
  new name. Sorry.

### `nil` with `?.` / `??`, no `Option<T>`

Absence is `nil`. Safe-navigation (`user?.name`) short-circuits on nil;
default-on-nil (`name ?? "anon"`) substitutes. No `Some` / `None`
wrapper, no pattern-matching on absence at the language level.

What was rejected:

- **Option-as-a-type (Rust, Swift, Haskell).** Right answer for static
  languages. mad-lang is dynamic; `Option<T>` without a type system buys
  you ceremony (`.unwrap()`, `match Some(x) | None`) without the safety
  payoff. The syntax tax without the type guarantee.
- **No null at all (Pony, the "billion-dollar mistake" position).**
  Architecturally clean; pedagogically punishing. Every "thing that
  might not be there" becomes a wrapper type for a ten-year-old to
  understand.

Costs:

- "Forgot to handle the absence case" stays a runtime error, not a
  compile error. The bet: `?.` and `??` keep the common cases short
  enough that the residual is manageable.

### Value semantics. User data is always a tree.

`let y = x` copies. Mutating `y` does not mutate `x`. Lists, maps,
strings — all the same. Cycles are unrepresentable in user code.

```mad
let xs = [1, 2, 3]
let ys = xs
ys[0] = 99
yield "print", xs[0]   // still 1
```

What was rejected:

- **Reference semantics (Python, Lua, JavaScript).** Makes "share a
  counter between two functions" a one-liner. Also makes save/load
  impossible-or-painful: cycles need a cycle-collector inside the
  serializer; aliasing means the snapshot has to track which list is
  the *same* list to preserve identity on load.
- **Persistent / copy-on-write collections (Clojure).** Best-of-both
  in theory. In practice it's a third semantics that beginners have to
  hold in their head on top of value and reference.

The constraint that makes the killer feature trivial: serializing a
value is a tree walk; loading is a tree build; identity is irrelevant
because no two values ever share storage.

Costs:

- Sharing mutable state requires a closure capturing it. (`summer()`
  at the top is exactly this pattern.) Two extra lines of code; for
  beginners, "if you want sharing, write a function" is a fine answer.
- Big-list copies look expensive. The implementation uses
  copy-on-write internally (`Rc<Vec>`-shaped — read-share,
  copy-on-mutate); language semantics stay value, the actual buffer
  isn't duplicated until a write hits.

### Data: maps for dynamic, records for known-shape, enums for closed domains

Three data shapes, and a discipline about when to reach for each.

**Maps** are for genuinely dynamic key sets — word counts, parsed
JSON-like blobs, runtime-keyed configurations:

```mad
let user = {name: "alice", age: 30}
user.name                         // "alice"
user["age"]                       // 30 (bracket form for dynamic keys)
user.get("email")                 // nil — get-or-nil, no KeyError
user.has("name")                  // true
```

Map iteration is insertion-order — part of the contract. Equality is
structural over key sets.

**Records** are for known-shape data with named fields:

```mad
record Point(x: Number, y: Number)

let p = Point(3, 4)               // positional
let q = Point(x: 5, y: 12)        // named
let p2 = Point(...p, x: 99)       // spread + override = immutable update
```

The block form adds `where` invariants checked on construction:

```mad
record Point(x: Number, y: Number)
    where x >= 0 and y >= 0
end

Point(-1, 5)                      // trap: invariant violation
```

The kid-facing rendering targets readability over formality:

```
InvariantError on line 12: Point requires x >= 0, but you passed
x = -1 to Point(x: -1, y: 5).
```

Multiple `where` lines are allowed and checked independently, so the
error names the specific invariant that failed, not "one of these
did." The exact rendering is one of the open UX questions — it's
easier to claim "kid-friendly invariant errors" than to land
wording that survives translation into Polish, Japanese, and Arabic.
See "What this is asking" below.

Records are pure data carriers. No methods, no inheritance, no `self`,
no method-call sugar. Behavior lives in free functions; you call
`distance(p, q)` directly or with the pipe (`p |> distance(q)`). The
dot is for fields, full stop. Even if a record's field holds a
function value, you call it with `(rec.f)(args)` — explicit, no sugar.

**Enums** are the tool for closed-domain modeling. Each case is a
**named tag, optionally carrying fields** — a record constructor in
miniature. `Patrol` is a bare tag with no payload; `Chase(target: Cell)`
is a tag that always carries one field called `target` of type `Cell`.
An enum value is *exactly one* case at any moment; you find out which
by pattern-matching, and the pattern destructures the carried fields:

```mad
record Cell(x: Number, y: Number)

enum RobotMode do
    Patrol                              // bare tag, no payload
    Chase(target: Cell)                 // a Chase carries one Cell
    Idle(seconds: Number)               // an Idle carries one Number
end

function describe(mode) do
    match mode do
        case Patrol then "patrolling"
        case Chase(target) then "chasing ${target.x},${target.y}"
        case Idle(seconds) then "${seconds}s left"
    end
end

yield "print", describe(Patrol)              // "patrolling"
yield "print", describe(Chase(Cell(3, 5)))   // "chasing 3,5"
yield "print", describe(Idle(7))             // "7s left"
```

`match` is **exhaustive at compile time**. Miss a case and the
compiler names the case you forgot. No silent fall-through, no
"unmatched case" runtime trap surfacing three weeks later in a
player's save file. The ten-year-old reads `you forgot 'case Idle'`
and goes and writes it.

Enum case names — not integer positions — serialize. A save taken with
`mode = Patrol` still loads as `Patrol` even if the script grows a new
`Charging` case inserted before it in the next version.

What was rejected:

- **Classes with inheritance (Python, Ruby, C++).** Inheritance
  hierarchies are the single biggest source of overengineering in
  beginner code. Hard pass.
- **Metatable-based classes** in the style some other dynamic languages
  use to bolt OO on top. Optional, "just the building blocks" — and
  every community that has them grows an OOP cult with frameworks of
  frameworks. Not handing kids the gun.
- **Method-call sugar on records (`p.distance(q)`).** It was in an
  earlier draft and got walked back. The structural argument:
  method-call sugar implies the record *has* a closed set of methods,
  which implies the set is enumerable, which implies introspection,
  which implies a metaobject protocol with a stable surface across
  the save format and the host boundary. Free functions sidestep that
  entire reflective surface. A function lives in a module; multiple
  modules can independently provide functions that take the same
  record; nothing has to be introspectable. The pipe operator
  (`p |> distance(q)`) recovers method-chain readability without the
  metaobject baggage.
- **Traits / protocols.** Useful in statically-typed languages. In a
  dynamic one, structural typing ("if it has `.x` and `.y` it's a
  Point") does the same work without ceremony.
- **C-style `enum` (named integer constants).** Here `enum` means
  Rust/Swift-flavored sum types — cases can carry data, `match` is
  exhaustive. C/Pascal people will read the keyword as a hijack. Vote.
- **Non-exhaustive `match`.** Exhaustiveness is the entire point of
  having a closed type; without it, "add a case, forget to handle it"
  becomes a silent runtime bug. Compile-time fail is the right answer.
  A wildcard `case _ then ...` opts out explicitly when you actually
  want the catch-all.
- **Validating constructor functions (the workaround language).** A
  language without invariants forces every project to invent the same
  `make_point(x, y)` boilerplate. Putting `where` clauses on the type
  declaration makes the invariant part of the contract, not a
  convention you hope everyone follows.

Costs:

- No polymorphism beyond first-class functions, `match`, and dispatch
  tables. Library authors can't define "the canonical way" to extend
  a type.
- Maps vs records is a choice the programmer has to make. The
  pedagogical rule: "if it has a fixed shape, it's a record; if the
  keys come from runtime, it's a map." Sometimes people get it wrong
  the first time.
- `where` invariants run on every construction, including inside loops.
  Cheap, not free.

### The host curates the capability set

Scripts have no built-in I/O. No filesystem, no network, no global
state, no `print`. **Everything a script can do is defined by the
host's capability set** — the named functions the host registers when
constructing the interpreter. There are two flavors, and from the
script's side they look identical:

- **Yielding functions** suspend the script. The host receives a
  payload, decides what to do, and resumes the script with the
  result. Use for anything that takes time or touches the world:
  `scan`, `move`, `turn`, `say`. Yield is also where most of the
  serializable suspended-state surface lives — the killer feature
  works *because* yielding is how the script naturally pauses.
- **Synchronous actions** fire a Rust callback inline and return a
  value without suspending. Use for pure-or-cheap operations:
  `log`, `random`, `now`. The script sees an ordinary function call
  return; there is no `await`, no special syntax.

```mad
let target = scan("forward")            // yielding — suspends here
if target == "wall" then
    turn("right")                       // yielding
else
    move(1)                             // yielding
end
log("decision made")                    // synchronous — no suspension
```

When a host registers `scan` as yielding, the script's `scan("forward")`
desugars to a yield with payload `["scan", "forward"]`. **Yield is an
expression**: the raw form `let target = yield "scan", "forward"` is
what `scan("forward")` lowers to, and where the script spends most of
its serializable suspended states.

The honest sandbox model: **scripts cannot do anything the host hasn't
authorized, via one of these two channels.** This is the same shape as
Lua's host-curated sandbox; it is *not* "yield is the only escape from
the script" — `log` is I/O and it goes through the synchronous-action
path. The principled stance is "host-curated capabilities, two
flavors," not "yield-only."

What was rejected:

- **Globals / direct I/O from scripts.** The whole point of the
  sandbox is that scripts cannot escape it. Adding "just one global"
  is how this fails.
- **`async` / `await` keywords on top of yield.** mad-lang already has
  a suspend mechanism. Adding a second is two suspend models doing the
  same job, and beginners would have to learn which to use where.
- **Callbacks / continuations passed from script to host.** Tempting
  for ergonomic reasons; impossible to reconcile with save/load. A
  script-supplied callback would need to survive serialization as a
  piece of program state *plus* a host pointer — the latter is exactly
  the wall mad-lang exists to climb.

Costs:

- Every host integration is a "design your yield verbs" task. There is
  no off-the-shelf I/O library; what you offer scripts is what scripts
  can do.

### Errors are structured, localizable, and aimed at the reader

There is no `try` / `catch`, no `Result<T>` wrapping, no checked
exceptions. A type mismatch, an index out of bounds, a missing map
key, an invariant violation — each traps with a **structured error**:
a typed `kind`, the offending values, the source location, and a tag
that the host renders into a message in the player's language. The
script unwinds; the host receives the error through the run loop.

The structured form is the contract. Roughly:

```
{
  kind: "TypeError.IfCondition",
  got_type: "Number", got_value: 5,
  line: 12, column: 4,
}
```

Rendered in English:

```
TypeError on line 12: 'if' needs a true/false condition, but got
the number 5. Try a comparison like `if x > 0 then`.
```

Rendered in Polish, from the same structured payload:

```
Błąd typu w linii 12: 'if' wymaga warunku prawda/fałsz, a podałeś
liczbę 5. Spróbuj porównania, np. `if x > 0 then`.
```

A ten-year-old learning to program in Polish gets nothing pedagogical
from a Java-style English stack trace. **The error message is the
lesson.** If the kid can't read it, the lesson is gone. Most
languages bake English strings into the interpreter; mad-lang treats
messages as templates rendered against a locale.

What this means concretely:

- The host owns the rendering, not the language core. mad-lang ships a
  default English bundle (and whatever other locales contributors
  land); a host can override any entry, supply an entire new locale,
  or render the structured form however it wants.
- **Error kinds are part of the public API** and freeze at v0.1.0
  along with the save format. A host's translation bundle keyed on
  `TypeError.IfCondition` doesn't break when mad-lang ships a new
  minor version.
- Hints are part of the contract, not free-form text. The hint for
  `TypeError.IfCondition` is "suggest a comparison" — the wording
  translates, the *intent* of the hint is fixed across locales.

What was rejected:

- **Try / catch.** A beginner's instinct on seeing a red error is to
  learn what went wrong, not to wrap the failing block in a
  swallower. Catching errors masks bugs more often than it handles
  them. If a host needs recovery semantics (e.g. "this script
  crashed, restart it from source"), the host handles that — the
  language doesn't expose the seam.
- **Result<T> in user code.** Same argument as `Option<T>`: ceremony
  without a type system to enforce it.
- **English-only error strings with post-hoc translation.** Some
  languages emit English message strings and rely on host-side regex
  parsing for localization. Every spec change breaks every
  translation. Structured-first means translations are stable across
  language versions, because translations key on `kind`, not on the
  English wording.

The host gets full programmatic access to the structured error and
can do whatever recovery the game needs (display the message in the
player's language, restart the script, leave the world alone).

### Other calls, briefly

- **One keyword for functions.** `function` introduces both named and
  anonymous forms. No `fn`, no `def`, no `lambda`, no `=>`. Anonymous
  forms read longer than they would in JavaScript; that's fine.
- **Tail-call elimination, required.** Direct *and* mutual. Promised
  because without TCE, "use recursion for state-machine loops" becomes
  a stack-overflow trap.
- **Sandboxed by default, bounded across long sessions.** The script
  can't attack the host except by burning CPU. The host can set
  per-yield instruction and memory budgets for untrusted content;
  trusted scripts leave them off. Block-scope environments reclaim
  immediately on block exit, so a `while true` loop with a `do ... end`
  body inside it allocates and frees one environment per iteration —
  the live env count stays constant whether the loop runs 10 times or
  10 million.

## Embedding it from Rust

mad-lang is a pure Rust library with no host dependency. The full
embedding shape — compile, run, save mid-execution, and resume in a
fresh process — fits in one program:

```rust
use mad_lang::{HostRegistry, Interpreter, RunControl, RunOutcome, Value};
use std::error::Error;

fn main() -> Result<(), Box<dyn Error>> {
    let source = r#"
        let target = scan("forward")
        if target == "wall" then
            turn("right")
        else
            move(1)
        end
    "#;

    // The host designs the verb set. "scan", "turn", and "move" are
    // registered as yielding functions — so `scan("forward")` in the
    // script desugars to a yield with payload ["scan", "forward"],
    // and the host responds via resume(). "log" fires synchronously
    // with no script-side pause.
    let hosts = HostRegistry::new()
        .with_action("log", Box::new(|args| {
            for v in args { println!("{v:?}"); }
            Ok(Value::Nil)
        }))
        .with_yielding("scan")
        .with_yielding("turn")
        .with_yielding("move");

    let mut interp = Interpreter::compile_with_hosts(source, hosts)?;
    interp.start();

    // Drive the script. At ANY iteration of this loop — including
    // mid-yield, mid-expression inside the script — interp.save()
    // returns bytes that can be loaded in a fresh process.
    loop {
        match interp.run(RunControl::UntilYield) {
            RunOutcome::Yielded(payload) => {
                // payload looks like [Value::String("scan"), Value::String("forward")].
                let response = respond_to(&payload);
                interp.resume(response);
            }
            RunOutcome::Finished(_) => break,
            RunOutcome::Errored(e) => { eprintln!("script error: {e}"); break; }
            _ => unreachable!(),
        }
    }

    // Save at any micro-step boundary.
    let bytes = interp.save()?;
    std::fs::write("game.save", &bytes)?;

    // Tomorrow, in a fresh process, possibly after the game updated:
    // re-register the same verb set, load, and run() continues from
    // exactly where interp was when saved — captured environments,
    // call stack, position inside the if-expression, all intact.
    let hosts2 = HostRegistry::new()
        .with_yielding("scan")
        .with_yielding("turn")
        .with_yielding("move");
    let mut restored = Interpreter::load_with_hosts(
        &std::fs::read("game.save")?,
        hosts2,
    )?;
    let _ = restored;  // resume on the next run() call

    Ok(())
}

// Game-supplied verb handler. Dispatches on payload[0], reads/mutates
// world state, returns what the script's `yield` expression sees.
fn respond_to(payload: &[Value]) -> Vec<Value> {
    let _ = payload;
    /* ... game logic ... */
    vec![]
}
```

`load_with_hosts` rejects snapshots whose host verbs aren't all
re-registered, with a real `Error` value — never a panic. The host is
responsible for keeping the verb set stable across versions of the
game; the language is responsible for never silently corrupting a
snapshot.

A Godot 4 GDExtension wrapping this library is in development as a
sister project; the library itself is host-agnostic and embeds in any
Rust application without dragging Godot in.

## Status

Pre-release; working toward **v0.1.0**. What freezes at v0.1.0 is
the *structural shape* of the save format and the public embedding API
— **not** the full catalog of error kinds or stdlib functions, which
will grow as real games ship and hit edge cases. The shipped subset —
numbers, strings, lists, maps, control flow, `for` loops, closures,
tail calls, yield-as-expression, host-registered functions, a minimum
stdlib — round-trips save/load at any micro-step boundary, verified
in CI on a checked-in baseline fixture.

Records, enums, `match`, pipe `|>`, string interpolation, modules, and
ranges are designed but not yet implemented.

**Honest gap in the save-format story.** Three rules govern what
crosses minor/patch versions cleanly: append-only enum variants
(new cases go at the *end* of the variant list — inserting in the
middle silently re-tags everything after), `#[serde(default)]` or
`Option<T>` on every new struct field (never reorder, never remove
without a major bump), and deterministic AST/env construction
(same source in, same NodeIds out, across versions). Within those
rules — which is the entire space of *additive* structural change
— old saves load forward-compatibly without ceremony. The
discipline is spelled out in `serialize.rs`, and one violation in
an early iteration cost a `FORMAT_VERSION` bump and a lesson
learned.

Two cases the rules don't cover, and the language doesn't pretend
they're solved:

1. **Deliberate breaking changes at major bumps.** A field's type
   has to change, a variant has to split, the resolver's algorithm
   shifts NodeIds — these are conscious structural breaks the
   discipline can't paper over. `Interpreter::load` returns a
   `SaveFormat` error; the host's recovery path is "compile the
   embedded source against the world state and restart the script
   from scratch." For a kid who ran a script for an hour across
   three play sessions, that's lost work. A cross-major migration
   mechanism — versioned per-type schemas with host-registrable
   migration functions — is on the v0.2+ list.

2. **Semantic drift inside a structurally-compatible change.** A
   field keeps its type and position but changes meaning between
   versions; the discipline says nothing, the save decodes,
   execution silently does the wrong thing. The safety net is the
   round-trip baseline fixture in CI catching the bug at PR time,
   plus a willingness to bump `FORMAT_VERSION` on purpose to
   invalidate stale saves rather than misexecute them.

What the rules deliberately don't cover, but tends to get
confused with the gap above: **the player edits their script
between save and load.** That's by design a restart — the
embedded source no longer matches the snapshot's NodeIds, `load`
rejects it, the host recompiles fresh. Not a missing migration;
an intentional contract.

The language surface is in freeze-prep — which is exactly why this
document exists.

## What this is asking

To make the asks explicit:

- **Decimal-only.** Wrong hill? Game devs who've done physics in
  scripts: how much does this actually hurt in practice?
- **Lua-narrow truthiness + `and`/`or` returning Bool.** Splitting
  selection (`??`) from Boolean combination (`and`/`or`) — defend or
  attack.
- **No shadowing, ever.** Rust people will hate this. Pedagogy people
  may not. Argue either way.
- **`nil` over `Option<T>`.** Anyone who's taught Option-style absence
  to beginners successfully — what did the failure modes look like?
- **Value semantics everywhere.** Reference-semantics people: what's
  the case where the value-only world genuinely breaks down for you,
  beyond "I want a shared counter"?
- **Records with `where` invariants.** Cheap-but-not-free runtime
  checks attached to the type declaration. Is the "invariant in the
  contract" win worth the per-construction cost vs hand-rolled
  validating constructor functions?
- **Exhaustive `match` over closed enums.** Compile-time
  exhaustiveness is non-negotiable in this design. Make the case it
  should be opt-in or off by default.
- **No method-call sugar on records.** This is the single most
  reverted decision in the design history. Argue for it coming back,
  or argue against second-guessing it.
- **Yield as the only escape from the sandbox.** Is "no I/O without
  host-designed verbs" defensible as a general embedding model, or is
  it a kids'-game-specific quirk? People who've embedded scripting
  into non-game hosts — does this hold up for you?
- **No `try`/`catch`.** Production-language people: argue that
  recoverable exceptions matter and the trap-and-restart model is
  too coarse.
- **Structured, localizable errors as a language contract.** Every
  runtime error is a typed `kind` with a host-rendered message, not a
  baked-in English string. Cost: every error site goes through a
  registry instead of an `err!("you can't add a {} and a {}", ...)`
  macro. Benefit: the Polish ten-year-old reads the error in Polish.
  Is the structure-first design overkill outside pedagogy, or has
  every language been getting this wrong for decades?
- **Kid-facing rendering of `where`-clause invariant errors.**
  Claiming "the error names the specific invariant" is easy; turning
  `where x >= 0 and y >= 0` into a sentence a ten-year-old reads and
  acts on — across English, Polish, Japanese, Arabic — is harder.
  What's the rendering you'd want to see?

**The honest one-line answer to "who is this for":** people who'd
rather own a small designed-for-this language than maintain a Lua
patch — and who want Decimal-default, value semantics, exhaustive
`match`, structured localizable errors, and the save/load property as
*language-level guarantees* rather than as host conventions layered on
top of someone else's interpreter. That's a smaller audience than
the rest of this pitch implies. The language is partly written for
the author. Be skeptical about whether it's also written for you.

This document exists for one thing: to be wrong about something, and to
hear about it. Now is the time to push back.
