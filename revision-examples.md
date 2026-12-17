# Revision examples

These are proposed checks, not claims about an implementation. An attributed assertion is not automatically a fact about the world.

## A sequence

**Add A:** A says "x or y." Retain the disjunction and its attribution. It does not by itself support either x or y individually.

**Add B:** B says "x." Show B as independent support for x while preserving A's original statement.

**Withdraw B:** Remove B's support for x. A's "x or y" remains; do not infer y merely because B was withdrawn.

**Restore B:** B's support for x returns without duplicating or changing A's statement.

**Add C:** C says "not x." Preserve both B and C with their sources and flag the conflict. Do not silently choose one or derive unrelated claims. The conflict semantics remain to be specified.

**Withdraw C:** Clear the conflict flag if no other conflicting support remains; B's support and A's disjunction remain.

## Evaluation

At each step, compare the assertions, derived results and support dependencies with an independently written expected state. Repeat operations and compare sequences that reach the same active set. Specify logic, identity and withdrawal semantics before interpreting a pass.

This is a bounded test of dependency-preserving revision, not proof of truth or understanding. No implementation is assumed.
