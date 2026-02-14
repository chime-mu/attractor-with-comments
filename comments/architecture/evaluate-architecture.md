# Instruction: Evaluate an Architectural Description

You are being asked to evaluate an architectural description. You will produce
two separate assessments:

1. **Quality of the description** — how complete, clear, and useful is the
   document itself?
2. **Quality of the architecture** — based on what the description reveals,
   how well-designed is the architecture it describes?

These are independent. A description can be excellent while describing a
terrible architecture (a thorough diagnosis of a sick patient). A description
can be poor while the underlying architecture might be fine (a bad X-ray of
a healthy patient).

---

## Input

You will receive an architectural description — a document that describes the
structure of a software system. This may be a specification for a new
architecture, a characterization of an existing one, or something in between.

If you also have access to the source code that the description refers to,
use it to verify claims. If you only have the description, evaluate it on its
own terms and note that you could not verify against code.

---

## Part 1: Evaluate the description

Assess the description against the following criteria. For each criterion,
state whether it is fully addressed, partially addressed, or missing.

### Completeness

Does the description cover all necessary elements?

- [ ] **Module inventory.** Are all modules listed with clear names and
  responsibilities?
- [ ] **Interfaces.** Are module interfaces defined with operations, data
  types, error contracts, and guarantees?
- [ ] **Dependency graph.** Are dependencies between modules stated explicitly?
  Is the direction clear? Are cycles identified?
- [ ] **Data flow.** Is the movement of data through the system described for
  major operations? Are data shapes at boundaries specified?
- [ ] **State ownership.** Is every piece of persistent state assigned to an
  owner? Are storage mechanisms and lifecycles described?
- [ ] **Failure boundaries.** Is it clear what can fail independently? Are
  failure modes and recovery described?
- [ ] **Cross-cutting concerns.** Are authentication, logging, error handling,
  configuration, and testing conventions described?
- [ ] **Constraints and decisions.** Are architectural rules stated with
  rationales? Are they marked as essential or incidental?

### Clarity

Is the description understandable?

- Can a developer new to the system read this and know where to put new code?
- Are module responsibilities described in domain language, not implementation
  language?
- Are interfaces described at the right level of abstraction — specific enough
  to implement against, abstract enough to not leak internals?
- Is the dependency graph presented in a form that can be understood at a
  glance?

### Consistency

Does the description agree with itself?

- Do the module interfaces match the dependency graph? (If A's interface is
  called by B, does the dependency graph show B -> A?)
- Do the data flow descriptions match the interfaces? (Does the data that
  flows between modules match what the interfaces accept and return?)
- Do the state ownership declarations match the module responsibilities?
  (Does the module described as owning user data actually have user-related
  operations in its interface?)

### Actionability

Is the description useful for its purpose?

- If this is a specification: can a developer implement the system from this
  description alone, without guessing?
- If this is a characterization: can a developer plan a refactor from this
  description, knowing what to preserve and what to change?
- Are there gaps that would force a developer to read the source code to
  answer basic structural questions?

### Description grade

Assign a percentage grade for the description quality:

| Range    | Meaning                                                      |
|----------|--------------------------------------------------------------|
| 90-100%  | Comprehensive and clear. A developer can work from this.     |
| 70-89%   | Mostly complete. Some gaps but the structure is sound.        |
| 50-69%   | Significant gaps. Key elements are missing or unclear.        |
| 30-49%   | Incomplete. More missing than present.                       |
| 0-29%    | Fragmentary. Not usable as an architectural reference.        |

State the grade and list the specific gaps that prevent a higher grade.

---

## Part 2: Evaluate the architecture

Based on what the description reveals, assess the architecture itself against
the following criteria.

If the description is incomplete, you can only evaluate what is described.
State what you could not evaluate due to missing information.

### Module design

- **Single responsibility.** Does each module have one clear purpose? Or do
  modules combine unrelated responsibilities? A module whose description uses
  "and" to join two unrelated concerns is a warning sign.
- **Appropriate granularity.** Are modules the right size? Too few large
  modules means responsibilities are tangled. Too many tiny modules means
  unnecessary indirection and coordination overhead.
- **Meaningful boundaries.** Do the module boundaries follow domain boundaries?
  Or are they organized by technical layer (all controllers in one module, all
  models in another)? Domain boundaries are usually better because they keep
  related things together.

### Coupling

- **Dependency direction.** Do dependencies flow in a clear direction (e.g.,
  presentation -> business logic -> data access)? Or do they go in all
  directions?
- **Dependency cycles.** Are there cycles? Cycles mean the modules cannot be
  understood, tested, or deployed independently.
- **Interface minimality.** Do interfaces expose only what callers need? Or do
  they expose internal details that create coupling?
- **Hidden coupling.** Are there shared databases, event buses, caches, or
  global state that couple modules without appearing in the dependency graph?

### Cohesion

- **Internal relatedness.** Within each module, are the components related to
  each other? A module where every function relates to the same concept has
  high cohesion. A module with functions for user management, email sending,
  and report generation has low cohesion.

### State management

- **Clear ownership.** Is each piece of state owned by exactly one module?
  Or is state shared, with multiple modules reading and writing the same
  storage?
- **Minimal statefulness.** Are modules stateless where possible? Stateful
  modules are harder to understand, test, and scale.
- **Lifecycle clarity.** Is it clear when state is created, updated, and
  deleted? Or are there orphaned records, stale caches, or state that grows
  without bound?

### Failure handling

- **Isolation.** Can modules fail independently? Or does a failure in one
  module cascade through the system?
- **Graceful degradation.** When a module is unavailable, does the rest of the
  system continue with reduced functionality? Or does everything stop?
- **Recovery.** Are failure recovery mechanisms described? Retries, fallbacks,
  circuit breakers?

### Simplicity

- **Necessary complexity.** Is the architecture as simple as the problem
  allows? Every module, every interface, every indirection should exist
  because the domain requires it, not because of speculative future
  requirements.
- **Understandability.** Can a new developer understand any single module
  without understanding the entire system? This is the practical test of
  whether the architecture is working.
- **Consistency.** Are similar problems solved in similar ways throughout the
  system? Or does each module invent its own patterns?

### Architecture grade

Assign a percentage grade for the architecture quality:

| Range    | Meaning                                                      |
|----------|--------------------------------------------------------------|
| 90-100%  | Clean and well-designed. Modules are focused, coupling is    |
|          | low, dependencies are clear, state is well-managed.          |
| 70-89%   | Generally sound. Some coupling or cohesion issues but the    |
|          | overall structure supports maintainability.                   |
| 50-69%   | Significant issues. Some modules are tangled, some           |
|          | dependencies are problematic, but the system is workable.    |
| 30-49%   | Substantial tech debt. The architecture actively hinders     |
|          | development. Major refactoring is needed.                    |
| 0-29%    | Severely compromised. The architecture provides little       |
|          | organizational value. The system is effectively a monolith   |
|          | regardless of its file structure.                            |

State the grade and list the specific issues that prevent a higher grade.

---

## Output format

### Summary

Two lines:

```
Description quality: XX%
Architecture quality: XX%
```

### Description assessment

For each criterion (completeness, clarity, consistency, actionability), state
your finding with specific evidence.

### Architecture assessment

For each criterion (module design, coupling, cohesion, state management,
failure handling, simplicity), state your finding with specific evidence.

### Top issues

List the three most important issues, in order of impact. For each:

- What the issue is.
- What harm it causes.
- What fixing it would require.

### Strengths

List the three strongest aspects of the architecture. Acknowledging what is
well-done provides balance and identifies patterns to preserve.

### Recommendations

If the architecture grade is below 70%, provide a prioritized list of
improvements. Order by impact — what change would most improve the grade?
Focus on structural changes (split this module, invert this dependency,
introduce this interface) rather than implementation details.
