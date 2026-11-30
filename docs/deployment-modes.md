# ProofDocket — Development and Deployment Readiness

## Current posture

ProofDocket is in development. A publicly available, production-ready service or independently validated end-to-end deployment has not been established.

This public repository contains documentation only. It is not an installation package, live product, or operational security service.

## Intended development progression

1. **Controlled development and research:** review the existing implementation, establish build inputs and dependencies, and identify evidence gaps.
2. **Reproducible evaluation:** demonstrate narrowly scoped behavior using controlled fixtures, recorded test execution, and explicit verification results.
3. **Independent technical review:** evaluate implementation correctness, trust assumptions, failure behavior, and reproducibility.
4. **Deployment assessment:** consider suitable integration and operational arrangements only after the relevant core behavior and security requirements have been validated.

These are review stages, not statements of milestones already completed or authorization to execute restricted tests.

## Release boundary

No demonstration, development artifact, or AI-generated result should be treated as a production security guarantee. External program deadlines do not justify bypassing verification controls.

Kubernetes single-cluster, hub-and-spoke, and advanced runtime deployments belong to the earlier ChangeLock reserve vision, not to the current delivery commitment. See [scope boundary](cross-cluster-model.md).
