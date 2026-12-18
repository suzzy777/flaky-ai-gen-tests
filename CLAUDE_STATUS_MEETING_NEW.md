# Claude (Opus 5.5) experiments: status and plan (2026-12-17)

Two students run the Claude version of the study:
- **Student 1:** ChatUniTest with Claude Opus instead of gpt-4o (the main study's generator).
- **Student 2:** mini-swe-agent with Claude Opus (the agent used in the prompt-condition experiments).

All checks are the main study's: replay, iDFlakies 20 rounds + od_confirm + od_recheck (OD), NonDex 100 (ID), NIO 100, 100 reruns. stress-ng (CPU/memory) and FlakeSync (TD) were run in the gpt-4o study but **not yet on any Claude tests**.

## What has been done

| Who | What | Result |
|---|---|---|
| Student 1 | Focal step again, with gpt-4o + Claude (both must agree) | main set 67 of 144 (the same 53 as before, same focal methods, + 14 new); expansion 155 of 323 (115 distinct focal methods). Hand check: 31 of 34 right |
| Student 1 | ChatUniTest + Opus on the 53, generation + checks | 39 generated, 36 pass alone (257 methods), checks done. $21 |
| Student 1 | ChatUniTest + Opus on rows 54-182 (14 new main-set + expansion), generation | 102 generated, 91 pass alone (608 methods). About $40 |
| Student 1 | Checks on a subset of rows 54-182: at most 2 rows per project (lowest row numbers, not random) | 48 rows, 369 methods, 40 projects. 10 flaky: mercury 7 (background-thread timing bug in one test class: 5 in reruns, 6 under NonDex), weblogic-monitoring-exporter 2 (ID, JSON field order), typescript-generator 1 (ID, output order). OD: 0 confirmed. Not covered: iDFlakies on 101 methods (not run or timed out), NonDex on 6 (zookeeper, JVM crash), NIO on 7 (pac4j). The other 43 passing rows (all ormlite) are not checked yet |
| Student 2 | Agent A on the 53, generation + checks | 53 generated, 330 methods in 43 files, checks done. About $9 |
| Student 2 | Agent A/F/FC/FCV on 10 focal methods (picked from her 53 by the rule), 3 runs each, generation + checks | 120 generated, checks done except dubbo ChangeTelnetHandler (rows 10-12, wrong jars in the checks). $18 |

Spent so far: about **$90**.

The rule for picking experiment focal methods (same as for gpt-4o): a test generated for the focal method was a polluter, victim or state-setter, or writes static or singleton state.

## What we found so far

**1. Opus tests don't pollute.** 0 polluters in every Claude run (ChatUniTest on the 53, agent on the 53, all four agent conditions). With gpt-4o, polluters were the main finding (main study 3 of 18 files, prompt experiment 4 of 8, agent A 6 of 13). Opus still changes shared state by reflection, like gpt-4o did, but it saves the old value in `@Before` and restores it in `@After`. It does by default what our cleanup prompt asked gpt-4o to do.

**2. Instead, Opus tests are victims.** They fail after existing developer tests that are already polluters:
- marine-api `SentenceFactoryTest#testRegisterParserWithAlternativeBeginChar` (all marine-api victims, both tools, all conditions);
- wikidata `DirectoryManagerFactoryTest#createDirectoryManagerNoConstructor`;
- wildfly `WritableServiceBasedNamingStoreTestCase#testPermissions`.

Opus tests exercise the real behaviour (e.g. parse real sentences), so they need the shared state in its default form. gpt-4o's tests for the same methods mostly tested only the exception path.

**3. Some Opus tests are ID-flaky (NonDex), gpt-4o's were not.**

| | Files checked | OD victims (methods) | NonDex | NIO | Rerun | Polluters |
|---|---|---|---|---|---|---|
| ChatUniTest + Opus, the 53 | 36 rows, 257 methods | 19 (marine-api 16, wikidata 3) | 6 (eco-schema-catalog 6) | 1 (elastic-job GsonFactory) | 0 | 0 |
| Agent A + Opus, the 53 | 43 files, 330 methods | 14 (marine-api 12, wildfly 2) | 15 (eco-schema-catalog 10, commons-lang 3, fury 1, dubbo 1) | 1 (elastic-job GsonFactory) | 0 | 0 |
| ChatUniTest + gpt-4o, the 53 (main study) | 23 files pass alone | 0 | 0 | 0 | 0 | 3 of 18 |

**4. The victim sentence works.** Agent experiment: 10 focal methods (picked from Student 2's run on the 53 by the rule) x 3 runs x 4 conditions = 120 runs, all generated, $18.

| Condition | Prompt | Polluters | Victim runs (of 9: marine-api 6, wikidata 3) | Victim methods | NonDex | Rerun flaky | NIO |
|---|---|---|---|---|---|---|---|
| A | generate a test | 0 | 6 (marine-api 4, wikidata 2) | 28 | 33 (all marine-api)* | 12 (all marine-api)* | 1 (GsonFactory) |
| F | + read the existing tests first | 0 | 4 (marine-api) | 26 | 0 | 0 | 3 (GsonFactory) |
| FC | + restore shared state in @After | 0 | 3 (marine-api) | 14 | 0 | 0 | 0 |
| FCV | + don't assume shared state is clean | 0 | **0** | 0 | 0 | 0 | 0 |

FCV adds "don't assume shared state is in its default state; set up what the test needs in @Before". All victims fail after the same developer polluter in marine-api (`SentenceFactoryTest#testRegisterParserWithAlternativeBeginChar`) or wikidata. Not covered yet: dubbo `ChangeTelnetHandler` (rows 10-12, recheck package ready) and the wildfly victims (flagged by iDFlakies, not confirmed).

\* Not real flakiness: a broken run, confirmed by Student 2's logs. The 33 and the 12 are in the same 6 marine-api files (condition A, rows 22-27), and every failure in the logs is the test or project code not loading: `NoClassDefFoundError`/`ClassNotFoundException` for project classes (e.g. `SentenceFactory`), "cannot find symbol" when compiling, and "Truncated class file" (a class file read while it was still being written). No failure is an assertion. The logs show two Maven runs working in the same marine-api folder at the same time (the reruns of row 22 and row 25 overlap in time, and the test files of both rows are in the folder together), so one run was recompiling or cleaning the classes while the other was running tests. In F, FC and FCV the same files passed every rerun. To fix: `marine_recheck_package.zip` runs the checks again for these 6 files, alone, after a clean rebuild.

**5. The generated tests have the same flakiness type as the original flaky test.** Every flaky Opus test on the 53 matches the type of the developer flaky test its focal method came from:

| Flaky Opus tests | Projects | Original flaky test was |
|---|---|---|
| NonDex (ID): 6 ChatUniTest, 15 agent | eco-schema-catalog, commons-lang, fury, dubbo | ID, every one |
| OD victims: 19 ChatUniTest, 14 agent | marine-api, wikidata, wildfly | OD, every one |
| NIO: 1 + 1 | elastic-job GsonFactory | NIO |

The expansion's ID rows (39 modules, from ReproFlake ID tests, 2 per project) will show whether this holds beyond these few projects; their checks are item 1 below.

The ID cases come from ChatUniTest (which never sees the developer tests) and agent condition A (not told to read them), so they are not copied from the developer tests: the method itself depends on HashMap order, and a test that checks its result falls into the same trap the developer's test did. Caveat: in the agent experiment, condition A also had 33 NonDex-flagged methods in marine-api, whose original flaky tests are OD. These were a broken run (two Maven runs in the same folder at once), not ID flakiness (see the note under finding 4).

**6. Rows 54-182 (subset of 48 rows, 40 projects): fewer flaky tests, the same kinds of causes.** 10 of 369 methods (2.7%) vs 26 of 257 on the 53. The 3 ID cases (weblogic, typescript-generator) come from focal methods whose original flaky test was ID, as in finding 5. Mercury's original test is also ID, but its generated tests are flaky for a different reason: the test's setUp clears a shared map while a background task started by the constructor still fills it (a timing problem). Not directly comparable with the 53: the subset is the first 2 rows per project, and iDFlakies covered less.

**Open issues in these results:**
- dubbo `ChangeTelnetHandler` (agent rows 10-12) not checked yet: `dubbo_recheck_package.zip` ready.
- wildfly victims in the agent conditions: iDFlakies flagged them, od_confirm has no rows for them.
- condition A's 33 NonDex and 12 rerun flags in marine-api: a broken run, confirmed by the logs (note under finding 4); the checks of these 6 files run again with `marine_recheck_package.zip`.
- One focal method meets the rule in Student 2's own results but is not in the agent experiment yet: ormlite `RuntimeExceptionDao#callBatchTasks` (her row 49, a state-setter, missed when the list was made). The experiment's focal methods are picked from the agent's own results only.
- Student 1's focal step: 3 of 34 hand-checked focal methods were wrong; they are kept, and the accuracy is reported.

## What is left

| # | Who | Task | Can start when | API cost | Time |
|---|---|---|---|---|---|
| 1 | Student 1 | Checks on the remaining 43 rows of 54-182 (all ormlite; the other 48 are done), `rest_checks_package.zip` | now | $0 | several days (one project, one lane) |
| 2 | Student 2 | Dubbo recheck, agent rows 10-12 in all 4 conditions, `dubbo_recheck_package.zip`; then marine-api recheck, condition A rows 22-27, `marine_recheck_package.zip` | now | $0 | 2-4 days (1-2 each) |
| 3 | Student 2 | The missed ormlite focal method (`callBatchTasks`, her row 49) in A/F/FC/FCV (12 runs) + checks (package to build) | after #2 (same machine) | about $2 | 3-5 days |
| 4 | Student 1 | Non-flaky side: 61 modules x 5 focal methods: collect, focal step, ChatUniTest + Opus, checks, `nonflaky_expansion_package.zip` | after #1 (same machine), or now on another machine | $140-165 | about 4 weeks |
| 5 | Student 2 | Agent A on everything Student 1 covers: rows 54-182 (about 130) + the non-flaky focal methods (about 305), + checks (package to build) | rows 54-182: after #3 (same machine); non-flaky part: also after #4 has picked its focal methods | about $70 | 3-4 weeks |
| 6 | Student 2 | Agent A/F/FC/FCV on the new focal methods that meet the rule in the agent's own results (#5), 3 runs each, + checks (package to build) | after #5 (its results decide which focal methods qualify) | $27-45 | 2-3 weeks |
| 7 | Student 1 | ChatUniTest + Opus prompt experiment: default, cleanup, cleanup + victim sentence, 3 runs, on the experiment focal methods, + checks (package to build) | once #6's focal methods are chosen | $35-50 | 1-2 weeks |
| 8 | Student 2 | stress-ng (CPU/memory) on all pass-alone Claude test methods (both tools), `claude_tests_bundle.zip` | now for the finished runs, then after each later item | $0 | to ask (main study: 421 methods) |
| 9 | Student 1 | FlakeSync (TD) on all pass-alone Claude test methods (both tools), `claude_tests_bundle.zip` | now for the finished runs, then after each later item | $0 | to ask (main study: 510 methods) |

**Total still to spend: about $275-330.** Items 1-6 (everything except the ChatUniTest prompt experiment) are about $240-280; #5 is needed because the agent experiment's focal methods come from the agent's own results.

Time: Student 1's machine has the longest chain (1 then 4, about 6 weeks). Student 2's work can run at the same time on her machine. Items 8 and 9 can be run in batches as results arrive.

## Before the reviews (Dec 22): free tasks

Nothing that costs API money until the reviews are in; they may change what is worth running. Only one of these jobs per machine at a time: Maven jobs running side by side can slow each other down or make tests fail, and stress-ng needs the machine to itself.

| Who | Task | What it is | Package | Cost | Time |
|---|---|---|---|---|---|
| Student 1 | Finish the checks on rows 54-182 | Her checks on rows 54-182 covered 48 rows (at most 2 per project). The other 43 rows that pass alone, all ormlite, are not checked yet. Same checks as before, results in a separate folder, nothing redone | `rest_checks_package.zip` (ready) | $0 | several days |
| Student 1 | FlakeSync (TD) on the Claude tests | Her TD tool, as she ran it on the gpt-4o tests, on all 1915 Claude test methods that pass alone (her rows 1-53 and 54-182, Student 2's 53 and experiment) | `claude_tests_bundle.zip` (ready): the test files and a `tests.csv` saying where each goes, same format as her gpt-4o bundle | $0 | to ask |
| Student 1 | Get the non-flaky side started (only on a second machine) | The first, free step of the non-flaky package: for each of the 61 modules, download the project and run its own developer tests (`mvn test`), and keep the list of passing, non-flaky tests. No LLM. The paid focal step that uses this list waits until after the reviews | `nonflaky_expansion_package.zip` (ready), command `bash run.sh collect` | $0 | 2-3 days |
| Student 2 | Send the marine-api failure logs (done) | The logs of the failing reruns and NonDex runs of condition A, rows 22-27. They show a broken run (two Maven runs in the same folder at once), not flakiness | none: files from her machine, `checks/out_checks_A/lane*/rerun/rows/out_A_row_02[2-7]/rerun_logs/` and the NonDex logs | $0 | minutes |
| Student 2 | Dubbo recheck | The experiment's checks for dubbo `ChangeTelnetHandler` (rows 10-12) used the wrong dubbo jars; this runs them again with the right ones, in all 4 conditions | `dubbo_recheck_package.zip` (ready) | $0 | 1-2 days |
| Student 2 | Marine-api recheck (after the dubbo one) | The 33 NonDex / 12 rerun flags in condition A, rows 22-27, came from two Maven runs in the same folder at once. This runs the checks on these 6 files again, alone, after a clean rebuild | `marine_recheck_package.zip` (ready) | $0 | 1-2 days |
| Student 2 | stress-ng on the Claude tests | Her stress-ng check (CPU and memory load), as she ran it on the gpt-4o tests, on the same 1915 test methods | `claude_tests_bundle.zip` (ready) | $0 | to ask |

After the reviews: the non-flaky focal step and generation ($140-165), agent A on everything (about $70), `callBatchTasks` in the agent experiment (about $2), the new experiment focal methods ($27-45), the ChatUniTest prompt experiment ($35-50).

## Notes for the discussion

- **Non-flaky side, 5 instead of 15 focal methods per module.** With gpt-4o, cutting the 13 main modules from 15 to 5 would leave about 27 checked files and p about 0.06 instead of 0.006 (simulated on the gpt-4o data). For Opus the non-flaky side has 61 modules, so 5 per module gives about 305 focal methods and about 150 checked files, about twice gpt-4o's 78. 5 is also closer to the flaky side's 1-2 per module. Going to 15 later only adds rows.
- **The non-flaky side's groups stay apart** in all result files (main13 = the main study's 13 modules, exp41 = the expansion, new8 = modules where only Opus passes), so each can be reported on its own.
- **The main finding changes with the model:** gpt-4o's tests break other tests, Opus's tests get broken by other tests. The prompt conditions fix both: the cleanup sentence for polluters (gpt-4o), the victim sentence for victims (Opus).
- **Project diversity.** The flaky Opus tests so far come from about 7 projects (OD victims: marine-api, wikidata, wildfly; NonDex: mostly eco-schema-catalog, plus commons-lang, fury, dubbo; NIO: elastic-job GsonFactory). Both tools hit the same projects because they got the same focal methods: the risk is in that code (a singleton or static registry, a HashMap, or a project that already has a developer polluter). The 53 cover 21 projects (ormlite 8, elastic-job 7, camel 7, dubbo 5, wildfly 5, the rest 1-2).

| Expansion, by type | Sampled | After the focal step | Opus rows that pass alone |
|---|---|---|---|
| ID | 145, 2 per project, 90 projects | 75, from 55 projects | 39, from 39 modules |
| OD | 89 (ormlite 78, wildfly 11) | 80 | 45, all ormlite |
| NIO | 89, all quickcheck | 0 (both LLMs picked JUnit's `testResult`) | 0 |

  The ID part is diverse; OD and NIO are not, because ReproFlake's OD tests are mostly ormlite (86 of 125) and wildfly (21), and its NIO tests are all quickcheck. If reviewers ask, without new runs: report results per type and per project (how many projects have a flaky generated test), recount with at most 2 rows per project (ormlite capped), use a per-project stratified test (Cochran-Mantel-Haenszel) for flaky vs non-flaky, and name the dataset concentration as a threat to validity. With new runs: OD tests from IDoFT (about 60 projects; build work plus about $40).
