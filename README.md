# ProofDocket — Independent Action Evidence Infrastructure

**Prove the action, not just record it.**

ProofDocket is an independent evidence and verification infrastructure in active research and development. It is designed to help enterprises establish independently verifiable relationships between authorization, applicable policy, a specific action, and its recorded outcome.

The initial focus is a narrowly scoped proof and verification engine. Enterprise compliance workflows, software delivery pipelines, and AI-driven business actions are intended application areas, not claims of currently available integrations.

## Why ProofDocket exists

A conventional audit record can tell a reviewer that an event was recorded. That alone does not establish that the action was authorized under the applicable policy, that the record refers to the same action, or that the claimed outcome is supported by sufficient evidence.

ProofDocket aims to make these relationships explicit, verifiable, and reviewable, while preserving uncertainty when evidence is missing or inconsistent.

## Design objectives

- Bind authorization, policy context, action identity, and outcome to reviewable evidence.
- Support tamper-evident evidence and independent verification within clearly defined trust boundaries.
- Make verification reproducible through audit replay where supported by the evidence.
- Distinguish verified claims from incomplete, unsupported, or contradictory claims.
- Keep the core proof engine separate from application-specific integrations and broader operational controls.

These are design objectives, not independently established security guarantees.

## Founder and development approach

ProofDocket is the original concept of its founder, Denis Grosek. He is a non-technical founder without a professional programming background. The technical architecture, research materials, and codebase developed to date have been produced with AI-assisted tools, including ChatGPT and OpenAI Codex, under his direction.

The project's immediate priority is practical mentorship and independent engineering review. We are looking for an experienced engineer who can assess the existing work, identify weaknesses, help with build and test processes, and guide the development of a reliable implementation.

## Current status

**In development — not production-ready.**

- Research, design, implementation, and validation work are ongoing.
- End-to-end correctness and production readiness have not been established.
- Independent human technical review is being sought.
- Documentation, proposed controls, and AI-generated tests do not by themselves establish successful execution or security guarantees.

No external funding, operational deployment, customer adoption, or independent certification is claimed here.

## Technical mentorship and collaboration

We welcome experienced systems engineers, security engineers, database specialists, and verification engineers interested in technical mentorship or a controlled review of the existing implementation.

Experience with systems programming, transactional integrity, reproducible builds and tests, security architecture, or cryptographic evidence is particularly relevant. Practical mentorship is a higher priority at this stage than financial funding.

Please contact the repository owner through GitHub to discuss potential collaboration. Do not post confidential information, credentials, private code, or security-sensitive implementation details in public issues.

Any private review access would be separately agreed, scoped, and controlled. This invitation is not an offer of equity, employment, payment, or unrestricted source access.

## Public documentation

- [Product overview](docs/product-overview.md)
- [Conceptual architecture](docs/architecture.md)
- [Security and evidence model](docs/security-model.md)
- [Development and deployment readiness](docs/deployment-modes.md)
- [Historical ChangeLock vision and scope boundary](docs/cross-cluster-model.md)
- [Technical review and mentorship guide](docs/evaluation-guide.md)

## Relationship to ChangeLock

ChangeLock is the earlier, broader delivery-security and runtime-trust vision from which this project evolved. Kubernetes security, multi-cluster operations, runtime containment, and wider cyber resilience remain a documented reserve direction, not the current ProofDocket development scope or a claim of delivered capabilities.

The earlier ChangeLock roadmap included Phase 9: Open-Source Trust Network Expansion (OSTN). This remains part of the documented historical and reserve direction, not a current ProofDocket requirement or a claim of completed capability.

The existing repository name is retained for continuity. Earlier public documentation remains in Git history. The immediate focus is the narrow proof engine; external deadlines or mentorship do not justify weakening verification requirements.

## Public / private boundary

This repository is documentation-only. It does not distribute private implementation code, internal test harnesses, detailed proof mechanisms, private deployment packaging, or controlled verification evidence.

The public descriptions are intended to communicate the concept and invite qualified review, not to establish implementation correctness.

## License

Project-owned documentation is subject to the [project rights notice](LICENSE): all rights reserved to the extent of rights held, except for applicable legal rights, GitHub platform permissions, specific licences and previously validly granted rights. No new blanket MIT licence is offered for this revision or later project-owned documentation.

The [historical MIT notice](LICENSES/legacy-MIT.txt) is retained for material previously licensed under those terms; existing valid grants and third-party licences remain unaffected. Public documentation does not grant access to or a licence for the separate private implementation. Additional permissions and controlled technical review are agreed separately in writing.
