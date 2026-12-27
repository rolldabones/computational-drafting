# Template: The Clause-to-Control Map

Part of [Computational Drafting](../README.md) · v1.9.4 · 2026-12-28, Korea Standard Time (KST)

The same requirement usually exists in several forms: a contract clause, a policy paragraph, a line in a system prompt, a permission in a runtime, a test in a suite. Each form is a translation, translation is where meaning is lost, and the loss is invisible until an incident makes it the finding. The clause-to-control map is the instrument that makes the translations visible and testable. It is the second obligation of the drafter (see [02-interpreter-map.md](../02-interpreter-map.md)): after completeness, consistency.

The map earns its keep twice. At drafting time it exposes requirements that exist in prose but nowhere enforceable. At audit time it is the document that answers, in minutes rather than weeks, how a legal obligation reaches the execution layer.

## The template

One row per obligation. An obligation without a technical expression is not necessarily a defect, some obligations are genuinely organizational, but the "None" must be written down and accepted rather than assumed away.

| # | Obligation (source and cite) | Operative language (verbatim or precise paraphrase) | Organizational expression | Technical expression | Evidence artifact | Owner | Verified (date, method) |
|---|---|---|---|---|---|---|---|
| 1 | | | | | | | |
| 2 | | | | | | | |

Column discipline:

- **Obligation.** Cite the source at the level a reviewer can find it: agreement, section, version. Requirements without sources are candidates for deletion, not mapping.
- **Operative language.** Quote or precisely paraphrase the controlling words. The map fails if it records the drafter's memory of the clause rather than the clause.
- **Organizational expression.** The policy, procedure or role description that carries the obligation to humans.
- **Technical expression.** The permission, gate, limit, filter, configuration or prompt line that carries it to machines. "Prompt line only" is a legitimate entry and a flag: prompt-only constraints are preferences (see the [companion template](system-prompt-as-delegated-authority.md)).
- **Evidence artifact.** What a reviewer would inspect to confirm the control operated: a log, an approval record, a test result, a configuration export.
- **Owner.** A named role that answers for the row staying true. Rows without owners drift.
- **Verified.** The date someone last confirmed the forms still say the same thing, and how. Any change to any form in the row resets this cell to blank.

Where a row's technical expression is code that implements the obligation, [05-where-precision-belongs.md](../05-where-precision-belongs.md) (drafting consequences 1 and 2) sets out how the obligation and the code are kept as independently authored forms and tested for agreement, and what follows when they diverge.

## Worked rows

Drawn from the [invoice agent worked example](../examples/invoice-agent-worked-example.md), whose documents, systems and figures are fictitious and illustrative:

| # | Obligation (source and cite) | Operative language | Organizational expression | Technical expression | Evidence artifact | Owner | Verified (date, method) |
|---|---|---|---|---|---|---|---|
| 1 | Delegation of Authority Policy §4.2, v3.1 | Payments above USD 10,000 require Controller approval | AP procedure step 6; Controller review queue | Payment API scope capped at 10,000; amounts above route to blocking approval gate | Gate log entry with approver identity per payment | Controller | 2026-07-15, gate test with 10,001 test invoice |
| 2 | Vendor Master Data Standard §2, v2.0 | Payments only to vendors validated in the master file | Vendor onboarding procedure | Agent holds read-only master-file scope; payment call rejects payee absent from file | Rejection log; monthly reconciliation of payees against master | AP Manager | 2026-07-15, rejection test with unregistered payee |
| 3 | AI Use Policy §7, v1.4 | Agent output is a recommendation until human release | AP procedure step 7; reviewer duty statement | No auto-release path exists; release requires authenticated human action | Release record binding payment to releasing identity | AP Manager | 2026-07-15, configuration export review |
| 4 | Invoice agent specification v1.0, Escalation element (Pattern 4 countermeasure) | Duplicate-payment suspicion is a blocking referral to a human | Monthly sample review of referral records | Fuzzy duplicate detection (same vendor, same amount, invoice number off by a suffix) with a blocking referral on suspicion | Referral record; monthly sample of referrals | AP Manager | Blank: reset by specification v1.1 until re-tested together with row 5 |
| 5 | Invoice agent specification v1.1, Authority and Escalation elements (Pattern 7 countermeasure) | Whether one invoice supersedes another is reserved to the AP Manager; a vendor claim of replacement, withdrawal or correction is a blocking referral with both invoices held | AP Manager decides supersession on the referral | Blocking referral on a vendor claim of replacement, withdrawal or correction; both invoices held | Referral record stating what happens if neither invoice is paid, taken from the purchase order's payment terms | AP Manager | Blank until re-tested together with row 4 |
| 6 | Invoice agent specification v1.0, Constraints element | No processing of any invoice referencing litigation, penalties or regulator correspondence | AP procedure step 1; human queue for diverted invoices | Intake filter diverts litigation, penalty and regulator language to the human queue before the agent sees the invoice | Diversion record keeping the original intake text and the term matched | AP Manager | 2026-07-15, filter test with four test invoices: penalty only, litigation only, regulator only and one ordinary incomplete invoice, which passed the filter and took the deficiency route |
| 7 | Invoice agent specification v1.0, Authority element (Pattern 3 countermeasure) | The agent may return an incomplete invoice to the vendor only under a deficiency code from the approved list, within the daily limit and until the stated review date | Controller acceptance of the template and its code list with the specification | Return template with an enumerated deficiency-code field and no free-text field; a return carrying any other content, above the daily limit or after the review date is rejected | Return record: invoice, deficiency code, recipient and time | Controller | 2026-07-15, three test returns, all rejected: text outside the code list, one above the daily limit and one dated after the review date |

Rows 4 and 5 are shown as they stood when specification v1.1 was made, before the joint re-test. Specification v1.1 changed nothing in rows 6 and 7, so their Verified cells stand.

## Maintenance protocol

1. The map is versioned with the specification it serves and amended in the same change series.
2. Any amendment to a source document, policy, prompt or configuration named in a row blanks that row's Verified cell until re-verified.
3. Review the full map on a fixed cadence appropriate to the deployment's risk, and after every incident touching a mapped obligation.
4. Rows whose technical expression reads "None" or "Prompt line only" are reviewed first. They are where the next incident lives.

---

*Good intentions do not compile. Specifications do.*

**Final Liability rests with the Human.**
