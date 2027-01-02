# Choose a case

Start with the question your team would have to answer after an agent reports success. Open the [interactive examples](https://proofdocket.com/#example) and choose a case. All records are fictional.

| Case | Question for the reviewer | What to compare |
| --- | --- | --- |
| [Contracts](architecture.md#contract-ct-417) | Which version reached the mailbox? | Approved attachment, dispatch request and mailbox record |
| Software releases | Did the deployed version match the approved release? | Approved version and deployment history |
| Access rights | Who could still edit after a change? | Approved permission and effective access |
| Credit limits | Did the change stay within the approved limit? | Authorised limit and recorded change |
| [Refund](architecture.md#refund-na-631) | Did the refund apply to the approved payment? | Payment reference, provider record and evidence of credit |

The website illustrates five cases with four possible outcomes each. [ProofDocket Contracts](contracts.md) is the first module under development. The website examples run separately from the module.

## Try a second outcome

In **Contracts**, compare [Delivered](https://proofdocket.com/?case=contract&scenario=delivered&lang=en#example) with [Accepted](https://proofdocket.com/?case=contract&scenario=accepted&lang=en#example). Both timelines show the outbound server accepting message `M-41` with the approved V3 attachment `PDF-73`. Only **Delivered** includes a mailbox receipt. What can you confirm without it?

In **Refund**, compare **Settlement** with **Final credit**. Which record would let you tell a customer that the funds reached them?

[Read the two worked examples](architecture.md) · [Development status](deployment-modes.md) · [Back to ProofDocket](../README.md)
