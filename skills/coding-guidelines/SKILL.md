---
name: coding-guidelines
description: "Coding and unit testing guidelines for C# and .NET, with review checklists and test naming examples. Use when writing, refactoring or reviewing C# code, unit tests or build scripts. Builds on the csharp-guidelines and http-api-guidelines skills."
---

- We follow the rules and guidelines from the csharp-guidelines skill as well as the http-api-guidelines skills. Read those skills before you continue.
- We keep code as close as possible to the folder under Features, unless it's supposed to be shared across features. This way we can easily find the code related to a specific feature. A `DbContext` and its design-time factory follow the same rule: place them inside the feature folder (or `Common` if shared across features), not at the project root.
- Code should be `internal` by default, unless it needs to be accessed outside the assembly. This helps to encapsulate the implementation details and reduces the risk of unintended usage. This is about the type: once a type is `internal`, its members may be `public`, because they can never be more visible than the type. Don't flag a `public` member on an `internal` type.
- Every new NuGet package (a new `PackageReference` or `PackageVersion`) needs approval before merge. Report it as 🔧 in a review, even when the package itself is fine. Two exceptions need no approval: a reference that only pins a package the project already gets transitively (for example to lift a vulnerable or badly licensed version), and a package that is already widely used, meaning other projects in the same repository or the other repositories of the team already reference it.
- We only use `var` when the type is obvious from the right-hand side of the assignment. This improves readability by making it clear what type of object is being created. The one case where `var` is *required* rather than merely allowed is an anonymous type — writing it out is impossible, and `var` preserves the type instead of degrading it to `object`.
- Prefer `init` over `set` on properties of DTOs, request bodies and response types. They are populated once during deserialization or construction and should not be mutable afterwards.
- Put `[UsedImplicitly]` on types or members that are only ever bound by a serializer or by reflection, so it's clear the apparently-unused setters and getters are deliberate. Use `[UsedImplicitly(ImplicitUseTargetFlags.WithMembers)]` on the type when this applies to all of its members.
- Never validate an email address with a regular expression. The grammar for a valid address is far too broad to express as a pattern, so every such regex both rejects valid addresses and accepts invalid ones. Use `System.Net.Mail.MailAddress.TryCreate`, and remember that the only real proof an address works is a delivered confirmation mail.
- Nullability must match the validation contract. If a property is mandatory, mark it `required` (or make it non-nullable) instead of declaring it nullable and rejecting `null` at run time — the nullable declaration plus a manual check is what forces `!` operators later. Conversely, a property that genuinely may be absent must be declared nullable rather than merely documented as optional.
- We prefer `is null` over `== null` for null checks, as it is more concise and can be more efficient in certain cases.
- A method which name starts with `Get` should never return `null`. If the response can be `null`, use `Find` as a prefix.
- The namespace follows the folder structure in the solution
- Never use abbreviations in folder names, type names, or namespaces. Use the full word at all times. For example: `Authentication` not `Auth`, `Repository` not `Repo`, `Configuration` not `Config`, `Synchronization` instead of `Sync`
- We don't introduce abstractions unless we use them in at least three different places
- We don't introduce interfaces just for dependency injection, unless it is used to cross feature boundaries
- Before writing plumbing such as response building, response-status checks or serialization, look for an existing helper in the project and use it. A hand-rolled copy of an existing helper is a finding.
- Don't introduce a `const` or field for a value that is used only once. Keep it inline, where the reader sees what actually happens. A name that stands in for a query string hides it instead of explaining it.
- Don't put fixed routes in configuration. Only the base URL of another service is configuration, because it differs per environment. A route such as `contacts/{id}/relationships` never changes per environment, so write it inline where the call is made.
- Methods should not be longer than 15 lines. If a method is longer, suggest a way to break it down into smaller methods with clear responsibilities. This improves readability and maintainability by making it easier to understand the purpose of each method and reducing the cognitive load on the reader.
- It's fine to use `// REFACTOR` or `// SMELL` comments to highlight improvements for the next person working on the code, but avoid leaving TODO comments without a clear owner and timeline for completion.
- We want all types and members to be documented, unless the documentation would be redundant or not add value. For example, a private method with a clear name may not need documentation, while a public method that is part of the API should have documentation to explain its purpose and usage.
- In XML doc comments, put `<summary>` and `</summary>` on their own lines with the summary text in between; never place the tags and the text on the same line, even for one-line summaries.
- We like to avoid calls like `(await Foo()).ToList()`. It's better to use `ToListAsync()` or split the call into two lines.
- Before writing code in an existing project, read the project's `.editorconfig` to discover any project-specific naming, formatting, or style rules. Apply those rules — they take precedence over the general preferences described in this skill.
- We prefer methods to be ordered by invocation order, so we can read the code like a book. This means that if method A calls method B, then method B should be defined after method A in the code file. This improves readability by allowing the reader to follow the flow of the code more easily and understand how different methods interact with each other.
- Each feature registers its own dependencies via an internal static extension method `Register[FeatureName](this IServiceCollection services)` in a single file inside the feature folder. `Program.cs` should only call these methods, not contain inline feature registrations.
- When a feature has implementations for multiple storage backends, use specific technology names for subfolders (e.g., `AzureSql` and `AzureTableStorage` rather than `Sql` and `TableStorage`).
- Do not use `bool?` for parameters or properties that are truly binary. If the absence of a value simply means `false`, use `bool` with a default value of `false` instead.
- Avoid early-return guards before operations that are already safe with empty input (e.g., EF Core's `AddRange` or `SaveChangesAsync`). Such guards add noise and can inadvertently suppress subsequent logging or post-processing steps.
- Never use the `!` null-forgiving operator on deserialization calls (e.g., `JsonSerializer.Deserialize<T>(...)!` or `.ToObjectFromJson<T>()!`). If deserialization returns `null` or throws, the `!` converts a clear failure into a `NullReferenceException`. Handle `null` explicitly or throw a meaningful exception.
- Use `decimal` for all monetary values. `double` and `float` are not acceptable for money due to floating-point precision loss.
- Never compare a `bool` expression to `true` or `false` directly. Write `if (isActive)` not `if (isActive == true)`.
- `IsNullOrDefault()` (from `Microsoft.Azure.WebJobs.Extensions.OpenApi.Core.Extensions`) is implemented as `instance?.Equals(default(T)) ?? true`. On a `Nullable<T>` it does what the name suggests, because `default(T)` is `null` — only `null` matches, and an explicit `false` or `0` does not. On a **non-nullable** value type it silently conflates the default with "missing": `IsNullOrDefault(0)` and `IsNullOrDefault(false)` both return `true`. Never use it to test whether a non-nullable value was supplied; check the value you actually care about instead.
- Never use `Thread.Sleep` in async code. Use `await Task.Delay` instead.
- Each field in a request validation must be validated independently and throw a specific exception that names the failing field. Grouping multiple fields into one generic error message makes it impossible to diagnose which field is invalid.

## Additional reference guidelines

Read the following files for topic-specific guidelines that apply alongside the rules above:

- `references/checklists.md` — per-file-type review checklists; walk these when reviewing a diff
- `references/build-pipelines.md` — guidelines for build and deployment scripts, including license and risk scanning of dependencies with PackageGuard
- `references/unit-testing.md` — guidelines for unit and integration tests
- `references/test-naming.md` — how to name tests, with worked examples