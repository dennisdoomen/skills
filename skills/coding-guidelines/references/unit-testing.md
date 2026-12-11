# Unit Testing

## General
- In tests, we use the AAA (Arrange, Act, Assert) pattern to structure our test methods. This helps to improve readability and maintainability by clearly separating the different phases of the test.
- Assertions belong under `// Assert`, never under `// Act` — even a single-line sanity check like `response.Should().Be200Ok()` is an assertion, not an action, and must not be lumped in with the Act section.
- Every statement sits under the phase it actually belongs to, and the three phases are the only ones that exist. A value computed to feed the call under test is Arrange, however late it appears. Reading and deserializing a response is an action, not an assertion, so it belongs under `// Act` even though the assertions that follow depend on it. Never invent a combined heading like `// Assign / Act`; the one legitimate combination is `// Act/Assert`, used when the act *is* the assertion (for instance asserting that a call does not throw).
- Leave out anything the scenario does not turn on. A cancellation token in a test adds nothing but noise; either follow xUnit1051 properly everywhere or disable it. Don't assert something the setup already guarantees — if a mock would never have been used unless the call happened, asserting that it happened proves nothing. Don't restate defaults you are relying on anyway. This is a requirement rather than a nicety: when everything is shown, nothing stands out, so detail that doesn't matter actively hides the detail that does.
- An assertion the scenario does not depend on is noise, even when it repeats what the test name says. Ask whether the test would prove less without it. If not, remove it. For example, an assertion that no request was sent to an unrelated endpoint, in a test whose point is the mail that was sent, where an unexpected call would already have failed the test.
- Construct dates with the FluentAssertions extensions: `1.September(2026)` gives you a `DateTime` directly. Never use `DateTime.Parse` in a test.
- Never derive a value from one hardcoded input and then apply it to a different, dynamically obtained one. Taking a time-zone offset from a fixed `"2026-09-01"` and applying it to a date the API returned at run time is wrong the moment the two fall in different DST periods, and it fails intermittently rather than honestly.
- Never test a mapper directly: no specs for a mapping profile, a mapping extension method or a `To...()` helper. Cover the mapping through the specs of the code that uses it, so the spec proves what the caller actually receives.
- Don't write specs for types without behavior, such as a DTO, an enum or a record that only holds data. Such a spec only repeats the declaration. Cover the type through the code that serializes or reads it.
- Test classes do not need to be `internal`. The `internal` by default convention applies to production code only.
- AV1520 (`var` only when the type is evident, never for built-in types) does not apply to test code. `var` is fine in a test, including for a `bool` or an `int`, and is not worth a review comment.
- Prefer not to use constructors in test classes. Keep tests as independent as possible — set up test-specific state inline in each test method rather than sharing state via constructor initialization.
- When the code under test depends on `IHttpClientFactory`, use `httpMock.GetClientFactory()` from Mockly rather than `A.Fake<IHttpClientFactory>()`. Note: `GetClientFactory()` and `GetClient()` return different `HttpClient` instances. If the service under test uses relative URLs, set `httpMock.GetClient().BaseAddress` before passing the factory to the constructor.
- Use [FluentAssertions](https://fluentassertions.com) for all assertions, not the assertions of the test framework. Use [FakeItEasy](https://fakeiteasy.github.io) for mocking and [Mockly](https://github.com/dennisdoomen/mockly) for code that uses `HttpClient`. Do not mix in other mocking libraries in the same code base.
- Reach for the single most specific FluentAssertions API rather than several manual ones. A run of per-key checks on a dictionary, or per-property checks on an object, almost always collapses into one `BeEquivalentTo` or one of the dictionary/collection assertions — and the failure message is better for it.
- Avoid `AssertionScope`. It is only worth it when you genuinely need every failure reported at once, which normal unit tests almost never do, and it turns a `null` result into a `NullReferenceException` inside the scope instead of a clean assertion failure.
- Arrange state through the public API wherever that is practical, rather than reaching around it into the store or the internals. A test that sets up through the back door stops proving that the front door works.

## Naming
See `test-naming.md` — it covers naming in full, with worked examples.

- Test classes must be suffixed with `Specs` (e.g. `SendInvoiceHandlerSpecs`), never `Tests`.
- Test files must mirror the source `Features/` folder structure so it is easy to find the tests for a given feature.

## API contract tests
- Tests that verify an HTTP endpoint's JSON contract must not deserialize the response using the same production response type the endpoint serializes from (e.g. `Deserialize<OrdersResponse>()`). Doing so means a property rename or removal in the DTO silently keeps the test green — it no longer proves anything about the actual wire shape. Deserialize against an independent anonymous/template type instead.
- This rule is about the **assertion** side only. What must stay independent is whatever you compare the response against. Building the production *request* type as input is fine.
- On the **request** side, call an HTTP endpoint in a spec with a JSON body, not by passing the deserialized request object (the `[FromBody]` parameter) to the method. Passing the object skips the model binding and the casing of the wire contract, so a renamed or wrongly cased property stays green. Building the production request type with a Test Data Builder is fine, as long as the spec serializes it into the body.

## Test object creation
- For creating test objects, prefer the Test Data Builder pattern over small private helper methods in the test class.
- Test Data Builders follow the name of the type they build. E.g. the `OrderFunctionsBuilder` builds a `OrderFunctions`. Renames of the type should affect the builder name.
- Test Data Builders should not have methods that are not used yet.
- Test data must be self-describing. A row of bare positional values in `TheoryData` or `[InlineData]` — `{ "82A-", "1C", "82", "A 1C" }` — or a helper call like `CreateContact("1", "82A-", "1C", "9/5", "")` is not "visible in the test body" in any useful sense (AV1608, AV1615): the reader cannot tell which string is input and which is expectation without counting arguments against a declaration somewhere else. Give the row a named record, use a Test Data Builder, or use named arguments. AV1555's dislike of named arguments is about production call sites; test data rows are exactly the case where labelling wins, so the two rules do not conflict.
- Hundreds of generated theory rows are themselves a finding. If a table is long enough that nobody will read it, either move it to a data file the test loads, or collapse it to a handful of rows that each demonstrate a distinct rule and keep the bulk as a separate regression fixture.
