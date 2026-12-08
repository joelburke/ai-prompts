Rename Java test methods touched by this pull request to follow the Microsoft naming standard:
https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices#follow-test-naming-standards

SCOPE: THIS PR ONLY. Determine the changed files and lines from the PR diff (`git diff origin/<target-branch>...HEAD`, or the PR's Files tab; if the target branch can't be determined, stop and ask). Rename only test methods (`@Test`, `@ParameterizedTest`, `@RepeatedTest`, `@TestFactory`) that this PR adds, or whose own lines (signature, annotations, or body) it modifies. For a renamed method, treat the new name as added. Do NOT rename other methods in the same file, and do not rename tests only affected indirectly (e.g. the PR changed a shared helper). Pure whitespace/import changes don't count. List any indirect ones under "Skipped".

NAMING CONVENTION
Format: `unitOfWork_StateUnderTest_ExpectedBehavior` (lowerCamelCase first segment, PascalCase for the other two, single underscores between).
- UnitOfWork: the method/class/behavior exercised (e.g. `transform`, `allocate`).
- StateUnderTest: the input or scenario (e.g. `InboundOrderWithExistingSku`).
- ExpectedBehavior: the concrete outcome (e.g. `SetsItemLocationAssignment`, `ThrowsUnknownIlaException`, `SendsNothing`) - never vague words like `Works` or `ReturnsLane`.
- Fewest words that are still clear. Aim for <= 60 characters, never exceed 80. Name ONE key outcome (the primary assertion); don't chain effects with "And". Drop filler (`test`, `should`, `correct`).
- Specific enough that two tests in the same class can't be confused, but don't restate setup details.
- Example: `testInboundOrderCorrectSku` -> `transform_InboundOrderWithExistingSku_SetsItemLocationAssignment`

ACCURACY
- Name each test from what its body actually calls and asserts, not from its old name or what it was probably meant to do.
- If two tests have identical bodies (so no unique, accurate names exist), leave BOTH names unchanged and list them under "Flags". Never edit bodies.

INTEGRATION TESTS
If a test is really an integration test (starts a client/Spring context, uses a real DB/DAO/files/network), apply the same format when it fits (e.g. DAO query tests: `queryStationsWithActiveOrders_MixedAssignments_ReturnsAssignedStations`). If it's a multi-step end-to-end flow with no sensible UnitOfWork_State_Expected name, leave it unchanged.

RULES
1. Rename only. Do not change bodies, annotations, assertions, imports, or formatting. Leave `@DisplayName` text alone, but flag it if it contradicts the new name.
2. Names must be unique within the class (including untouched methods), valid Java identifiers, and must not collide with existing helper methods.
3. Don't rename non-test methods (helpers, `@BeforeEach`/`@AfterEach`, `@MethodSource` providers), even if they start with `test`.
4. Before renaming, grep the repo for other references to the old name (`@MethodSource`, `{@link}`/`@see`, reflection, test-suite/CI filter configs, e.g. `-Dtest=Class#method`) and update them.
5. Already-compliant names stay as they are.
6. Compile when done (`mvn -q test-compile` or `gradle compileTestJava`) and run the touched test classes if feasible. Report if you couldn't.
7. Add the rename as a separate commit so reviewers can see it in isolation.

OUTPUT
A table: file | old name | new name (or "unchanged: reason"); a "Skipped" list (in-scope-adjacent tests not renamed because the PR didn't touch them); and a "Flags" list for anything suspicious (duplicate bodies, misleading old names/DisplayNames, compile problems).
