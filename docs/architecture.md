# How to read an example

Read the approval, the request and the receiving system’s record separately. Match identifiers before comparing the outcome. Both cases below use fictional records from the [public demo](https://proofdocket.com/#example).

## Contract CT-417

An agent reports “Contract sent successfully.” Legal needs to know which cancellation clause reached Studio Bor.

| Time (UTC) | Source | Record |
| --- | --- | --- |
| 09:00 | Legal | Approved V3, attachment `PDF-73`, for Studio Bor |
| 09:03 | Agent | Requested dispatch of V2, attachment `PDF-62`, in message `M-41` |
| 09:04 | Outbound server | Accepted `M-41` with `PDF-62` |
| 09:05 | Studio Bor’s mailbox | Recorded delivery of `M-41` with `PDF-62` |

**Finding.** The first discrepancy appears in the dispatch request. The server and mailbox both record the same older attachment. The mailbox record supports delivery, but it cannot tell Legal whether anyone read the contract.

**If the last row were missing**, the mismatch in the request would still be visible. Delivery would be unconfirmed. A reviewer could ask for the mailbox record for `M-41`.

[Explore the Contracts module](contracts.md) · [View the sample contract report (PDF)](https://proofdocket.com/reports/ProofDocket-contract-wrong-version-en.pdf)

## Refund NA-631

Studio Svit paid €1,575 for an equipment rental. The rental company keeps €300 for setup and approves a €1,275 refund.

| Source | Record |
| --- | --- |
| Approval `OK-73M` | €1,275 against payment `TX-58K` |
| Agent request `ZA-93V` | €1,275 with a reference to the approval. No payment ID appears in the request. |
| Billing system | Returned `SUCCESS` for request `ZA-93V` and assigned refund ID `VR-6X8` |
| Provider | Refund `VR-6X8` for €1,275 against payment `TX-92Q` |

**Finding.** The amount agrees. The payment reference conflicts with the approval. The records do not establish where the payment ID was chosen, whether the approved payment settled or whether Studio Svit received credit.

**Next evidence to request.** Ask for the record linking `ZA-93V` to the payment selection and the provider’s history for `TX-58K`. Check for an existing refund before considering another request.

[Explore the refund](https://proofdocket.com/?case=refund&scenario=wrong-payment&lang=en#example) · [View the sample refund report (PDF)](https://proofdocket.com/reports/ProofDocket-refund-wrong-payment-en.pdf)

[Limits of the evidence](security-model.md) · [Back to ProofDocket](../README.md)
