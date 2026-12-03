# Methodology and limitations

## Experimental design

Experiments 008–018 document individual observations rather than a statistically controlled comparison of AI models.

Experiments 012–017 compared GPT-6 Luna (`gpt-6-luna`) and GPT-6.1 Sol (`gpt-6.1-sol`), both at medium reasoning effort, in fresh Codex CLI sessions. Each pair started from the same commit. Luna always ran first. Execution order was neither randomized nor counterbalanced, and the effects of machine load, warming, and other order-dependent factors were not measured.

Tasks specified which files agents could modify and required agents to write tests. Because each agent produced different test coverage, repository test counts are not directly comparable measures of implementation quality. Independent acceptance tests were maintained separately.

Instructions and information-access controls evolved throughout the experiments. Earlier experiments did not establish a complete information-access boundary. Only one run per model and task was preserved.

Original prompts and structured measurements for experiments 008–011 were unavailable. Source snapshots were reconstructed from existing commits without inferring missing timings or outcomes. The recovered acceptance suite for experiment 011 supports fresh evaluation but does not establish the historical outcome.

Both candidates in experiment 010 started from Luna's implementation of experiment 009. Reports for experiments 012–014 incorrectly identify some permitted implementation changes as unexpected. These records have been preserved without correction.

The historical task files in `experiments/` contain the inputs supplied to the models. Behavioral fixtures and independent tests are stored separately.

## Experiment 018: Code review and repair

Sol reviewed a copy of Luna's original scheduler from experiment 015, without access to its version history, against the original task requirements. The reviewer did not modify the implementation.

Sol reported one defect, designated R1, which independent testing reproduced in all 20 trials. Only this verified finding was supplied to a fresh Luna session for repair. No further repair was attempted using feedback from independent acceptance tests, supplementary interruption tests, or final evaluation.

Information-access checks supported the intended separation of implementations, prior results, and independent tests. These checks establish the observed controls but do not demonstrate complete isolation.

The reviewer did not execute pytest. The repair session had both pytest and Ruff available. This difference should be considered when interpreting the review results.

The repaired implementation was frozen before independent evaluation. The three implementations evaluated were original Luna, original Sol, and repaired Luna. Acceptance, interruption, and R1 results were recorded separately.

The original experiment also compared scheduler test suites across implementations. These results are preserved in the final comparison. The portable evaluator runs repository tests, supported independent tests, and both scoped and repository-wide lint checks, but does not reproduce every historical cross-suite comparison.

The repair captures the insertion cutoff before reading the injected clock. It adds one short lock acquisition, preserves the public API and scan/sort complexity, and retains the 18 original scheduler tests while adding one regression test.

Both interruption tests still fail in the repaired implementation. Sol's review did not identify the underlying cleanup defect.

Luna's added regression test is incompatible with Sol's design, which holds the lock while reading the clock. The independent R1 regression test accommodates both locking designs.

No additional behavioral regressions were observed in the evaluated test suites. This does not establish correctness beyond the tested behavior.

## Execution time and token usage

| Stage | Agent execution (s) | Input tokens | Cached input tokens | Output tokens |
| --- | ---: | ---: | ---: | ---: |
| Original Luna implementation | 92.66 | 205,862 | 188,416 | 4,271 |
| Sol review | 40.02 | 89,340 | 73,856 | 1,466 |
| Luna repair | 28.41 | 83,016 | 76,160 | 1,076 |
| Total | 161.09 | 378,218 | 338,432 | 6,813 |

Compared with Luna's original implementation, review and repair added 68.43 seconds of agent execution time (73.85%), 172,356 input tokens, and 2,542 output tokens.

Cached input tokens are included in the input totals. Reasoning tokens are included in the output totals.

Sol's original implementation took 122.98 seconds. This is a separate comparison and is not included in the combined implementation, review, and repair measurements.

Agent execution time represents only part of the engineering effort. Additional measured activities included:

| Activity | Time (s) |
| --- | ---: |
| Review preparation | 485.39 |
| Repair preparation | 13.98 |
| Finding verification | 36.06 |
| Independent evaluation | 8.54 |
| Evaluator infrastructure preparation after freezing the repaired implementation | 44.34 |

Experimental setup took at least 499.37 seconds. Finding verification and independent evaluation took another 44.60 seconds combined.

These measurements exclude some infrastructure development, initial inspection, and idle time between stages. They do not represent model execution time or measured human labor.

Historical orchestration effort, active human effort, and orchestrator token usage were not measured. Applicable billing rates were unavailable, so no monetary cost comparison is made.

The [effort record](results/018/phase23/cumulative-effort.json) preserves the original measurements and identifies unavailable data.

## Reproduction and known failures

The evaluator:

- Verifies published input hashes and expected test identities and counts.
- Runs tests against temporary copies of the implementations.
- Validates implementation import locations.
- Disables automatic loading of third-party pytest plugins.
- Checks that source snapshots remain unchanged during evaluation.

No AI credentials or access to the original repositories are required.

Validation was performed with Python 3.14.7 on macOS, using pytest 9.1.1 and Ruff 0.16.8. The project permits Python 3.14 or later, but other configurations remain unverified.

All 23 evaluation entries produced their documented outcomes: 20 entries for experiments 008–017 and three for experiment 018. Because experiment 018 reuses the two original implementations from experiment 015, these entries represent 21 distinct implementation snapshots. Expected failures include:

- Interruption tests for original and repaired Luna.
- The R1 regression test for original Luna.
- Inherited repository-wide Ruff `I001` failures in `order_processor.py` for experiments 014–018.

Experiment 011 passes its recovered 16-case acceptance suite in fresh evaluation. This does not establish its historical outcome. Independent acceptance suites for experiments 008–010 are unavailable.

Baseline snapshots document the starting implementations and are not counted as additional implemented candidates.

The published test suites omit identified example cases for which distribution permission was not established. Historical test counts remain associated with their original test sets.

The historical interruption and R1 test suites remain unchanged. Subsequent acceptance-test corrections and their baselines are documented in [audit corrections](provenance/AUDIT_CORRECTIONS.md).

Concurrent tests use bounded waits and may behave differently on slower machines.

The evaluator does not measure experiment 014 performance, execute AI agents, or reconstruct missing independent test suites.

The supplementary tests are now publicly available. Future blinded experiments would require a new experimental design.

## Experimental records and provenance

Reports in `results/012–017` preserve the recorded measurements from those experiments.

Experiment 018 includes both review-stage measurements and measurements for the complete implementation, review, and repair sequence. The final comparison is documented in:

- [Experimental results](results/018/phase23/final-report.json)
- [Execution time and token usage](results/018/phase23/cumulative-effort.json)

Published records normalize machine-specific paths, annotate agent self-reports, and omit incidental execution records. Hashes of original sources and published derivatives are recorded in the [provenance manifest](provenance/manifest.json).

Integrity checks verify file and link consistency and scan for selected privacy-related patterns. They do not establish editorial quality, comprehensive privacy protection, legal clearance, or correctness beyond the executed tests.
