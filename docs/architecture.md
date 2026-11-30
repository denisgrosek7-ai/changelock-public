# ProofDocket — Conceptual Architecture

This document describes design intent, not a verified as-built architecture. Private implementation details are intentionally omitted.

## Conceptual evidence relationships

ProofDocket aims to connect the following elements within an explicitly bounded verification context:

- authority and applicable policy;
- identity of the intended action;
- evidence associated with execution and its outcome;
- verification results, supporting evidence, and known limitations.

An independent reviewer should be able to assess whether the relationships are supported, including when evidence is incomplete or contradictory.

## Separation of responsibilities

The proposed architecture distinguishes:

1. **Evidence sources:** existing enterprise systems, workflow components, or other authorized sources that provide evidence.
2. **Proof and verification core:** the narrow, application-independent logic intended to evaluate supported evidence relationships.
3. **Review and replay:** mechanisms intended to let a reviewer reproduce verification decisions where sufficient evidence is available.
4. **Application integrations:** future adapters and product-layer functionality, developed separately from the core.

A source's assertion is not automatically proof of its truth. The reliability and coverage of evidence sources, the trust assumptions, and the limits of each verification claim must be explicit.

## Engineering priorities

- Reproducible builds and tests.
- Traceability from requirements to implementation and evidence.
- Clear separation of proposed behavior, static review, executed tests, and accepted results.
- Independent verification of claims rather than reliance on AI-generated descriptions.

The architecture and implementation require experienced human review. No claim of completed end-to-end validation is made in this public document.
