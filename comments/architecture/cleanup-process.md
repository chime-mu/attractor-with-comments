# Cleaning Up Tech Debt: A Process

## The problem

You have a messy system. Modules are tangled. Responsibilities are smeared
across boundaries that no longer make sense. State lives in surprising places.
Dependencies form cycles. The system works, but every change is harder than it
should be, and every new developer takes longer to become productive.

You want to clean it up.

## Why not start with the architecture

The instinct is to characterize the current architecture — draw the boxes and
arrows, map the dependencies, document the module boundaries. But if the
architecture is messy, this produces a messy document. A faithful map of a
labyrinth does not help you build a straight road. It just confirms how bad
the labyrinth is.

The architecture of the messy system is the thing you want to replace. Spending
effort to precisely document it gives you a description of the wrong thing.

There is one exception: if you must refactor incrementally while the system
stays in production, you need to know where the current seams are. Not to
preserve them, but to know which seam to cut first and where to put temporary
supports. In that case, an architectural characterization of the old system is
a demolition plan, not a blueprint.

## What to preserve

What must survive the refactor is not the architecture. It is the behavior at
the boundaries:

- What external interfaces exist (APIs, CLIs, UIs, integrations).
- What each interface accepts as input and produces as output.
- What side effects occur (database writes, emails sent, events emitted).
- What users see and can do.
- What business rules and invariants the system enforces.
- What happens when things go wrong.

This is the behavioral contract. If the system behaves the same way at its
boundaries after the refactor, the refactor is correct — regardless of how
much the internal structure changed.

## The sequence

### Step 1: Characterize the behavior

Produce a behavioral characterization of the existing system. Use the
characterization instruction in the parent directory
(characterisation-instruction.md). Focus on external interfaces, observable
behaviors, business rules, and invariants.

This is your regression specification. Everything in this document must still
be true when you are done.

Do not describe the internal architecture in this step. Describe what the
system does, not how it is built.

### Step 2: Design the new architecture

Write the target architecture from scratch. Let the domain tell you what the
modules should be. Do not start from the current code and try to improve it
incrementally in your head — that anchors you to the existing structure.

Define:

- Modules and their responsibilities.
- Interfaces between modules.
- The dependency graph (which modules may know about which others).
- Data flow (what data moves between modules, in what form).
- State ownership (which modules hold state, what kind, what lifecycle).
- Failure boundaries (what can fail independently).

Use the architectural specification document (architectural-specification.md)
as your reference for completeness.

Mark each constraint as essential (this is a deliberate design decision that
must be maintained) or incidental (this is a reasonable default that can be
changed if a good reason arises).

### Step 3: Map old behaviors onto the new architecture

Take each behavior from Step 1 and determine where it lands in the new
architecture from Step 2. This is where you discover the hard parts:

- **Clean mappings.** A behavior maps entirely to one module. This is the
  easy case. Implement it in the new module, verify it against the behavioral
  characterization.
- **Smeared behaviors.** A behavior is currently spread across multiple modules
  and must be consolidated into one. You need to identify all the places it
  currently lives and bring them together.
- **Hidden couplings.** Two modules that seem independent turn out to share
  state, a database table, a cache, or a side effect. Your new architecture
  must account for this coupling — either by making it explicit in the
  interface or by eliminating it.
- **Contradictions.** A behavior relies on architectural properties of the old
  system that the new architecture does not have. You must either adjust the
  new architecture or change the behavior (with stakeholder agreement).

Document the mapping. For each behavior, note which module in the new
architecture owns it and what changes are required.

### Step 4: Plan the migration

You now have three documents: the behavioral characterization (what must be
preserved), the target architecture (where you are going), and the mapping
(how behaviors move from old to new).

Plan the migration as a sequence of steps. Each step should:

- Move one behavior or one module boundary from the old shape to the new shape.
- Leave the system in a working state after the step is complete.
- Be verifiable against the behavioral characterization.
- Be small enough that if something goes wrong, you can revert it.

Order the steps to minimize risk. Start with the changes that reduce coupling
— splitting a tangled module into two, introducing an interface where a direct
dependency exists. These make subsequent steps easier.

Avoid big-bang migrations where you rewrite everything and switch over at once.
The risk is proportional to the size of the change. Small steps with
verification after each one catch problems early.

### Step 5: Execute and verify

Execute each step. After each step:

- Run the behavioral characterization against the system. Does it still
  behave the same way at the boundaries?
- Review the architectural constraints. Does the system now conform more
  closely to the target architecture?
- Update the behavioral characterization if you discover behaviors you missed.
- Update the target architecture if you discover constraints you did not
  anticipate.

The behavioral characterization and the target architecture are living
documents. They converge toward accuracy as you execute the migration. This is
the same iterative convergence we see in specification work generally — the
document gets more precise as you discover what was ambiguous or missing.

## When to stop

The migration is complete when:

- All behaviors from the characterization are verified against the new system.
- The system conforms to the target architecture.
- The behavioral characterization and the target architecture are consistent
  with each other and with the running system.

Perfection is not the goal. The goal is that the system is maintainable: each
module has a clear responsibility, interfaces are crisp, dependencies flow in
one direction, and a developer new to the system can understand any single
module without understanding all of them.

## What if you cannot stop the world

Most real refactors happen while the system is in production and new features
are being developed. This creates tension: the old architecture is the one
developers are working in, but the new architecture is the one you are moving
toward.

Strategies:

- **Strangle pattern.** Build new modules in the new architecture alongside
  the old ones. Route traffic to the new modules one behavior at a time. The
  old modules shrink until they are empty and can be deleted.
- **Branch by abstraction.** Introduce an interface in front of the module you
  want to replace. Point all callers at the interface. Build the new
  implementation behind the interface. Switch over when ready.
- **Feature freeze on the old module.** If a module is actively being
  refactored, new features that would touch it are implemented in the new
  architecture instead. This requires coordination but prevents the old
  module from growing while you are trying to shrink it.

In all cases, the behavioral characterization is your safety net. Run it
frequently. Update it when behaviors change intentionally. Trust it to catch
unintentional changes.
