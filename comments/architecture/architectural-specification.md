# What an Architectural Specification Should Contain

This document defines the elements of a complete architectural specification.
It is a reference for anyone writing, reviewing, or implementing an
architecture — whether human or LLM.

An architectural specification describes the structure of a software system at
a level above individual functions and files but below the system's external
behavior. It answers the question: how is the system organized internally so
that it can deliver its external behavior while remaining understandable,
maintainable, and changeable?

---

## 1. Module inventory

List every module in the system. A module is a unit of organization with a
clear boundary — it could be a package, a service, a library, a bounded
context, or any other grouping that the team treats as a coherent unit.

For each module, state:

- **Name.** A short, descriptive name.
- **Responsibility.** One or two sentences describing what this module does.
  If you cannot describe it in two sentences, the module may be doing too
  much. The description should use domain language, not implementation
  language.
- **Boundary.** What is inside and what is outside. What this module owns and
  what it explicitly does not own. Ambiguity here is the primary source of
  architectural decay — when two modules both think they own a concept, or
  neither does.

### Completeness check

Every significant piece of functionality in the system should be assignable to
exactly one module. If a behavior cannot be assigned, a module is missing. If
a behavior must be assigned to two modules, a boundary is wrong.

---

## 2. Interfaces

For each module, define its public interface — the contract that other modules
may depend on.

An interface definition includes:

- **Operations.** What can a caller ask this module to do? Name each operation,
  describe its inputs and outputs, and state its side effects (if any).
- **Data types.** What data structures cross the module boundary? Define them
  precisely enough that both sides can implement independently.
- **Error contract.** What errors can the module return? Under what conditions?
  The caller needs to know what to handle.
- **Guarantees.** What does the module promise? Idempotency, ordering,
  atomicity, latency bounds, availability. These are the properties that
  callers are allowed to depend on.

### What not to include

Do not include internal implementation details in the interface. If the
interface mentions a database table, a cache key, or an internal class, the
abstraction is leaking. The interface should be describable without knowing
how the module is built.

---

## 3. Dependency graph

Define which modules are allowed to depend on which other modules. This is a
directed graph: an arrow from A to B means A may call B's interface.

State the rules:

- **Allowed dependencies.** List them explicitly. If a dependency is not
  listed, it is not allowed.
- **Direction.** Dependencies should generally flow in one direction. Identify
  the layers or tiers and state the rule: "modules in layer N may depend on
  modules in layer N-1 but not on layer N+1."
- **Cycles.** State whether dependency cycles are permitted. In most
  architectures they should not be. If a cycle exists, it means the modules
  are not truly independent and should be merged or restructured.
- **Shared dependencies.** Identify modules that many others depend on (utility
  libraries, data models, configuration). These are stability anchors — they
  change rarely because changing them affects everything.

### Why this matters

The dependency graph is the single most important architectural constraint for
maintainability. A module can be understood, tested, and rewritten independently
only if its dependencies are known and limited. When any module can depend on
any other, the system is a monolith regardless of how the files are organized.

---

## 4. Data flow

Describe how data moves through the system. This is distinct from the
dependency graph — dependencies describe what modules know about each other,
data flow describes what information actually travels between them.

For each significant data path:

- **Origin.** Where does the data enter the system? User input, external API,
  scheduled job, event.
- **Transformations.** How does the data change as it passes through modules?
  What does each module add, remove, or reshape?
- **Destination.** Where does the data end up? Database, external API, user
  display, log, event bus.
- **Format at each boundary.** What is the shape of the data as it crosses
  each module interface? This catches hidden coupling — if module A passes a
  raw database row to module B, they are coupled to the database schema even
  if the dependency graph looks clean.

### Data flow vs dependency graph

Two modules with no dependency between them might still be coupled through
shared data: both read from the same database table, both consume the same
event stream, both write to the same cache. The dependency graph will not
show this. The data flow description will.

---

## 5. State ownership

For each piece of persistent or long-lived state in the system, declare which
module owns it.

- **What is stored.** Name the data: user records, session tokens, order
  history, cached computations, configuration.
- **Owner.** Which module is the single source of truth? Other modules may
  hold copies (caches, projections, denormalized views), but only the owner
  may write to the authoritative store.
- **Storage mechanism.** Database, file system, in-memory, external service.
  This is an implementation detail, but it matters for understanding failure
  modes and performance characteristics.
- **Lifecycle.** When is the state created? When is it updated? When is it
  invalidated or deleted? What triggers each transition?
- **Access pattern.** Who reads this state and how? Direct query, event
  subscription, cache lookup, API call.

### Purity and statelessness

For each module, state whether it is stateful or stateless. A stateless module
receives all its inputs through its interface and produces all its outputs
through its interface — it holds nothing between calls. Stateless modules are
easier to understand, test, and rewrite because their behavior depends only
on their inputs.

When a module is stateful, the state is part of its behavior and must be
accounted for in testing and refactoring. Flagging which modules are stateful
and which are pure helps a developer understand where complexity concentrates.

---

## 6. Failure boundaries

Define what can fail independently and what fails together.

- **Isolation units.** Which modules run in the same process, on the same
  machine, in the same container? If one crashes, which others are affected?
- **Failure modes.** For each module, what happens when it is unavailable?
  Do callers get an error, a timeout, a default value, or a cached response?
  Does the rest of the system continue or stop?
- **Recovery.** How does the system recover from a module failure? Automatic
  restart, manual intervention, failover to a replica, graceful degradation?
- **Blast radius.** If this module fails, what is the worst-case impact on
  the user? A single feature is unavailable? The entire system is down? Data
  is lost?

### Why this matters for refactoring

During a refactor, modules are temporarily in an inconsistent state. Knowing
the failure boundaries tells you what you can safely touch without risking
cascading failures. A module with a small blast radius is a safe place to
start.

---

## 7. Cross-cutting concerns

Some concerns span multiple modules. Identify them and describe how they are
handled consistently:

- **Authentication and authorization.** Where are identity and permissions
  checked? Is it centralized (middleware, gateway) or distributed (each
  module checks independently)?
- **Logging and observability.** What is logged? In what format? Where do logs
  go? Is there structured tracing across module boundaries?
- **Error handling conventions.** How are errors represented, propagated, and
  reported? Is there a standard error format?
- **Configuration.** How do modules get their configuration? Environment
  variables, config files, service discovery, feature flags?
- **Testing conventions.** How are modules tested? Unit tests, integration
  tests, contract tests? What is the expected coverage?

Cross-cutting concerns are where architectural consistency lives. When each
module handles logging differently, the system is harder to operate. When each
module has its own error format, callers must handle N different shapes.
Standardizing these across the architecture is a design decision worth stating.

---

## 8. Constraints and decisions

State the architectural constraints explicitly. These are rules that must be
followed when adding or changing code.

For each constraint:

- **The rule.** What must or must not be done.
- **The rationale.** Why this rule exists. Without a rationale, developers will
  violate the rule when it seems inconvenient, because they do not understand
  what it protects.
- **Essential vs incidental.** Mark each constraint. Essential constraints are
  deliberate design decisions that protect important properties (decoupling,
  testability, failure isolation). Incidental constraints are reasonable
  defaults that can be changed if a good reason arises.

Examples:

- "The API module must not import from the data access module directly. It
  must go through the service module. This preserves the ability to change
  the database without affecting the API contract." (Essential)
- "All modules use JSON for inter-module communication." (Incidental — could
  be changed to protobuf if performance requires it.)
- "No module may depend on the notification module. Notifications are
  triggered by events, not by direct calls. This prevents notification logic
  from coupling to business logic." (Essential)

---

## 9. Internal module structure (optional)

For modules that are large or complex enough to warrant it, describe their
internal layering:

- **Public API layer.** The part that implements the module's interface. All
  external access goes through here.
- **Business logic layer.** The domain rules and computations. Should not know
  about HTTP, databases, or other infrastructure.
- **Data access layer.** The part that talks to storage. Should not contain
  business logic.

This is the same layering principle applied one level down. It is optional
because not every module needs it — simple modules with a clear responsibility
may have no meaningful internal structure.

State whether callers outside the module may only use the public API layer.
This is the most common rule and prevents external coupling to internal
implementation details.

---

## Qualities of a good architectural specification

A specification is good when:

- **Every module has a single, clear responsibility.** If a module's
  description uses the word "and" to join two unrelated concepts, it should
  probably be two modules.
- **Interfaces are minimal.** Each interface exposes only what callers need,
  not everything the module can do.
- **The dependency graph has no cycles** and flows in a clear direction.
- **State ownership is unambiguous.** For any piece of data, exactly one
  module is the owner.
- **The specification is self-consistent.** The module inventory, the
  interfaces, the dependency graph, and the data flow all agree with each
  other.
- **A new developer can read it and know where to put new code.** If the
  specification does not answer the question "which module does this belong
  in?" for a new feature, it is incomplete.
- **Essential constraints have rationales.** Rules without reasons will be
  broken.
