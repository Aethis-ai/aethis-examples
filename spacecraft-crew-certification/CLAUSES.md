# Spacecraft Crew Certification Act 2049: clause table

This table compares every clause of [`sources/source.md`](sources/source.md) with the rules in
`spacecraft-crew-certification:20261023-a28c476e`. A person can use it to see what the ruleset tests and what it leaves to the caller.

- **Checked**: a rule applies this clause itself, to plain facts the caller gives.
- **Needs judgement**: a rule relies on the caller's answer, and the caller has to interpret the clause, or check dates
  or figures, before giving it.
- **Not checked**: no rule tests this clause. The last column says why, or what the caller must do.

The ruleset accepts the caller's answers as given. It does not verify them against documents.

| Clause | What it says | Mark | How the ruleset treats it |
|---|---|---|---|
| 1(1) | Title | Not checked | Names the Act; there is nothing to test. |
| 1(2) | In force from 1 January 2049 | Not checked | The ruleset does not ask for the application date. |
| 2, "the Authority" | Galactic Aviation Authority | Not checked | A name, used in the questions. |
| 2, "approved provider" | A body approved under the Authority's regulations | Needs judgement | `medical_approved_provider` takes a yes or no. The caller decides whether the provider is approved. |
| 2, mission types | Meanings of orbital, suborbital and lunar | Needs judgement | The caller picks one of the three. The ruleset does not work it out from the flight plan. |
| 2, "eligible species" | Any species not excluded by section 3(2) | Checked | `species_eligible` refuses only Vogon. The question offers five species, so any other species cannot be entered. |
| 2, "approved propulsion type" | A system listed in section 8(2) | Checked | `propulsion_approved`. |
| 3(1) | Must be an eligible species | Checked | `species_eligible`. |
| 3(2) | Vogon nationals are not eligible | Checked | `species_eligible`. The question asks for species, not nationality. |
| 3(3) | Refuse a Vogon without considering anything else | Checked | Vogon gives `not_eligible` with no other answers. |
| 4(1)(a) | At least 500 flight hours | Checked | `flight_readiness_met`: 499 fails and 500 passes. Give whole hours, rounded down. |
| 4(1)(b) | Valid pilot licence issued or recognised by the Authority | Needs judgement | `flight_readiness_met` takes a yes or no. Validity and recognition are for the caller. |
| 5(1), opening words | Must hold a valid medical certificate | Needs judgement | No question asks this directly. The ruleset relies on the route answers and on the answer to 5A(2), so say yes there only if a certificate is held. |
| 5(1)(a) | Route A: medical examination by the Authority | Checked | `medical_gaa_exam`. |
| 5(1)(b) | Route B: certificate from an approved provider | Needs judgement | `medical_approved_provider` takes a yes or no. The caller decides whether the provider is approved. |
| 5(2) | Either route is enough | Checked | The two routes are alternatives. |
| 5A(1) | A medical certificate lasts 730 days from issue | Needs judgement | The question states the 730 days. The ruleset does not ask for the issue date, so the caller counts them. |
| 5A(2) | Must be valid at the application date | Needs judgement | `medical_cert_validity` takes one yes or no. The caller counts the days to the application date, which the question does not mention. |
| 6(1) | Aged 60 or over is exempt from section 4 | Checked | `flight_readiness_exempt_age`: 59 is not exempt and 60 is. Give the age in completed years. |
| 6(2) | No age exemption on orbital missions | Checked | `flight_readiness_exempt_age` excludes orbital. |
| 6(3) | 1,000 or more flight hours is exempt on any mission | Checked | `flight_readiness_exempt_1000hrs`: 999 is not exempt and 1,000 is. Give whole hours, rounded down. |
| 6(4)(a) | 60 or over, suborbital or lunar: exempt | Checked | Follows from the rule for 6(1). |
| 6(4)(b) | 60 or over, orbital: not exempt unless 1,000 hours | Checked | Follows from the rules for 6(2) and 6(3). |
| 6(4)(c) | 59 or under must meet section 4 unless 1,000 hours | Checked | Follows from the rules for 4 and 6(3). |
| 7(1)(a) | Orbital missions need a valid radiation certificate | Needs judgement | `radiation_cert_orbital` takes a yes or no. The caller decides whether the certificate is valid. |
| 7(2) | No radiation certificate needed otherwise | Checked | The rule applies only to orbital missions. |
| 8(1) | Propulsion must be an approved type | Checked | `propulsion_approved`. |
| 8(2)(a) to (c) | The three approved types | Checked | All three are listed in `propulsion_approved`. |
| 8(3) | Conventional propulsion is not approved | Checked | It is not in the approved list, so it is refused. |
| 9(1) | Must carry a towel at all times during the mission | Checked | `towel_compliance` takes a yes or no. The 2042 Regulations it mentions are not part of the source. |
| 10(1)(a) to (f) | All the conditions above are required | Checked | Every group of rules must pass. |

## Before you rely on it

- Work out the 730 days yourself, from the certificate's issue date to the application date.
- Flight hours and age must be whole numbers; decimals are rejected. Round down, so that 499.6 hours is not entered as 500.
