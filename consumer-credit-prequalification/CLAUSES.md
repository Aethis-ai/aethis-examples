# Consumer Credit Pre-Qualification Rules 2025: clause table

This table compares every clause of [`sources/source.md`](sources/source.md) with the rules in
`consumer-credit-prequalification:20261023-ab7e7dbf`. A person can use it to see what the ruleset tests and what it leaves to the caller.

- **Checked**: a rule applies this clause itself, to plain facts the caller gives.
- **Needs judgement**: a rule relies on the caller's answer, and the caller has to interpret the clause, or check dates
  or figures, before giving it.
- **Not checked**: no rule tests this clause. The last column says why, or what the caller must do.

The ruleset accepts the caller's answers as given. It does not verify them against documents.

**Three conditions in section 4 are not checked.** The ruleset follows the summary in Appendix B of the source,
which lists only the employment categories and leaves these conditions out. See "Before you rely on it" below.

| Clause | What it says | Mark | How the ruleset treats it |
|---|---|---|---|
| 1(1) | Title | Not checked | Names the rules; there is nothing to test. |
| 1(2) | Applies to the Meridian facility, secured or unsecured | Not checked | The ruleset assumes the application is for this facility. |
| 2, "gross annual income" | Total annual income before tax | Not checked | The caller works out the figure. |
| 2, "monthly debt obligation" and "debt-to-income ratio" | How the ratio is made up | Not checked | The caller works out the percentage. See 6(2). |
| 2, "credit score band" | Set by a recognised credit reference agency | Not checked | The caller supplies the band. The ruleset does not ask who set it. |
| 2, other definitions | Applicant, joint applicant, facility types, loan-to-value ratio, stress-tested rate | Not checked | Meanings the caller uses when answering. |
| 2, "existing customer" | An account in good standing for at least 24 months | Needs judgement | `dti_check` takes one yes or no covering both the 24 months and good standing. The caller checks both. |
| 3(1) | Adverse history: refuse without considering anything else | Checked | `adverse_history_check`. A yes gives `not_eligible` with no other answers. |
| 3(2)(a) to (d) | What counts, within the last 6 years | Needs judgement | One yes or no covers everything. The question lists CCJ, IVA, bankruptcy and default. It leaves out "or equivalent" to a CCJ and "sequestration"; answer yes for those too. The caller checks the 6 years. |
| 4(1)(a) | Employed, full-time or part-time | Checked | `employment_check`. |
| 4(1)(b), self-employed | Is an accepted category | Checked | `employment_check`. |
| 4(1)(b), 2 years' trading | Must have traded for at least 2 years | Not checked | There is no question about it. A self-employed applicant passes section 4 however long they have traded. |
| 4(1)(c), retired | Is an accepted category | Checked | `employment_check`. |
| 4(1)(c), pension income | Must be receiving pension income | Not checked | There is no question about it. A retired applicant passes section 4 without pension income. |
| 4(2), unemployed or student | Not eligible | Checked | `employment_check`. The question does not say how to enter a student who also works. |
| 4(2), zero-hours contract | Not eligible | Not checked | There is no question about it. An employed applicant on a zero-hours contract passes section 4. |
| 5(1)(a) | Route A: sole income of GBP 15,000 or more | Checked | `income_route_a`: 14,999 fails and 15,000 passes. Give whole pounds, rounded down. |
| 5(1)(b) | Route B: joint income of GBP 20,000 or more | Checked | `income_route_b`: 19,999 fails and 20,000 passes. It needs a joint applicant. Round each income down to whole pounds; if the rounded total is 19,999, check the exact figures by hand. |
| 5(2) | Either route is enough | Checked | The two routes are alternatives. |
| 6(1) | Debt-to-income ratio must not exceed 45% | Checked | `dti_check`: 45 passes and 46 fails. |
| 6(2) | How to calculate the ratio | Not checked | The caller calculates it and gives a whole number. The question does not say how to round; round any fraction up, so that 45.4% is refused. |
| 7(1)(a) | Secured: fair, good or excellent | Checked | `credit_score_secured`. |
| 7(1)(b) | Unsecured: good or excellent | Checked | `credit_score_unsecured`. |
| 7(2) | Poor or very poor is never eligible | Checked | Neither band is accepted for either product. |
| 8(1) | Secured: loan-to-value ratio must not exceed 85% | Checked | `ltv_check`: 85 passes and 86 fails. |
| 8(2) | How to calculate the ratio | Not checked | The caller calculates it and gives a whole number. The question does not say how to round; round any fraction up, so that 85.4% is refused. |
| 8(3) | Does not apply to unsecured facilities | Checked | `ltv_check` applies only to secured facilities. |
| 9(1) | Repayments must stay affordable under a stressed rate | Needs judgement | `stress_test_check` takes one yes or no. The caller does the whole calculation in 9(2) and 9(3). |
| 9(2) | Stressed payment uses the standard rate plus 3 points | Not checked | The caller calculates the payment. The question does not state the rate. |
| 9(3) | Stressed payment must not exceed 35% of gross monthly income | Not checked | The caller makes this comparison and gives the yes or no. The question does not state the 35% limit. |
| 10(1) | Existing customers are exempt from section 6 | Checked | `dti_check` passes at any ratio for an existing customer. |
| 10(2) | Every other requirement still applies to them | Checked | No other rule looks at customer status. |
| 10(3) | Good standing: no missed payments or adverse events in 24 months | Not checked | The caller applies this when answering the existing customer question. |
| Appendices A and B | Input fields and a summary of the rules | Checked | The ruleset follows them, but Appendix B leaves out three conditions in section 4. |

## Before you rely on it

- Check these three conditions yourself before you use the result:
  - a self-employed applicant has traded for at least 2 years;
  - a retired applicant is receiving pension income;
  - the applicant is not on a zero-hours contract.
- Work out the stress test yourself, from sections 9(2) and 9(3).
- An `eligible` result does not cover the three section 4 conditions. The numbered section and Appendix B disagree, and this ruleset follows Appendix B.
