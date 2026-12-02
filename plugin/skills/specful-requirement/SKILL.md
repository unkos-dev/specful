---
name: specful-requirement
description: >-
  Use when evaluating, selecting, creating, writing, or updating a Specful Requirement under
  `docs/specs/**/requirements/*.md`: a candidate normative obligation, a new obligation, or a change to what the
  software must do. Do not use for general product discovery.
compatibility: Requires the specful CLI on PATH.
---

# Writing a Specful Requirement

A Requirement records a current normative obligation: what the software must do now, written as though it has always
been so. It is not a Design (how the system works) and not an ADR (why a decision was made); if the change is about how
or why, load `specful-design` or `specful-adr` instead. History and transitions never appear in the prose: a transition
is a plan, and what used to be true is Git history.

## Workflow

1. Before evaluating or selecting a candidate obligation, read the bundled
   [Requirement profile](references/profiles/requirement.md) (or run `specful profile requirement`) and
   [Requirement versus ADR](references/profiles/adr.md#requirement-versus-adr), including Rationale and Acceptance
   criteria. Confirm the real need and authority for the obligation and whether its acceptance criteria can observe a
   violation. Existing behaviour alone does not establish what the software must do. Apply approved local selection
   rules as supplements; surface a conflict with the profile rather than silently replacing its definitions. If the
   evidence cannot settle product intent, return that decision to the human. Zero selected Requirements is valid.
2. When a candidate obligation touches a standards-governed domain (such as authentication, session handling,
   cryptography, HTTP or network protocols, accessibility, or web and API specifications), verify the project's adopted
   edition (or living-standard snapshot or commit) and target tier first, then read that primary standard before
   drafting instead of relying on memory or secondary cheat sheets. Treat upgrading to a newer edition as a separate
   decision. If the primary source is unavailable, flag the gap to the human or track it in the change plan rather than
   citing a clause from memory; the Requirement is not complete until the exact reference is supplied or verified.
   Confirm with the human if the obligation exceeds, replaces, or relaxes standard behaviour rather than attributing
   project policy to the standard.
3. Start at `docs/specs/index.md` and follow the scope indexes to the module the obligation belongs to. Read the
   neighbouring Requirements and the Designs that satisfy them before writing.
4. Scaffold with `specful new requirement --title <TITLE> --scope <SCOPE>`. Never hand-allocate an identifier; the
   command owns the counter.
5. Complete the placeholders. The Statement section carries one normative paragraph with at least one uppercase BCP 14
   keyword (MUST, MUST NOT, SHOULD, SHOULD NOT, MAY); cite governing ADRs through `governed-by`, naming only the ADR
   whose rationale this obligation embodies, never a related or organising decision such as the decision to adopt a
   convention, and omit the field when that record does not exist in the profile. Write obligations testably: a
   Requirement that no observable behaviour could violate is decoration, not specification. Where an external standard
   applies, follow the profile's [External standards](references/profiles/requirement.md#external-standards) rule in
   plain `## Rationale` prose, and omit standards text when none applies. More information is optional and is removed
   completely when it adds nothing; it never restates a `governed-by` edge as a link, since `specful show` already
   renders it.
6. Run `specful index`, then `specful validate`; commit the regenerated views with the change.
7. Mechanical validation does not judge substantive quality. Use `specful-review` when the adopting repository requires
   substantive review or the user asks for it.

## Blurred versus clean

- **Blurred:** `## Statement` uses two paragraphs and a bulleted list prescribing an internal worker queue and SQL
  schema. **Clean:** `## Statement` is one paragraph stating the observable external contract with an uppercase BCP 14
  keyword; the worker queue and schema live in a satisfying Design.
- **Blurred:** `## Rationale` weighs three candidate frameworks and explains why two lost, while
  `## Acceptance criteria` uses `- [ ]` rollout checkboxes. **Clean:** Option trade-offs live in an ADR cited via
  `governed-by`, and acceptance criteria are plain bullets stating yes/no observable checks.
- **Blurred:** `## Statement` forces full logout of the current session on a self-service password change while
  `## Rationale` cites an OWASP cheat sheet as mandating it. **Clean:** `## Rationale` notes that current-password
  re-authentication (OWASP ASVS 5.0.0 V6.2.3, L1) brings the flow under
  [OWASP ASVS 5.0.0 V7.2.4](https://github.com/OWASP/ASVS/blob/v5.0.0/5.0/en/0x16-V7-Session-Management.md) (L1:
  generate a new session token on authentication, including re-authentication, and terminate the current token), labels
  cheat-sheet advice as informative guidance, and scopes `## Statement` to token rotation or explicitly justifies full
  logout as a project extension. Any replacement of required standard behaviour is recorded as a departure.
- **Blurred:** `## Statement` weakens or replaces a normative standard clause without naming it, or `## Rationale`
  debates architectural alternatives for departing from the standard. **Clean:** Durable architectural departures live
  in an ADR cited via `governed-by` while `## Rationale` pins the clause and points to that ADR; a narrow local
  exception carries its brief justification and compensating control directly in `## Rationale`.
