# ProofDocket

**Your AI reports success. Do the records agree?**

ProofDocket is being built to help teams compare what someone approved, what an AI agent requested and what the receiving system recorded.

[Explore the interactive examples](https://proofdocket.com/#example) · [Read the evidence guide](docs/architecture.md) · [Get in touch](https://proofdocket.com/#contact)

The public demo uses fictional records and simulated results. No live systems or verification engine are connected. This repository contains documentation only.

## Which contract reached the mailbox?

[![Contract CT-417. Legal approved V3 at 09:00 UTC. The agent requested V2 at 09:03. The mailbox received V2 at 09:05.](docs/contract-timeline.svg)](https://proofdocket.com/#example)

The agent reported “Contract sent successfully.” The mailbox confirms delivery of V2. The **first mismatch** appears in the agent’s request, which already names the older attachment.

[Follow the contract records](docs/architecture.md#contract-ct-417) · [Sample contract report (PDF)](https://proofdocket.com/reports/ProofDocket-contract-wrong-version-en.pdf)

[ProofDocket Contracts](docs/contracts.md), our first business module, is in development. Its offline tests show how a reviewer can confirm dispatch while delivery is still uncertain.

## What if the amount is right?

A team approves a **€1,275 refund** on payment `TX-58K`. The billing system returns `SUCCESS` for request `ZA-93V` and assigns refund ID `VR-6X8`. The provider records that refund against `TX-92Q` for €1,275.

The records show a **different payment**. The agent’s request omits the payment ID, so the reviewer cannot tell who selected it. Whether Studio Svit received the money also remains unconfirmed.

[Explore the refund](https://proofdocket.com/?case=refund&scenario=wrong-payment&lang=en#example) · [Sample refund report (PDF)](https://proofdocket.com/reports/ProofDocket-refund-wrong-payment-en.pdf)

## Review a case

- [Choose a scenario](docs/product-overview.md) across contracts, software releases, access rights, credit limits and refunds.
- [See what the records establish](docs/security-model.md) when evidence conflicts or goes missing.
- [Check the development status](docs/deployment-modes.md) before evaluating the project.

Have an example from your field? [Share a fictional version](docs/evaluation-guide.md). Please leave out customer information, credentials and private documents.

## Documentation rights

See the [rights notice](LICENSE) and [historical MIT notice](LICENSES/legacy-MIT.txt). Earlier valid grants remain unaffected.
