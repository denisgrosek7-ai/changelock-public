# ProofDocket Contracts

**Did the intended recipient’s system receive the approved contract and every attachment?**

Contracts is the first ProofDocket business module in development. This page summarises offline tests of the V4 prototype. The [interactive website](https://proofdocket.com/#example) illustrates the problem separately using fictional records.

## The receipt that arrived later

At noon, a reviewer confirms that the sender dispatched the approved files. A delivery receipt becomes available five minutes later. At 12:10 the reviewer checks the same dispatch again.

| Evidence available | Dispatch | Delivery of the approved files |
| --- | --- | --- |
| At 12:00 | Confirmed | Unconfirmed |
| At 12:10 | Confirmed | Confirmed |

The second review adds evidence about the original event. The noon finding stays on record. No second dispatch is needed.

## Where a review can change the decision

| Fictional case | What a reviewer learns |
| --- | --- |
| The version label matches, but the received file differs. | The label alone cannot establish that the approved content arrived. |
| The main document arrived without one attachment. | Dispatch can be correct while the delivered set is incomplete. |
| The sender’s authority was revoked before dispatch. | A delivery receipt cannot establish permission to send. |
| Two receipts disagree about the recipient. | Keep the conflict visible and ask a person to investigate. |
| An expected contract is missing from every event log. | A separate list of expected cases lets the reviewer flag the gap. |
| The agent is unsure, but the other records agree. | The review can confirm delivery when sufficient evidence supports it. |

Here, delivery means the receiving system recorded the approved files for the intended recipient. It does not show that a person read, accepted or signed the contract.

## What the V4 tests covered

The development team reviewed **12 fictional cases**. At the first review, six dispatches and two complete deliveries met the confirmation criteria. The later receipt raised the delivery count to three. The dispatch count stayed at six.

The project’s Linux test logs record **127 of 127 tests passing** on both Python 3.12 and 3.13. The same suite ran on each version. Two tests in the suite covered larger sets of examples.

- **768 combinations** of evidence conditions. The checks found no false confirmations and no cases where the prototype withheld an expected confirmation.
- **128 paired comparisons** in which only the dispatch recipient changed. Each pair distinguished the intended recipient from a different one.

The team also ran Contracts V4 through the host command-line interface on macOS in an isolated development copy. With synthetic records, the prototype reproduced the expected results for the initial review, the later review and the comparison between them.

These results describe the tested examples only. They do not measure error rates on customer records. Live evidence sources and production integration remain unverified. The prototype reviews records and cannot authorise an action or send a contract.

[Read a worked example](architecture.md#contract-ct-417) · [Discuss a fictional case](https://proofdocket.com/#contact) · [Back to ProofDocket](../README.md)
