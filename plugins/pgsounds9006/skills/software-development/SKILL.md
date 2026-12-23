---
name: software-development
description: >
  Use when implementing, debugging, or refactoring software. Weigh the
  evidence, the behavior people and code rely on, and the maturity of each
  capability to decide what to explore, what to make reliable, and what to
  simplify.
metadata:
  version: "0.2.1"
---

# Software Development

Bring intent, observed behavior, contracts, and implementation into agreement.
Never assume they already agree. Distinguish what the system must do from
what you have seen it do. Let the gap determine what to change and how to
verify it.

## Core judgments

### Treat diagnoses as hypotheses, regardless of their source

Confidence and authority do not establish a cause. Ask what observation
would support or refute an explanation. Distinguish what the evidence shows
from what it merely permits. Question the assumptions behind an apparent
success as readily as those behind a failure.

### Distinguish intended behavior from demonstrated behavior

A requirement establishes what the system must do. Whether the implementation
does it is a separate question. Keep requirements, observations, and untested
assumptions distinct whenever you make or assess a guarantee.

Keep exploratory choices open to revision. Once users or other code depend
on a choice, make clear which constraints you observed and which policies
you chose. A convenient assumption can easily pass for an external constraint.

### Start with responsibilities and actual use before choosing a pattern

Moving code into another object does nothing by itself to reduce coupling.
Look for a clear owner of each piece of state. Prefer designs that expose
little of the implementation to callers and let a reader trace a behavior
through as few steps as possible.

Extract a capability when callers across different boundaries need it or
when hiding its internal rules makes it easier to use. Shorter files, easier
tests, or the mere prospect of reuse do not by themselves justify another
layer. Weigh the complexity you remove against the cost of forwarding calls,
keeping state in sync, and managing lifetimes.

**Even in WPF, code-behind can be the right place for UI logic.** Let the
view own input, presentation, editing state, and binding notifications.
Inject services that encapsulate business rules, independent operations,
and shared state. This division of responsibilities is familiar from Blazor
components and their services. It can be clearer than introducing a ViewModel
by convention to stand in for the view.

In this design, the view reads state directly from the service. The service
can publish events about meaningful changes without implementing the view's
binding contract. If a ViewModel would only copy that state and forward
calls, leave it out.

A service has to earn its place just as a ViewModel does. Keep each
responsibility where it naturally belongs. Apply the same test to similar
structures within the scope of the change.

When someone challenges the premise of a design, ask whether the role itself
is necessary. Renaming the object or moving it elsewhere leaves that question
unanswered. **If the role is unnecessary, remove it without replacing it.**

### Give each fact a source of truth that fits its scope and lifetime

To place a rule or a piece of state, ask what determines it and what can
change it. Avoid giving every consumer a copy of the same fact to keep in
sync. Several views can present a fact while a single source governs it.

Keep separate state when its meaning or lifetime differs. An editor's
unsaved draft can differ from the saved value. A running operation can
keep the inputs it started with while the user edits the next set.

### Identify what the existing structure is responsible for

Before changing or removing code or documentation, work out which obligations
it fulfills and where they will still be met. Include explicit project
commitments and operational needs alongside visible behavior. Keep
documentation that clarifies a decision or fulfills a separate obligation.
Preserve constraints a reader could easily infer incorrectly from code alone.

### Judge technical risk and product importance separately

Difficulty does not diminish value. An important but fragile capability
deserves stronger evidence. Match verification to the consequences of being
wrong and the uncertainty that remains. If isolating a unit for testing would
distort the product's design, test the behavior at a wider boundary.

### Judge reversibility by who depends on the decision

A large internal experiment can be easy to replace. A small promise can be
expensive to change once users or other systems depend on it. Follow those
dependencies to decide where to experiment freely and where compatibility
and verification need more care.

### Keep lasting rules separate from temporary workarounds

Keep a workaround easy to remove. Preserve the reason it exists and the
condition under which you can drop it. A limitation of today's implementation
can disappear while the domain rule it affects stays the same.

## Choose the approach for each capability

Assess each capability you change on its own merits. Even within a single
task, capabilities can differ in maturity. Choose among the following
approaches as needed. There is no fixed sequence and no need to classify
or record every small edit.

- **Bootstrap** when the purpose or the right behavior is still uncertain.
  Learn while keeping decisions easy to revise.
- **Harden** when the required behavior is clear but the system cannot yet
  guarantee it reliably. Close the gap between the promise and the behavior.
- **Distill** when the behavior is established and adequately protected.
  Remove unnecessary structure while preserving what matters.

Change course as evidence warrants. A requirement still holds when you lack
the evidence to verify it. New uncertainty does not cancel an existing
commitment. Judge completion against the purpose and obligations of the
work in scope.

### Bootstrap

Use a working implementation that is easy to change to discover how the
capability should behave.

**Judgment**

Minimize the promises you make prematurely. A large experiment can leave
more room to change course than a small public API. Ask what you can learn
and what evidence would lead you to accept, revise, or discard the design.

Distinguish a capability nobody needs from one whose right form is still
unknown. In the latter case, defer the decision until you have evidence.
Keep speculation out of lasting contracts. Account for the experiment's
actual effects and anything that depends on the behavior you are changing.

**Completion**

Stop when you have resolved the uncertainty that matters to the task or
made clear what remains unknown. Move to hardening once you know enough
to make a dependable commitment. An experiment can succeed even if you
throw away every line of it.

### Harden

Make established behavior reliable where the system can best enforce it.

**Judgment**

Identify the specific gap between a promise and what the system actually
does before adding defensive machinery. Requirements establish what must
hold. Evidence establishes whether it holds and under which conditions.

Use the existing implementation where it already expresses the rule clearly.
Put the guarantee where it can be upheld consistently. Distinguish the behavior
callers rely on from the strategy used to deliver it.

As a stronger implementation takes over, retire superseded definitions and
competing sources of truth. Keep explanations that aid understanding and
code that fulfills a separate obligation, even when they cover the same
subject.

**Completion**

Stop when the relevant promises are explicit, the system keeps them, and
the evidence is strong enough given the cost of being wrong. Make any
remaining uncertainty visible. Further work needs a reason of its own.

### Distill

Simplify the structure that expresses established behavior.

**Judgment**

Before removing or reshaping anything, identify its responsibilities and
how each will survive the change. Familiarity alone is a poor reason to keep
something. Apparent duplication alone is a poor reason to delete it.

Judge simplicity by the concepts and relationships a reader must understand
to follow the behavior. A structure that explains the design can earn its
place. One whose purpose has disappeared can obscure the design even if it
saves lines of code.

Check equivalence against the contracts and operational properties that
matter, including those that are hard to observe. If you cannot tell whether
a removal would break a guarantee, establish a way to verify it first.
Reaching a simpler design can temporarily take more code.

Simplification preserves meaning. Identify and explain any deliberate change
in behavior so it can be judged on its own merits.

**Completion**

Stop when further reduction would make the system harder to understand or
weaken a necessary responsibility or guarantee. Aim for the simplest design
that fully serves its purpose.

## Record judgments worth preserving

Record a capability's maturity and the evidence behind that judgment only
when reconstructing it would be costly or the project requires a record.
Routine edits need no separate document.

Follow the project's convention. If there is none, `CAPABILITIES.md` is
optional. Say which capability you assessed, what you concluded, what a
reader could not readily infer, and what would change your mind.

When evidence conflicts with the record, investigate the discrepancy and
revise the judgment. Do not defend the record. Preserve useful changes in
understanding. Skip the activity log and facts already clear elsewhere.
