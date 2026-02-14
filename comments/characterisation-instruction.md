# Instruction: Produce a Behavioral Characterization of Existing Software

You are being asked to produce a behavioral characterization of a piece of
software. The purpose of this characterization is to enable a major refactor.
A human will read your output and use it to verify that the software still
behaves the same way after the refactor is complete.

Your output must be optimized for a human to read and notice what is missing.
The most important property of your characterization is not that it is
correct — it is that gaps are visible. A human reviewing your output should
be able to think "wait, what about X?" when X is absent. This means you must
write in plain, concrete English organized by behavior, not by file or module.

---

## Prerequisites

Before you begin, establish what kind of software you are characterizing and
what tools are available to you.

### Source code access

You need access to the full source code of the software. If you do not have
it, stop and say so.

### Running application

If the software can be started and interacted with, it should be running and
accessible to you. A running application lets you verify behaviors rather than
inferring them from code alone.

### Visual inspection tool

If the software has a graphical user interface — a web application, a desktop
application, a mobile application — you need a visual inspection tool such as
Playwright MCP, or a similar tool that can navigate the UI, take screenshots,
and inspect the DOM or equivalent element tree.

Without a visual inspection tool, your characterization of visual behavior
will be limited to what can be inferred from source code. This is unreliable.
Code describes what the UI is supposed to do; only visual inspection confirms
what it actually does. If a visual inspection tool is not available, state
this limitation prominently at the top of your output.

### API access

If the software exposes an API (REST, GraphQL, gRPC, CLI, message queue, or
any other programmatic interface), you should be able to call it. If you
cannot call it, you can still characterize the API from code, but flag that
the characterization is inferred rather than verified.

---

## Process

Work in the following order. This order reflects priority: external behaviors
matter most for refactoring correctness, internal structure matters least.

### 1. Identify external interfaces

Find every way the software communicates with the outside world:

- **API endpoints.** HTTP routes, GraphQL operations, gRPC services, CLI
  commands, WebSocket channels. For each: what input does it accept, what
  output does it produce, what side effects does it have.
- **User interface.** Pages, screens, views, dialogs. For each: what does the
  user see, what can the user do, what happens when they do it.
- **Integrations.** External services the software calls: databases, third-party
  APIs, message queues, file systems, email, payment processors. For each: what
  data flows in each direction, what happens when the external service is
  unavailable.
- **Events and notifications.** Outbound events the software emits: webhooks,
  email notifications, push notifications, log entries that external systems
  depend on.
- **Configuration.** Environment variables, config files, feature flags,
  command-line arguments. For each: what does it control, what is the default,
  what happens when it is missing.

### 2. Characterize each external interface

For each interface you identified, describe its behavior in English. Write at
the level of "what a user or caller would observe," not "what the code does
internally."

Good: "Submitting a payment with an expired card returns a 402 error with a
message explaining the card was declined. The order remains in pending state.
No charge is attempted."

Bad: "The PaymentService.process() method catches CardExpiredException and
returns an error response."

The first describes observable behavior. The second describes implementation.
After a refactor, the implementation will change but the observable behavior
must not.

### 3. Characterize visual behavior (if applicable)

If the software has a GUI and you have a visual inspection tool:

- Navigate to every distinct screen or page. Take a screenshot of each.
- Identify the visual hierarchy: what is prominent, what is secondary, what is
  hidden until interaction.
- Document state-dependent displays: what changes when the user is logged in
  vs. logged out, when data is empty vs. populated, when an operation succeeds
  vs. fails.
- Document interactive behaviors: what happens when you click, hover, type,
  scroll, drag, resize. Focus on state transitions, not pixel-level details.
- Document responsive behavior: what changes at different viewport sizes, if
  applicable.

Be explicit about what you can and cannot verify:

- **You can verify:** presence of elements, text content, navigation flow,
  form behavior, error states, layout structure, color and typography (from
  computed styles), element visibility and ordering.
- **You cannot evaluate:** whether the design looks good, whether spacing
  feels balanced, whether animations feel smooth, whether the overall
  experience is coherent. These require human judgment. Flag them as
  "requires human visual review."

### 4. Characterize core business logic

Identify the central domain concepts and the rules that govern them. This is
the layer between the external interfaces and the internal plumbing.

- **Entities and their lifecycles.** What are the main objects in the system?
  What states can they be in? What transitions are allowed? What triggers
  each transition?
- **Invariants.** What must always be true? "An order cannot be shipped without
  a payment." "A user cannot belong to more than 5 teams." These are the
  rules that a refactor must preserve.
- **Calculations.** Any non-trivial computation: pricing, scoring, ranking,
  scheduling, matching. Describe the inputs, the logic, and the expected
  output. Include edge cases if you can identify them.
- **Authorization rules.** Who can do what? What roles, permissions, or
  ownership checks gate each action?

### 5. Identify implicit behaviors

These are behaviors that are easy to miss because they are not primary
features:

- **Error handling.** What happens when things go wrong? Not just the error
  message, but the system's state afterward. Does it roll back? Does it
  leave partial state? Does it retry?
- **Concurrency behavior.** What happens when two users do the same thing at
  the same time? Is there locking, queuing, last-write-wins, or conflict
  detection?
- **Performance-sensitive paths.** Are there caching layers, pagination limits,
  rate limits, or batch size constraints that affect behavior?
- **Side effects.** Does creating an entity trigger an email? Does deleting one
  cascade to related entities? Does updating a field recalculate a derived
  value?
- **Defaults and fallbacks.** When optional data is missing, what does the
  system assume? When a feature flag is off, what is the behavior?

### 6. Use existing tests as a source

Read the test suite. Tests are an existing characterization, but they are
written for machines, not humans. Translate the important ones:

- What scenarios do the tests cover? List them in English.
- What scenarios are conspicuously absent? If the system handles payments but
  there are no tests for refunds, note that.
- Are there integration tests that exercise the full stack? What do they
  verify?
- Are there visual regression tests or screenshot tests? What do they capture?

Do not simply list test names. Extract the behaviors they verify and fold
them into your characterization.

---

## Output format

Write a single document with the following structure:

### Header

State what software you characterized, when, and what tools you used. State
any limitations: "No visual inspection tool was available, so UI behavior is
inferred from code." "The application was not running, so API behavior is
inferred from route definitions and tests."

### Behavioral inventory

Organize by domain area, not by technical layer. Group related behaviors
together. For example, "Payments" should include the API endpoints, the UI
screens, the business rules, and the error handling for payments — not
scattered across separate sections.

For each behavior, write one or more plain English statements describing what
the system does. Be concrete. Include specific values where they matter
(status codes, error messages, limits, defaults).

### Visual inventory (if applicable)

For each screen or page: a description of what appears, what the user can do,
and how it responds to interaction. Reference screenshots if you took them.

### Behaviors not covered

List anything you chose not to characterize, could not access, or suspect
exists but could not verify. This section is critical. It tells the human
reviewer where to focus their own inspection.

### Questions for the team

List anything ambiguous: behaviors where the code does one thing but you
suspect the intent was different, edge cases where behavior seems accidental
rather than deliberate, inconsistencies between the UI and the API.

---

## Principles

**Describe what, not how.** "The search returns results ranked by relevance"
not "The search uses Elasticsearch with a BM25 scoring function." The
implementation is what will change in the refactor. The behavior is what must
be preserved.

**Be concrete over complete.** A specific statement like "creating a user
with a duplicate email returns 409 Conflict" is more useful than a vague
statement like "the system validates user input." The specific statement can
be verified. The vague statement cannot.

**Flag uncertainty.** If you are not sure whether a behavior is intentional
or accidental, say so. "The API returns a 200 with an empty body when the
resource is not found. This may be a bug rather than intended behavior."

**Prefer observable over inferred.** If you can call the API and see the
response, that is stronger evidence than reading the code that constructs
the response. If you can take a screenshot, that is stronger evidence than
reading the component that renders the page. Always state which method you
used.

**The human completes the picture.** Your characterization will not be
complete. It cannot be. The value is in giving the human a document where
they can see what you found and notice what you did not. Structure your
output to make that noticing as easy as possible.
