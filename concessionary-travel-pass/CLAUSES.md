# Concessionary Travel Pass Act 2051: clause table

This table compares every clause of [`sources/source.md`](sources/source.md) with the rules in
`concessionary-travel-pass:20261023-50a88d8e`. A person can use it to see what the ruleset tests and what it leaves to the caller.

- **Checked**: a rule applies this clause itself, to plain facts the caller gives.
- **Needs judgement**: a rule relies on the caller's answer, and the caller has to interpret the clause, or check dates
  or figures, before giving it.
- **Not checked**: no rule tests this clause. The last column says why, or what the caller must do.

The ruleset accepts the caller's answers as given. It does not verify them against documents.

| Clause | What it says | Mark | How the ruleset treats it |
|---|---|---|---|
| 1(1) | Title | Not checked | Names the Act; there is nothing to test. |
| 1(2) | In force from 1 January 2051 | Not checked | The application date is not compared with this date. An application dated in 2050 can be `eligible`. |
| 2, "the Authority" | Transport Concessions Authority | Not checked | A name, used in the certificate question. |
| 2, "pass age" | 66 completed whole years at the application date | Checked | `age_route` counts completed years between the two dates. |
| 2, "qualifying disability certificate" | A certificate issued by the Authority under regulations | Needs judgement | `disability_route` takes a yes or no. Whether a certificate qualifies and is valid is for the caller. |
| 2, "ordinarily resident" | Ordinary common law meaning | Needs judgement | `residency_check` takes a yes or no. The caller applies the common law meaning. |
| 3(1) | Must be ordinarily resident in the UK at the application date | Needs judgement | `residency_check` requires yes. The answer depends on the meaning in section 2. |
| 3(2) | Not resident means not eligible, whatever else is true | Checked | A no gives `not_eligible` even with no other answers. |
| 4(1) | Qualifies by age on reaching pass age | Checked | `age_route`. |
| 4(2) | 65 the day before the 66th birthday, 66 from that day | Checked | Tested on both days. For a 29 February birth date in a year without one, the birthday is treated as 1 March; the Act does not name the day. |
| 4(3) | Too young for the age route can still use the disability route | Checked | The two routes are alternatives. |
| 5(1) | A valid certificate qualifies at any age | Needs judgement | `disability_route` takes a yes or no. The caller decides whether the certificate is valid. The date of birth is not needed when the certificate answer is yes. |
| 5(2) | Either route is enough | Checked | `age_route` or `disability_route`. |
| 6(1)(a) | Residency is required | Checked | `residency_check` must pass. |
| 6(1)(b) | Age route or disability route is required | Checked | At least one of the two routes must pass. |

## Before you rely on it

- Give the real application date. The ruleset does not use today's date and does not reject a date before the Act began.
