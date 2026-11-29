---
name: to-lean-spec
description: Turn the current conversation into a spec like to-spec, with user stories folded into Solution and Implementation Decisions. Use when the user wants a lean spec or a spec without user stories.
disable-model-invocation: false
---

# To Lean Spec

Call the Skill tool for "to-spec" and run it as written, with one change to its template: the spec's sections are exactly Problem Statement, Solution, Implementation Decisions, Testing Decisions, Out of Scope, and Further Notes. The User Stories section is replaced, not lost: every behaviour a story would have stated lands in one of two places.

- **Solution**: each actor, what they can now do, and why it matters to them, written as prose from the user's perspective.
- **Implementation Decisions**: each concrete behaviour (states, edge cases, error paths, permissions, specific interactions) as a decision.

The spec is ready to publish when every behaviour the conversation settled appears in Solution or Implementation Decisions.
