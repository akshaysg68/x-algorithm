# Review Policies

## Pipeline stage contract changes
- **Paths**: `candidate-pipeline/**`, `home-mixer/candidate_pipeline/**`
- **Severity**: high
- **Reason**: Small contract or assembly changes can silently alter candidate ordering, stage execution, and scoring semantics in ways tests may not fully cover, so humans must verify end-to-end behavior.

## Home mixer component wiring and registration
- **Paths**: `home-mixer/sources/**`, `home-mixer/filters/**`, `home-mixer/scorers/**`, `home-mixer/selectors/**`, `home-mixer/side_effects/**`, `home-mixer/candidate_hydrators/**`
- **Severity**: high
- **Reason**: AI-generated component additions can compile yet remain unused if registry and pipeline wiring are incomplete, causing silent recommendation behavior gaps.

## Grox task and plan execution flow
- **Paths**: `grox/tasks/**`, `grox/plans/**`
- **Severity**: high
- **Reason**: Changes to task wrappers or dependency maps can introduce retry, skip, or scheduling regressions that are hard to catch statically and require human workflow validation.

## Service bootstrap and runtime config
- **Paths**: `home-mixer/main.rs`, `home-mixer/server.rs`
- **Severity**: medium
- **Reason**: Startup and dependency-injection changes can alter runtime feature flags, client wiring, and environment handling with production impact not obvious from unit checks.

## Instructions
- Require human judgment when a PR changes how Hydrator or Scorer outputs align to input candidates, even if length checks still pass, because subtle ordering shifts can change ranking behavior.
- Require human review when component files are added or moved to confirm the corresponding module registry and pipeline assembly changes reflect the intended production wiring.
- Require human review when logic moves candidate removal behavior between Filter and Hydrator or Scorer stages to validate the intended semantics and observability tradeoffs.
- Require human review when task execution paths bypass shared Task.exec behavior to decide whether any deviation from standard retry, metrics, or skip handling is acceptable.
- Require human review for non-trivial TASK_DEPENDENCIES rewrites to confirm the new execution ordering and failure behavior are operationally safe.
