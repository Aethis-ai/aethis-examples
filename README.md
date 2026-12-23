# aethis-examples

Language models interpret rules well. They do not execute them reliably. The failure mode is silent: high confidence, wrong answer, no trace. In high-stakes decisions — eligibility, compliance, claims, screening — that is not a model-tuning problem. It is a category mismatch. Probabilistic systems cannot guarantee reproducible, auditable outcomes against written rules.

Each example includes source legislation, golden test cases, and a one-command test runner that calls the live API. The anonymous allowance covers one example's suite at a time; set `AETHIS_API_KEY` for the complete sweep (see [Run tests](#run-tests) and [Anonymous limits](#anonymous-limits) below).

**Documentation:** [docs.aethis.ai](https://docs.aethis.ai) · [OpenAPI spec](https://docs.aethis.ai/api-reference/openapi.json) · agents via MCP: `claude mcp add aethis -- npx -y aethis-mcp`

## Start here

**1. Run the [travel pass example](concessionary-travel-pass/) against the live API. No sign-up, no key:**

```bash
uv run run_tests.py concessionary-travel-pass/
```

Six cases on a short fictional statute, including the day before a 66th birthday
and a 29 February birth.

**2. See a decision with its evidence, using the [agent quickstart](agent-quickstart/). Also no key, and no model call:**

```bash
uv run agent-quickstart/quickstart.py --tool-only
```

It calls the engine through the MCP server and prints the exact ruleset version
and the source passage each rule cites. It needs Node.js 18 or newer.

Everything below is optional, and each capability says up front what it costs you.

| What you want to do | What you need | Where |
|---|---|---|
| Evaluate a public showcase ruleset — tests, REST | **Nothing.** Anonymous, no key | [Run tests](#run-tests), [As a REST API](#as-a-rest-api) |
| Trace decision routes, or answer questions one at a time | An Aethis API key. Every step asks for a trace, so the anonymous limit stops you after three requests in a minute | [Inspect decision routes](#inspect-decision-routes), [Interactive walk-through](#interactive-walk-through) |
| Repeated sweeps across every example | An Aethis API key (free sign-up) — the anonymous tier is [capped per IP address](#anonymous-limits) | [Run tests](#run-tests) |
| Watch an agent call a decision and prove it did | **Your own** model-provider key, billed to your own account | [Agent quickstart](agent-quickstart/) |
| Author and publish your own rulesets | An Aethis API key with authoring access — **invite-only, private beta** | [Request access](https://aethis.ai/developer-access) |

### Anonymous limits

Without a key, each IP address gets **20 units a minute, 300 an hour and 2,000 a
day** on the decision endpoint. A plain decision costs 1 unit. Asking for a trace,
asking for an explanation, or bypassing the cache adds 5 units each, so a decision
with both a trace and an explanation costs 11. Over the limit, the API answers
HTTP 429 and says how long to wait. Refused calls count too, so wait rather than
retry in a loop.

## The problem

Simpson 2026 evaluates eight models against formal rule fixtures across 225 scenarios in four sections. On the 68-scenario adversarial suite of nested exception chains, frontier models scored 88–100%; a compiled ruleset agrees with those fixtures by construction (Simpson 2026 §6.3). The construction-CAR scenarios below are one of those four sections.

Numbers below from the paper ([Simpson, Kozak, Doake, v3.13, 2026](https://github.com/Aethis-ai/confidently-wrong-benchmark/blob/main/paper/Simpson_Exception_Chain_Collapse_2026.md)).

**v3.8 adversarial construction-CAR extension (paper §6.4.1):** 20 newly-authored adversarial scenarios stratified across 5 complexity dimensions. The compiled ruleset agrees with these fixtures by construction, so its row is not a measured accuracy. In the April 2026 evaluation one frontier configuration, GPT-5.4 at low reasoning effort, also matched all 20, and three missed at least one:

| Model | Matches the fixtures (20 scenarios) | Notes |
|--|:--:|--|
| Aethis Engine | 20/20 | agrees with the fixtures by construction |
| GPT-5.4 (low reasoning effort) | 20/20 (100%) | no failures |
| Claude Sonnet 4.6 | 19/20 (95%) | fails E4 (DE3/LEG3 carveback gap) |
| GPT-5.4 (default) | 19/20 (95%) | fails E4 |
| **Claude Opus 4.7** (Anthropic's strongest model at evaluation time, April 2026) | **18/20 (90%)** | fails E4 + B3 (£499 M boundary) |

Three of four frontier configurations fail the same scenario across both Anthropic and OpenAI families. Reproducible from `confidently-wrong-benchmark/legalbench/tools/replication_run.py` against `dataset/construction-all-risks/scenarios_v3_8_adversarial.yaml`.

**External validation on LegalBench (Simpson 2026 §6.10).** A pipeline using Claude Sonnet 4.6 to extract facts and Aethis to apply the rules scored 94.8% on 949 held-out LegalBench cases, significantly better than three frontier models alone. Combined paired-binomial McNemar's test across 9 tasks: *p* < 0.001 against Claude Sonnet 4.6, *p* = 0.003 against Claude Opus 4.7, *p* < 0.001 against GPT-5.4. See [`confidently-wrong-benchmark/legalbench/`](https://github.com/Aethis-ai/confidently-wrong-benchmark/tree/main/legalbench) for the full harness.

**The shifting-ground problem (paper §6.5 Finding 6).** Several v3.7 paper cells closed silently between March and April 2026 under the same model alias — GPT-5.4 on construction-CAR moved from 96.6% to 100%; Opus 4.6 on spacecraft from 89.7% to 98.5%. Frontier-LLM accuracy is a moving target. The Aethis Engine is invariant by construction.

[Per-test breakdown →](results/llm-vs-engine.md) | [Full benchmark paper →](https://github.com/Aethis-ai/confidently-wrong-benchmark)

```bash
# Reproduce it yourself (requires OPENAI_API_KEY + ANTHROPIC_API_KEY)
uv run llm_comparison.py construction-all-risks/ --models gpt-5.4 claude-sonnet-5-5 gpt-5-mini
```

## Who this is for

- **Agent builders** who need reliable decisions inside tool-calling workflows
- **LangChain / LangGraph users** replacing brittle prompt chains with rules that give the same answer for the same input
- **Policy and compliance engineers** who need auditable, explainable decisions
- **Anyone building regulated workflows** where "95% accurate" isn't good enough

## Examples

| Example | Domain | Patterns | Tests |
|---------|--------|----------|-------|
| [Concessionary Travel Pass](concessionary-travel-pass/) | Transport / public services | Completed-whole-years date arithmetic (`years_between`), disqualification, OR route, `/graph` ruleset-map demo | 6 |
| [Spacecraft Crew Certification](spacecraft-crew-certification/) | Space regulation | Disqualification, AND/OR, exceptions, conditional, enum | 8 |
| [Construction All Risks](construction-all-risks/) | Insurance | Five-level exception chain, IMPLIES, override, early termination | 16 |
| [Consumer Credit Pre-Qualification](consumer-credit-prequalification/) | Lending | Income thresholds, DTI ratios, credit bands, customer exceptions. [Does not check every condition in its source](consumer-credit-prequalification/#what-this-ruleset-does-not-check) | 8 |
| [UK Free School Meals](uk-free-school-meals/) — **out of date** | Teaching model only | Multi-section rulebook composition: `child_eligibility AND (household_criteria OR universal_infant)` | 23 (6 + 11 + 6 per section) |

Each of the four fictional examples has a clause table showing what its ruleset checks and what it leaves to you: [travel pass](concessionary-travel-pass/CLAUSES.md), [spacecraft](spacecraft-crew-certification/CLAUSES.md), [construction](construction-all-risks/CLAUSES.md) and [consumer credit](consumer-credit-prequalification/CLAUSES.md).

> **Do not use the Free School Meals example to work out anyone's entitlement.**
> It is an out-of-date, simplified teaching model kept to show how rulesets
> compose, and it gives wrong answers under current law. See
> [GOV.UK](https://www.gov.uk/apply-free-school-meals) for the real rules.

## Run tests

```bash
uv run run_tests.py concessionary-travel-pass/
```

Run every example's suite in one command:

```bash
uv run test_all.py
```

**Auth.** The default request is lean: 1 unit per case, so the travel pass, spacecraft, consumer credit and construction suites (6, 8, 8 and 16 cases) each fit in the anonymous minute, one suite at a time. `--rich` adds explanations and traces and costs 11 units per case, so use it with a key. The complete 61-case manifest and composed [`uk-free-school-meals/`](uk-free-school-meals/) work require an evaluation key:

```bash
export AETHIS_API_KEY=ak_...    # sign up at https://aethis.ai
uv run run_tests.py construction-all-risks/
```

Each test shows the decision and how many fields were supplied:

```
   PASS   Age route — exactly on the 66th birthday (Section 4)
         eligible (4/4 fields provided)

   PASS   Age route — one day before the 66th birthday (Section 4)
         not_eligible (4/4 fields provided)
```

With `--rich` it also shows per-group status, the source passages behind each rule, and engine timing.

## Inspect decision routes

See how the engine picks the optimal question order and short-circuits as soon as a decision is reached. Each step costs 6 units, so set `AETHIS_API_KEY` first:

```bash
uv run show_routes.py construction-all-risks/
```

For each test case it prints the fields in the order the engine asked for them, the step at which the decision was reached, and the rule group that failed. Different answers lead to different paths.

## Interactive walk-through

Answer questions one at a time. The engine picks the next most informative question. Each answer costs 6 units, so set `AETHIS_API_KEY` first:

```bash
uv run walk_through.py construction-all-risks/
```

## Agent quickstart

> Requires **your own** Anthropic API key, billed to your own account. This
> script still sends no Aethis credential.

A LangGraph agent that uses an Aethis decision and prints the evidence — the
pinned ruleset identity, the replay handles, and the verbatim passages the rules
cite. If the agent skips the tool or invents a result, the run fails loudly
instead of reporting a plausible answer.

```bash
export ANTHROPIC_API_KEY=sk-ant-...
uv run agent-quickstart/quickstart.py
```

There is also a free path that skips the model provider entirely and calls the
decision tool directly:

```bash
uv run agent-quickstart/quickstart.py --tool-only
```

Prerequisites, cost and data-flow notes, and a recorded transcript:
[`agent-quickstart/`](agent-quickstart/).


## How to use

### With AI agents (MCP)

```bash
claude mcp add aethis -- npx -y aethis-mcp

# Then ask your agent:
# "Is a Vogon eligible for crew certification?"
```

Anonymous access works for individual public ruleset decisions and for browsing the public rulebook catalogue (`aethis rulebooks list`, no key needed); *deciding* against a composed rulebook requires an API key. See [aethis-mcp](https://github.com/Aethis-ai/aethis-mcp).

### With the CLI

> **Authoring is invite-only.** `generate`, `test` and `publish` write rulesets
> into your own tenant and need an API key with authoring access, currently in
> private beta — [request access](https://aethis.ai/developer-access). Reading
> and evaluating public rulesets needs no key at all.

```bash
uv tool install aethis-cli
cd spacecraft-crew-certification
aethis generate --poll
aethis test
aethis publish
```

### As a REST API

```bash
curl -X POST https://api.aethis.ai/api/v1/public/decide \
  -H "Content-Type: application/json" \
  -d '{"ruleset_id": "aethis/spacecraft-crew-certification", "field_values": {"space.crew.species": "Vogon"}}'
```

Expected result:

```json
{
  "decision": "not_eligible",
  "ruleset_id": "spacecraft-crew-certification:20261023-a28c476e"
}
```

## Contributing an example

Copy the `_template/` directory:

```bash
cp -r _template/ my-example/
```

Each example follows this structure:

```
my-example/
├── aethis.yaml              # Project config (project name, API key env var)
├── README.md                # What it covers, patterns exercised
├── sources/
│   └── source.md            # The legislation, policy, or specification text
├── guidance/
│   └── hints.yaml           # Domain knowledge hints for the rule generator
└── tests/
    └── scenarios.yaml       # Test cases: inputs + expected outcomes
```

## Related

- [aethis-mcp](https://github.com/Aethis-ai/aethis-mcp) — MCP server for AI agents (npm)
- [aethis-cli](https://github.com/Aethis-ai/aethis-cli) — Python CLI for rule authoring
- [aethis.ai](https://aethis.ai) — Sign up and get your API key

## License

MIT
