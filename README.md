# What Passing Tests Missed: Reviewing and Repairing AI-Written Code

This repository examines the effectiveness and limitations of AI-assisted code generation, review, and repair through 11 Python coding experiments conducted with GPT-6 Luna (`gpt-6-luna`) and GPT-6.1 Sol (`gpt-6.1-sol`).

In one experiment, both models implemented a concurrent job scheduler and passed all 18 original independent acceptance tests. Further investigation revealed two defects in Luna's implementation. Sol identified one during code review, and Luna subsequently repaired it. The second defect remained undetected by the reviewer and unresolved by the repair.

## Results

Experiment 018 evaluated the original scheduler implementations from experiment 015 and a targeted repair of Luna's implementation.

| Independent tests | Original Luna | Original Sol | Repaired Luna |
| --- | ---: | ---: | ---: |
| Original acceptance suite | 18/18 | 18/18 | 18/18 |
| Scheduling-race regression | 0/1 | 1/1 | 1/1 |
| Interruption handling | 0/2 | 2/2 | 0/2 |

Sol reviewed Luna's original implementation. The independently reproduced finding was then supplied to a fresh Luna session for repair.

The review session could not execute pytest. The repair session had both pytest and Ruff available.

Review and repair added approximately 68 seconds of agent execution time, a 74% increase over Luna's original implementation time. Setup, evaluation, and human effort are not included in this comparison.

See the [experimental results](results/018/phase23/final-report.json) and [methodology](METHODOLOGY.md) for detailed measurements.

## Scheduler defects

### Scheduling race

The scheduler's `run_due()` method selects a batch of jobs and executes their callbacks. Jobs inserted after the batch boundary must wait until the next invocation.

The [original implementation](snapshots/015/luna/problems/job_scheduler.py) reads the injected clock before capturing the insertion sequence that defines the batch boundary. If another thread inserts a job while the clock call is blocked, that job can incorrectly enter the current batch.

The [repair](results/018/phase23/repair.diff) captures the insertion sequence under a short lock before reading the clock. Jobs inserted after that boundary are excluded from the current batch.

### Interruption handling

The original implementation reserves all selected jobs before executing their callbacks. If a callback raises `KeyboardInterrupt` or `SystemExit`, the execution loop terminates, leaving unexecuted jobs in the reserved state.

Subsequent invocations select only pending jobs, so the remaining jobs are stranded.

Neither the review nor the repair addressed this defect. Both interruption tests expose the same underlying cleanup problem and supplement the original acceptance requirements.

## Engineering implications

The observed benefit of additional review was limited to one defect, with approximately 74% more agent execution time. Whether this overhead is justified depends on the complexity and risk of the implementation.

Independent behavioral tests remain necessary to verify review findings, validate repairs, and expose defects outside the original test coverage.

## Reproducing the results

Install [uv](https://docs.astral.sh/uv/) and run the following commands from the repository root:

```sh
uv run --locked python tools/check_publication.py
uv run --locked python tools/evaluate.py --experiment 018
```

The project requires Python 3.14 or later. Validation was performed with Python 3.14.7 on macOS; other environments remain unverified. No AI credentials or model calls are required.

The evaluator verifies input hashes, runs tests against temporary copies of the implementations, and checks the expected test identities and counts. Results are written to `validation/` in JSON and JUnit XML formats, accompanied by a summary.

An exit code of zero indicates that the observed outcomes match the expected results, including documented test failures. It does not indicate that every implementation passed every test.

The evaluator also expects inherited repository-wide Ruff I001 failures in `problems/order_processor.py` for experiments 014–018.

Run the integrity checker before generating evaluation reports because additional files affect the publication inventory.

To evaluate all experiments, test the evaluator itself, and reproduce the separate pair-counting scaling assessment:

```sh
uv run --locked python tools/evaluate.py
uv run --locked python -B tools/test_evaluate.py
uv run --locked python tools/assess_scaling_014.py
```

## Repository contents

| Directory | Contents |
| --- | --- |
| [experiments/](experiments/) | Original task inputs, where available |
| [fixtures/](fixtures/) | Starting implementations |
| [snapshots/](snapshots/) | Starting baselines, agent-generated implementations, and tests |
| [acceptance/](acceptance/) | Independent acceptance tests |
| [results/](results/) | Recorded experimental outcomes |
| [tools/](tools/) | Evaluation and integrity tools |
| [validation/](validation/) | Validation reports |
| [provenance/](provenance/) | Source history and publication records |

The scheduler case includes the [independent race regression](results/018/phase23/test_r1.py), [interruption tests](acceptance/test_015_interrupt.py), and [repaired implementation](snapshots/018/repaired-luna/problems/job_scheduler.py).

## Limitations

The experiments consist of individual runs rather than repeated statistical trials. Experimental controls and test coverage evolved throughout the study.

Independent acceptance suites for experiments 008–010 are unavailable. Historical timing and token measurements have limited publicly available primary evidence.

Original execution records for experiments 008–011 are unavailable, preventing independent authentication of their model attribution.

Subsequent validation strengthened acceptance tests for experiments 011, 013, and 016 and introduced additional evaluator safeguards. These changes do not replace the original recorded outcomes. See the [validation corrections](provenance/AUDIT_CORRECTIONS.md) for details.

The results describe the evaluated implementations and should not be interpreted as a general ranking of AI models.

## License and authorship

This project was developed with AI assistance, including agent-generated implementations and tests.

The repository is distributed under the [MIT License](LICENSE), subject to the documented [license scope](LICENSE_SCOPE.md). Additional information is available in the [publication provenance](provenance/PUBLICATION.md) and [authorship records](provenance/RIGHTS_REVIEW.md).
