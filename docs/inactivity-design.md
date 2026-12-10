# Weekend Practice fork: preserve the exercise baseline and clarify learner use

Review date: 2026-12-10 (UTC)

<!-- factory-inactive-repo-design:v1 -->

## What the repository does

The [README](https://github.com/TomYang1993/weekend_work/blob/eb95bf7c74b5dbc8ae2c61f7946212fcd600e838/README.md) presents short Ruby algorithm and object-oriented programming exercises. Four source files contain learner stubs and inline driver examples, not a finished application.

## Current state and inactivity

- Latest default-branch commit and last development commit: [eb95bf7, “reorganized file structure”](https://github.com/TomYang1993/weekend_work/commit/eb95bf7c74b5dbc8ae2c61f7946212fcd600e838), 2016-01-14 02:54:56 UTC. It moves exercises into `algo/` and `oop/` and adjusts the README.
- Inactivity: **3,983 full days**. `master` is the only branch. Commit dates, rather than repository metadata dates, establish inactivity. No workflow-generated design commits were found to exclude.
- Owned fork of [acltc/weekend_work](https://github.com/acltc/weekend_work). Its [default-branch comparison](https://github.com/TomYang1993/weekend_work/compare/acltc:master...TomYang1993:master) is identical: 0 ahead, 0 behind at review time.
- Empty algorithm methods and absent `Person`/`Rectangle` classes are consistent with the stated teaching purpose. They are not evidence of a broken finished product. A complete exercise starter is a stronger hypothesis than abandoned product development; the owner's intended use remains unknown.

## Outstanding work, CI, and dependency signals

- Open issues: 0 visible, with issues disabled. Open PRs: 0. No published GitHub releases were returned. No unresolved local issue/PR items were available to rank.
- Default-branch Actions runs: 0; head check runs: 0; commit statuses: 0. No CI configuration was found. Console driver examples exist, but no tests were run and no pass claim is made.
- No dependency manifest, lockfile, Dependabot/Renovate configuration, or dependency-maintenance PR was found. These small Ruby files do not establish any third-party runtime dependency. Ruby compatibility has not been tested; there is no verified vulnerability or dependency-upgrade claim.
- No separate roadmap or fork-specific design document was found in the source tree. The upstream comparison does not prove whether the owner uses this fork privately for learning.

## Recommended direction

Prefer **maintain-as-is with a small documentation clarification**. Preserve the unsolved baseline and describe how learners should use it. Do not fill stubs, copy solutions into the starter, add a framework, or archive it solely because it is old.

Alternative: revive as a personal practice collection if the owner wants to solve or extend it; establish a clear separation between starter material and solutions first.

## Proposed next steps and design

### Now: make the exercise contract explicit (1 hour)

1. Confirm whether this fork is a teaching reference or a personal solution workspace.
2. Propose an index for all four exercise files, explain that incomplete methods/classes are intentional, and retain upstream attribution.
3. Document the existing sample expectations without treating them as complete specifications: longest word returns `longest`; reversal maps `abcde` to `edcba` without Ruby's built-in reverse; `Person` exposes names and `full_name`; `Rectangle` exposes dimensions and area.

Acceptance: each exercise is discoverable and a learner can tell intentional blanks from setup failures. Existing exercises and drivers remain unchanged.

### Next: only if renewed practice is desired (2–4 hours for a separate proposal)

1. Decide the unanswered contracts: punctuation and ties for longest word, empty strings, Unicode reversal, and invalid rectangle dimensions.
2. Design optional checks that report failure with a nonzero exit status, without replacing the original learner-facing examples.
3. Choose an owner-approved location for solutions separate from the starter baseline; do not publish answers by default.

Acceptance: proposed cases distinguish sample behavior from new policy choices and do not leak solutions. Risks are turning deliberate blanks into supposed bugs, overspecifying exercises, and diverging from the upstream curriculum without intent.

### Optional

Add more exercises only after choosing a learning goal. A package manager or CI service is unnecessary unless the owner wants a reproducible teaching harness. Consider archive only as an explicit ownership decision, not an inactivity response.

## Owner decisions and evidence

- Preserve the starter unchanged, or use this fork for personal completed solutions?
- Should future checks stay lightweight Ruby scripts or use a test framework?
- Which edge cases should remain open-ended teaching questions?

Evidence: [source tree](https://github.com/TomYang1993/weekend_work/tree/eb95bf7c74b5dbc8ae2c61f7946212fcd600e838), [longest-word stub](https://github.com/TomYang1993/weekend_work/blob/eb95bf7c74b5dbc8ae2c61f7946212fcd600e838/algo/find_longest_word.rb), [reversal stub](https://github.com/TomYang1993/weekend_work/blob/eb95bf7c74b5dbc8ae2c61f7946212fcd600e838/algo/reverse_a_string.rb), [Person exercise](https://github.com/TomYang1993/weekend_work/blob/eb95bf7c74b5dbc8ae2c61f7946212fcd600e838/oop/person.rb), [Rectangle exercise](https://github.com/TomYang1993/weekend_work/blob/eb95bf7c74b5dbc8ae2c61f7946212fcd600e838/oop/rectangle.rb), [PR feed](https://github.com/TomYang1993/weekend_work/pulls), and [Actions](https://github.com/TomYang1993/weekend_work/actions). Counts and comparisons are review-time snapshots.

This proposal is design/documentation only, with no implementation changes. Repository code, package installation, builds, and tests were not executed. This is not a security audit.
