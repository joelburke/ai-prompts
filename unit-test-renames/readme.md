# Test Naming Refactor Prompts

Two AI prompts that rename Java test methods to the Microsoft convention
`unitOfWork_StateUnderTest_ExpectedBehavior`
([standard](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices#follow-test-naming-standards)).

Example: `testInboundOrderCorrectSku` -> `transform_InboundOrderWithExistingSku_SetsItemLocationAssignment`

## Which file to use

| File | Scope | Use when |
|---|---|---|
| `PROMPT_1_all_tests.md` | Every test under `src/test` and `src/integrationtest` | A dedicated cleanup PR across the whole project |
| `PROMPT_2_pr_only.md` | Only tests this PR adds or modifies (from the PR diff) | Applying the standard to the tests in a feature PR |

Both prompts share the same naming rules. They differ only in scope. Prompt 2 also skips tests affected only indirectly (e.g. a changed shared helper), asks you to stop if the target branch can't be determined, and asks for the rename as a separate commit.

## How to use

1. Check out the branch you want to change.
2. Paste the full text of one prompt into your AI coding agent (e.g. Copilot) at the repo root.
3. Review the agent's output: a table of old/new names, a "Skipped" list (prompt 2), and "Flags".
4. Review the diff, then compile and run the touched tests (`mvn -q test-compile` / `gradle compileTestJava`).
5. For prompt 1, consider running it per package to keep the diff reviewable.

## What the prompts enforce

- Names are derived from what the test body actually calls and asserts, not the old name.
- Short names: aim for 60 characters, never more than 80. One key outcome per name.
- Expected behavior must be concrete (`ThrowsUnknownIlaException`, not `Works`).
- Integration tests (DB/DAO, Spring context, network) are renamed when the format fits; multi-step end-to-end flows are left alone.
- Rename only: no changes to bodies, annotations, assertions, imports, or `@DisplayName`. Helpers, lifecycle methods and `@MethodSource` providers are not renamed.
- References to old names (`@MethodSource`, `@see`, `-Dtest=Class#method` filters) are updated.
- Tests with identical bodies are left unchanged and flagged, since no accurate unique names exist.

## How they were validated

Both prompts were refined over three rounds against a scratch copy of five test files (three unit, two integration). Each round fixed an issue found in review: overly long names, vague outcomes, and a pair of duplicate-body tests that were named for their intended rather than actual behavior. Scope 2 was dry-run on a simulated one-method change. They have not been run against the full project, and no build was available during testing, so always compile and run the tests afterward.

## Known finding

`UnloadingScannerNodeListenerGoodCaseTest.testGetUnloadingLaneBeacon1` has the same body as `...Beacon2` and uses `UNLOADING_LANE_2`, so it likely never exercises lane 1. The prompt flags this and leaves both names unchanged.
