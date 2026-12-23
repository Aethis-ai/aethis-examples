# Consumer Credit Pre-Qualification Rules 2025

A synthetic lending regulation modelled on UK FCA MCOB and US CFPB ability-to-repay rules. The lender, the regulation and the thresholds are fictional. Exercises eligibility engine patterns in a consumer finance context — boolean and threshold logic with no discretion.

The ruleset checks sections 3 to 10, except three conditions in section 4 (two years' trading, pension income and zero-hours contracts), the calculations in sections 6(2), 8(2), 9(2) and 9(3), and what counts as good standing in section 10(3). It leaves the calculations and good standing to you; [CLAUSES.md](CLAUSES.md) covers every clause.

## What this ruleset does not check

The live ruleset (`consumer-credit-prequalification:20261023-ab7e7dbf`) leaves out three conditions that are written in [its source](sources/source.md). It asks only for an employment category, so it can return `eligible` for an applicant the source would refuse:

| Source clause | What the source says | What the ruleset does |
|---|---|---|
| S.4(1)(b) | Self-employed applicants must have been trading for at least 2 years | Accepts `self_employed` without asking how long |
| S.4(2) | Applicants on a zero-hours contract are not eligible | Has no zero-hours value or question; answering `employed` passes |
| S.4(1)(c) | Retired applicants must be receiving pension income | Accepts `retired` without asking about a pension |

The explanation for the employment rule quotes the source wording, including the 2-year condition. Quoting it does not mean it was checked.

Two calculations are also left to the caller. You supply the debt-to-income and loan-to-value ratios as whole-number percentages, and you answer yes or no to the affordability stress test in S.9.

## What this example covers

| Pattern | Section | Description |
|---------|---------|-------------|
| Early termination | S.3 | Adverse credit history = immediate decline, no further checks |
| Enum membership | S.4 | Employment must be employed, self-employed, or retired ([category only](#what-this-ruleset-does-not-check)) |
| Multi-route OR | S.5 | Sole income ≥ 15K OR joint income ≥ 20K |
| Numeric threshold | S.6 | Debt-to-income ratio ≤ 45% |
| Product-conditional enum | S.7 | Secured allows "fair"+, unsecured requires "good"+ |
| Conditional requirement | S.8 | LTV ≤ 85% applies only to secured facilities |
| Boolean supplied by the caller | S.9 | Whether the applicant passes the stress-tested affordability check |
| Exception bypass | S.10 | Existing customers exempt from DTI check |

## Test cases

8 test cases, one or more for each section the ruleset checks:

1. **Adverse credit** — immediate decline (early termination)
2. **Unemployed** — excluded employment status
3. **Good standalone applicant** — all checks pass, approved
4. **Joint application rescues low income** — Route B (multi-route OR)
5. **High DTI, existing customer** — exemption bypasses DTI check
6. **Stress test failure** — affordability under stressed rates fails
7. **Secured loan, high LTV** — loan-to-value exceeds 85%
8. **Fair credit on unsecured** — needs "good" or better for unsecured

## Try it

### Run the tests

```bash
uv run run_tests.py consumer-credit-prequalification/
```

This calls the live public API and should pass all 8 scenarios without an API key.

### With REST

```bash
curl -X POST https://api.aethis.ai/api/v1/public/decide \
  -H "Content-Type: application/json" \
  -d '{"ruleset_id": "aethis/consumer-credit-prequalification", "field_values": {"credit.has_adverse_history": true}}'
```

## Fields

| Field | Type | Description |
|-------|------|-------------|
| `credit.has_adverse_history` | boolean | CCJ, IVA, bankruptcy, or default in last 6 years |
| `credit.employment_status` | enum | employed, self_employed, retired, unemployed, student |
| `credit.gross_annual_income` | integer | Gross annual income (GBP) |
| `credit.has_joint_applicant` | boolean | Joint applicant present |
| `credit.joint_annual_income` | integer | Joint applicant's gross annual income (GBP) |
| `credit.dti_percent` | integer | Debt-to-income ratio (%) |
| `credit.credit_score_band` | enum | excellent, good, fair, poor, very_poor |
| `credit.product_type` | enum | secured, unsecured |
| `credit.ltv_percent` | integer | Loan-to-value ratio (%) — secured only |
| `credit.stress_test_passed` | boolean | Passes affordability stress test |
| `credit.is_existing_customer` | boolean | Meridian customer 24+ months, good standing |
