Rename Java test methods touched by this PR to the Microsoft convention (https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices#follow-test-naming-standards).

SCOPE: only test methods (`@Test`, `@ParameterizedTest`, `@RepeatedTest`, `@TestFactory`) this PR adds, or whose own lines (signature, annotations, body) it modifies. A renamed method counts as added. Don't rename other methods in the same file or tests affected only indirectly (e.g. a changed shared helper); just count those as "skipped". Whitespace/import-only changes don't count.

PROCESS (token-efficient)
1. Get the changes with `git diff -U0 origin/<target-branch>...HEAD -- "src/test" "src/integrationtest"` (or the PR Files tab). If the target branch is unknown, stop and ask.
2. Work from the hunks. Open a method body only if the hunk lacks enough context to name it. Don't read whole files.
3. Apply all renames in a file with a single multi-edit. Don't re-view the file afterward.
4. One grep at the end for references to the old names: `@MethodSource|@see|\{@link|-Dtest=|#<oldName>`. Update any you find.
5. Compile once (`mvn -q test-compile` or `gradle compileTestJava`) and run touched classes if feasible. Report if you couldn't.
6. Put the renames in their own commit.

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
3. Names must be unique in the class (including untouched methods), valid identifiers, and not collide with helpers.
4. Don't rename helpers, lifecycle methods, or `@MethodSource` providers, even if they start with `test`.
5. Already-compliant names stay as they are.
6. Integration tests (Spring context, real DB/DAO, files, network): use the same format when it fits (e.g. `queryStationsWithActiveOrders_MixedAssignments_ReturnsAssignedStations`). Multi-step end-to-end flows with no sensible name: leave unchanged.

OUTPUT (terse): only changed rows as `Class: oldName -> newName`; "Skipped: N" (count of untouched test methods in the changed files); then "Flags" (duplicate bodies, misleading names/DisplayNames, compile problems).
