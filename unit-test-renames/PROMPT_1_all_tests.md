Rename Java test methods to the Microsoft convention (https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices#follow-test-naming-standards).

SCOPE: all test methods (`@Test`, `@ParameterizedTest`, `@RepeatedTest`, `@TestFactory`) under `src/test` and `src/integrationtest`.

PROCESS (token-efficient)
1. Work one package at a time, and finish it before moving on. If you can delegate, give each package to a separate sub-agent with a fresh context and a small/fast model.
2. Pre-filter: grep each package for test method declarations and skip files whose names already match the convention. Don't read them.
3. Read only the test methods themselves (setup, call under test, assertions), not whole files. Name from the body, not the old name.
4. Apply all renames in a file with a single multi-edit. Don't re-view the file afterward.
5. Once per package, grep for references to the old names: `@MethodSource|@see|\{@link|-Dtest=|#<oldName>`. Update any you find.
6. Compile once at the end (`mvn -q test-compile` or `gradle compileTestJava`) and run touched classes if feasible. Report if you couldn't.

FORMAT: `unitOfWork_StateUnderTest_ExpectedBehavior` (lowerCamel, PascalCase, PascalCase; single underscores).
- UnitOfWork: method/behavior exercised (`transform`, `allocate`).
- State: input/scenario (`InboundOrderWithExistingSku`).
- Expected: ONE concrete outcome (`SetsItemLocationAssignment`, `ThrowsUnknownIlaException`, `SendsNothing`), never vague (`Works`, `ReturnsLane`).
- Shortest name that is still unambiguous within the class: aim for <= 60 chars, max 80; when forced to choose, prefer the shorter name unless it becomes ambiguous with a sibling. No filler (`test`, `should`, `correct`), no "And" chains.
- UnitOfWork is the method name (`transform`), not the class name. Assertions that only verify preconditions are setup, not the outcome.
- Example: `testInboundOrderCorrectSku` -> `transform_InboundOrderWithExistingSku_SetsItemLocationAssignment`

RULES
1. Rename only. Never change bodies, annotations, assertions, imports, formatting, or `@DisplayName` (flag it if it contradicts the new name).
2. Name by what the body actually does, not what it was meant to do. If two tests have identical bodies, leave BOTH unchanged and flag them.
3. Names must be unique in the class, valid identifiers, and not collide with helpers.
4. Don't rename helpers, lifecycle methods, or `@MethodSource` providers, even if they start with `test`.
5. Already-compliant names stay as they are.
6. Integration tests (Spring context, real DB/DAO, files, network): use the same format when it fits (e.g. `queryStationsWithActiveOrders_MixedAssignments_ReturnsAssignedStations`). Multi-step end-to-end flows with no sensible name: leave unchanged.

OUTPUT (terse): only changed rows as `Class: oldName -> newName`, then "Flags" (duplicate bodies, misleading names/DisplayNames, compile problems). Don't list unchanged tests; give just a count.
