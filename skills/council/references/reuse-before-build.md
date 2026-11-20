# Reuse before implementation

Apply this gate when a code change may add an API operation, schema field, data fetch, selector, helper, component, or service. Ordinary edits that reuse the existing path need only name that path. This gate does not require a council or additional agents.

## Establish the requirement

Separate the user's observable outcome from the story's proposed implementation and additional constraints. Verify statements about existing behavior against the repository. A detailed story is still allowed to contain mistaken assumptions.

Explicit constraints remain binding. If the simplest existing solution conflicts with a stated security, privacy, compatibility, or scope constraint, expose that conflict before implementation. Resolve it from prior user decisions, or ask one focused question with the existing capability, exact conflict, and recommended option. Continue independent investigation while the decision is pending. Do not silently relax the constraint or assume that implementing its proposed mechanism is the intended product decision.

## Trace the existing path

Follow the actual affected screen or entry point through its data loading, query/resolver, state/cache, selectors/hooks, and shared UI. Inspect what the relevant role already receives, not just what a new component imports. Use the repository's code navigation tools and source conventions.

Before adding a surface, record:

| Proposed addition | Existing capability and source | Concrete unmet requirement | Decision |
| --- | --- | --- | --- |
| Query, field, fetch, selector, helper, component, or service | Exact operation/symbol, caller, available data, and relevant role | Behavior the existing path cannot supply; cite the requirement or experiment | Reuse, extend, or add, with the smallest sufficient change |

Trace existing candidates far enough to verify their contracts. A different name or location does not establish a gap. When no candidate exists, record the searches and closest existing path. Missing investigation is not evidence that new code is needed.

Prefer reuse, then a small extension at the existing boundary, then a new surface. Justify the latter two against the simpler option. Reuse is appropriate only when it preserves the agreed behavior and access rules.

Show the user a compact implementation delta before edits: what will be reused, what will be added, and why. Routine implementation decisions need no new approval. Unresolved material requirement conflicts do.

**Gate:** implementation can start when each proposed addition has a demonstrated gap, the simplest sufficient approach is selected, and material conflicts are resolved. A list of reusable symbols alone does not pass. Preserve the decisions in the task record through handoffs and compaction; reopen the gate if the design adds another surface.

## Review the additions

Reviewers trace relevant existing code outside the diff and compare each addition with the decision record. Check whether the new request duplicates data already loaded for that role, whether an existing selector/helper already solves the problem, and whether a small existing-boundary change is sufficient.

Treat an addition without a demonstrated gap as an unresolved design finding, even when tests pass and the code follows the story literally. State the reusable alternative and the requirement it satisfies or conflicts with. Functional verification establishes behavior; it does not establish the need for a new abstraction.

## Example: account admin hint

An admin-only notice needs the company owner. The secure shell already loads company users, including their permissions, and an owner selector already exists. Those facts must appear before proposing a separate hint query.

If the story additionally requires server-side masking, compare that constraint with the existing full-email response. Reusing the raw list with client-side masking changes the requirement; adding a masked field leaves the existing exposure unchanged. Present that product decision before adding backend plumbing. Neither option is justified by omitting the conflicting facts.
