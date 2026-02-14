# English as a Convergence Medium

## The claim that needs qualifying

Attractor's specifications are written in English. It is tempting to frame this
as "English as a programming language." But that framing misses what is actually
happening and obscures the real strengths and limits of the approach.

## Where English works: formal domains

The Attractor specs describe pipelines, state machines, handler registries, edge
selection algorithms. These are formal structures with unambiguous semantics.
English maps cleanly onto them because the underlying domain has inherent
formality. The English is a readable encoding of structure that *could* be
expressed formally but gains flexibility by staying informal:

- It is tech-stack independent. The same spec can produce a Rust, TypeScript,
  or Python implementation. The choice can be made late, per-component, or
  changed entirely.
- It is reviewable by humans who don't know the target language.
- It defers commitment without sacrificing precision where precision exists.

## Where English struggles: visual and spatial domains

"Emits typed events for any frontend to consume" is a clean interface spec. But
what about the frontend itself?

English handles some aspects of frontends well: component hierarchy, data flow,
user flows, constraints. But it struggles with:

- **Spatial relationships.** "The label sits 8px below the node circle,
  centered, truncated with ellipsis at the node boundary" is already fighting
  the medium. And that is one element out of thousands.
- **Visual aesthetics.** "Clean and modern" means nothing. "A muted blue" means
  a thousand different hex values.
- **Interaction feel.** "The node snaps into place smoothly" hides dozens of
  decisions: easing curve, duration, overshoot, drag vs release behavior.
- **Emergent composition.** You can describe each element correctly and still get
  something that looks wrong when assembled. Visual harmony is not compositional
  the way data pipelines are.

Frontend specification is high-bandwidth and low-formality. A pipeline graph has
maybe 50 meaningful parameters. A single UI screen has thousands of visual
decisions, most of which humans make by looking, not by reasoning.

## The formal languages exist

Alan Kay's STEPS project (VPRI, 2006-2012) proved that visual domains *do* have
formal structure. Dan Amelang's Nile language expressed a complete 2D vector
graphics renderer in a few hundred lines of mathematical stream notation. The
full stack — Nile for rendering, Gezira for vector graphics, KScript for
reactive UI — showed compression ratios of 100x over conventional
implementations.

The problem is not that visual formality is missing. The formal languages exist.
The problem is that humans do not think in them.

## How humans actually think about visual things

David Besier's *Mathematica* illustrates that mathematical understanding is
deeply visual and spatial. Mathematicians do not derive a proof and then draw the
diagram. They draw the diagram and *see* the proof. The formalism comes after.

The same applies to design. A designer does not deduce that a sidebar should be
240px from first principles. They see it at 200px, see it at 280px, and
*recognize* which is right. The formal specification is the output of a visual
search process, not an input to one.

This means the iterative approach to frontend specification — generate, look,
adjust — is not a workaround for inadequate tools. It is how visual cognition
works. The looking *is* the thinking. We are not failing to specify; we are
searching, and search requires seeing candidates.

## English as convergence medium

The reframing: English is not a programming language. It is a **convergence
medium**. Specifications get more precise over time as the author and the
implementing agent discover gaps together. Each ambiguity found and resolved is a
delta applied to a living document.

The Attractor specifications themselves are evidence for this. Nobody wrote 5,700
lines of precise pipeline semantics from a complete mental model in one pass.
The specs were built iteratively — write something, try to build from it,
discover what is ambiguous or missing, refine the spec, repeat. The spec is the
artifact of an iterative search, not the starting point.

This suggests two different modes of convergence depending on the domain:

- **Formal domains** (pipelines, protocols, state machines): English encodes
  structure that has inherent formality. Convergence happens through logical
  validation — the agent implements, hits an ambiguity, the spec gets refined.
  Completion is when the goal gate passes.

- **Visual domains** (UI, layout, aesthetics): English serves as a delta
  language within a tight iteration loop. The LLM generates candidates, but the
  human eye is the evaluation function. Completion is when the human says it is
  done.

Both processes are iterative. The difference is what performs the evaluation.

## Implications for migration: English as characterization

When migrating software to a new tech stack, the standard approach is to write
characterization tests — API-level tests for backends, Playwright or visual
regression tests for frontends. The core problem with these tests is not writing
them. It is knowing if you have enough of them.

A Playwright test suite might be 2,000 lines of selectors and assertions. A
developer reviewing it can verify each test is correct, but cannot easily see
what is absent. The negative space is invisible.

English inverts this. A behavioral description like "the invoice page displays
line items sorted by date, each showing description, quantity, unit price, and
total" lets a human immediately think "what about discounts? What about currency
formatting?" The gaps are legible because the reader's mental model fills in what
the spec does not mention.

This suggests a two-layer approach to characterization:

1. **Behavioral inventory** in English — a reviewable list of everything the
   system does, optimized for a human to spot gaps. Broad, readable, complete.

2. **Precise specs** per behavior — detailed enough to implement against,
   refined iteratively as the implementing agent hits ambiguities.

The first layer is what you review before migration. The second is what you
converge on during migration. The gap between them is where the iterative loop
lives — the agent implements from the inventory, hits an ambiguity, inspects the
existing system or asks, and the precise spec grows.

Characterization testing reframed as a convergence process rather than a
snapshot.
