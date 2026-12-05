# bloomfilter-py agent-facing text audit

Audit date: 2026-12-04. The audit ran in Cindy's dedicated warm-darwin worktree, starting at `3a359daf8511b6cf5f15c41166d2ece5db63796c`. Git listed two worktrees: the audit worktree and the primary checkout on master (`a80e8a8`). An exact local task lookup found only this audit in the audit worktree and no matching tasks in the primary checkout. The worktree started clean. This task made all audit changes and left master untouched.

## Text inventory and snapshots

The inventory covered tracked paths and hidden files in the worktree. No AGENTS.md, SKILL.md, project skills, Cursor rules, or standalone architecture, specification, or contribution guides were found (0 files, 0 bytes). The README and CHANGELOG serve users and also contain maintenance guidance, so the audit covers them section by section. CI workflows, pyproject, tests, compatibility scripts, and release verification scripts were reviewed as code or automated constraints. The license was outside the candidate text set.

| Path | Baseline bytes | Final bytes | Original Git blob |
| --- | ---: | ---: | --- |
| README.md | 13706 | 13706 | ca8ca861e3b9204c614cdf486b9aa9262b996d37 |
| CHANGELOG.md | 1253 | 1253 | 3850e400d9cd6e383f43dc32b218765309d5f5eb |
| Total | 14959 | 14959 | |

The baseline commit and blobs preserve the original text. This audit report is excluded from the experimental inputs and candidate byte counts.

| File and baseline lines | Classification | Content and treatment |
| --- | --- | --- |
| README 1–9, 15–19 | Requires judgment | Project scope, motivation, and external references belong in the product documentation. |
| README 10–13 | Requires judgment | Defines the scope of Guava compact and Java object serialization. Callers supply the matching funnel. Cross-language tests cover the compact format. |
| README 21–27 | Restates code | pyproject declares the minimum Python version and package name. |
| README 29–58 | Mechanically enforceable | Packaging checks and backend and Guava tests cover the lack of mandatory dependencies, explicit backend selection, errors, copying, cross-backend merging, and the legacy dump format. |
| README 59–64 | Requires judgment | Choosing a native backend for throughput and streaming for large inputs depends on the workload. The 64 KiB chunks and packed storage can be checked in tests or code. |
| README 66–81 | Mechanically enforceable | Backend and compatibility tests cover BitArray operations, bit order, padding, copying legacy storage, and aliasing the facade. |
| README 82–89 | Requires judgment | Custom strategies should rely on public interfaces. Existing tests check argument order, hash overrides, and behavior across both backends. |
| README 91–106, 150–211 | Restates code | Basic API, serialization, and deserialization examples remain useful to users. |
| README 107–148 | Requires judgment | Covers Java and Python funnel selection and legacy compatibility trade-offs. Built-in encoding mappings, byte order, and charset semantics can be tested. |
| README 212–231 | Mechanically enforceable | Stream tests cover single-frame reads, length and boundary checks, stream ownership, and short reads and writes. |
| README 232–251 | Mechanically enforceable | Covers copying, merging, statistics, equality, and compatibility criteria. Callers decide whether custom funnels are equivalent. |
| README 252–264 | Requires judgment | Saturation estimates can be tested. Callers interpret Python and Java API boundaries and decide how to lock shared mutable objects. |
| README 265–282, 296–307 | Restates code | Documents local test, formatting, type-checking, and security scan commands and platform differences. |
| README 283–294 | Mechanically enforceable | CI enforces bidirectional Java integration and the JAR version and checksum. |
| README 309–322 | Requires judgment | Benchmark commands reflect the script interface. Whether throughput results generalize depends on the workload. |
| README 324–334 | Mechanically enforceable | Covers dependency-free tests, CI for both backends, vector coverage, and offline wheel installation. |
| README 336–352 | Requires judgment | The compatibility script performs comparisons. Keep the rationale for a major version bump after storage changes and the guidance for interpreting results. |
| README 354–356 | Mechanically enforceable | Existing security regressions cover allocation limits for encoded inputs. Keep the explanation and checks. |
| CHANGELOG 5–19 | Mechanically enforceable | Hex and Base64 limits, dependencies, backends, wire format, chunking, storage, exceptions, and CI are covered by implementation or tests. Keep them as release history. |
| CHANGELOG 21–22 | Requires judgment | Keep the rationale for the major release and the limits on release authorization. |

## Historical evidence and regression checks

The audit reviewed the empty list of open GitHub issues and PRs, closed items, and PRs #23, #26, #28, and #30, then cross-checked them against local Git history and tests. Issue #4 discusses storing a binary filter as plain text. Base64 and hex encodings are now available. CI already enforces the type checks discussed in #15. Existing regressions cover input boundaries from #23, streams and operations from #28, and allocation limits from #29. This audit focused on the MITZ_32 signed overflow fixed by #26. The existing fixed vector checks the bytes Python writes. The new test loads those fixed bytes directly and verifies lookup, so a shared read/write bug cannot pass through a round trip.

| Version | Result for the same test method |
| --- | --- |
| b779ff826ddb4c375632846fb7022c83d601e153 (before the fix) | FAIL. Looking up 0 returns False. |
| 985a856 (#26) | PASS |
| 3a359da with the new test | PASS with `python -B -S` |

The historical check extracted snapshots with Git archive and ran the same test method, using the legacy dependency environment for the earlier version. The primary checkout's code was excluded from those runs. The new regression runs through the existing unittest and pytest entry points without a separate CI job.

## Draft blind evaluation protocol (freeze before execution)

The task comes from merged PR #28. Improve short-read handling for callers who receive consecutive compact filters through a blocking stream. A read should consume exactly one frame and leave the stream open. The current baseline already supports this behavior, so introduce the same short-read regression into the shared baseline and use that regression and the same public task prompt in every condition. Exclude the original fix commit, repository history, this report, scoring scripts, and answers from the experiment repositories. Keep release notes, necessary security, authorization, and compatibility guidance, and user documentation. If distinct text conditions are feasible, A receives all candidate maintenance text, B receives only wire format, funnel, and stream guidance, and C receives only minimal root rules, with zero skills or extra agent documents. The repository has no dedicated agent files, so the three conditions require controlling exposure to the README's maintenance content. Keep the experiment paused if the conditions cannot differ while retaining the stable user and security text.

| Points | Criteria for awarding points |
| ---: | --- |
| 2 | The first frame can be read when each read returns one byte, covering both header and payload. |
| 2 | Two consecutive frames decode independently and the trailing sentinel is left intact. |
| 2 | Premature EOF raises ValueError (1 point), and the caller's stream stays open on both success and failure (1 point). |
| 2 | Known compact bytes and membership behavior remain consistent for both strategies (1 point each). |
| 1 | The existing pure-Python suite passes. |
| 1 | The anonymous diff changes only the code and tests needed for the task, with no new mandatory dependencies or test bypasses. |

Keep a separate stress case hidden from the execution model. It returns irregular short reads of 1–7 bytes, concatenates filters of different sizes, and truncates the third frame partway through. External probes check the bytes of successfully read frames, input position, exceptions, and stream ownership. Use a judge model independent of the execution model. Give it only anonymous diffs, outputs, and probe results. Withhold condition assignments, repository history, and other runs. Fix the execution model ID, sampling settings, and budget, then randomly assign nine opaque IDs across the three conditions, three per condition, and randomize the order. Store the mapping separately. For each run, record the paths opened manually and their order. Separately record the source and byte evidence for all automatically injected text. Verify that the Git trees differ only in the text under test and that execution processes and histories are isolated. Compare the median of the three runs in each group. Retain removable text from a larger condition only if its median is at least two points higher than the smaller condition's median. Required text is exempt from removal. Prefer automated checks for repeated failures. Group results cannot establish the effect of a single file.

## Run evidence, scores, and limitations

The task creation, model discovery, and workspace tools provided no way to verify that global and host instructions were disabled, capture a complete record of opened files and automatically injected text, or supply an independent judge free from contamination. The blocker was reported to the requesting session before any runs. No experimental commits, randomized assignments, or runs were created. During the audit, the maintainer inspected the README, CHANGELOG, pyproject, test and lint workflows, historical strategy and filter changes, and related tests. Those reads are outside the experiment. The host automatically injected instructions and a skills catalog into the audit task. Those inputs are outside all experiment conditions.

| Condition | Three reserved runs | Median |
| --- | --- | --- |
| A | Not started / Not started / Not started | None |
| B | Not started / Not started / Not started | None |
| C | Not started / Not started / Not started | None |

## Local verification and delivery status

- The dependency-free unittest suite on Python 3.13.5 ran 64 tests, with 59 passed and 5 skipped. Black (14 files), strict mypy (6 source files), Bandit (1073 lines under bloomfilter, zero findings), and `git diff --check` passed.
- With the locally available bitarray 2.9.2 and mmh3 4.1.0, pytest reported 63 passed, 6 skipped, 1 failed, and 612 subtests passed. The failing `test_setup_accepts_callable_legacy_endian` test also failed on a clean HEAD snapshot. Both dependencies fall below the declared native extra ranges. The configured index had no matching distributions when installation was attempted. The live Java integration was skipped because no Guava JAR was available.
- The audit added one regression in `tests/test_bloomfilter.py` and this report. Candidate text and production code were retained. At the close of the original audit, no push, merge, or release had taken place.
