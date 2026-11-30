# ProofDocket — Security and Evidence Model

ProofDocket is intended to support bounded, independently reviewable evidence claims. Its security properties have not yet been independently established. This document describes the principles guiding development.

## Design principles

- **Explicit authority:** authorization and applicable policy must be distinguishable from execution and its outcome.
- **Evidence binding:** claims about an action should be linked to the corresponding evidence rather than inferred from unrelated records.
- **Integrity and provenance:** evidence should be tamper-evident within defined assumptions. Integrity alone does not establish completeness, truth, or correct execution.
- **Uncertainty preservation:** missing, inconsistent, or unsupported evidence must not be represented as verified success.
- **Independent review:** where evidence permits, a separate reviewer should be able to reproduce the verification decision and inspect its limitations.
- **Bounded scope:** verification results apply only to the claim, evidence, and trust boundaries actually evaluated.

## Validation discipline

Documentation, source inspection, proposed controls, and executed tests are distinct categories. None is a substitute for the others.

A successful result requires evidence supporting the specific claim under review. A missing test, unresolved dependency, or incomplete evidence record cannot be promoted to a pass or a closed verification gate.

## Limits

ProofDocket is not a replacement for identity governance, access control, secure development, infrastructure security, or incident response. Cryptographic techniques cannot establish the truth of an untrusted input merely by protecting its bytes.

Private threat analysis, implementation details, and test materials are reserved for controlled technical review. Production security and compliance certification are not claimed.
