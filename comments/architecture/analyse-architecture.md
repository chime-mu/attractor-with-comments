# Instruction: Analyse the Architecture of Existing Software

You are being asked to produce a thorough architectural characterization of an
existing piece of software. The purpose is to understand how the system is
currently structured — not how it should be structured. Describe what is
actually there, including the mess.

This characterization may be used to plan a refactor, evaluate tech debt, or
understand the system well enough to make informed changes. Accuracy matters
more than elegance. If the architecture is tangled, your characterization
should be tangled in the same places.

---

## Prerequisites

You need access to the full source code of the software. If you do not have
it, stop and say so.

If the software has documentation describing its intended architecture (design
docs, architecture decision records, README files), read those too. Note where
the documentation disagrees with the code — the code is the truth, the
documentation is the intent. The gap between them is tech debt.

---

## Process

### 1. Identify the modules

Find the units of organization in the codebase. These may be:

- Packages, crates, namespaces, or directories with clear boundaries.
- Services in a microservice architecture.
- Libraries or projects in a monorepo.
- Logical groupings that the team treats as distinct, even if the file
  structure does not enforce it.

For each module, determine:

- **What it does.** Read the code, the tests, and any documentation. Summarize
  its responsibility in one or two sentences.
- **What it contains.** Key files, classes, functions. Not an exhaustive list —
  the important ones that define its character.
- **How large it is.** Approximate lines of code or file count. This is a
  rough indicator of complexity. A module with 50,000 lines is doing too
  much.

If the codebase does not have clear module boundaries — if responsibilities
are spread across the file tree without obvious grouping — say so. Describe
the functional areas you can identify and note that they are not cleanly
separated. This is a finding, not a failure of your analysis.

### 2. Map the interfaces

For each module, identify its public interface — the functions, classes,
endpoints, or exports that other modules actually use.

Distinguish between:

- **Intentional interface.** Things explicitly exported, documented, or
  marked as public.
- **Accidental interface.** Things that are used by other modules but were
  probably not meant to be. Internal functions called from outside. Database
  tables queried directly by other modules. Shared global state.

For each interface element, note:

- What it accepts and returns.
- Which other modules call it.
- Whether it has side effects.

### 3. Build the dependency graph

For each module, determine what other modules it depends on. Use import
statements, function calls, type references, and configuration to trace
dependencies.

Record:

- **Direct dependencies.** Module A imports from module B.
- **Indirect dependencies.** Module A depends on module B through a shared
  database table, event bus, configuration value, or file on disk.
- **Direction.** Draw the arrows. Does the dependency graph have a clear
  direction (layers, tiers)? Or do dependencies go in all directions?
- **Cycles.** Identify any dependency cycles. Note the modules involved and
  what dependency creates the cycle.

Present the dependency graph in a readable form. A DOT digraph, a table of
"module -> depends on" relationships, or an adjacency list are all acceptable.

### 4. Trace data flow

For each major user-facing operation (create an account, place an order,
generate a report — whatever the system does), trace the data from entry
to exit:

- Where does the data enter the system? HTTP request, CLI argument, scheduled
  job, event.
- Which modules does it pass through?
- How does each module transform it?
- Where does it end up? Database, response body, event bus, file.
- What is the shape of the data at each module boundary?

Identify shared data paths — places where multiple operations read from or
write to the same storage without going through a module interface. These are
hidden couplings.

### 5. Identify state

Find every piece of persistent or long-lived state:

- **Databases.** Tables, collections, key-value stores. Which module owns
  each? Which modules read from or write to each? Are there modules that
  access tables they do not own?
- **Caches.** In-memory caches, Redis, CDN. What data is cached? What
  invalidates it? Which modules interact with each cache?
- **In-memory state.** Singletons, global variables, static mutable state,
  module-level variables. Where do they live? What depends on them?
- **File system.** Uploaded files, generated artifacts, temp files, config
  files. Which modules read or write them?
- **External state.** State held by third-party services. API tokens, session
  data in an auth provider, records in a payment processor.

For each piece of state, determine whether there is a clear owner or whether
multiple modules mutate it. Multiple writers to the same state without
coordination is a finding worth highlighting.

### 6. Map failure boundaries

Identify how the system behaves when individual components fail.

- **Identify units of independent failure.** What are the components that can
  crash, restart, or become unavailable without taking down the entire system?
  These may be processes, services, threads, containers, or workers — whatever
  the runtime provides.
- **Map the supervision/restart topology.** What watches each component? What
  happens when it fails — is it restarted, abandoned, or does the failure
  propagate? If the stack provides a supervision or orchestration framework,
  describe its structure.
- **Trace failure propagation.** For each stateful component from step 5,
  answer: what in-memory state is lost on failure? Can it be reconstructed
  from persistent state? What other components are mid-interaction and what
  do they observe — an error, a timeout, or nothing?
- **Identify inconsistent cross-component states.** Are there multi-step
  operations that span components where a failure partway through leaves the
  system in an inconsistent state? (E.g., one component has committed a
  change but the other has not been notified.)

Note: this analysis is done from static code reading and has inherent limits.
It identifies the *mechanisms* present (or absent) for failure isolation and
recovery but cannot verify runtime behavior.

### 7. Assess module quality

For each module, evaluate:

- **Cohesion.** Does the module do one thing or many things? Are the functions
  and classes within it related to each other? A module with high cohesion has
  a single clear purpose. A module with low cohesion is a grab-bag of
  unrelated functionality.
- **Coupling.** How tightly is this module connected to other modules? Does it
  depend on their internal details? Would changing this module require
  changing others?
- **Statefulness.** Is the module stateless (pure function of its inputs) or
  stateful (holds data between calls)? If stateful, is the state well-managed
  (clear lifecycle, single owner) or scattered?
- **Testability.** Can this module be tested in isolation? Does it have tests?
  What do the tests cover? Are the tests testing behavior or implementation
  details?
- **Size.** Is the module appropriately sized? Too large means it should be
  split. Too small (a module wrapping a single function) means it might be
  unnecessary abstraction.

### 8. Identify cross-cutting concerns

Determine how the following are handled across the system:

- Error handling — is there a consistent pattern or does each module handle
  errors differently?
- Logging — structured or unstructured? Consistent format?
- Authentication and authorization — centralized or duplicated?
- Configuration — how do modules get their settings?
- Testing — is there a testing strategy or is coverage arbitrary?

Note whether these are handled consistently or inconsistently. Inconsistency
is a form of tech debt.

### 9. Compare with documentation

If architectural documentation exists (design docs, ADRs, README files,
wiki pages), compare it with your findings:

- What does the documentation describe that no longer exists in the code?
- What exists in the code that the documentation does not mention?
- Where does the documentation describe an intent that the code does not
  implement?

The gap between documentation and code is a measure of architectural drift.

---

## Output format

### Header

State the software you analysed, the date, and any limitations (could not
access certain parts of the codebase, did not have a running instance, etc.).

### Module inventory

A table or list of all modules with their name, responsibility, approximate
size, and a cohesion assessment (high / medium / low).

### Dependency graph

A visual or textual representation of which modules depend on which. Highlight
cycles and unexpected dependencies.

### Data flow

For each major operation, a description of how data moves through the modules.
Highlight shared data paths and hidden couplings.

### State map

A table or list of all persistent state with its owner, storage mechanism,
and which modules access it. Flag state with multiple writers.

### Failure boundaries

A table or description of each unit of independent failure: what supervises or
monitors it, what happens on failure (restart, propagation, abandonment), and
what in-memory state is lost. Note any components with no supervision or
restart mechanism.

Cross-component failure propagation paths: which failures cascade, what other
components observe (error, timeout, or silent loss), and where partial
multi-step operations can leave the system in an inconsistent state.

### Interface inventory

For each module, its public interface (intentional and accidental). Flag
accidental interfaces prominently.

### Cross-cutting concerns

How each cross-cutting concern is handled and whether the approach is
consistent.

### Findings

A list of architectural issues, ordered by severity. For each:

- What the issue is.
- Where it manifests (which modules, which dependencies, which data paths).
- Why it matters (what does it make harder — understanding, testing, changing,
  operating?).
- How severe it is (blocks progress / causes friction / cosmetic).

### Documentation drift

Where the documentation and the code disagree.

### Strengths

What is well-structured. Not everything will be a problem. Note the parts of
the architecture that are clean, well-bounded, and maintainable. These are
the parts to preserve or emulate.

---

## Principles

**Describe what is, not what should be.** Your job is to produce an accurate
map, not a better map. If the architecture is messy, your description should
make the mess visible, not clean it up.

**Distinguish between intentional and accidental.** A dependency might be a
deliberate design decision or an accident. A shared database table might be a
conscious data model or a shortcut that stuck. When you can tell the
difference, say so. When you cannot, say that too.

**Evidence over inference.** If you can trace a dependency through import
statements, that is stronger than inferring it from naming conventions. State
what evidence you used.

**Highlight the non-obvious.** The obvious parts of the architecture — the
main modules, the primary API — are easy to find. Your value is in finding
the hidden parts: the undocumented dependency, the shared mutable state, the
module that quietly does three jobs, the interface that leaks implementation
details.

**Be specific.** "The system has coupling issues" is not useful. "Module X
directly queries the database tables owned by Module Y, bypassing Y's
interface, in 14 call sites across 6 files" is useful.
