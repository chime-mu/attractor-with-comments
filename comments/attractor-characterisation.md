# Attractor: Behavioral Characterization

This document describes what the Attractor system does, written as a behavioral
inventory in plain English. It is intended for a human to read and notice what is
missing. It covers the three-layer stack: the unified LLM client, the coding
agent loop, and the pipeline orchestrator.

---

## What the system is

Attractor is a pipeline runner for multi-stage AI workflows. You define a
workflow as a directed graph using Graphviz DOT syntax. Nodes are tasks — LLM
calls, human review points, conditional branches, parallel fan-outs. Edges
define the flow between them. The engine traverses the graph, executing each
node through a handler, passing context between them.

Underneath the pipeline runner sits a coding agent — an autonomous system that
pairs an LLM with developer tools (file reading, editing, shell execution,
search) through an agentic loop. The agent takes a natural language instruction,
plans a solution, and executes it by reading files, editing code, and running
commands until the task is done.

Underneath the coding agent sits a unified LLM client — a single interface that
talks to OpenAI, Anthropic, and Google Gemini through their native APIs, handling
all the translation so that everything above it is provider-agnostic.

---

## Layer 1: The unified LLM client

### Connecting to providers

The client reads API keys from environment variables. If OPENAI_API_KEY is set,
the OpenAI adapter is registered. If ANTHROPIC_API_KEY is set, the Anthropic
adapter is registered. If GEMINI_API_KEY is set, the Gemini adapter is
registered. Only providers with keys present are available. The first registered
provider becomes the default.

You can also construct the client programmatically with explicit adapter
instances, custom base URLs, and custom headers.

### Sending requests

You build a Request with a model identifier, a list of messages, and optional
parameters (temperature, max tokens, tools, response format, reasoning effort).
The model string is the provider's native identifier — "claude-opus-4-6",
"gpt-5.2", "gemini-3-flash-preview". The client routes to the right adapter
based on a provider field, or uses the default.

There are two low-level methods: complete() blocks until the response is ready,
stream() returns an async iterator of events as tokens arrive. Neither retries
automatically.

There are three high-level functions: generate() wraps complete() with tool
execution loops and retries, stream() does the same for streaming, and
generate_object() adds structured output with schema validation.

### Messages and content

A message has a role (system, user, assistant, tool, developer) and a list of
content parts. Content parts can be text, images (URL, base64, or local file
path), audio, documents, tool calls, tool results, or thinking blocks.

Images sent as local file paths are read, MIME-typed by extension, base64-encoded,
and sent using the provider's inline format. Each provider has different
conventions for image upload; the adapter handles the translation.

Thinking blocks from Anthropic carry a signature that must be round-tripped
verbatim in subsequent messages. Redacted thinking blocks are opaque and passed
through as-is.

### Provider-specific translation

Each adapter speaks the provider's native API:

- OpenAI uses the Responses API. System messages become the instructions
  parameter. Tool calls and results are top-level input items. Reasoning tokens
  are reported in usage.
- Anthropic uses the Messages API. System messages are extracted to a system
  parameter. Messages must strictly alternate between user and assistant roles.
  Tool results appear as blocks inside user messages. max_tokens is always
  required.
- Gemini uses the native Gemini API. System messages become systemInstruction.
  Tool calls arrive as complete objects, not incrementally. The adapter generates
  synthetic unique IDs for tool calls because Gemini does not assign them.

### Tool calling

You define tools with a name, description, JSON Schema parameters, and an
optional execute handler. When the execute handler is present, the high-level
generate() function automatically executes tool calls and feeds results back to
the model in a loop. Without a handler, tool calls are returned to the caller.

When the model returns multiple tool calls in one response, they are all executed
concurrently. All results are sent back in a single continuation request. If
some executions fail, error results are sent alongside successes — the batch is
not aborted.

Tool choice can be set to auto (model decides), none (no tools), required (must
use a tool), or named (must use a specific tool). Anthropic does not support
tool_choice "none" when tools are present; the adapter omits the tools array
instead.

### Structured output

generate_object() enforces a JSON Schema on the response. OpenAI uses native
json_schema mode. Gemini uses native responseSchema. Anthropic has no native
structured output, so the adapter either injects schema instructions into the
prompt or uses tool-based extraction.

### Streaming

Stream events follow a start/delta/end pattern for text, reasoning, and tool
calls. This allows multiple concurrent segments and correlating deltas to their
segment. The FINISH event carries the complete accumulated response with usage
data.

Provider streaming formats differ. OpenAI Responses API uses event-typed SSE.
Anthropic uses SSE with content block lifecycle events. Gemini uses SSE or
newline-delimited JSON with complete function calls in single chunks.

### Error handling and retry

Errors are classified into a hierarchy: authentication, access denied, not found,
invalid request, rate limit, server error, content filter, context length, quota,
timeout, abort, network, stream, invalid tool call, no object generated, and
configuration errors.

Each error carries a retryable flag. Rate limits, server errors, timeouts, and
network errors are retryable. Authentication, access denied, not found, and
invalid request errors are not. Unknown errors default to retryable.

Retry uses exponential backoff with jitter. Default: 2 retries, 1-second base
delay, 2x multiplier, 60-second maximum. When the provider sends a Retry-After
header within the max delay, that delay is used instead. When Retry-After
exceeds the max, the error is raised immediately.

Retries apply per-step, not to entire multi-step operations. Streaming does not
retry after partial data has been delivered.

### Prompt caching

OpenAI and Gemini cache automatically. Anthropic requires explicit cache_control
annotations; the adapter injects them automatically for system prompts, tool
definitions, and conversation prefixes. Cached tokens cost 90% less on
Anthropic. All providers report cache statistics mapped to cache_read_tokens and
cache_write_tokens in Usage.

### Middleware

The client supports middleware for cross-cutting concerns. Middleware wraps
provider calls and can inspect or modify requests and responses. Execution order
follows the onion pattern: request phase runs in registration order, response
phase runs in reverse. Middleware also applies to streaming, wrapping the event
iterator.

### Model catalog

The client ships with a catalog of known models including their provider,
context window, capabilities, and costs. The catalog is advisory — unknown model
strings pass through. Lookup functions return model info by ID, list models by
provider, or find the latest model with a specific capability.

---

## Layer 2: The coding agent loop

### Session

The Session is the central orchestrator. It holds conversation history, a
provider profile (tools and system prompt for the active model), an execution
environment (where tools run), an event emitter, configuration, and queues for
steering and follow-up messages.

Session states: idle (waiting for input), processing (running the loop),
awaiting input (model asked the user a question), closed (terminated). An abort
signal transitions from any state to closed.

### The agentic loop

When the user submits input, the session enters the processing state. It drains
any pending steering messages, then enters a loop:

1. Check limits (round limit, turn limit, abort signal).
2. Build the LLM request: system prompt from the provider profile, conversation
   history converted to messages, tool definitions from the profile.
3. Call the LLM via the unified client (complete, not generate — the agent
   manages its own loop).
4. Record the assistant's response in history.
5. If no tool calls, break (natural completion).
6. Execute tool calls through the execution environment.
7. Drain any steering messages injected during tool execution.
8. Check for loops.
9. Repeat.

After the loop, if follow-up messages are queued, process the next one
recursively. Otherwise return to idle.

### Provider profiles

Each LLM provider has a profile that defines the tools and system prompt
optimized for that model family. The principle is provider alignment: use the
exact same tools and system prompt that the model was trained and evaluated
against, then extend from there.

OpenAI models use apply_patch (v4a diff format) for editing. Anthropic models
use old_string/new_string exact match replacement. Gemini models use their own
conventions. Forcing a universal toolset on all models produces worse results.

Custom tools can be registered on top of any profile. Name collisions are
resolved by latest-wins.

### Tools

All profiles include: read_file (with line numbers, offset/limit), write_file,
edit_file (or apply_patch for OpenAI), shell (command execution with timeout),
grep (regex search), and glob (file pattern matching).

The shell tool spawns commands in a new process group. Default timeout is 10
seconds (120 for Anthropic convention). On timeout: SIGTERM, wait 2 seconds,
SIGKILL. Environment variable filtering excludes API keys, secrets, tokens, and
passwords by default.

### Tool output truncation

Tool output is truncated before being sent to the LLM. Character-based
truncation runs first (handles pathological cases like single lines that are
megabytes long), then line-based truncation runs as a readability pass.

Truncation uses a head/tail split: keep the beginning and end, remove the
middle, insert a visible marker explaining what was removed. The full
untruncated output is always available through the event stream.

Default limits: read_file 50K chars, shell 30K chars / 256 lines, grep 20K
chars / 200 lines, glob 20K chars / 500 lines.

### Steering

The host application can inject messages into the conversation between tool
rounds. steer() queues a message for injection after the current tool round.
follow_up() queues a message for after the current input completes entirely.
Steering messages appear as user-role messages to the model.

### Loop detection

The agent tracks tool call signatures (name + arguments hash). If the last N
calls (default 10) contain a repeating pattern of length 1, 2, or 3, a warning
is injected telling the model to try a different approach.

### Reasoning effort

Configurable as low, medium, high, or null (provider default). Maps to
reasoning token budget on OpenAI, thinking budget on Anthropic, thinkingConfig
on Gemini. Changeable mid-session; takes effect on the next LLM call.

### System prompts

The system prompt is assembled from layers: provider-specific base instructions,
environment context (platform, git branch, working directory, date, model),
tool descriptions, project-specific instructions (AGENTS.md, CLAUDE.md,
GEMINI.md, .codex/instructions.md), and user overrides. Later layers take
precedence. Project docs have a 32KB budget. Only files matching the active
provider profile are loaded, except AGENTS.md which is always loaded.

### Subagents

The parent agent can spawn child sessions for scoped tasks. Each subagent has
its own conversation history but shares the parent's execution environment
(same filesystem). Default maximum nesting depth is 1 — subagents cannot spawn
sub-subagents. The parent can send messages to a running subagent, wait for
completion, or terminate it.

### Event system

Every agent action emits a typed event: session start/end, user input, assistant
text (start/delta/end), tool call (start/output delta/end), steering injected,
turn limit, loop detection, error. Events are delivered via async iterator.
TOOL_CALL_END events carry the full untruncated output; the LLM receives the
truncated version.

### Context window awareness

The agent estimates token usage (1 token ~ 4 characters) and emits a warning
when usage exceeds 80% of the context window. No automatic compaction — the
host application decides what to do.

### Error handling

Tool execution errors are caught and sent to the LLM as error results, giving
the model a chance to recover. Session-level errors (authentication, context
overflow) surface immediately. The graceful shutdown sequence: cancel LLM
stream, SIGTERM all processes, wait 2 seconds, SIGKILL, flush events, emit
session end, clean up subagents, transition to closed.

---

## Layer 3: The pipeline orchestrator

### Pipeline definition

Pipelines are defined as DOT digraphs. Graph-level attributes configure the
pipeline: goal (natural language description of what the pipeline achieves),
model_stylesheet (CSS-like rules assigning LLM models per node), retry policy
defaults, and interviewer configuration.

Each node is a DOT node with attributes: prompt (the instruction for the LLM),
handler class, max_retries, timeout, goal_gate (boolean — does this node require
explicit success validation?), and retry/fallback targets.

Each edge is a DOT edge with attributes: condition (expression evaluated against
node output), label, weight (for priority), thread_id (for context scoping),
and fidelity (how much context to carry: full, truncate, compact, summary).

### Node handlers

The engine dispatches each node to a handler based on its class attribute:

- **start**: Pipeline entry point. No-op. Passes through.
- **exit**: Pipeline exit point. No-op. Collects final output.
- **codergen** (default): LLM task execution. Sends the prompt to the coding
  agent, collects the result. This is where the actual AI work happens.
- **wait.human**: Human-in-the-loop gate. Pauses execution and emits an event
  asking for human input. Resumes when the human responds.
- **conditional**: Evaluates conditions on the incoming context and routes to
  the appropriate outgoing edge. No LLM call.
- **parallel**: Fan-out. Launches multiple downstream branches concurrently.
- **parallel.fan_in**: Fan-in. Waits for all parallel branches to complete and
  consolidates their results.
- **tool**: External tool execution. Runs a shell command or API call directly,
  without an LLM.
- **stack.manager_loop**: Supervisor loop. Runs a sub-pipeline repeatedly,
  evaluating results each iteration, until a goal is met or a limit is reached.

### Edge selection

When a node completes, the engine selects the next edge using a five-step
priority algorithm:

1. Evaluate condition expressions on outgoing edges. The first edge whose
   condition is true wins.
2. If the node's outcome includes a preferred_label, match it against edge
   labels.
3. If the node's outcome includes suggested next node IDs, match them.
4. Fall back to edge weights (higher weight wins).
5. Lexical tiebreak on edge target node IDs.

### Run lifecycle

A pipeline run goes through phases: PARSE (read and parse the DOT), VALIDATE
(check for structural errors), INITIALIZE (set up context and state), EXECUTE
(traverse the graph), FINALIZE (collect results and clean up).

### Goal gates

When a node has goal_gate set to true, the engine validates the output against
the node's goal before proceeding. If the goal is not met, the node is retried
(up to max_retries). This is the mechanism for ensuring quality at critical
stages.

### Retry and failure

Nodes can specify max_retries and a retry target (which node to jump to on
retry). Failed nodes can also specify a fallback target (a different node to
try instead). Retry uses exponential backoff. If all retries are exhausted, the
engine follows the fail edge if one exists, or halts the pipeline.

### Context and state

The pipeline maintains a context — a key-value store that nodes read from and
write to. Each node's outcome can include context_updates that are merged into
the context after execution.

Context fidelity on edges controls how much data flows between nodes:
- full: pass everything
- truncate: pass with character limits
- compact: pass only explicitly declared outputs
- summary: pass a summarized version

### Checkpointing

The engine can serialize its state to a checkpoint at any point during
execution. A checkpoint captures the current node, the context, the run phase,
and the status of all nodes. Checkpoints enable crash recovery and pause/resume
— the engine can be stopped and restarted from the last checkpoint.

### Model stylesheet

A CSS-like syntax for assigning LLM models to nodes. Rules match nodes by
class, ID, or attribute selectors. More specific rules take precedence. This
allows a pipeline author to say "use the expensive model for code review, the
cheap model for formatting" without changing individual node definitions.

### Transforms

AST-level graph modifications that run after parsing but before execution.
Transforms can add, remove, or modify nodes and edges. This enables pipeline
composition — merging sub-pipelines into a parent graph, injecting standard
patterns (like logging or approval gates), or conditionally restructuring the
graph based on configuration.

### Human-in-the-loop (interviewer pattern)

The wait.human handler implements an interviewer protocol. The system presents
information to the human (what the pipeline has done so far, what it needs to
know), the human responds, and the pipeline continues with the human's input
incorporated into the context.

This is not just an approval gate. The human can provide new information,
redirect the pipeline, or make decisions that affect downstream nodes. The
pipeline can include multiple human touchpoints at different stages.

### Condition expression language

Edge conditions use an expression language that evaluates against the context
and the most recent node outcome. The language supports comparisons, boolean
logic, string matching, and access to nested context values. Conditions
determine which branch the pipeline takes after a node completes.

### Validation and linting

Before execution, the engine validates the graph: every node must be reachable
from start, every path must reach exit, node attributes must be valid for their
handler class, edge conditions must parse correctly, the model stylesheet must
be valid. Validation errors are reported with node/edge locations.

### Pipeline composition

Pipelines can reference sub-pipelines. A node can point to another DOT file,
which is parsed and inlined into the parent graph. The stack.manager_loop
handler can run a sub-pipeline iteratively, evaluating results each time.
Graphs can also be merged — combining two pipeline definitions into one,
connecting their nodes via new edges.

### Serving modes

The pipeline can be invoked through an HTTP API (POST to /pipelines with a DOT
definition), through a CLI (pass a DOT file path), or programmatically as a
library.

---

## What crosses all three layers

### Event-driven throughout

Every layer emits typed events. The LLM client emits stream events. The coding
agent emits session events. The pipeline engine emits execution events. A host
application (CLI, web UI, IDE plugin) can observe the full stack through a
single event stream.

### Provider agnosticism throughout

The choice of LLM provider is deferred as late as possible. The pipeline
definition does not name providers. The model stylesheet maps to model
identifiers. The coding agent uses provider profiles. The LLM client routes by
provider string. Switching from Anthropic to OpenAI is a configuration change,
not a code change.

### Tech stack independence

All three specs are language-agnostic. Data structures use neutral notation.
Code samples are pseudocode. The same specs can produce a Rust implementation,
a TypeScript implementation, or a Python implementation.

---

## Behaviors not covered in this characterization

This section exists so that a reader can explicitly evaluate whether these
omissions are acceptable.

- **Authentication and authorization.** Who is allowed to run pipelines, submit
  agent input, or access the API? No user model or permission system is
  described.
- **Persistence.** Where are pipeline definitions stored? How are run histories
  retained? What database, if any, backs the system?
- **Observability.** Events are emitted, but how are they collected, stored,
  queried, or visualized? No logging, metrics, or tracing system is described.
- **Deployment.** How is the system packaged, deployed, scaled, or updated? No
  container images, process management, or infrastructure is described.
- **Multi-tenancy.** Can multiple users run pipelines concurrently? How is
  isolation maintained between runs? How are resources allocated?
- **Cost management.** Token usage is tracked, but there is no budget system,
  spending alerts, or cost allocation.
- **Versioning.** Pipeline definitions evolve. How are versions tracked? Can you
  roll back to a previous version? Is there a migration path for breaking
  changes to the DSL?
- **Testing.** How do you test a pipeline definition before running it for real?
  Is there a dry-run mode, a mock provider, or a simulation environment?
- **Security boundaries.** The execution environment abstraction provides
  isolation options, but no threat model, sandboxing policy, or security audit
  framework is described.
- **Frontend.** The system is headless. No UI is specified — not for pipeline
  authoring, not for monitoring runs, not for human-in-the-loop interaction.
  The event stream is the interface contract; everything visual is out of scope.
- **Collaboration.** Can multiple people work on a pipeline simultaneously? Is
  there conflict resolution for concurrent edits?
- **Rate limiting and backpressure.** The LLM client handles provider rate
  limits, but what about system-level rate limiting? If 100 pipelines are
  submitted simultaneously, what happens?
- **Data governance.** What data flows through the system? Where does context
  go? Are there retention policies, PII handling rules, or audit trails?
