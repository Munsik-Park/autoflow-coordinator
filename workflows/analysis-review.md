# analysis-review: AutoFlow for analysis and review only

## Goal

With AutoFlow analysis, find how to resolve the problem the issue raises, and implement and open the PR outside AutoFlow. The final review is done with AutoFlow, up to a PR that meets the quality goal. Two analyses come before the implementation, both in the Analysis step: one settles whether the problem the issue raises holds and what causes it; the other finds how to resolve the problem the first settled, or the problem the issue's criteria state when the first does not run.

## Groups and sessions

Each step is a new session.

| Step | How | Goal of the step |
|---|---|---|
| Analysis | The AutoFlow criterion review group, the criterion decision and the analysis group. criterion-decision decides every point the criterion review leaves in one run, in a new session | Settle whether the problem the issue raises holds and what causes it; decide each change to a criterion's content and each item the criterion review left undecided; find how to resolve the problem the issue raises, starting from the settled account of whether the problem holds and what causes it, or from the issue's criteria; and set the criteria to apply |
| Implementation and PR | A work session outside AutoFlow | Make a PR that meets the criteria, with the analysis result as input |
| Review | AutoFlow review | Review the PR |

## Default quality goal

The default quality goal covers every finding of the evaluations and the review. Implementation outside AutoFlow relies on the analysis report, and no AutoFlow evaluation runs on that implementation before the review, so a finding against the report is weighed with its carrying into the implementation.

## Final result

The PR, the verdict and findings condensed from the review report and posted on the PR.

## What to look for in the workspace's `coordination.md`

Repository structure, PR rules, the repository's quality goal.
