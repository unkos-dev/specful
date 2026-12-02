# ADR review lens

Apply this lens only when an ADR is in scope. The canonical rules are the bundled [ADR profile](profiles/adr.md) and the
named ADR itself.

Inspect the durable decision record and the smallest linked artifacts needed to judge it. Check whether:

- the context and decision drivers make the durable choice and its forces clear;
- considered options are materially viable, distinct, and evaluated against the drivers;
- the outcome names a choice and credible reason, while consequences include material trade-offs;
- when the decision departs from an applicable external standard, the record follows the profile's departure rules:
  pinning the primary edition (or living-standard snapshot or commit), target tier where defined, clause, and normative
  force, listing conformance in Considered options only when materially viable and considered without inventing
  retrospective rationale, and recording resulting risk and compensating controls under Consequences;
- More information, where present, does not restate a `satisfies`, `governed-by`, `supersedes`, or `superseded-by`
relationship the frontmatter already carries;
- lifecycle state, supersession, and relationships are appropriate, and the ADR does not bind the system or become a
mutable description of how it currently works;
- the decision has a reason to exist under the profile: its considered options were materially viable and its
  consequences are material, per the profile's Considered options and Consequences sections;
- a maintainer with no prior context can understand from the record why the losing options lost, so an ADR that states
  the obvious or omits that reasoning fails its purpose;
- the decision is not one another ADR already records, and one decision is not split across records.

Corrections may update any section or factual metadata of an accepted, deprecated, or superseded ADR, including moving
misplaced implementation details or obligations into Designs or Requirements. Check that the record retains the choice,
rationale, credible alternatives, and material consequences, and that later knowledge is not presented as the original
rationale. A finding that requires supersession identifies a change to the architectural choice, scope, or operative
conditions; accepted status, the section edited, and diff size alone are not grounds. The maintainer resolves
uncertainty. An authorised correction needs no renewed acceptance, special exception, or mandatory amendment log.

Do not require a fixed number of options, reject an option solely because it lost, demand a Requirement for an internal
choice that creates no observable obligation, or report prose preferences without a consequence; a prose preference
without a purpose-fit consequence remains unreportable.
