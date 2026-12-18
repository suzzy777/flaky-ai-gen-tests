# Claude (Opus 5.5) experiments: status and plan (2026-12-17)

Two students run the Claude version of the study:
- **Hana:** ChatUniTest with Claude Opus instead of gpt-4o (the main study's generator).
- **Devanshi:** mini-swe-agent with Claude Opus (the agent used in the prompt-condition experiments).

All checks are the main study's: replay, iDFlakies 20 rounds + od_confirm + od_recheck (OD), NonDex 100 (ID), NIO 100, 100 reruns. stress-ng (CPU/memory) and FlakeSync (TD) were run in the gpt-4o study but **not yet on any Claude tests**.

## What has been done

| Who | What | Result |
|---|---|---|
| Hana | Focal step again, with gpt-4o + Claude (both must agree) | main set 67 of 144 (the same 53 as before, same focal methods, + 14 new); expansion 155 of 323 (115 distinct focal methods). Hand check: 31 of 34 right |
| Hana | ChatUniTest + Opus on the 53, generation + checks | 39 generated, 36 pass alone (257 methods), checks done. $21 |
| Hana | ChatUniTest + Opus on rows 54-182 (14 new main-set + expansion), generation | 102 generated, 91 pass alone (608 methods). About $40. Checks not run yet |
| Devanshi | Agent A on the 53, generation + checks | 53 generated, 330 methods in 43 files, checks done. About $9 |
| Devanshi | Agent A/F/FC/FCV on 10 focal methods (picked from her 53 by the rule), 3 runs each, generation + checks | 120 generated, checks done except dubbo ChangeTelnetHandler (rows 10-12, wrong jars in the checks). $18 |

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

**4. The victim sentence works.** Agent conditions, victim runs out of 9 (marine-api 6, wikidata 3):

| A | F | FC | FCV |
|---|---|---|---|
| 6 | 4 | 3 | **0** |

FCV adds "don't assume shared state is in its default state; set up what the test needs in @Before".

**Open issues in these results:**
- dubbo `ChangeTelnetHandler` (agent rows 10-12) not checked yet: fix package ready.
- wildfly victims in the agent conditions: iDFlakies flagged them, od_confirm has no rows for them.
- 3 ormlite focal methods meet the rule but are not in the agent experiment yet (one from Devanshi's own results was missed when the list was made).
- Hana's focal step: 3 of 34 hand-checked focal methods were wrong; they are kept, and the accuracy is reported.

## What is left

| # | Who | Task | Can start when | API cost | Time |
|---|---|---|---|---|---|
| 1 | Hana | Checks on rows 54-182 (91 rows) | now | $0 | 8-10 days |
| 2 | Devanshi | Dubbo recheck, agent rows 10-12 in all 4 conditions (package ready) | now | $0 | 1-2 days |
| 3 | Devanshi | 3 ormlite focal methods in A/F/FC/FCV (36 runs) + checks | after #2 (same machine) | about $5 | 3-5 days |
| 4 | Hana | Non-flaky side: 61 modules x 5 focal methods (package ready): collect, focal step, ChatUniTest + Opus, checks | after #1 (same machine), or now on another machine | $140-165 | about 4 weeks |
| 5 | Devanshi | Agent A on everything Hana covers: rows 54-182 (about 130) + the non-flaky focal methods (about 305), + checks | rows 54-182: after #3 (same machine); non-flaky part: also after #4 has picked its focal methods | about $70 | 3-4 weeks |
| 6 | Devanshi | Agent A/F/FC/FCV on the new focal methods that meet the rule (from 1, 4 and 5), 3 runs each, + checks | after #1, #4 and #5 (they decide which focal methods qualify) | $27-45 | 2-3 weeks |
| 7 | Hana | ChatUniTest + Opus prompt experiment: default, cleanup, cleanup + victim sentence, 3 runs, on the experiment focal methods, + checks | once #6's focal methods are chosen | $35-50 | 1-2 weeks |
| 8 | Devanshi | stress-ng (CPU/memory) on all pass-alone Claude test methods (both tools) | now for the finished runs, then after each later item | $0 | to ask (main study: 421 methods) |
| 9 | Hana | FlakeSync (TD) on all pass-alone Claude test methods (both tools) | now for the finished runs, then after each later item | $0 | to ask (main study: 510 methods) |

**Total still to spend: about $280-335.** Items 1-4 and 6 (the core) are about $175-215.

Time: Hana's machine has the longest chain (1 then 4, about 6 weeks). Devanshi's work can run at the same time on her machine. Items 8 and 9 can be run in batches as results arrive.

## Notes for the discussion

- **Non-flaky side, 5 instead of 15 focal methods per module.** With gpt-4o, cutting the 13 main modules from 15 to 5 would leave about 27 checked files and p about 0.06 instead of 0.006 (simulated on the gpt-4o data). For Opus the non-flaky side has 61 modules, so 5 per module gives about 305 focal methods and about 150 checked files, about twice gpt-4o's 78. 5 is also closer to the flaky side's 1-2 per module. Going to 15 later only adds rows.
- **The non-flaky side's groups stay apart** in all result files (main13 = the main study's 13 modules, exp41 = the expansion, new8 = modules where only Opus passes), so each can be reported on its own.
- **The main finding changes with the model:** gpt-4o's tests break other tests, Opus's tests get broken by other tests. The prompt conditions fix both: the cleanup sentence for polluters (gpt-4o), the victim sentence for victims (Opus).
