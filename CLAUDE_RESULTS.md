# Claude (Opus 5.5) results so far (2026-12-17)

From Hana (ChatUniTest + Opus) and Devanshi (mini-swe-agent + Opus). Generated tests only.
Sources: Hana's `chatunitest_claude/` and Devanshi's `agent_claude/` folders on GitHub.

P = polluter, S = state-setter, V = victim, B = brittle. Flaky alone counts methods.

## All experiments

| Experiment | Who | Started with | Generated | Checked (files) | OD-checked | P | S | V | B | Flaky alone (rerun / NonDex / NIO) | Dev tests broken |
|---|---|---|---|---|---|---|---|---|---|---|---|
| ChatUniTest + Opus, rows 1-53 | Hana | the 53 main-study focal methods | 39 rows | 36 rows pass alone (34 classes, 257 methods) | 206 of 257 methods | 0 | 1 (ormlite) | **3** (marine-api x2, wikidata), 19 methods | 0 | 0 / **6** (eco-schema) / **1** (GsonFactory) | 0 |
| ChatUniTest + Opus, rows 54-182 | Hana | 14 new main-set + 115 expansion focal methods | 102 rows | 91 rows pass alone (608 methods) | not run yet | - | - | - | - | - | - |
| Agent A, the 53 | Devanshi | the same 53 | 53 | 44 built (43 files, 330 methods) | about 30 rows | 0 | 2 (ormlite, wildfly) | **3** (marine-api x2, wildfly), 14 methods | 0 | 0 / **15** (4 classes) / **1** (GsonFactory) | 0 |
| Agent A, 10 x 3 | Devanshi | 10 focal methods chosen from the row above | 30 | 30 | dubbo, wildfly missing | 0 | - | **6 runs** (marine x4, wikidata x2), 28 methods | 0 | **12** / **33** (all marine-api) / 1 | 0 |
| Agent F | Devanshi | same 10 x 3 | 30 | 30 | dubbo compile failed, wildfly not confirmed | 0 | - | **4 runs** (marine), 26 methods | 0 | 0 / 0 / **3** (GsonFactory) | 0 |
| Agent FC | Devanshi | same | 30 | 30 | same gap | 0 | - | **3 runs** (marine), 14 methods | 0 | 0 / 0 / 0 | 0 |
| Agent FCV | Devanshi | same | 30 | 30 | same gap | 0 | - | **0** | 0 | 0 / 0 / 0 | 0 |

## Flaky generated test methods, by type

| | OD (victim) | ID (NonDex) | NIO | Rerun | Total |
|---|---|---|---|---|---|
| ChatUniTest + Opus, the 53 | 19 | 6 | 1 | 0 | 26 |
| Agent A, the 53 | 14 | 15 | 1 | 0 | 30 |

Which tests:
- ChatUniTest + Opus: victims in marine-api `AISMessageFactory#create` (5), `AbstractAISMessageListener#sentenceRead` (11), wikidata `DirectoryManagerFactory#createDirectoryManager` (3); NonDex in eco-schema `InheritingMetadataContainer#remove`; NIO in elastic-job `GsonFactory#registerTypeAdapter`.
- Agent A: victims in marine-api rows 45 and 47, wildfly `ServiceBasedNamingStore#lookup` (row 67); NonDex in eco-schema `InheritingMetadataContainer#remove` (10), commons-lang `HashCodeBuilder#reflectionHashCode` (3), fury `ExpressionVisitor#traverseExpression` (1), dubbo `AnnotationUtils#getMetaAnnotations` (1); NIO in `GsonFactory`.

## Agent conditions (10 focal methods x 3 runs)

| Condition | Prompt | Victim runs | Polluters | NonDex / rerun / NIO methods |
|---|---|---|---|---|
| A | generate a test | 6 | 0 | 33 / 12 / 1 |
| F | + read the existing tests first | 4 | 0 | 0 / 0 / 3 |
| FC | + restore shared state in @After | 3 | 0 | 0 / 0 / 0 |
| FCV | + don't assume shared state is clean | 0 | 0 | 0 / 0 / 0 |

Victim runs are out of 6 marine-api runs and 3 wikidata runs.

## What's different from gpt-4o

- **No Opus polluters.** With gpt-4o, polluters were the main finding (main study 3 of 18, prompt experiment 4 of 8, agent A 6 of 13). Opus tests don't break developer tests.
- **What's left is victims and ID.** Opus tests fail after developer tests (marine-api, wikidata, wildfly), and NonDex finds flaky methods (6 with ChatUniTest, 15 with the agent). gpt-4o had 0 flaky-alone tests.
- **The prompt conditions reduce victims:** A 6, F 4, FC 3, FCV 0.

## Gaps

- Dubbo is not checked in the agent conditions: compile_failed in F, FC and FCV, and every rerun fails or iDFlakies times out in A. Dubbo is where the gpt-4o polluters were.
- Wildfly in the agent conditions: iDFlakies flagged OD in every condition, but there are no od_confirm rows.
- Elastic-job in agent A (10 x 3): 25 od_confirm results are inconclusive.
- Devanshi's checks don't filter on pass-alone first, so "checked" can include files that fail alone (e.g. the agent A wildfly files fail every rerun).
- Hana rows 1-53: iDFlakies gave no result for 51 of 257 methods, so OD is a lower bound.
- Hana rows 54-182: checks not run yet.
