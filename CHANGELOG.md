# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/), and this project adheres to
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.6.2](https://github.com/unkos-dev/specful/compare/v0.6.1...v0.6.2) - 2026-12-08

### Other

- update Cargo.lock dependencies

## [0.6.1](https://github.com/unkos-dev/specful/compare/v0.6.0...v0.6.1) - 2026-12-02

### Added

- *(profiles)* ground Requirements, ADRs, and Designs in primary external standards ([#333](https://github.com/unkos-dev/specful/pull/333))

### Fixed

- *(hooks)* keep harness reminders silent outside Specful repositories ([#311](https://github.com/unkos-dev/specful/pull/311))

### Dependencies

- *(deps)* update rust crate jsonschema to 0.63.0 ([#321](https://github.com/unkos-dev/specful/pull/321))
- *(deps)* lock file maintenance ([#329](https://github.com/unkos-dev/specful/pull/329))
- *(deps)* update rust crate clap to v4.6.10 ([#327](https://github.com/unkos-dev/specful/pull/327))

## [0.6.0](https://github.com/unkos-dev/specful/compare/v0.5.7...v0.6.0) - 2026-11-22

### Breaking changes

- bundle offline profiles, enforce stricter boundary validation, and add pre-edit hook reminders ([#303](https://github.com/unkos-dev/specful/pull/303))

  - Bundle the canonical ADR, Design, and Requirement profiles under
  `profiles/`, expose them offline via `specful profile <kind>` (requiring
  no `.specful/config.yaml`), and copy all three into `specful-adr`,
  `specful-design`, `specful-requirement`, and `specful-review` under
  `references/profiles/` with automated byte-parity tests against
  `profiles/` and `site/src/content/docs/profiles/`.
  - Tighten `specful validate` with five objective checks:
  single-paragraph Requirement `## Statement`, foreign canonical level-two
  heading rejection across artifact kinds, whole-section bare-filler
  rejection (`Not applicable`, `N/A`, `NA`, `None`, `TBD`, `TODO`, `TBA`),
  Markdown task checkbox rejection outside code, and `governed-by`
  lifecycle enforcement (allowing `accepted` and provisional `proposed`
  ADRs; rejecting `superseded` and `deprecated`).
  - Sharpen authoring skills with path discovery cues and blurred-vs-clean
  contrasts, make `specful-review` lenses self-contained offline (removing
  broken `templates/*.md` citations), add an optional Claude Code pre-edit
  `PreToolUse` (`Edit|Write`) advisory reminder to `harness-hooks.md`, and
  update CLI, validation, charter, and `SPECFUL-DESIGN-0002` docs.

  Coding agents regularly blur Requirement, Design, and ADR shapes during
  ordinary edits because they edit `docs/specs/` and `docs/adr/` without
  invoking authoring skills, while skills and review lenses previously
  pointed to external URLs and adopter-local `templates/*.md` paths that
  `specful init` never creates. Making the canonical profiles offline and
  version-matched, catching objective boundary violations mechanically in
  `specful validate`, and offering an earlier pre-edit reminder keeps
  artifact shapes crisp before changes land.

  Upgrading from 0.5.x may surface existing documents that fail the five
  stricter `specful validate` checks; no `profile-version` bump or config
  migration is required:

  - **Multi-block Requirement `## Statement`:** condense `## Statement`
  into one normative paragraph (move lists, tables, examples, or
  subheadings to `## Acceptance criteria` or `## More information`).
  - **Foreign canonical `##` headings:** move content under another
  artifact type's canonical level-two heading (for example `## Considered
  options` in a Requirement or `## Acceptance criteria` in a Design) into
  the appropriate artifact, or rename a custom Design section so it does
  not collide with another profile's canonical heading.
  - **Bare filler sections:** replace sections consisting solely of `Not
  applicable`, `N/A`, `NA`, `None`, `TBD`, `TODO`, or `TBA` with real
  content, state a concrete reason in required Requirement/Design sections
  (for example `Not applicable: stateless module.`), or remove
  empty/unused optional sections (`## More information`, `## Pros and cons
  of the options`).
  - **Markdown task checkboxes outside code:** replace `- [ ]` / `- [x]`
  checklist items in permanent artifacts with plain list items or move
  work tracking into a plan.
  - **`governed-by` citations to `superseded` or `deprecated` ADRs:**
  review each flagged Requirement or Design and either update
  `governed-by` to the governing replacement ADR (named in the diagnostic
  when `superseded-by` is set) or remove the citation.

  Refresh installed skills with `gh skill install unkos-dev/specful --all
  --scope user --pin <TAG> --force`, replacing `<TAG>` with the release
  tag matching the installed binary, to pick up the bundled offline
  profiles and updated review lenses.

### Dependencies

- *(deps)* update rust crate saphyr-parser to 0.4.0 ([#309](https://github.com/unkos-dev/specful/pull/309))
- *(deps)* update rust crate jsonschema to 0.62.0 ([#308](https://github.com/unkos-dev/specful/pull/308))
- *(deps)* update rust crate clap to v4.6.9 ([#307](https://github.com/unkos-dev/specful/pull/307))
- *(deps)* update rust crate clap to v4.6.8 ([#302](https://github.com/unkos-dev/specful/pull/302))
- *(deps)* update rust crate jsonschema to 0.61.0 ([#286](https://github.com/unkos-dev/specful/pull/286))

## [0.5.7](https://github.com/unkos-dev/specful/compare/v0.5.6...v0.5.7) - 2026-11-08

### Fixed

- *(authoring)* make new accept exactly the scopes validate accepts ([#281](https://github.com/unkos-dev/specful/pull/281))
- *(authoring)* leave no generated views behind when init fails ([#282](https://github.com/unkos-dev/specful/pull/282))

### Other

- keep plan progress current ([#276](https://github.com/unkos-dev/specful/pull/276))

## [0.5.6](https://github.com/unkos-dev/specful/compare/v0.5.5...v0.5.6) - 2026-10-29

### Fixed

- *(planning)* preserve decision authority through plan execution ([#254](https://github.com/unkos-dev/specful/pull/254))

### Dependencies

- *(deps)* update rust crate saphyr-parser to 0.3.3 ([#253](https://github.com/unkos-dev/specful/pull/253))

## [0.5.5](https://github.com/unkos-dev/specful/compare/v0.5.4...v0.5.5) - 2026-10-28

### Fixed

- *(yaml)* reject keys without values under saphyr-parser 0.1.0 ([#192](https://github.com/unkos-dev/specful/pull/192))

### Other

- *(adr)* allow corrections without supersession ([#239](https://github.com/unkos-dev/specful/pull/239))

### Dependencies

- *(deps)* lock file maintenance ([#251](https://github.com/unkos-dev/specful/pull/251))
- *(deps)* update rust crate saphyr-parser to 0.2.0 ([#241](https://github.com/unkos-dev/specful/pull/241))
- *(deps)* update rust crate jsonschema to 0.60.0 ([#240](https://github.com/unkos-dev/specful/pull/240))
- *(deps)* update rust crate pulldown-cmark to v0.13.5 ([#231](https://github.com/unkos-dev/specful/pull/231))
- *(deps)* lock file maintenance ([#224](https://github.com/unkos-dev/specful/pull/224))
- *(deps)* update rust crate jsonschema to 0.58.0 ([#205](https://github.com/unkos-dev/specful/pull/205))
- *(deps)* lock file maintenance ([#210](https://github.com/unkos-dev/specful/pull/210))
- *(deps)* lock file maintenance ([#202](https://github.com/unkos-dev/specful/pull/202))
- *(deps)* update rust crate jsonschema to 0.57.0 ([#198](https://github.com/unkos-dev/specful/pull/198))

### Upgrade guidance

- Accepted and terminal ADRs may be corrected in place, including moving misplaced content into Designs or
  Requirements, while preserving the architectural decision. Supersession remains required when the choice, scope, or
  operative conditions change. Refresh installed skills with
  `gh skill install unkos-dev/specful --all --scope user --pin <TAG> --force`, replacing `<TAG>` with the release tag
  matching the installed binary, to receive the correction workflow. Existing records need no migration or
  profile-version change.
- A frontmatter or configuration key with no value, such as `x-note:`, is now a loading error instead of resolving to
  `null`, matching the documented rule that empty unquoted scalars are rejected. Write `x-note: null` for an intended
  null, or `x-note: ""` for an empty string.

## [0.5.4](https://github.com/unkos-dev/specful/compare/v0.5.3...v0.5.4) - 2026-09-18

### Fixed

- *(release)* detect skill-only changes in release automation ([#176](https://github.com/unkos-dev/specful/pull/176))

### Skill updates

- `specful-review` uses a compact summary table for multiple findings and keeps minor advisories brief. Reviewers check
  contrary evidence and recovery paths before assigning severity, distinguish proposed checks from observed results,
  and treat prior findings as leads. Independent reviews exclude memories and cached assessments; scratch space does
  not authorise mutating investigation.

## [0.5.3](https://github.com/unkos-dev/specful/compare/v0.5.2...v0.5.3) - 2026-09-18

### Added

- *(skills)* unify review standards and execution modes ([#170](https://github.com/unkos-dev/specful/pull/170))

### Dependencies

- *(deps)* lock file maintenance ([#172](https://github.com/unkos-dev/specful/pull/172))

### Skill updates

- `specful-review` explicitly supports implementation plans and defaults to in-session review. Natural-language requests
  can select one independent reviewer or two reviewers with reconciliation only when needed, up to three rounds total.
- Review reuses existing evidence without automatically running validation or development checks. Missing or stale
  corpus coverage is now advisory, including gaps introduced by the change; substantive obligation violations can
  still hold the work. Reports scale detail with severity and explain uncertainty without confidence scores. Review
  no longer requires the Specful CLI.

## [0.5.2](https://github.com/unkos-dev/specful/compare/v0.5.1...v0.5.2) - 2026-09-16

### Added

- *(skills)* apply corpus questions in planning and review ([#146](https://github.com/unkos-dev/specful/pull/146))
- *(skills)* guide brownfield Specful onboarding ([#142](https://github.com/unkos-dev/specful/pull/142))

### Fixed

- allow artifact slugs up to 128 characters ([#166](https://github.com/unkos-dev/specful/pull/166))
- clarify unsupported file encoding diagnostics ([#162](https://github.com/unkos-dev/specful/pull/162))
- accept CRLF line endings in generated views ([#161](https://github.com/unkos-dev/specful/pull/161))
- *(validate)* locate code exemptions with a CommonMark parser ([#148](https://github.com/unkos-dev/specful/pull/148))

### Other

- highlight index protection and release verification ([#167](https://github.com/unkos-dev/specful/pull/167))
- explain the document model before onboarding ([#163](https://github.com/unkos-dev/specful/pull/163))
- embed dependency inventories in release binaries ([#159](https://github.com/unkos-dev/specful/pull/159))
- add security policy and refine guidance ([#158](https://github.com/unkos-dev/specful/pull/158))
- guide readers to their first Specful artifact ([#156](https://github.com/unkos-dev/specful/pull/156))
- preserve release polish through changelog regeneration ([#155](https://github.com/unkos-dev/specful/pull/155))

### Dependencies

- *(deps)* lock file maintenance ([#153](https://github.com/unkos-dev/specful/pull/153))
- *(deps)* lock file maintenance ([#136](https://github.com/unkos-dev/specful/pull/136))
- *(deps)* update rust crate jsonschema to 0.56.0 ([#134](https://github.com/unkos-dev/specful/pull/134))

### Release highlights

- Index generation now refuses to overwrite existing Markdown indexes whose generated marker cannot be verified.
  Unreadable or BOM-prefixed indexes are reported and preserved, including those at orphan locations.
  ([#162](https://github.com/unkos-dev/specful/pull/162))
- Binary archives include embedded Rust dependency inventories and have downloadable `.sigstore.json` provenance
  bundles alongside them. See the README's release verification instructions to scan an extracted binary or verify an
  archive's build provenance.
  ([#159](https://github.com/unkos-dev/specful/pull/159), [#160](https://github.com/unkos-dev/specful/pull/160))

### Skill and documentation updates

- Planning checks must detect absent behaviour and avoid matching unrelated text. Design reviews require evidence for
  universal claims, and onboarding withholds exploitable security gaps from public artifacts until a fix lands. The CLI
  reference states scope naming rules, and adoption guidance lists formatter exclusions for generated views.
  ([#147](https://github.com/unkos-dev/specful/pull/147))
- Validation integration guidance uses Git pre-push and CI for mechanical checks. Harness hooks provide an optional
  substantive review reminder before a push; the examples no longer run validation after each edit or at turn end.
  ([#145](https://github.com/unkos-dev/specful/pull/145))

### Upgrading from 0.5.1

Install the matching binary and refresh the skills, including the new `specful-onboard` skill. Replace `<VERSION>` with
the chosen version number and `<TAG>` with its matching tag, including the `v` prefix:

```sh
cargo install --locked --version <VERSION> specful
gh skill install unkos-dev/specful --all --scope user --pin <TAG> --force
```

A prebuilt binary from the release can replace the Cargo installation. The skill command overwrites installed copies.

If you copied the previous harness-hook examples, remove only Specful's validation hooks from `PostToolUse` and `Stop`,
preserving unrelated hooks. Skill updates do not edit harness configuration. Use the
[validation integration reference](https://unkos-dev.github.io/specful/reference/validation-integration/) to configure
`specful validate` in Git pre-push and CI; retain the optional pre-push review reminder if wanted.

## [0.5.1](https://github.com/unkos-dev/specful/compare/v0.5.0...v0.5.1) - 2026-09-08

### Fixed

- correct package boundaries and adoption guidance ([#114](https://github.com/unkos-dev/specful/pull/114))

  - Anchor Cargo's source, schema and template includes so the crate
  excludes website files, including installed site dependencies.
  - Correct root and scope arguments in the CLI reference and authoring
  skills.
  - Clarify alpha compatibility, matching release pins, manual upgrades
  and rollback, legacy ADR provenance, and branch-allocation
  reconciliation.

  Unanchored package patterns selected website content, while several
  documented commands failed because their arguments did not match the
  CLI. Existing-repository adoption also needed an explicit path for
  legacy documents and conflicting branch allocations that preserves
  established identities and provenance.

- *(authoring)* reject symlinked configuration directories before allocation ([#112](https://github.com/unkos-dev/specful/pull/112))

  - Reject a symlinked `.specful` directory before creating the allocation
  lock. Previously, `specful new` could advance configuration counters
  outside the selected repository root.
  - Reuse directory verification while preserving missing-configuration
  diagnostics, exclusive allocation and skipped-number recovery.

### Dependencies

- *(deps)* update rust crate jsonschema to v0.55.1 ([#125](https://github.com/unkos-dev/specful/pull/125))
- *(deps)* update rust crate jsonschema to 0.55.0 ([#119](https://github.com/unkos-dev/specful/pull/119))
- *(deps)* lock file maintenance ([#106](https://github.com/unkos-dev/specful/pull/106))
- *(deps)* update rust crate jsonschema to 0.53.0 ([#101](https://github.com/unkos-dev/specful/pull/101))

## [0.5.0](https://github.com/unkos-dev/specful/compare/v0.4.1...v0.5.0) - 2026-09-05

### Breaking changes

- *(profile)* drop the consulted and informed ADR fields ([#95](https://github.com/unkos-dev/specful/pull/95))

  - Remove the `consulted` and `informed` fields from the ADR schema, its
  cases, the template, and the profile pages; `decision-makers` stays
  required
  - Add a Read by column to each profile page's frontmatter table naming
  the command that consumes each field
  - State on each profile page exactly what `specful validate` checks
  about sections and where authoring craft begins

  The two roles were read by no code and acted on by nobody after the
  decision, so they held only filler. Existing records delete the
  `consulted` and `informed` lines, because the schema rejects unknown
  keys.

### Added

- *(trace)* list the artifacts that cite an ADR ([#96](https://github.com/unkos-dev/specful/pull/96))

  - `specful trace <ADR-id>` now lists every Requirement and Design whose
  `governed-by` names the record, sorted by identifier, plus its
  supersession links; an uncited record prints `(uncited)` and exits
  cleanly
  - Update the CLI reference, the profile pages, and the trace skill so an
  ADR identifier is a documented argument

  The ADR profile reads whether a decision is followed from the artifacts
  that cite it, and until now no command answered that question; the
  Requirement branch already performed the same reverse lookup over
  `satisfies`. An uncited record is the normal state for a decision that
  creates no obligation, so it is reported plainly rather than as a
  finding.

### Fixed

- *(profile)* drop the ADR Confirmation section and make More information optional ([#94](https://github.com/unkos-dev/specful/pull/94))

  - Drop the required `### Confirmation` subsection from the ADR profile:
  a record that still carries one validates, but the section is no longer
  defined, taught, or reviewed; it is now the one ADR section that may be
  edited in place after acceptance.
  - Make `## More information` optional on Requirements and Designs as it
  already is on ADRs, non-empty when present, and state that it never
  restates a relationship the frontmatter carries.
  - Remove Confirmation from this repository's own ADR records and strip
  More information links that only restated a relationship already in
  frontmatter.

  Whether a decision is followed is read from the Requirements and Designs
  that cite it through `governed-by`, which `specful trace` reports. A
  prose Confirmation section duplicated that edge by hand, could not be
  checked by the validator, and drifted from the tree in every adopter
  record reviewed. More information sections were restating `satisfies`
  and ADR links the same way.

- *(validate)* exempt inline code spans from placeholder residue checks ([#91](https://github.com/unkos-dev/specful/pull/91))

  - Strip backtick code spans from a body line before the placeholder
  residue matchers and the multi-line brace balance see it, so literal
  `{id}` paths and `${{ }}` expressions quoted inline no longer fail
  validation.
  - Fenced blocks were already exempt; inline code now gets the same
  treatment, including the `NNNN` and HTML comment markers.

  An adopter's Requirements quote workflow expressions and identifier
  paths in inline code, and authors had to reword valid prose to satisfy
  the check. Only the plan templates place a placeholder inside a code
  span, and plans are never validated, so no real residue escapes.

### Other

- *(adoption)* state how pre-profile decision records enter the ADR profile ([#87](https://github.com/unkos-dev/specful/pull/87))

  - Replace the existing-repository adoption step that told adopters to
  re-record every pre-existing decision, with the re-recording trigger,
  dating, and retirement rule that keeps an accepted ADR from being
  rewritten.
  - Add a Relationship to MADR section to the ADR README and the site ADR
  profile, naming exactly where the profile diverges from the MADR 4.0.0
  complete template.
  - Tighten `governed-by` guidance in the Requirement and Design authoring
  skills and the Requirement review lens so it names only the ADR whose
  rationale the artifact embodies, not a related or organising decision.

## [0.4.1](https://github.com/unkos-dev/specful/compare/v0.4.0...v0.4.1) - 2026-09-04

### Fixed

- *(skills)* close the planning and execution gaps the first pilot found ([#85](https://github.com/unkos-dev/specful/pull/85))

  - Add a Merge conditions section to the change-plan and arc-plan
  templates for maintainer-owned acts that must happen
    after the pull request is green and before merge.
  - Extend the specful-plan review checklist to require running every
  Verify command, checking absence-asserting checks
  against the current tree, keeping path-keyed ignore entries in step with
  file moves, and searching the whole tree for
    renamed identifiers.
  - Update specful-implement's hand-off rules so a step stays active until
  its pull request merges, reports unrun merge
    conditions, and quotes a tool's verdict before any inferred cause.

  The first adopter pilot ran a plan through the implement skill, and
  every executor stop traced to a gap in the plan
  skill's checklist, the templates, or the implement skill's hand-off
  rules.

## [0.4.0](https://github.com/unkos-dev/specful/compare/v0.3.2...v0.4.0) - 2026-09-04

### Breaking changes

- *(config)* drop the specful-version field ([#83](https://github.com/unkos-dev/specful/pull/83))

  - Remove the `specful-version` field from the config schema, its cases,
  `init`, `Config`, and every repository fixture
  - Drop the corresponding sentence from `docs/configuration.md`
  - Add an Updating section to the adoption page covering the binary, the
  skills, validation after an update, and conversion steps carried by
  release notes

  The field was written by `init` and read by no code path, so it drifted
  from the truth as soon as a migration forgot
  to set it. Existing repositories delete the `specful-version` line from
  `.specful/config.yaml`, because the schema
  rejects unknown keys.

### Other

- *(adoption)* update skills by reinstalling with --force ([#84](https://github.com/unkos-dev/specful/pull/84))

  - Replace the bare `gh skill update` instruction with the install
  command plus `--force`, which refreshes the installed skills and adds
  ones a release introduced.

  `gh skill update` without arguments walks every installed skill and
  prompts for a source repository on each skill installed by other means,
  and it does not add skills that a release introduced. The install
  command with `--force` covers both cases in one step.

- point adoption at harness hooks and record the review contract ([#80](https://github.com/unkos-dev/specful/pull/80))

  - Link the harness hooks blocks from the adoption page's skills section.
  - Add the substantive review contract ([#72](https://github.com/unkos-dev/specful/pull/72)) to the 0.3.2 changelog
  section so it matches the published release notes.

## [0.3.2](https://github.com/unkos-dev/specful/compare/v0.3.1...v0.3.2) - 2026-09-03

### Added

- *(hooks)* add harness hook adapters for validation and review ([#77](https://github.com/unkos-dev/specful/pull/77))

  - Add committed Claude Code (`.claude/settings.json`) and Codex
  (`.codex/hooks.json`) hook adapters that run `specful index --check` and
  `specful validate` after every edit and on stop, and nudge a
  `specful-review` pass before a `git push` touching `docs/specs`,
  `docs/adr`, or `.specful`.
  - Document the hooks in a new `specful-validate` skill reference
  (`harness-hooks.md`) and link it from the skill body and description.
  - Add a "Harness hooks" section to the validation integration reference
  docs, between local hooks and CI.

- *(skills)* add planning and execution workflows ([#73](https://github.com/unkos-dev/specful/pull/73))

  - add `specful-plan` and `specful-implement` as the ninth and tenth
  optional harness-side skills
  - package exact change-plan and arc-plan templates with planning-craft
  guidance
  - update the charter, package Design, canonical templates, attribution,
  and public workflow documentation

  Persistent plans need to give an agent enough exact context to execute
  the work without rediscovery or invention. The
  planning skill now produces complete work orders and separates
  unresolved choices from settled tasks. The implementation
  skill executes one step at a time, records progress in the plan, and
  stops for approval when the repository contradicts
  the plan or correctness requires a deviation. Repository instructions
  continue to own branching, publication, and
  merging.

- *(review)* add substantive review contract ([#72](https://github.com/unkos-dev/specful/pull/72))

  - Define substantive review boundaries for individual Specful artifacts,
  aggregate changes, and correction re-reviews.
  - Add minimum-context Requirement, Design, and ADR lenses plus a compact
  conversational report format.
  - Package-test the exact supporting reference set and document the
  delivered harness-side behaviour.

  The existing review skill was a single checklist. It did not distinguish
  draft from gate-grade review, tie validation evidence to the reviewed
  target, or give correction reviews a bounded contract. The revised skill
  keeps mechanical validation separate from substantive judgement while
  leaving invocation and enforcement policy with adopting maintainers.

- *(skills)* retire Claude marketplace ([#68](https://github.com/unkos-dev/specful/pull/68))

  - remove the Claude marketplace manifests and their dedicated pin gate
  - document `gh skill install` as the single installation channel
  - retain the harness-neutral manifest and Agent Skills validation

  The Claude marketplace duplicated the common skill payload without
  providing an additional capability. One installation channel now serves
  every harness supported by the GitHub CLI while keeping Specful
  responsible only for Agent Skills conformance.

### Other

- *(validation)* document adopter-owned gates ([#70](https://github.com/unkos-dev/specful/pull/70))

  - add a validation integration reference with the canonical read-only
  command sequence
  - show concise examples for an existing local hook and CI job
  - link the reference from Adoption and the documentation sidebar

  Adopters need a clear way to run Specful checks without implying that
  `specful init` installs or owns enforcement. The guidance keeps hook and
  CI policy with each adopting repository.

## [0.3.1](https://github.com/unkos-dev/specful/compare/v0.3.0...v0.3.1) - 2026-09-01

### Added

- *(init)* retire installed instruction files ([#67](https://github.com/unkos-dev/specful/pull/67))

  - Stop `specful init` from creating or modifying agent instruction
  files.
  - Remove the retired instruction templates, repository copy, and managed
  `AGENTS.md` block.
  - Update the charter and public documentation to describe the delivered
  adoption boundary.

  Installed instruction files duplicated the repository configuration,
  schemas, templates, and artifact corpus, and could become a competing
  source of project authority. Agent support now remains opt-in and
  harness-side, consistent with ADR-0005, while the convention stays
  usable through ordinary repository files.

- *(plugin)* add focused authoring and CLI skills ([#64](https://github.com/unkos-dev/specful/pull/64))

  - replace the shared authoring and adoption skills with focused
  Requirement, Design, and ADR authoring skills
  - add concise skills for validation, indexing, catalog lookup, and
  traceability without granting write authority to checks
  - align the charter and ADR with adopter-owned validation and
  substantive-review policy

  Skills should teach artifact-specific craft and make Specful operations
  available when useful without becoming canonical project policy or
  deciding how an adopting repository enforces review.

### Other

- *(readme)* surface the agent skills and refresh the status ([#61](https://github.com/unkos-dev/specful/pull/61))

  - Renames the README's `Two tiers` section to `Agent skills` and names
  the three skills (`specful-author`, `specful-review`, `specful-adopt`)
  with what each does, keeping the install commands and the
  defer-to-repository rule.
  - Drops the `Status` section: the README describes what Specful is and
  how to use it, and release maturity signalling belongs in the release
  notes.

  A reader scanning the README for agent support could miss the plugin
  entirely: the section heading did not mention skills or agents, and the
  skills were never named. The status section narrated delivery progress
  in a document that introduces the current-state writing model.

## [0.3.0](https://github.com/unkos-dev/specful/compare/v0.2.0...v0.3.0) - 2026-08-31

This release replaces the MSRS/MSDD artifact model with first-class Requirement and Design artifacts, following the
accepted ADRs SPECFUL-ADR-0002 through SPECFUL-ADR-0004. It is a direct, pre-1.0 break: there is no compatibility layer
and no automated migration. It also delivers the documentation site at <https://unkos-dev.github.io/specful/> and an
opt-in agent plugin, installed from this repository's own marketplace, carrying skills for authoring, reviewing, and
adopting the convention.

### Breaking changes

- `schemas/msrs/` and `schemas/msdd/` are removed. `schemas/requirement/v1` (`type: REQ`) and `schemas/design/v1`
  (`type: DESIGN`) replace them.
- The ADR schema's discriminator moves from `kind: adr` to `type: ADR`, in place at `profile-version: 1`. Existing ADRs
  must update their frontmatter.
- ADR section headings move to sentence case: `Context and problem statement`, `Decision drivers`, `Considered options`,
  `Decision outcome` (and, where present, `Pros and cons of the options`, `More information`).
- `.specful/config.yaml` counters change from `next-adr-sequence` / `next-msrs-sequence` /
  `next-requirement-sequence` / `next-msdd-sequence` to `next-adr-sequence` / `next-requirement-sequence` /
  `next-design-sequence`. `config-version` stays `1`.
- `specful new msrs` and `specful new msdd` are removed. Use `specful new requirement` and `specful new design`, each
  taking `--scope` as before. Requirements and Designs live under `docs/specs/<scope>/requirements/` and
  `docs/specs/<scope>/design/` respectively (previously `msrs/` and `msdd/`).
- A Requirement is one normative obligation per file (`Statement`, `Rationale`, `Acceptance criteria`,
  `More information`); the old per-module bundled requirements with source citations are gone. A Design describes one
  subject across eight canonical sections (`Purpose and boundaries`, `Structure`, `Interfaces and dependencies`,
  `Data and state`, `Runtime behaviour`, `Failure and recovery`, `Security and operations`, `More information`) and
  declares the Requirements it `satisfies`.

### Manual conversion steps for an existing repository

1. Edit `.specful/config.yaml`: replace `next-msrs-sequence` and `next-msdd-sequence` with `next-design-sequence`, and
   rename any existing Requirement counter to `next-requirement-sequence` if it is not already named that.
2. For every ADR, change `kind: adr` to `type: ADR` and update its `##` headings to sentence case.
3. For every MSRS module, split its bundled requirements into individual `type: REQ` files under a `requirements/`
   directory, one obligation per file, following `templates/requirement.md`.
4. For every MSDD module, convert it to a `type: DESIGN` file under a `design/` directory, following
   `templates/design.md`, and set `satisfies` to the Requirement identifiers it satisfies.
5. Run `specful index` to regenerate the catalog and navigation views, then `specful validate` to confirm the result.

### Added

- *(plugin)* publish the first marketplace pin ([#58](https://github.com/unkos-dev/specful/pull/58))
- *(plugin)* add the Specful agent plugin with an empty marketplace root
  ([#57](https://github.com/unkos-dev/specful/pull/57))
- deliver the documentation site ([#50](https://github.com/unkos-dev/specful/pull/50))
- [**breaking**] implement the Requirement and Design artifact model ([#49](https://github.com/unkos-dev/specful/pull/49))

### Fixed

- *(templates)* stop stamping scaffolded artifacts with an SPDX licence tag ([#56](https://github.com/unkos-dev/specful/pull/56))
- *(deps)* update rust crate jsonschema to 0.52.0 ([#47](https://github.com/unkos-dev/specful/pull/47))

### Other

- adopt the Requirement and Design artifact model ([#48](https://github.com/unkos-dev/specful/pull/48))
- use absolute masthead URLs in the README ([#41](https://github.com/unkos-dev/specful/pull/41))

## [0.2.0](https://github.com/unkos-dev/specful/compare/v0.1.2...v0.2.0) - 2026-08-28

### Other

- add repository badges ([#40](https://github.com/unkos-dev/specful/pull/40))
- apply Specful brand identity ([#38](https://github.com/unkos-dev/specful/pull/38))
- reflow the AGENTS.md block template to fill the 120-column limit ([#37](https://github.com/unkos-dev/specful/pull/37))
- [**breaking**] consolidate specful state under .specful ([#34](https://github.com/unkos-dev/specful/pull/34))
- reflow Markdown prose to fill the 120-column limit ([#35](https://github.com/unkos-dev/specful/pull/35))

## [0.1.2](https://github.com/unkos-dev/specful/compare/v0.1.1...v0.1.2) - 2026-08-27

### Fixed

- render generated views for a zero-artifact repository ([#32](https://github.com/unkos-dev/specful/pull/32))

## [0.1.1](https://github.com/unkos-dev/specful/compare/v0.1.0...v0.1.1) - 2026-08-27

### Fixed

- restrict the published crate to shipped content ([#30](https://github.com/unkos-dev/specful/pull/30))

## [0.1.0](https://github.com/unkos-dev/specful/releases/tag/v0.1.0) - 2026-08-26

### Added

- add change-plan and arc-plan templates ([#24](https://github.com/unkos-dev/specful/pull/24))
- install instruction content at adoption ([#23](https://github.com/unkos-dev/specful/pull/23))
- discover the repository root in every command ([#9](https://github.com/unkos-dev/specful/pull/9))
- answer lookup and trace queries from the catalog ([#5](https://github.com/unkos-dev/specful/pull/5))
- scaffold repositories and artifacts ([#3](https://github.com/unkos-dev/specful/pull/3))
- generate navigation indexes and catalog ([#2](https://github.com/unkos-dev/specful/pull/2))
- implement specful validate ([#1](https://github.com/unkos-dev/specful/pull/1))
- establish specful v0.1

### Fixed

- *(deps)* update rust crate jsonschema to 0.51.0 ([#29](https://github.com/unkos-dev/specful/pull/29))
- *(deps)* update rust crate jsonschema to 0.50.0 ([#14](https://github.com/unkos-dev/specful/pull/14))
- *(deps)* update rust crate saphyr-parser to 0.0.12 ([#12](https://github.com/unkos-dev/specful/pull/12))
- abort index generation on collection errors ([#8](https://github.com/unkos-dev/specful/pull/8))

### Other

- *(deps)* update github/codeql-action digest to cdf488f ([#28](https://github.com/unkos-dev/specful/pull/28))
- *(ci)* record accepted dist installer bootstrap risk ([#27](https://github.com/unkos-dev/specful/pull/27))
- replace unreleased status with install instructions ([#26](https://github.com/unkos-dev/specful/pull/26))
- publish release binaries with cargo-dist ([#25](https://github.com/unkos-dev/specful/pull/25))
- add repository guidelines ([#22](https://github.com/unkos-dev/specful/pull/22))
- *(templates)* drop frontmatter comment guidance ([#21](https://github.com/unkos-dev/specful/pull/21))
- adopt default markdown lint rules ([#20](https://github.com/unkos-dev/specful/pull/20))
- automate releases with release-plz ([#18](https://github.com/unkos-dev/specful/pull/18))
- *(deps)* update dependency jdx/mise to v2026.8.12 ([#16](https://github.com/unkos-dev/specful/pull/16))
- *(deps)* lock file maintenance ([#17](https://github.com/unkos-dev/specful/pull/17))
- *(deps)* update dependency jdx/mise to v2026.8.10 ([#11](https://github.com/unkos-dev/specful/pull/11))
- lint pull request titles and commits ([#10](https://github.com/unkos-dev/specful/pull/10))
- add contributor process and DCO check ([#4](https://github.com/unkos-dev/specful/pull/4))
- *(deps)* update rust to v1.98.0 ([#13](https://github.com/unkos-dev/specful/pull/13))
- add issue forms and pull request template ([#6](https://github.com/unkos-dev/specful/pull/6))
- adopt the justfile-driven pipeline with coverage, lint, and dependency gates
  ([#7](https://github.com/unkos-dev/specful/pull/7))
- match rustfmt import layout
