---
name: maintainable-code
description: >-
  Use when writing, modifying, refactoring, or reviewing production code in any
  language. Keep behavior understandable in one pass through clear control flow,
  local decisions, useful comments, and visible side effects. Follow project
  conventions. Exclude generated output and requests for minification, code golf,
  or intentionally compressed code.
---

# Maintainable code

> Can a competent developer who knows the language but is new to this codebase
> read the implementation in one pass, explain what happens and why, and know
> where to change it?

Make the operation easy to skim and the details easy to follow. A reader should
be able to trace the normal path, spot exceptions, and find the point where
state changes without repeatedly jumping between files.

The uppercase terms MUST, MUST NOT, SHOULD, SHOULD NOT, and MAY carry their
BCP 14 meanings under [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119.html)
and [RFC 8174](https://www.rfc-editor.org/rfc/rfc8174.html). Depart from a
SHOULD or SHOULD NOT only for a specific reason after weighing the consequences.

## Resolve tradeoffs

Protect correctness, security, and contracts first. Meet the request and
project constraints, then follow the local architecture and idioms. Within
those bounds, favor readability, ease of change, and debugging. Account for
the real workload. Use conciseness to break ties.

- You MUST follow applicable project instructions, linter rules, and formatter
  configuration. Inspect nearby code and relevant configuration before editing.
  If a formatter produces a dense expression, simplify the expression itself.
- You SHOULD use the clearest established pattern in the affected subsystem.
  A tangled function nearby is weak evidence of a convention. Write clear new
  code and leave surrounding code alone unless it complicates the change.
- You MUST preserve behavior, external APIs, persisted formats, and meaningful
  guarantees except where the requested change calls for different behavior.
  Preserve relevant validation, types, tests, and documented constraints.
- You MUST keep changes within scope. Discuss breaking changes and substantial
  refactors first. Flag consequential unrelated debt briefly and ask for
  explicit consent before fixing it. Leave incidental style issues alone.

## Keep a business operation together

Start with the simplest cohesive implementation. Parsing, validating, and
saving customers can all belong to one import operation. Length alone says
little about whether the reader can follow it.

Before adding a helper, class, interface, module, dependency, or layer,
silently ask what problem it solves, what the reader will need to look up,
and whether keeping the behavior here would be clearer.

- You SHOULD keep straightforward steps in reading order. Prefer public entry
  points first, then private helpers in the order the reader encounters them,
  where language and project conventions allow.
- Extract a helper when its name lets the reader understand the caller while
  safely deferring a substantial detail, or when it centralizes a shared rule.
  Keep the decision visible at the call site if the reader needs it there.
- You SHOULD reserve separate files or layers for significant complexity,
  genuine independent responsibilities, or an established architectural
  boundary. Several one-line methods can cost more to read than one cohesive
  function.
- Share knowledge that must change together. Two identical calculations MAY
  stay separate when different policies govern them. Ask whether changing one
  would require changing the other for the same reason.
- You MAY support foreseeable variation early. Look for an upcoming requirement,
  an existing variation, a domain expectation, or a credible use case that is
  cheap to accommodate now. Scale the design to that evidence. An optional
  parameter can be enough.
- Prefer existing dependencies and language facilities. Justify a new package
  by its maintenance benefit. Use established implementations of sensitive
  primitives. Apply design patterns only where they fit the project and solve
  a concrete problem.

## Write for a single pass

**Give decisions names.** Use precise domain nouns, verbs that reveal effects,
and predicates such as `canRenew`. Prefer `userIds` and `user` to `data` and
`u`. Keep conventional short names in obvious contexts. Name policy values
and units near their use. Promote them to shared configuration only when their
scope or variability warrants it.

**Keep the main path visible.** Use guard clauses to reduce nesting when
cleanup and ordering remain clear. Prefer sequential conditions or pattern
matching to nested ternaries. Use braces by default in languages that support
them for blocks. Compact guards MAY follow an established local idiom.

**Make intermediate state inspectable.** Keep simple pipelines together.
Split expressions when they combine decisions, hide an effect, require
horizontal scrolling, or make it hard to tell which step failed. Give
meaningful results a name and a natural breakpoint. Use a simple loop when it
makes the work easier to follow.

**Use blank lines like paragraphs.** Group tightly related statements.
Separate changes of purpose, such as loading records, deciding eligibility,
and writing results. Avoid both uninterrupted walls of code and a blank line
after every statement.

## Leave useful context

- Substantial operations SHOULD have short section comments where they let
  readers skim the phases before reading the details. A comment can explain
  what a group of statements accomplishes even when each line is clear.
- Record known reasons, business exceptions, invariants, ordering constraints,
  compatibility workarounds, and non-obvious performance costs close to the
  relevant code. You MUST NOT invent a rationale.
- Public functions, methods, classes, and externally consumed contracts SHOULD
  have idiomatic documentation useful in an editor. Explain the caller's
  decision, units, defaults, effects, failure cases, or return semantics.
  Avoid boilerplate that merely repeats a signature.
- Preserve useful comments when moving or rewriting code. Update them with
  behavior changes. Remove them only when inaccurate, obsolete, or redundant.
  You SHOULD NOT introduce banners, numbered steps, or line-by-line narration
  unless the project already uses that style for comparable code.

## Make contracts and effects visible

**Types and validation.** Prefer explicit public return types where idiomatic
and inference for obvious locals. Keep domain types that prevent a real mix-up.
Validate untrusted input at entry. Internally, ask whether an allowed value
can still violate the rule. A signed integer can be negative. A validated
positive quantity already carries that guarantee. Check each constraint where
it becomes known and rely on it while it holds.

**Failure.** Let errors propagate unless this scope can recover, translate,
add useful context, or report at the established boundary. Narrow the protected
region to the operation that can fail in the expected way. Preserve the cause.
Avoid duplicate logs, silent fallbacks, and catches that only rethrow.

**State and time.** Make reads, decisions, and writes distinct where helpful.
Reveal I/O and mutation in names. Prefer straightforward local mutation when
ownership permits it. Make shared state, resource lifetime, cleanup, execution
order, cancellation, and failure propagation apparent. Preserve deliberate
parallelism and keep dependent operations ordered.

**Cost.** Prefer the simpler path when costs are comparable. Significant
overhead can justify more complexity. Consider round trips, allocations,
collection sizes, and hot paths. Isolate the extra machinery and document
the constraint that makes it worthwhile.

## Guard against common agent mistakes

- You MUST NOT trade human readability for fewer tokens. Keep the response
  concise without squeezing the implementation.
- You SHOULD NOT turn every phase into a file, every expression into a
  variable, or every possible future into an option. Avoid importing patterns
  from another language or adding defensive branches for impossible states.
- Remove obsolete internal code only when this change supersedes it and its
  callers are accounted for. You MUST NOT use the task to rename, move,
  reformat, or clean up unrelated code or change unrelated dependencies.
- For generated artifacts, work on the source template or generator when in
  scope. Follow project rules for generated files.

## Review the result silently

Read from the entry point once. Where did you have to jump away, mentally
unpack an expression, guess why a rule exists, or wonder what could fail?
Simplify those spots within scope. Check the diff for lost guarantees,
misleading comments, and unrelated changes. Keep this check internal.

When reviewing someone else's code, report concrete consequences and the
smallest useful remedy. Skip equivalent style alternatives. When working on
tests, keep the scenario, action, and expected outcome visible. Follow the
user and project rules for adding tests, running checks, and seeking approval.

For close calls about expression density, extraction, comments, validation,
or performance, consult the relevant comparison in
[the examples](references/examples.md). The examples illustrate judgment
across languages. Local conventions still apply.
