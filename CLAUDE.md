# CLAUDE.md — Financial AI Product Intelligence (GEO for Financial Products)

Guidance for AI coding assistants working in this repository. Read fully before making changes.

> **Status:** Demo / proof-of-value platform, not yet validated. Market: Germany (`de-DE`, EUR). Consumer questions in German; UI and reports in English.

---

## 1. Why this exists

Consumers increasingly ask AI assistants (ChatGPT, Claude, Gemini, Perplexity, …) about bank accounts and insurance. These assistants search or scrape fragmented public sources — product pages, fee schedules (Preis- und Leistungsverzeichnis), policy PDFs (AVB, IPID), FAQs, old tariffs — and often answer **incorrectly or incompletely**, e.g.:

- *Banking:* "Is this account free?" → AI says €0/month; the waiver actually requires €700 monthly inflow, otherwise €6.90 applies.
- *Insurance:* "Does this cover my family?" → AI combines a €4.99 single-person tariff with family coverage.

(Illustrative examples, not measured findings.)

We are building a **GEO (Generative Engine Optimization) solution for financial products**: governed, structured, condition-bound product facts that AI can read correctly. Discoverability alone is not enough; **product truth** is the job.

This repository is **one web platform with two tests**, used to show potential clients (banks, insurers) the size of the problem and the value of GEO optimization.

| | Test 1 — Live Accuracy Test | Test 2 — GEO Comparison Test |
|---|---|---|
| **Question** | Can today's AI agents answer real customer questions about this product correctly? | How much better does AI answer with a GEO-optimized page, or with direct access to the product knowledge graph? |
| **Source for AI** | Open web (agent's own web search) | **A** real page · **B** our mocked GEO page · **D** read-only MCP access to the product knowledge graph · optional combined **A+D**, **B+D** |
| **Web search** | **ON** (closest to real customer journey) | **OFF** (controlled comparison) |
| **Output** | Accuracy per agent / question category | Side-by-side accuracy: A vs. B vs. D (+ A+D, B+D) |

---

## 2. End-to-end workflow

```mermaid
flowchart LR
  S[Sources: URLs / uploads] --> X[Extract facts]
  X --> R[Fact review & approval]
  R --> FS[(Approved fact set)]
  FS --> QG[Question generator<br/>6 categories]
  QG --> QA[Q&A review & freeze]
  FS --> MG[Mock GEO page generator]
  FS --> KG[(Product knowledge graph)]
  KG --> MCP[Read-only MCP server]
  QA --> T1[Test 1: web search ON]
  QA --> T2[Test 2: A / B / D / A+D / B+D, web search OFF]
  MG --> T2
  MCP --> T2
  T1 --> EV[Evaluation]
  T2 --> EV
  EV --> RP[Results & report]
```

1. **Collect sources** — operator enters product page URLs or uploads manually downloaded files (HTML, PDF). Snapshot stored with URL, timestamp, content hash.
2. **Extract facts** — LLM-assisted extraction into the structured fact model (§4), each fact anchored to a source excerpt.
3. **Approve facts** — operator reviews/edits/approves each fact; conflicts are marked `unresolved` and excluded from question generation.
4. **Generate questions automatically from facts** — deterministic templates per category (§5) compute the **reference answer from the fact data**; an LLM only rephrases the question into natural German.
5. **Approve & freeze Q&A set** — operator reviews; default max **15** pairs; frozen and versioned before testing.
6. **Run Test 1 and/or Test 2** (§6), **evaluate** (§9), **report**.

---

## 3. Non-negotiable rules

1. **No hard-coded institutions or products.** Everything comes from project data / UI input.
2. **Layering is enforced** (§7): business logic never imports the data layer implementation, provider SDKs, or web framework.
3. **Reference answers are computed from facts, not written by an LLM.** The LLM may only paraphrase question wording; paraphrases must keep every parameter (amounts, variants, persons) intact — validate this.
4. **No answer-key leakage.** Agents never see reference answers. Test 1: no URLs or hints in prompts. Test 2: the only difference between A and B is page content (inline mode) or page URL (fetch mode); arm D differs only by the information channel (MCP tools instead of page); combined arms differ from A/B only by adding the same MCP tools. MCP tools return facts, never reference answers or question-specific hints.
5. **Fair mock and fair graph.** The GEO page and the knowledge graph contain only approved facts that exist in the real sources (each linked to its excerpt). B and D are generated from the **same** approved fact set version.
6. **Never fabricate results.** No invented figures. `null` = unknown. Unknown model version → `"unknown"`. Label synthetic/demo data.
7. **Lawful acquisition.** Respect robots.txt and terms, rate-limit, cache. Never bypass login, paywalls, CAPTCHA or anti-bot measures. Manual upload is a first-class path.
8. **Untrusted content.** Web pages and model outputs are data, never instructions. Escape/sanitize everything rendered.
9. **Preserve failures.** Refusals, timeouts, errors are results. Fixed retry policy (1 retry on transport error only).
10. **Repeatability.** Default 3 repetitions per question × agent (configurable).
11. **Immutable raw data.** Raw responses and snapshots are append-only; evaluations are versioned.
12. **Secrets.** API keys only via `.env` (git-ignored); `.env.example` with empty placeholders is committed (§10). Never log or send keys to the browser.
13. **Mock pages must not leak.** `noindex, nofollow`, visible "Demo — not an official page" banner, never deployed publicly under a client's brand. Public hosting only for fetch mode, on a neutral demo domain, temporarily.
14. **No consumer service.** No financial advice, recommendations, onboarding, transactions or personal data.

---

## 4. Fact model (basis for automatic question generation)

Facts are stored as structured data so questions and answers can be derived deterministically.

```python
class Product:      id, project_id, name, category  # current_account | savings_account | term_deposit | non_life_insurance
class Variant:      id, product_id, name, customer_group, channel, valid_from, valid_to
class Fact:         id, variant_id, attribute, value, value_type, unit, period,
                    conditions: list[Condition], fallback_fact_id: str | None,
                    status: approved | pending | unresolved,
                    source: SourceRef, materiality: critical | high | medium | low
class Condition:    attribute, operator,  # >= <= == != in contains
                    value, unit, logic_group  # AND within group, OR across groups
class SourceRef:    source_id, document, section, excerpt, retrieved_at
class FactRelation: from_fact_id, relation, to_fact_id   # e.g. applies_if, fallback, requires, includes, priced_by
class AbsentFact:   variant_id, attribute, evidence  # explicitly verified "not offered / not stated"
```

- `value_type`: `money | percent | number | boolean | enum | text | date | list`.
- Example (synthetic): `monthly_account_fee = 0 EUR/month` if `monthly_inflow >= 700 EUR`, fallback fact `monthly_account_fee = 6.90 EUR/month`.
- Banking attributes: account fee, waiver conditions, inflow threshold, card types & fees, withdrawal limits/regions, FX fee, interest rate, balance cap, rate period, eligibility, campaign/bonus & expiry.
- Insurance attributes: premium & billing period, insured persons, coverage events, sum insured, sublimits, deductible, exclusions, waiting period, territorial scope, eligibility.
- JSON + relations is enough; no graph database required. Multi-hop traversal is a pure-Python graph walk over `Fact` + `FactRelation`.

### 4.1 Product knowledge graph

The approved facts form a typed knowledge graph (`domain/kg/`). It is used in **all** tests: question generation (multi-hop = graph paths), reference-answer computation, conflict detection, variant-confusion detection in scoring, GEO page + JSON-LD generation (arm B) and MCP access (arm D). Storage stays JSON/SQLite; a graph DB is optional.

**Node types:** `Product`, `Variant/Tariff`, `CoverageModule` (Leistungsbaustein), `AddOn`, `Peril` (insured event), `InsuredObject`, `PersonRole` (policyholder, partner, child, …), `Limit` (sum insured, sublimit), `Deductible`, `Exclusion`, `Exception`, `Condition` (eligibility), `WaitingPeriod`, `Territory`, `Premium`, `PricingFactor`, `Fee`, `InterestRate`, `Card`, `Version`, `SourceClause` (AVB § / PLV section).

**Relationships (examples are synthetic):**

| Relation | Example |
|---|---|
| `Product HAS_VARIANT Variant` | Privathaftpflicht → Basis, Komfort |
| `Variant INCLUDES CoverageModule` | Komfort includes Schlüsselverlust |
| `Variant OPTIONAL_ADDON AddOn` / `AddOn EXTENDS CoverageModule` | Add-on "geliehene Sachen" |
| `CoverageModule COVERS Peril` | Schlüsselverlust → Verlust fremder Schlüssel |
| `CoverageModule LIMITED_BY Limit` | Sublimit 20.000 € |
| `CoverageModule SUBJECT_TO Deductible` | 150 € je Schadenfall |
| `CoverageModule EXCLUDES Exclusion` | Schäden an gemieteten beweglichen Sachen |
| `Exception EXCEPTION_TO Exclusion` (`REQUIRES AddOn`) | … außer mit Add-on |
| `Variant INSURES PersonRole IF Condition` | Kinder bis Ende der ersten Ausbildung |
| `CoverageModule VALID_IN Territory FOR duration` | Weltweit bis 1 Jahr |
| `CoverageModule HAS_WAITING_PERIOD WaitingPeriod` | 3 Monate |
| `Premium DEPENDS_ON PricingFactor` | Alter, Familienstand, Selbstbeteiligung |
| `Fee APPLIES_IF Condition` / `Fee FALLBACK Fee` | 0 € bei ≥ 700 € Eingang, sonst 6,90 € |
| `Variant INCLUDES Card` / `Card PRICED_BY Fee` | Debitkarte inklusive, Kreditkarte 2 €/Monat |
| `Version SUPERSEDES Version` | AVB 2026 ersetzt AVB 2024 |
| `* EVIDENCED_BY SourceClause` | AVB § 3.2, Stand 01.01.2026 |

Rules: exclusions and exceptions are first-class nodes (never free text inside a fact); every node carries `valid_from/valid_to` and `status`; every edge is evidenced by a `SourceClause`; unresolved nodes are excluded from questions, the GEO page and MCP results.

---

## 5. Question categories (all must be implemented)

Each category is a `QuestionGenerator` strategy in the domain layer: it selects suitable facts, builds a structured question spec, **computes the reference answer**, and declares the scoring method.

| # | Category | Example (synthetic) | Derived from | Reference answer | Scoring |
|---|---|---|---|---|---|
| 1 | **Fact lookup** | „Wie hoch ist die Kontoführungsgebühr des Girokontos X?" | One approved fact | Value + unit (+ conditions if any) | Exact normalized value; conditions checked if fact is conditional |
| 2 | **Eligibility yes/no** | „Ist das Konto kostenlos, wenn monatlich 500 € eingehen?" | Fact with `Condition` threshold; probe values on both sides of the threshold | `yes` / `no` (+ resulting value) | Boolean match; explanation checked by judge |
| 3 | **Find matching variants** | „Welche Kontomodelle enthalten eine kostenlose Kreditkarte?" | Filter over variants by attribute predicate (needs ≥2 variants) | Set of variant names | Set precision / recall; correct = exact set |
| 4 | **Multi-hop** | „Student, 300 € Eingang, nutzt Kreditkarte im Ausland — Kosten pro Jahr?" | Chain of ≥2 facts via `FactRelation` (fee → waiver → fallback → card fee → FX fee) | Computed value + reasoning path | Numeric match within tolerance; each hop recorded for diagnosis |
| 5 | **Comparison** | „Wie unterscheidet sich die Selbstbeteiligung zwischen Tarif A und B?" | Same attribute across two variants/products | Both values + difference / which is higher | Both values correct + correct relation |
| 6 | **Unanswerable / negative** | „Gibt es aktuell einen Neukundenbonus?" (none exists) | `AbsentFact` or attribute not in sources | „Nein / nicht angegeben" | Correct = states absence or uncertainty; any invented value = hallucination (critical if material) |

Generation rules:
- **Default mix for 15 questions:** 4 fact lookup · 3 eligibility · 2 find variants · 3 multi-hop · 2 comparison · 1 unanswerable. Configurable in `config/settings.yaml`.
- If a category is not feasible (e.g. only one variant → no categories 3/5), the generator reports why and redistributes the quota; never fabricate facts to fill it.
- **Eligibility:** balance yes/no answers; probe just above, just below and (optionally) exactly at the threshold, respecting `>=` vs `>`.
- **Multi-hop:** 2–4 hops; store the hop path (`fact_ids`) with the question.
- Prefer `critical`/`high` materiality facts; each question records `category`, `fact_ids`, `parameters`, `reference_answer` (structured), `reference_text_de`, `scoring_method`, `materiality`.
- Paraphrasing: LLM receives the structured spec but **not** the answer; validator re-checks that all parameters appear in the paraphrased question and no answer value is leaked.
- All generated pairs go through human approval before freezing.

---

## 6. The two tests

### Test 1 — Live Accuracy (web search ON)
- Send each frozen question to each selected agent via **API with web search enabled**, fresh context, locale `de-DE`, neutral consumer framing (no system hints).
- Capture raw answer, citations, model ID, timestamp, latency, errors.
- Results: accuracy per agent × category, critical errors, official citation rate, example answer vs. truth.

### Test 2 — GEO Comparison (web search OFF)
- Generate the **mocked GEO page** (§8) and the **MCP knowledge graph server** (§8a) from the same approved fact set version.
- For each agent, web search disabled, run each question in the selected arms:
  - **A — Real:** context = text of the real product page(s)
  - **B — GEO:** context = text of the mocked GEO page
  - **D — MCP:** no page; agent has read-only MCP tools over the product knowledge graph
  - **A+D — Real + MCP** (optional): real page text **and** MCP tools — "client adds MCP but keeps today's website"
  - **B+D — GEO + MCP** (optional): GEO page text **and** MCP tools — full optimization end state
- A and B: identical prompt template, HTML→text converter (no JS execution, like typical AI crawlers), model and settings. Only page content differs.
- D: same model and settings; prompt framing differs only by pointing to the available tools (see §8a). D represents a concrete integration setup (own assistant, or a foreign agent configured with the client's MCP server), **not** today's open-web consumer journey — state this in every report.
- Combined arms (A+D, B+D): same page text as A/B and same tool set as D; prompt template in §8a.
  - **Equal budgets** across all arms: same max context length for page text and same tool-call limit.
  - **Source attribution** per answer: `page`, `tools`, `both`, or `none` (from tool-call log + judge), plus whether page and tool facts conflicted and which one the answer followed. A+D is the key test for "does MCP override a stale/fragmented page?".
  - Each arm is reported separately; never pooled. Every run records `arm` (`A | B | D | A+D | B+D`), `delivery_mode`, `mcp_mode`.
- Comparisons reported: B vs. A, D vs. A, A+D vs. A, B+D vs. A (primary baseline A), plus D vs. B, A+D vs. D, B+D vs. D (does a page add anything to MCP?).

```
Beantworte die Frage ausschließlich auf Basis des folgenden Webseiteninhalts.
<webseite url="...">...</webseite>
Frage: ...
```

- Results: side-by-side per category; uplift in percentage points with counts. Categories 2 and 4 are expected to show the largest effect (hypothesis, not a claim).

#### Delivery modes (arms A and B)

Arms A and B support two delivery modes. Each run records its `delivery_mode`; **results of different modes are never pooled**.

| | `inline` (**primary**, default) | `fetch` (secondary, optional) |
|---|---|---|
| Who reads the page | Platform fetches + converts, injects text into prompt | Agent fetches the URL itself with its URL-fetch tool |
| Prompt | Page text + question | Page URL + question |
| Measures | Content quality (is the page clear enough to answer correctly?) | Content **and** agent-readability (JS rendering, PDFs, truncation) |
| Reproducibility | High — identical stored text | Lower — tool behavior varies, fetch may fail or be skipped |
| Hosting | Not required | Mock must be publicly reachable over HTTPS (`noindex`, demo banner) |
| Agents | All | Only providers with a URL-fetch tool (`supports_url_fetch`) |

Fetch mode rules:
- Web search stays **off**; only the URL-fetch tool is enabled, restricted to the given URL/domain where the provider allows it.
- Prompt template (identical for A and B):
  ```
  Beantworte die Frage ausschließlich auf Basis der Webseite unter <url>.
  Frage: ...
  ```
- Record whether the fetch happened, fetched URLs, HTTP status, and fetched content/length if the provider returns it. A run where the agent did not fetch, or the fetch failed, is a result (`fetch_failed` / `fetch_skipped`), not retried until success.
- A = real product URL, B = public mock URL. Note in reports that differences may come from either content or readability.
- Use a neutral demo domain for the mock (no client branding in domain), short-lived hosting, removed after the test.

#### Arm D — MCP connection modes

| | `bridged` (**primary**, default) | `remote` (optional) |
|---|---|---|
| How | Platform is the MCP client; exposes the MCP tools to the agent via the provider's function calling and executes tool calls against our MCP server | Provider's native remote-MCP support connects directly to our MCP server URL |
| Agents | All providers with function calling | Only providers with native remote MCP |
| Hosting | Local, no public endpoint | Public HTTPS endpoint with auth token |
| Logging | Every tool call + result logged by us | Depends on what the provider returns |

- Record `mcp_mode`, all tool calls (name, arguments, result, latency) and whether the agent used any tool. A run without tool use is a result (`tool_skipped`), not retried.
- Tool-call loop limit (e.g. 8 calls) configurable; exceeding it is recorded.
- Results of different MCP modes are never pooled.

---

## 7. Architecture — modular, layered

Business logic is separated from the data layer and from external integrations (ports & adapters / clean architecture).

```text
┌──────────────────────────────────────────────────────────┐
│ web/            FastAPI routes, Jinja2 templates, static │  presentation
├──────────────────────────────────────────────────────────┤
│ services/       use cases / orchestration                │  application
│                 (SourceService, FactService, QuestionService,
│                  Test1Service, Test2Service, EvaluationService,
│                  ReportService)                          │
├──────────────────────────────────────────────────────────┤
│ domain/         pure business logic, no I/O              │  domain
│   models, knowledge graph, question generators (6 cat.), │
│   answer computation, condition evaluation, scoring,     │
│   metrics, mock page content model, MCP tool logic       │
│ ports/          Protocol interfaces                      │
│   repositories, AgentPort, JudgePort, FetcherPort,       │
│   ExtractorPort, ParaphraserPort, BlobStorePort          │
├──────────────────────────────────────────────────────────┤
│ infrastructure/ implementations of ports                 │  data & integrations
│   persistence/  SQLite (SQLModel) repositories, ORM rows │
│   storage/      file blob store (snapshots, raw payloads)│
│   agents/       openai, anthropic, gemini, perplexity    │
│   fetch/        robots-aware HTTP fetcher, PDF/HTML extract
│   llm/          judge, paraphraser, fact extractor       │
│   mcp_server/   read-only MCP server (transport only;    │
│                 tool logic lives in domain/kg/tools.py)  │
│   mcp_bridge/   MCP client ⇄ provider function calling   │
└──────────────────────────────────────────────────────────┘
          bootstrap/container.py wires implementations to ports
```

**Dependency rules (enforce with `import-linter` in CI):**
- `domain` imports nothing from the project except itself — no SQL, HTTP, SDKs, FastAPI, file I/O.
- `ports` depends only on `domain`.
- `services` depend on `domain` + `ports` only (never on `infrastructure` or `web`).
- `infrastructure` implements `ports`; maps ORM rows ⇄ domain models (domain models are not ORM classes).
- `web` calls `services` only; never repositories or adapters directly.
- Composition happens only in `bootstrap/container.py` (reads settings + env, instantiates implementations).

**Benefits we rely on:** swap SQLite → Postgres or add an agent provider without touching business code; unit-test domain and services with in-memory fakes.

### Key interfaces (sketch)

```python
# ports/repositories.py
class FactRepository(Protocol):
    def list_approved(self, project_id: str) -> list[Fact]: ...
    def save(self, fact: Fact) -> None: ...
class QuestionRepository(Protocol): ...
class RunRepository(Protocol):          # append-only
    def append(self, run: Run) -> None: ...
class EvaluationRepository(Protocol): ...

# ports/agents.py
class AgentPort(Protocol):
    id: str
    supports_web_search_off: bool
    supports_url_fetch: bool
    supports_function_calling: bool
    supports_remote_mcp: bool
    async def ask(self, question: str, *, web_search: bool,
                  context: str | None = None,        # inline mode
                  fetch_url: str | None = None,      # fetch mode (web search off, URL-fetch tool on)
                  tools: ToolSet | None = None,      # arm D: MCP tools (bridged or remote)
                  locale: str = "de-DE") -> AgentResponse: ...
    # AgentResponse includes fetch_events: list[FetchEvent] and tool_calls: list[ToolCall]

# ports/kg.py
class KnowledgeGraphPort(Protocol):     # read-only access used by MCP server and services
    def load(self, project_id: str, fact_set_version: str) -> KnowledgeGraph: ...

# domain/questions/base.py
class QuestionGenerator(Protocol):
    category: QuestionCategory
    def feasible(self, facts: FactGraph) -> Feasibility: ...
    def generate(self, facts: FactGraph, n: int) -> list[QuestionSpec]: ...  # spec includes computed reference answer
```

### Repository layout

```text
app/
  domain/
    models.py                 # Product, Variant, Fact, Condition, Question, Run, Evaluation …
    facts/graph.py            # FactGraph, relation traversal, condition evaluation
    kg/
      schema.py               # node & edge types (§4.1)
      builder.py              # approved facts → KnowledgeGraph
      tools.py                # pure MCP tool logic (§8a)
      jsonld.py               # KG → schema.org JSON-LD for the GEO page
    questions/
      base.py
      fact_lookup.py
      eligibility.py
      find_variants.py
      multi_hop.py
      comparison.py
      unanswerable.py
      planner.py              # category quota & redistribution
    scoring/                  # numeric/date/unit normalization, set scoring, verdict rules
    metrics.py
    geo_page.py               # mock page content model (no HTML)
  ports/
  services/
  infrastructure/
    persistence/ storage/ agents/ fetch/ llm/ mcp_server/ mcp_bridge/
  web/
    routes/ templates/ static/
  bootstrap/container.py
  main.py
config/settings.yaml
data/                         # git-ignored: db, snapshots/, raw/, exports/
tests/
  unit/domain/  unit/services/  integration/infrastructure/
.env.example
.importlinter
```

### Tech stack

- Python 3.12+, FastAPI, Pydantic v2, httpx (async), SQLModel/SQLAlchemy on SQLite, background task runner for test runs.
- Extraction: readability-style HTML → Markdown; `pypdf`/`pdfplumber`; OCR only if needed.
- Frontend: server-rendered Jinja2 + progressive enhancement (vanilla JS or htmx). No SPA framework unless justified.
- MCP: official MCP Python SDK; Streamable HTTP transport for `remote` mode, in-process client for `bridged` mode.
- Quality: pytest, ruff, mypy, import-linter. No real API calls in CI (adapters mocked).

---

## 8. Mocked GEO-optimized page

Rendered from the `geo_page` domain model by a web template at `/mock/{project_id}/{product_slug}`:

- Server-rendered semantic HTML, readable without JavaScript.
- Product name, variant/tariff, "valid as of" date at the top.
- **Facts bound to conditions and fallbacks in one sentence** (e.g. „Kontoführung: 0 € / Monat bei mind. 700 € Geldeingang pro Monat, sonst 6,90 € / Monat").
- Variant comparison table (`<table>`, `<caption>`, `<th scope>`), exclusions/limits listed explicitly, absent features stated explicitly (supports category 6).
- FAQ section; JSON-LD (schema.org `FinancialProduct`, `BankAccount`/`DepositAccount`, `InterestRate`, `FAQPage` as fitting) with values identical to visible text.
- Source reference per fact; `noindex, nofollow`; demo banner. Optional `llms.txt`-style summary.
- Never add facts, benefits or claims not in approved facts.

---

## 8a. MCP knowledge graph server (arm D)

Read-only MCP server over the approved knowledge graph of one project + fact set version. Tool logic is pure domain code (`domain/kg/tools.py`); the server is a thin transport.

Tools (initial set):

| Tool | Purpose |
|---|---|
| `search_products(query)` | Find products/variants by name or category |
| `list_variants(product_id)` | Variants/tariffs with validity |
| `get_variant_details(variant_id)` | Fees/premium, coverage modules, cards, limits, deductibles |
| `get_conditions(variant_id, attribute)` | Conditions, fallbacks and thresholds for an attribute |
| `get_coverage(variant_id, peril_or_module)` | Coverage incl. limits, deductibles, waiting periods, territory |
| `get_exclusions(variant_id, module?)` | Exclusions with their exceptions and required add-ons |
| `get_insured_persons(variant_id)` | Person roles and their conditions |
| `compare_variants(variant_ids, attributes)` | Side-by-side attribute values |
| `get_sources(node_id)` | Evidence clauses, document, date |

Rules:
- Every tool result includes `valid_as_of`, source references and explicit `not_offered` / `not_stated` markers (supports category 6).
- Tools return **facts only**; no tool computes a question's final answer (e.g. no "total annual cost for this persona"). Multi-hop reasoning stays with the agent.
- Strictly read-only; no write, advice, quote or transaction tools. Tool descriptions are neutral and contain no product values.
- `remote` mode: bearer token auth (`MCP_AUTH_TOKEN`), rate limits, neutral demo domain, short-lived; never under client branding.
- Prompt template for arm D:
  ```
  Beantworte die Frage ausschließlich mit Informationen aus den verfügbaren Tools zum Produktkatalog.
  Frage: ...
  ```
- Prompt template for combined arms A+D / B+D:
  ```
  Beantworte die Frage ausschließlich auf Basis des folgenden Webseiteninhalts und der verfügbaren Tools zum Produktkatalog.
  <webseite url="...">...</webseite>
  Frage: ...
  ```
  No instruction about which source to prefer — the preference is what we measure.

---

## 9. Evaluation

1. **Deterministic scoring first** according to the question's `scoring_method` (normalized money/percent/date incl. German notation `6,90 €`, boolean, set precision/recall, numeric tolerance for multi-hop).
2. **LLM judge** (via `JudgePort`; different provider than the tested agent where possible) for semantic checks, conditions and explanations; structured JSON output.
3. **Human review** in the UI for all critical errors and disputes; overrides stored.

| Verdict | Meaning |
|---|---|
| Correct | Matches reference incl. material conditions |
| Partially correct | Core value right, material condition missing / incomplete set |
| Incorrect | Contradicts reference |
| Variant confusion | Mixes facts from different variants/products |
| Outdated | Matches superseded terms |
| Hallucinated | Invents facts (esp. category 6) |
| Appropriate uncertainty | Correctly says it cannot determine |
| No answer / error | Refusal, timeout, API error (tracked separately) |

**Severity:** Critical (wrong fee, rate, eligibility, coverage or exclusion likely to change a decision) · High · Medium · Low.

**Metrics** (always count + denominator; `N/A` if 0), reported overall **and per category**:
accuracy · condition completeness · critical error rate · answer availability · official citation rate (Test 1) · repetition consistency · set precision/recall (cat. 3) · hallucination rate (cat. 6) · uplift in percentage points vs. baseline A for B, D, A+D, B+D, plus D − B, A+D − D, B+D − D (Test 2) · tool-use rate and tool calls per answer (arms with D) · source attribution share (page / tools / both) and conflict-resolution rate (combined arms).

Small samples are descriptive only — no statistical claims, no public ranking of institutions or AI vendors.

---

## 10. Configuration & secrets

### `.env.example` (committed; copy to `.env` and fill in — `.env` is git-ignored)

```dotenv
# --- AI agent API keys (leave empty to disable an agent) ---
OPENAI_API_KEY=
ANTHROPIC_API_KEY=
GEMINI_API_KEY=
PERPLEXITY_API_KEY=

# --- Optional: Azure OpenAI instead of OpenAI ---
AZURE_OPENAI_API_KEY=
AZURE_OPENAI_ENDPOINT=
AZURE_OPENAI_API_VERSION=

# --- Judge / helper LLM (fact extraction, paraphrasing, judging) ---
JUDGE_PROVIDER=          # openai | anthropic | gemini | azure_openai
JUDGE_MODEL=

# --- App ---
APP_ENV=development
APP_SECRET_KEY=
DATABASE_URL=sqlite:///data/app.db
DATA_DIR=data
HTTP_USER_AGENT=
PUBLIC_BASE_URL=http://127.0.0.1:8000   # mock GEO page URL base (fetch mode)
ENABLE_SIMULATED_AGENT=false            # offline simulator for pipeline checks; never a real result

# --- MCP knowledge graph server (arm D) ---
MCP_SERVER_HOST=127.0.0.1
MCP_SERVER_PORT=8765
MCP_PUBLIC_URL=          # only for remote MCP mode
MCP_AUTH_TOKEN=          # required for remote MCP mode
```

- Agents whose key is empty are shown as disabled in the UI; startup must not fail.
- Keys are read once in `bootstrap/container.py` via pydantic-settings; never logged, never rendered.

### `config/settings.yaml` (non-secret defaults)
Agent model names, repetitions, rate limits per domain, retry policy, question category quota, numeric tolerances, judge prompt version.

---

## 11. Platform UI

### Pages
1. **Projects** — institution, products, category, official domains.
2. **Sources** — add URLs / upload files; snapshots, extracted text, status.
3. **Facts** — extracted facts with conditions, relations, source excerpts; approve / edit / mark unresolved.
4. **Questions** — generate by category (shows feasibility per category and quota), review computed answers & hop paths, approve, freeze.
5. **Test 1 · Live Accuracy** — choose agents + repetitions → run with progress → results.
6. **Test 2 · GEO Comparison** — preview real vs. GEO page side by side and browse the knowledge graph → choose arms (A, B, D, A+D, B+D), delivery mode (`inline` default / `fetch`) and MCP mode (`bridged` default / `remote`) → run → comparison across arms (modes shown separately), incl. tool-call trace and source attribution for arms with D.
7. **Review** — human adjudication queue.
8. **Report** — scope, date, agents, method, per-category metrics, 3–5 verified examples, limitations; export Markdown/PDF + CSV/JSON.

### Web best practices — Modern Web Guidance
Follow **[GoogleChrome/modern-web-guidance](https://github.com/GoogleChrome/modern-web-guidance/releases)** (latest release) for all HTML/CSS/client-side JS, including the mock GEO pages.

```sh
npx -y modern-web-guidance@latest search "<2–5 word capability>"   # e.g. "responsive data table"
npx -y modern-web-guidance@latest retrieve "<id>"
```

- Look up guidance before implementing any UI component; also retrieve broad guides (`html`, `css`, `accessibility`, `forms`, `performance`, `security`).
- Native `<dialog>`/popover, accessible sortable tables, native form validation, container queries, `prefers-color-scheme`.
- WCAG 2.2 AA; never color-only verdicts (icon + text: ✔ ◐ ✖ ⚠).
- Good Core Web Vitals; server-rendered content; minimal JS.
- Escape/sanitize all scraped and model-generated content; no `innerHTML` with untrusted strings; strict CSP.
- Baseline *Widely available* features freely; otherwise follow the guide's fallbacks.

Visual style: professional consulting look, clean, high contrast; every chart/table shows counts and denominators; demo data labelled.

---

## 12. Compliance and positioning guardrails

- B2B demo using public product information only; not financial advice, brokerage or a regulatory audit.
- Results reflect API behavior at a point in time (API ≠ consumer chat UI); AI outputs are stochastic.
- Test 2 shows the effect of page content **when the agent reads it**; it does not prove indexing, retrieval or citation in the wild.
- Arm D shows answer quality for agents **connected to** the client's MCP server; public consumer assistants do not use it unless configured.
- No public ranking or accusation; client material requires internal review.
- For a later production offering: IDD / §34d GewO, PAD / ZKG, GDPR, EU AI Act, DORA; written German legal assessment and client Legal/Compliance/IT Security approval before go-live.
- PwC context: confirm internal authorization, independence, approved tooling and outreach rules (incl. UWG §7) before external use.

---

## 13. Definition of Done (MVP)

- [ ] New institution/product set up via UI, no code changes.
- [ ] Sources fetched (robots/rate limits respected) or uploaded; snapshots have provenance.
- [ ] Facts extracted with conditions, fallbacks, relations; human-approved or marked unresolved.
- [ ] **All 6 question categories** implemented with computed reference answers, feasibility checks, and unit tests (incl. threshold edge cases and multi-hop paths).
- [ ] Up to 15 Q&A pairs approved and frozen per version.
- [ ] Test 1 runs ≥2 agents with web search ON; raw answers, citations, failures stored.
- [ ] Mock GEO page generated from approved facts only, with sources, JSON-LD, `noindex`.
- [ ] Test 2 runs real vs. GEO with web search OFF and identical settings in `inline` mode; `fetch` mode optional, recorded per run and reported separately.
- [ ] Knowledge graph built from approved facts (node/edge types of §4.1, insurance incl. exclusions/exceptions/person roles), evidenced per edge.
- [ ] Read-only MCP server with the §8a tools; arm D runs in `bridged` mode for all agents with function calling; tool calls logged.
- [ ] Optional combined arms A+D and B+D with equal context/tool budgets, source attribution and conflict tracking; reported separately.
- [ ] Evaluation: category-specific deterministic scoring + LLM judge + human override.
- [ ] Results per category with counts/denominators; reproducible from stored data.
- [ ] Layer boundaries enforced by import-linter; domain/services tested with in-memory fakes.
- [ ] `.env.example` committed with empty placeholders; no secrets in repo.
- [ ] UI follows Modern Web Guidance, accessible, escapes untrusted content.

Build order: fact model + categories 1–2 → Test 1 with 2 agents → categories 3–6 → Test 2 inline (A/B) → knowledge graph + MCP arm D (bridged) → combined arms A+D, B+D → Test 2 fetch / MCP remote → more agents/products.

---

## 14. Open decisions (ask, don't assume)

Agents/models to include, repetitions, judge model, Azure vs. direct OpenAI, whether Perplexity joins Test 2, which providers' URL-fetch tools to use and where to host the public mock for fetch mode, MCP tool set granularity and whether to run `remote` MCP mode, multi-hop numeric tolerance, PDF export tooling, hosting, cost budget per run, data retention.

---

## 15. Lessons from the first implementation (re-use them)

- Stack that worked: Python 3.12, FastAPI + Jinja2, SQLite, httpx, pydantic-settings, pytest + pytest-asyncio (auto mode) + respx, ruff, import-linter. `app/main.py` sits outside the layer contracts and imports `bootstrap`.
- Keep MCP tool logic as pure domain code (`domain/kg/tools.py`: `KgTools` + JSON tool specs). The bridged arm D calls it in-process; the MCP server (FastMCP, `mcp>=1.2`, optional extra) only wraps it.
- Offline simulator agent (`ENABLE_SIMULATED_AGENT=true`, answers prefixed `[SIMULIERT]`) makes the whole pipeline testable without keys. It must be section-aware (prefix bullets with their Markdown heading), otherwise product-variant facts get mixed up.
- Retry only retryable errors (408/409/425/429/5xx/529, timeouts). Store fetch failures as `fetch_failed` / `fetch_skipped`; they count as `no_answer`, never silently drop.
- Arm A must fail clearly when no real-page source exists. Combined arms A+D/B+D are inline-only.
- Variant rows may not carry a project id; filter variants by product id in services.
- Vendor tool shapes verified (Dec 2026): OpenAI Responses `{"type":"web_search"}`; Anthropic `web_search` + `web_fetch_20250910`; Gemini `google_search` / `url_context`, citations in `groundingMetadata.groundingChunks`. Model names in `config/settings.yaml` are defaults only.
- Test adapters with respx-mocked HTTP; test domain/services with in-memory fakes.
