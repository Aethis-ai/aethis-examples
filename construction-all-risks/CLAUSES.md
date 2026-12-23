# CAR Policy Defect Exclusion Endorsement Schedule 2025: clause table

This table compares every clause of [`sources/source.md`](sources/source.md) with the rules in
`construction-all-risks:20261023-d64e7abd`. A person can use it to see what the ruleset tests and what it leaves to the caller.

- **Checked**: a rule applies this clause itself, to plain facts the caller gives.
- **Needs judgement**: a rule relies on the caller's answer, and the caller has to interpret the clause, or check dates
  or figures, before giving it.
- **Not checked**: no rule tests this clause. The last column says why, or what the caller must do.

The ruleset accepts the caller's answers as given. It does not verify them against documents.

| Clause | What it says | Mark | How the ruleset treats it |
|---|---|---|---|
| 1(1) | Title | Not checked | Names the endorsement; there is nothing to test. |
| 1(2) | Effective from 1 March 2025 | Not checked | The ruleset does not ask for the date of loss. |
| 2, "the Works" | Permanent and temporary works, including materials on site | Needs judgement | The caller decides what belongs to the Works. |
| 2, "defective component" | Defective in design, plan, specification, materials or workmanship | Needs judgement | `insuring_clause` takes a yes or no. The list of defect origins has no "plan" option (see below). |
| 2, "rectification cost" | Cost of repairing or replacing the defective component | Needs judgement | The caller decides whether the claim is for this cost. |
| 2, "access damage" | Damage caused solely to reach, remove or replace the component | Needs judgement | The caller decides whether that was the sole cause. |
| 2, "resultant damage" | Damage to other, sound property caused by the failure | Not checked | No question asks whether the property was sound, and the question about cause never changes the result. See 7(1). |
| 2, "enhanced cover project" | Total insured value of GBP 100 million or more | Checked | Used in `access_damage_enhanced_cover_reinstated`. Give whole GBP millions, rounded down (see below). |
| 2, "pioneer infrastructure project" | Total insured value of GBP 500 million or more | Checked | Used in `access_damage_enhanced_cover_reinstated`. Give whole GBP millions, rounded down. |
| 2, "JCT-compliant contract" | JCT standard form or an equivalent approved form | Needs judgement | The caller decides whether a form is equivalent and approved. |
| 3(1) | Loss must be within the policy period | Needs judgement | `policy_period_valid` takes a yes or no. The caller compares the dates. |
| 3(2) | Outside the period, refuse without considering anything else | Checked | A no gives `not_eligible` whatever the other answers are. |
| 4(1)(a) | Physical loss or damage has occurred | Checked | `insuring_clause`. |
| 4(1)(b) | A defective component has been identified | Needs judgement | `insuring_clause` takes a yes or no. The caller applies the meaning in clause 2. |
| 4(2) | Both are needed | Checked | `insuring_clause` requires both. |
| 5(1)(a) to (d) | Four insured categories of property | Checked | `insured_property_category`. |
| 5(2) | Plant and equipment is not covered | Checked | It is not in the insured list, so it is refused. |
| 6(1) | Rectification cost is always excluded | Needs judgement | `not_rectification_claim` refuses on a yes. The caller decides whether the claim is for rectification cost. |
| 6(2)(a) to (c) | Nothing else overrides that exclusion | Checked | It is refused at any project value and under any carve-back. |
| 6(3) | No other clause reinstates rectification cost | Checked | As above. |
| 7(1), opening words | Covers damage to **other** insured property | Not checked | No question asks whether the damaged property is separate from the defective component. A claim can be `eligible` without that being established. |
| 7(1)(a) | Route A: damage was a consequence of the component failing | Not checked | A question exists, but its answer never changes the result. Any claim that is not access damage already passes Route B. |
| 7(1)(b) | Route B: damage was not solely for access | Needs judgement | `carve_back_non_access_damage` takes a yes or no. The caller decides whether access was the sole cause. |
| 7(2) | Either route is enough | Checked | Route B alone decides, because Route A never adds a claim. |
| 7(3) | A defect alone is not damage | Needs judgement | The caller applies this when saying whether physical loss occurred. |
| 8(1) | Access damage is excluded, subject to clause 9 | Checked | Access damage passes only through `access_damage_enhanced_cover_reinstated`. |
| 8(2) | What counts as access damage | Needs judgement | The caller applies this when answering the access damage question. |
| 9(1) | Enhanced cover projects are covered for access damage | Checked | Where the principal contractor installed the component, 99 fails and 100 passes. Round the value down. |
| 9(2) | Not where the defect came from design | Checked | The standard tier excludes a `design` origin. The caller's choice of origin decides this; see below on "plan". |
| 9(3) | Pioneer projects are covered for every defect origin | Checked | For a design defect, 499 fails and 500 passes, subject to clause 9A. Round the value down. |
| 9(4) | Clause 9 does not override clause 6 | Checked | Rectification is refused at any project value. |
| 9A(1) | No pioneer override if the defect was known, or should have been | Needs judgement | The rule tests the answer. Whether the defect "ought reasonably to have been known" is for the caller. If unanswered, the ruleset treats it as known. |
| 9A(2) | Unless an independent chartered engineer confirmed in writing, before the works began, that the defect was not material to structural integrity | Needs judgement | A yes restores the pioneer override. The caller decides whether the assessment meets every part of this. If unanswered, the ruleset treats it as no assessment. |
| 9A(3) | Known means found in an earlier survey, report or review | Needs judgement | The caller applies this when saying whether the defect was known. |
| 9B(1) | A component installed or fabricated by a subcontractor raises the threshold to GBP 200 million | Checked | 199 fails and 200 passes. Round the value down. If the installer is unanswered, 200 million applies. |
| 9B(2) | The GBP 500 million threshold does not change | Checked | The pioneer tier does not depend on the installer. |
| 9B(3) | Principal contractor: the clause 9 thresholds apply | Checked | 100 million applies when the answer is no. |
| 10(1) | Existing structures need a JCT-compliant contract at the date of loss | Needs judgement | `existing_structures_jct_contract` takes a yes or no. The caller applies the meaning in clause 2 and checks the date. |
| 10(2) | Other property does not need one | Checked | The rule applies only to existing structures. |
| 11(1) | Notify within 30 days of discovery | Needs judgement | `notification_within_period` takes a yes or no. The caller counts the days. |
| 11(2) | Late notification voids the claim | Checked | A no gives `not_eligible`. |
| 12(1)(a) to (h) | All the conditions above are required | Checked | Every group of rules must pass. |

## Before you rely on it

- **Check that the damaged property is not the defective component itself.** Clause 7(1) covers only other property,
  and the ruleset does not ask.
- **Three unanswered questions can count against an access damage claim.** They can give `not_eligible` rather than
  `undetermined`:
  - whether the component was installed or fabricated by a subcontractor: treated as yes;
  - whether the defect was known: treated as known;
  - whether an engineer assessed the known defect: treated as no assessment.

  The source does not say what to do when these facts are missing. The ruleset takes the stricter reading.
- **Round the project value down to whole GBP millions.** Decimals are rejected. Rounding GBP 99.6 million up to 100
  would wrongly give cover.
- **A defect in "plan" cannot be entered as such, and the caller's choice can decide the claim.** Clause 2 lists it, but
  the allowed origins are design, specification, materials, workmanship and none. For access damage on a GBP 150 million
  project where the principal contractor installed the component, "specification" is `eligible` and "design" is
  `not_eligible`.
- **An origin of "none" is accepted alongside a defective component.** The ruleset does not reject that combination.
