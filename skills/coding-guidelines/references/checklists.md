# Review checklists

Keyed to what is visible in a diff. For each changed file, classify it and walk the matching block.
Every changed method also gets block `E`, whatever file it is in.

Every item carries a **stable ID**. Report a verdict for every ID in the block, in order, so a
skipped item shows up as a gap in the sequence rather than as silence. IDs are not rules, they are
handles — so a finding you drop can name the item it came from.

Every line **cites** the rule that owns it — go read that rule rather than relying on the summary
here. Nothing in this file is a new rule.

A team skill can add its own checklist with extra blocks for the same archetypes, such as
`<team>-coding-guidelines/references/checklists.md`. When that skill is loaded, walk its matching
blocks as well.

---

## A new or changed HTTP endpoint

- **A1.** Is the public API method placed **above** the private helpers it calls, so the reader doesn't scroll
  back up? (coding-guidelines: methods ordered by invocation · AV2406)
- **A2.** Does the status code match the semantics? A synchronous create ⇒ `201 Created` **with a `Location`
  header**. `202 Accepted` only for work that continues after the response. (http-api-guidelines: POST)
- **A3.** Route: lowercase, kebab-cased, plural nouns, no verbs, at most three nesting levels, and reflects
  the feature name? (http-api-guidelines: URLs and Routes)
- **A4.** Is an explicit cache expiration set, even if it is `no-cache`? (http-api-guidelines: Caching)
- **A5.** Is the endpoint method within 15 statements and at a single level of abstraction?
  (AV1500 · coding-guidelines)
- **A6.** Does the change add or change a status code an existing caller can receive (a new `409`, a `200`
  that becomes a `201`)? Then ask whether every caller handles it. A new response code on an existing
  endpoint is a breaking change, even when it is documented in OpenAPI.
  (http-api-guidelines: Breaking changes)

## A new or changed request or response DTO

- **B1.** Is the type `internal` unless it genuinely has to cross the assembly boundary? `public` members on
  an `internal` type are fine. (coding-guidelines · AV1501)
- **B2.** Does every member carry documentation that says something the caller could **not** read off the
  declaration? A `<summary>` that only restates the member name — "Normalizes a house number and its
  addition" — is a *missing* description, not a present one. Positional record parameters count: each
  needs its own `<param>`. (AV2305 · AV2306 · AV2308 · coding-guidelines: document all types and
  members)
- **B3.** Are mandatory properties marked `required`, rather than nullable plus a runtime check, so no `!` is
  needed downstream? (AV1585 · coding-guidelines: nullability matches the validation contract)
- **B4.** Are the setters `init` rather than `set`? (coding-guidelines)
- **B5.** Is `[UsedImplicitly]` present if the members are only bound by a serializer? (coding-guidelines)
- **B6.** No `bool?` where the value is genuinely binary and absence just means `false`? (coding-guidelines)
- **B7.** `decimal` for every monetary value? (coding-guidelines)
- **B8.** Do strings, collections and tasks never return `null`? (AV1135)
- **B9.** JSON conventions honoured — camelCase names, ISO 8601 dates, UTC where not a local time?
  (http-api-guidelines: JSON Conventions)
- **B10.** Does it live in the feature folder rather than a shared location? (coding-guidelines)
- **B11.** Does each validated field throw its own exception naming that field, rather than one generic
  message? (coding-guidelines)

## A new or changed `*Specs.cs` file or spec method

- **C1.** Do assertions compare against an **anonymous type or template — never the production DTO**? Reusing
  the production type means a renamed property leaves the test green while the contract breaks.
  Constructing the production *request* type as input is fine. (unit-testing: API contract tests)
- **C2.** Class name suffixed `Specs`, not `Tests`? (unit-testing · AV1602)
- **C3.** Does the name state the **fact** rather than the mechanism, read as real English with articles, and
  avoid `Can_` for non-optional behaviour, the method under test and type names?
  (test-naming · AV1600)
- **C4.** Is Arrange/Act/Assert respected — every statement under the phase it belongs to, response reads
  under `// Act`, no invented headings like `// Assign / Act`? (unit-testing)
- **C5.** Is everything the scenario does not turn on left out — no cancellation tokens, no assertions the
  setup already guarantees, no restated defaults? (unit-testing)
- **C6.** Are dates built with `1.September(2026)` rather than `DateTime.Parse`, and is no value derived from
  one hardcoded input then applied to a different dynamic one? (unit-testing)
- **C7.** No constructor in the test class? (unit-testing)
- **C8.** Test Data Builder rather than private helper methods, named after the type it builds, with no unused
  builder methods? (unit-testing: Test object creation · AV1610)
- **C9.** Does the file mirror the `Features/` structure of the code under test? (unit-testing)
- **C10.** Are the values that matter to the scenario visible in the test body — including inside
  `TheoryData`/`[InlineData]` rows and multi-argument helper calls, where a run of bare positional
  strings tells the reader nothing about which value is input and which is expectation?
  (AV1608 · AV1615 · unit-testing: Test object creation)
- **C11.** Should this spec exist at all? A spec that tests a mapper directly, or a type without behavior
  such as a DTO or an enum, is a violation: the coverage belongs in the specs of the code that uses it.
  (unit-testing)
- **C12.** Does a spec of an HTTP endpoint send the request as a JSON body, rather than passing the
  deserialized request object to the method? (unit-testing: API contract tests)

## A new or changed type that calls an external system

- **D1.** Is every deserialization result explicitly null-checked, with no `!` on the deserialize call?
  (coding-guidelines)
- **D2.** Do `Get`-prefixed methods never return `null` — renamed to `Find` if they can? (coding-guidelines)
- **D3.** Is the most specific exception type thrown, so upstream failures map onto our own error contract?
  (AV1205)
- **D4.** Are LINQ results materialized before being returned? (AV1250)
- **D5.** Is a new abstraction or interface justified — used in at least three places, or crossing a feature
  boundary? (coding-guidelines)
- **D6.** Is it registered through the feature's own registration method? (coding-guidelines)
- **D7.** Is the type `internal`? `public` members on an `internal` type are fine.
  (coding-guidelines · AV1501)
- **D8.** Does it live in the folder of the feature that uses it? A shared location needs a second feature
  that uses it today. (coding-guidelines)
- **D9.** Is every fixed route written inline, with only the base URL coming from configuration?
  (coding-guidelines)

## Any changed method, whatever file it lives in

Walk this block for every changed method, on top of the block for its file. This includes methods
that no other block claims, such as a handler, a normalizer or a private helper. A method no block
covers is exactly where defects go unreviewed.

- **E1.** Within 15 statements and at a single level of abstraction? (AV1500 · coding-guidelines)
- **E2.** Can the next reader follow every branch without reconstructing the author's intent? A multi-branch
  chain that would need per-path explanation to be understood is a comprehensibility defect, not a
  refactoring nice-to-have. (AV1547 · AV2306 · AV2308)
- **E3.** Is any hand-rolled plumbing here already available as a helper — response building,
  response-status checking, serialization? (coding-guidelines: reuse existing helpers)
- **E4.** Is `var` used only where the right-hand-side type is obvious from it? (coding-guidelines: var usage)
- **E5.** Is a new method that only its own type uses `private`? On an `internal` type, `public` and `internal`
  are equivalent, so don't flag `public` there. (coding-guidelines · AV1501)
- **E6.** Is no `const` or field introduced for a value used only once? (coding-guidelines)

## A changed `*.csproj` or `Directory.Packages.props`

- **F1.** Does it add a package reference or package version? Every new package is a 🔧: it needs approval
  before merge, even when the package itself is fine. Don't flag a reference that only pins a package the
  project already gets transitively (check the restore graph or the PR's reason, such as a vulnerability or license
  fix), or a package that is already widely used: other projects in the same repository or the other repositories of
  the team already reference it. (coding-guidelines: new packages)
