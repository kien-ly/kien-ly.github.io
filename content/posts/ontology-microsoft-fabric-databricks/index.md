---
title: "Ontology in Simple Terms: What Is an Ontology in Microsoft Fabric and Databricks?"
date: 2026-12-02T11:50:00+07:00
draft: false
tags: ["ontology", "microsoft-fabric", "databricks", "semantic-model", "ai-agents", "data-architecture"]
categories: ["Data Engineering"]
description: "A practical breakdown of ontologies in modern data platforms—how they differ from semantic models, how Microsoft Fabric and Databricks implement them, and where they fit in an AI-ready data stack."
---

> **Source & Attribution:** This article is adapted from and expands on Tabular Editor’s deep dive, [*Ontology in simple terms: what is an ontology in Microsoft Fabric and Databricks?*](https://tabulareditor.com/blog/ontology-in-simple-terms-what-is-an-ontology-in-microsoft-fabric-and-databricks)[^1], supplemented with official documentation from Microsoft Fabric, Databricks, Apache Ossie, and W3C standards.

## Key Takeaways

- **An ontology is a business map of your data for AI:** In modern data platforms, an ontology aims to provide an authoritative conceptual model of a domain—covering business concepts, relationships, and rules—so AI agents have structured context when writing queries or building artifacts.[^1]
- **Ontologies live in the context layer, not the semantic layer:** Semantic models and metric views give data queryable meaning for humans, BI reports, apps, and AI alike. Ontologies are primarily AI-facing context metadata; they do not replace a semantic model and are not a query engine themselves.[^1]
- **Microsoft Fabric builds an explicit TMDL artifact:** Fabric’s Ontology item (preview) is a workspace artifact defined in Tabular Model Definition Language (TMDL). It shares core table metadata with Power BI semantic models while layering ontology-specific files (`entities/`, `rules/`, `metrics/`, `entityRelationships.tmdl`) on top.[^1][^2]
- **Databricks curates a managed layer over Unity Catalog:** The Databricks Genie Ontology is not a standalone file you hand-author. Instead, it combines **modeled knowledge** you govern in Unity Catalog (Metric Views, Pages, Domains, Certifications) with **learned knowledge** that Genie extracts from usage.[^1][^3]
- **Fundamentals still come first:** Before investing heavily in an ontology, prioritize data quality, clear documentation, well-designed semantic models or metric views, and disciplined CI/CD governance.[^1]

---

## What Is an Ontology in a Data Platform?

In a modern data platform, an **ontology** is structured metadata that describes your business domain—the entities your organization cares about, the relationships between them, the vocabulary people use, and the operational rules that raw tables never state—and maps those concepts to underlying data assets.[^1][^4]

To understand where an ontology fits, it helps to separate a data stack into four distinct layers:

![Where Ontologies Sit in a Modern Data Platform](data-platform-layers.jpg)

1. **Data Layer (Storage):** Lakehouses, warehouses, eventhouses, and governed catalogs (OneLake, Unity Catalog) store the actual rows. An ontology binds entity types to these tables, while the data stays in place.[^1]
2. **Semantic Layer (Queryable Meaning):** Semantic models and semantic/metric views turn raw tables into queryable business logic—relationships, DAX measures, SQL metrics, and row-level security. Reports, dashboards, Copilots, and agents all query this layer directly.[^1][^5]
3. **Context Layer (AI Guidance):** This is where **ontologies**, **agent skills**, and **agent documentation** live. They are AI-specific metadata layers that help agents decide *which* data asset to query, *which* business rules apply, and *how* concepts connect across silos.[^1]
4. **Consumption Layer:** Humans consume BI reports and apps directly from the semantic layer, whereas AI Copilots and data agents read the context layer first (for example, via an MCP server) before generating DAX, SQL, or KQL queries against the semantic or data layers.[^1]

Placing ontologies in the **context layer** clarifies an important distinction: semantic models serve *every* consumer (dashboards, Excel, apps, and AI), while ontologies exist primarily to supply structured context to AI agents.[^1]

---

## Why "Ontology" Causes So Much Confusion

Part of the reason ontology discussions get tangled is that the word carries completely different meanings across fields—and even across competing data vendors:

- **Philosophy:** The study of being, existence, and the fundamental categories of reality.[^6]
- **Information Science & Symbolic AI:** A *"formal, explicit specification of a shared conceptualisation"* (Gruber, 1993; Studer et al., 1998).[^7][^8] These classical ontologies are typically expressed in W3C standards like **RDF** and **OWL**, using standardized vocabularies, taxonomies, and strict logical rules so symbolic reasoners can infer new facts from stated ones.[^9][^10] Domains like medicine (SNOMED CT) and genetics (Gene Ontology) rely heavily on them.[^11][^12]
- **Modern Data Platforms:** Cloud analytics vendors adopted the term for AI context engineering. Although data platform ontologies borrow vocabulary like *entities*, *triples*, and *properties*, they are **not** classical RDF/OWL ontologies—and two platforms calling something an "ontology" can implement it in drastically different ways.[^1]

When researching ontologies online, most academic or technical guides describe RDF/OWL ontology engineering. That background is useful conceptually, but it rarely maps cleanly onto what Microsoft Fabric or Databricks ships under the same name.[^1]

---

## What Problem Does an Ontology Actually Solve?

Before rushing to adopt an ontology, it is worth asking an honest engineering question: **if you already have a clean, well-documented semantic model, do you even need an ontology?**

With today’s frontier LLMs, a well-modeled semantic layer that follows solid naming conventions and AI-readiness practices already delivers strong analytical answers without a separate ontology.[^1][^13] In fact, outside of Palantir, data platform ontologies are still young, and independent third-party benchmarks proving ROI over well-crafted semantic models plus agent skills remain scarce.[^1]

Even so, an ontology addresses three real structural gaps that a single semantic model struggles to cover:

1. **Cross-model business relationships:** Core concepts like *Invoice*, *Customer*, or *Budget* rarely belong to one report or model. Revenue might intersect with supply chain planning, pricing analytics, and incentive calculations. An ontology provides a unified conceptual superset spanning multiple semantic models and lakehouse tables.[^1]
2. **Centralized natural-language business rules:** Exceptions, edge cases, and reporting conventions (such as month-end close cutoffs) are awkward to scatter across individual table descriptions or measure comments—especially when teams build decentralized reports from a shared lakehouse. An ontology gives agents a single entry point for domain rules.[^1]
3. **Platform-native context delivery and token efficiency:** For conversational analytics, you rely on the platform’s context-engineering plumbing. In Microsoft Fabric, built-in MCP servers deliver ontology metadata more predictably than ad-hoc semantic model annotations. Similarly, Databricks reported in a Genie Ontology benchmark that Genie achieved higher accuracy while using fewer than half the tokens of competing coding agents without access to the ontology.[^1][^14]

---

## Anatomy of an Ontology: An Order-to-Cash Walkthrough

Because ontology terminology can feel abstract, consider a concrete **Order-to-Cash** scenario (adapted from Tabular Editor’s *SpaceParts* training model).[^1][^15] Suppose a company already has a sales semantic model containing `Sales`, `Budget`, `Customers`, `Products`, `Date`, `Regions`, and `Sales People`, along with measures such as `Turnover`, `Turnover MTD`, `Turnover Quantity`, and `Budget MTD`.

Now the data team wants enterprise AI agents to answer ad-hoc sales and budget questions accurately across shifting business scenarios. Here is how the ontology takes shape—using Microsoft Fabric’s TMDL syntax (as of late 2026) to make each piece concrete:

![From Physical Tables to an Order-to-Cash Ontology Graph](ontology-graph-example.jpg)

### 1. Entity Types, Backing Tables, and Keys

An **entity type** represents a canonical business concept—not simply a mirror of a table name. The `Sales` table stores invoice lines, so the canonical entity type is named `Invoice`, bound to `Sales` via `backingTable`. Dimension-like entities such as `Customer` also specify a `keyProperty` that uniquely identifies each row:[^1][^2]

```tmdl
/// A billing document that we send to one customer, represented here at invoice-line grain.
entity Invoice
	backingTable: Sales

	synonym 'billing document'
	synonym bill
```

```tmdl
/// An account that orders parts and that we bill.
entity Customer
	backingTable: Customers
	keyProperty: 'Customer Key'
```

Notice that `Invoice` has **no key**—adding high-cardinality key columns to fact tables bloats semantic models, and ontologies do not force you to break good dimensional modeling practices.[^1]

> **Watch out for schema coupling:** In Fabric, binding an entity type to a semantic model table currently copies part of that table’s metadata (`tables/Sales.tmdl`, `relationships.tmdl`) into the ontology definition. Renaming or deleting columns in the source semantic model can break the binding until updated.[^1]

### 2. Synonyms and Conceptual Properties

**Synonyms** bridge the gap between formal schema names and everyday business jargon (`bill`, `billing document`, `CGRD`, `PODAT`). **Properties** describe an entity’s attributes, data types, and source columns:[^1]

```tmdl
entity Invoice
	backingTable: Sales

	/// The date that the customer confirms the goods arrived. One invoice can have multiple ship dates (partial deliveries).
	property 'Ship Date'
		dataType: dateTime

		backingConfiguration
			valueColumn: Sales.'Ship Date'

		synonym 'shipping date'
		synonym 'Confirm Goods Receipt Date'
		synonym CGRD
		synonym PODAT
```

Conceptually, a property does not have to live on the same physical table as its entity (for example, a Customer’s *Territory* may live in `Regions`), and calculated aggregations like *Open Balance* belong as **metrics** rather than properties.[^1]

### 3. Metrics

A **metric** defines an agreed-upon business calculation. In Fabric’s ontology model, a metric can be defined in three ways:[^1][^16]

1. **Referencing a semantic model measure** (keeping authoritative DAX inside the semantic model using composite-model-style `EXTERNALMEASURE` references):

```tmdl
table Sales

	/// The number of units that we invoiced.
	measure 'Turnover Quantity' = EXTERNALMEASURE("Turnover Quantity", DOUBLE, "DirectQuery to AS - <workspace-id>/<semantic-model-id>")
		formatString: #,0
```

2. **Writing an expression in SQL or KQL** (for entities backed directly by OneLake tables in a lakehouse, warehouse, or eventhouse):

```tmdl
/// The number of units that we invoiced.
metric 'Turnover Quantity'

	expression
		dialect: SQL
		expression: SUM([Net Invoice Quantity])
```

3. **Describing the logic in natural language** (letting the agent translate it at query time):

```tmdl
/// The number of units that we invoiced.
metric 'Turnover Quantity'

	expression
		dialect: NaturalLanguage
		expression: The sum of the Net Invoice Quantity of all invoice lines.
```

*(Note: As of November 2026, standalone SQL, KQL, and natural-language metrics require a target scope that cannot yet be deployed purely through TMDL—illustrating how rapidly the preview spec is still evolving.)*[^1][^2]

### 4. Relationships and Semantic Triples

Connecting two entity types with a meaningful verb forms a **semantic triple**: `Subject → Predicate → Object`—for example, `Invoice --billedTo--> Customer`.[^1]

```tmdl
/// The customer that we bill the invoice to.
entityRelationship billedTo
	fromEntity: Invoice
	toEntity: Customer

	backingConfiguration
		relationship: rel_invoice_customer
```

This also clarifies multi-role relationships that are ambiguous in raw schemas: an `Invoice` can connect to `Date` twice via `billedOn` (active) and `shippedOn` (inactive), giving the agent clear semantic intent for each join path.[^1]

### 5. Concepts Beyond 1:1 Tables

If an ontology merely mirrored every table and foreign key 1:1, it would add little beyond a standard ERD. Its real expressive power shows up when modeling concepts that are *not* standalone tables:[^1]

- **From a column:** `Territory` exists only as a column in `Regions`, yet the business treats territories as first-class concepts managed by directors (`Employee --responsibleFor--> Territory`).
- **From a column value:** `KeyAccount` is a subtype of `Customer` representing rows where `Account Type = 'Key Account'`, governed by its own rules.
- **Not yet in the data:** `IncentivePlan` has no table in the semantic model at all, yet defining it as an unbound entity lets rules explain how sales bonuses exclude late-delivery penalties:

```tmdl
/// The sales incentive plan, which pays a bonus to people in the sales organization for the turnover that they are responsible for.
entity IncentivePlan

	synonym SIP
	synonym 'sales incentive plan'
	synonym 'bonus plan'
```

### 6. Rules, Annotations, and the Risk of Semantic Drift

**Rules** capture operational conventions in plain language and attach them to specific entities, properties, and relationships. For example, a `MonthClose` rule tells the agent when to switch from ship date to billing date:[^1][^17]

```tmdl
rule MonthClose
	statement: The month-end close happens on the 5th workday of the month. After this, invoices for the previous month can only be reported by billing date. Before the month-end close, invoices must be reported by ship date.

	ruleReferencedEntity Invoice
		propertyScope: specific
		ruleReferencedProperty 'Billing Date'
		ruleReferencedProperty 'Ship Date'

	ruleReferencedEntity Date
		propertyScope: specific
		ruleReferencedProperty 'Workdays MTD'

	ruleReferencedRelationship billedOn
	ruleReferencedRelationship shippedOn
```

And **annotations** capture structured metadata—for instance, flagging `Budget` as the primary target for `Turnover` ahead of Forecast or multi-year plans:[^1]

```tmdl
entity Budget
	annotation role = Target
	annotation targetFor = Turnover
	annotation targetPriority = 1
```

Two critical caveats apply here:

1. **Rules are advisory, not deterministic:** Nothing in Fabric *enforces* a natural-language rule at execution time. It guides the LLM’s reasoning, rather than acting as a hard guardrail.[^1]
2. **Watch out for semantic drift:** If the "5th workday" logic exists both inside a DAX measure and inside an ontology rule, changing month-end close to the 3rd workday requires updating every copy. Whenever identical business logic lives in multiple artifacts, definitions eventually diverge—a failure mode known as **semantic drift**.[^1]

---

## How an AI Agent Actually Uses an Ontology

An agent cannot run SQL or DAX directly *against* an ontology—the ontology holds metadata, not rows. Instead, in Microsoft Fabric, every ontology exposes a dedicated **Model Context Protocol (MCP) server** endpoint.[^1][^18]

![How an AI Agent Uses an Ontology via MCP](agent-mcp-flow.jpg)

As of late 2026, Fabric’s Ontology MCP server exposes three tools across two patterns:[^1][^18]

1. **Fast lookup tools (< 1 second):** Two tools return entity types (properties, synonyms, annotations, backing tables) and rules. They let an external agent quickly inspect relevant business definitions, though they do not expose full graph traversal or metrics on their own.
2. **The `ask` tool (baton-pass execution):** Your external agent (such as Claude or Copilot) passes the full natural-language question to the `ask` tool. Behind the scenes, the MCP server spins up an ephemeral agent inside Fabric that:
   - Traverses the ontology graph progressively (for example, `Budget → Date → Invoice`), pulling in attached rules (`MonthClose`, `TargetGrain`) and metrics—similar to progressive disclosure in agent skills.[^1][^19]
   - Translates the question into the right query dialect—**DAX** for a semantic model, **SQL** for a lakehouse or warehouse, or **KQL** for an eventhouse—and executes it against the underlying data item.
   - Returns the grounded answer (ideally citing which metrics and rules it applied).

Because the `ask` tool currently relies on an agent-to-agent handoff, it can be noticeably slower and less token-efficient than direct query workflows, and some conversational nuance can be lost across the handoff.[^1] Fabric data agents bypass the MCP layer by loading a read-only copy of the ontology directly into their context.[^1][^20]

---

## Microsoft Fabric vs. Databricks (and the Broader Ecosystem)

One of the biggest surprises for data architects is how little the major platforms agree on what an ontology looks like in practice. Beyond both serving as metadata for AI agents, **Microsoft Fabric** and **Databricks** take fundamentally different design approaches:[^1]

![Microsoft Fabric Ontology vs. Databricks Genie Ontology](fabric-vs-databricks-ontology.jpg)

### Microsoft Fabric Ontology

In Fabric, an ontology is an **explicit workspace item** you build from scratch or generate from an existing semantic model, stored as TMDL files.[^1][^2][^4]

- **Tight semantic model lineage:** Generating an ontology from a semantic model creates a lightweight composite-model-like reference (`DirectQuery to AS`) so DAX measures remain owned by the semantic model while surfacing as ontology metrics. It also supports importing and exporting supported RDF, Turtle, and OWL definitions.[^1][^4]
- **Not a full semantic model:** Deploying an extended semantic model definition as an ontology silently strips query-engine features not supported by ontologies—including calculation groups, DAX UDFs, row-level security roles, perspectives, and translations.[^1]
- **Optional GraphDB:** You can optionally materialize a graph database behind the ontology when path traversal itself is the analytical query (for example, Bill-of-Materials analysis), though for standard BI reporting the metadata layer alone avoids graph database cost and complexity.[^1][^21]

### Databricks Genie Ontology

In Databricks, **you do not author or deploy an ontology file at all.** The **Genie Ontology** is a managed, unified context layer sitting on top of **Unity Catalog**, governed automatically by Unity Catalog permissions.[^1][^3] It blends two distinct sources:

- **Modeled knowledge (governed by your team):** Unity Catalog **Metric Views** (measures and dimensions in YAML), **Pages** (business term definitions), **Domains** (governed asset groupings), and asset certifications.[^1][^3][^22]
- **Learned knowledge (auto-extracted by Genie):** Reusable context snippets that Genie harvests automatically from real workspace usage, scored by authority, frequency, and recency—conceptually similar to auto-memory in coding assistants. You can inspect which snippets Genie used, though you cannot edit them directly; to fix a wrong snippet, you fix the underlying dashboard or metric view. Whenever learned knowledge conflicts with modeled knowledge, **modeled knowledge always wins**.[^1][^3]

Internally, Databricks uses a proprietary ranking and ontology layer to select the best Unity Catalog context for a prompt, exposing it to external agents via the **Genie One MCP server**.[^1]

### Apache Ossie (Incubating) & Palantir Foundry

Two other reference points round out the landscape:

- **Apache Ossie (incubating):** Formerly the Open Semantic Interchange (OSI), Apache Ossie is an open, vendor-agnostic specification for both semantic models and ontologies, designed to prevent vendor lock-in and make semantic context portable across platforms.[^1][^23] Fabric’s preview **semantic views** already use a YAML subset of this format, where a single metric can carry multiple dialect expressions:

```yaml
version: 0.2.0.dev0
metrics:
  - name: Net Invoice Value
    expression:
      dialects:
        - dialect: DAX
          expression: "SUM('invoices'[net_invoice_value])"
        - dialect: ANSI_SQL
          expression: "SUM(invoices.net_invoice_value)"
```

- **Palantir Foundry Ontology:** The longest-running commercial implementation (tracing back to a 2006 patent rooted in OWL and DARPA’s DAML+OIL).[^1][^24] Unlike analytics-focused context layers, Palantir’s ontology is a full **operational layer** featuring a *kinetic layer* where business **actions** and security policies are first-class citizens alongside data and logic.[^1][^25]

### Platform Comparison at a Glance

| Dimension | Microsoft Fabric Ontology | Databricks Genie Ontology | Apache Ossie (Incubating) | Palantir Foundry Ontology | Classical RDF / OWL |
|---|---|---|---|---|---|
| **Artifact Type** | Explicit workspace item (TMDL files) | Managed context layer (no definition file) | Open YAML specification (standard only) | Proprietary operational platform layer | W3C machine-readable formal logic files |
| **Scope & Governance** | Fabric workspace item | Unified layer governed by Unity Catalog permissions | Vendor-agnostic repo / portable spec | Enterprise operational digital twin | Global web / domain standard (IRIs) |
| **How It Is Built** | Authored in UI/TMDL or generated from a semantic model | Team governs UC assets; Genie auto-learns usage snippets | Hand-authored or vendor-exported YAML | Modeled with objects, links, actions & policies | Ontology engineering with classes & axioms |
| **Primary Consumer** | AI agents (via MCP) & Fabric data agents | Databricks Genie & external agents (via Genie One MCP) | Participating BI/AI tools & migration pipelines | Operational apps, humans, workflows & AI | Symbolic reasoners & GraphRAG systems |
| **World Assumption** | Closed-world (bound to data tables) | Closed-world (bound to Unity Catalog) | Schema / interchange spec | Operational closed-world + actions | Open-world (unstated ≠ false) |

---

## What an Ontology Is NOT

Clearing up misconceptions is half the battle when evaluating ontologies for your architecture:[^1]

- **Not an AI agent:** An ontology does not reason or answer questions on its own—it is structured context consumed *by* agents.
- **Not a database:** Even though Fabric allows attaching an optional graph database, the ontology itself is metadata and does not store your transactional or analytical rows.
- **Not a knowledge graph:** A knowledge graph stores *specific instances* and their links (`Invoice #4012 --billedTo--> Acme Corp`). An ontology defines the *schema of concepts and rules* (`Invoice --billedTo--> Customer`) that describe those instances.
- **Not a data dictionary:** Both promote shared business vocabulary, but a data dictionary is written for human readers, whereas an ontology is a structured technical specification built for machines, reasoners, or AI agents.
- **Not a replacement for a semantic model:** You cannot point standard Power BI reports directly at an ontology as a query engine (Real-Time Dashboards and entity exploration views in Fabric are narrow exceptions). The semantic model remains your query engine, calculation layer, and security boundary.

| Capability | Semantic Model | Data Platform Ontology |
|---|---|---|
| **Primary Audience** | BI reports, dashboards, Excel, apps, analysts, and AI | AI chatbots, Copilots, and autonomous data agents |
| **Query Execution Engine** | Yes (e.g., VertiPaq / DirectQuery DAX engine) | No — routes queries to underlying models or tables |
| **Security & Governance Logic** | Enforces Row-Level Security (RLS) / Object-Level Security | Inherits or defers security to underlying data/catalog |
| **Cross-Model Business Rules** | Limited to single-model descriptions & DAX logic | First-class natural-language rules spanning multiple assets |
| **Non-Table Concepts** | Must be physically modeled as tables or columns | Can define conceptual entities not yet backed by a table |

---

## Do You Still Need a Semantic Model—or an Ontology at All?

**Yes, you unequivocally still need a semantic model (or governed metric views).** In Microsoft BI especially, the semantic model remains the highest-leverage asset in your data estate—powering deterministic calculations, performance tuning, and security for every downstream report and AI query.[^1]

The sharper question for most data teams today is whether you need an ontology *right now*. Because platform ontologies are still maturing, the highest-ROI investments remain the timeless engineering fundamentals:[^1]

1. **Data quality and completeness:** No ontology can rescue inconsistent keys, broken pipelines, or missing business records.
2. **Strong semantic models and metric views:** Clean star schemas, unambiguous naming, verified measures, and certified assets pay dividends immediately for both humans and AI.
3. **Single source of truth to prevent semantic drift:** Keep every business definition in as few places as possible so rule changes propagate reliably.
4. **Lifecycle management (Git & CI/CD):** Treat semantic models, metric views, and future ontology definitions as version-controlled code with automated testing, deployment pipelines, and clear ownership.

Even if your team decides to wait before adopting a preview ontology artifact, the discipline ontologies demand—turning tribal business knowledge into explicit, structured documentation—will immediately elevate your analytics stack.[^1]

---

## Conclusion

Ontologies in Microsoft Fabric and Databricks represent an exciting evolution in **context engineering for AI**, giving agents a structured map of business concepts, relationships, and rules across sprawling data estates. At the same time, they diverge sharply from classical RDF/OWL ontologies—and from each other—making it essential to look past the buzzword and examine what each platform actually stores and executes.[^1]

Treat ontologies as a **complement to your semantic layer**, never a shortcut around it. Nail your data foundation, documentation, and semantic models first—and when your AI workflows genuinely outgrow single-model context, an ontology layer will have a rock-solid foundation to stand on.

---

## References

[^1]: [Ontology in simple terms: what is an ontology in Microsoft Fabric and Databricks? — Tabular Editor Blog](https://tabulareditor.com/blog/ontology-in-simple-terms-what-is-an-ontology-in-microsoft-fabric-and-databricks)

[^2]: [Ontology definition (TMDL) — Microsoft Fabric REST API Documentation](https://learn.microsoft.com/en-us/rest/api/fabric/articles/item-management/definitions/ontology-definition)

[^3]: [Genie Ontology — Databricks Documentation](https://docs.databricks.com/aws/en/genie/genie-ontology/)

[^4]: [What is ontology (preview)? — Microsoft Fabric IQ Documentation](https://learn.microsoft.com/en-us/fabric/iq/ontology/overview)

[^5]: [What is a semantic layer? — Tabular Editor Blog](https://tabulareditor.com/blog/what-is-a-semantic-layer)

[^6]: [Logic and Ontology — Stanford Encyclopedia of Philosophy](https://plato.stanford.edu/entries/logic-ontology/)

[^7]: [A Translation Approach to Portable Ontology Specifications — Thomas R. Gruber (1993)](https://tomgruber.org/writing/ontolingua-kaj-1993.pdf)

[^8]: [Knowledge Engineering: Principles and Methods — Rudi Studer, V. Richard Benjamins, Dieter Fensel (1998)](https://publikationen.bibliothek.kit.edu/189497/3003)

[^9]: [RDF 1.1 Concepts and Abstract Syntax — W3C Recommendation](https://www.w3.org/TR/rdf11-concepts/)

[^10]: [OWL 2 Web Ontology Language Primer — W3C Recommendation](https://www.w3.org/TR/owl2-primer/)

[^11]: [What is SNOMED CT? — SNOMED International](https://www.snomed.org/what-is-snomed-ct)

[^12]: [The Gene Ontology Resource](https://geneontology.org/)

[^13]: [AI-readiness and best practices for semantic models: a comprehensive guide — Tabular Editor Blog](https://tabulareditor.com/blog/ai-readiness-and-best-practices-for-semantic-models-a-comprehensive-guide)

[^14]: [Genie with Genie Ontology Delivers +16% Accuracy in Less Than Half the Tokens — Databricks Blog](https://www.databricks.com/blog/genie-genie-ontology-delivers-16-accuracy-less-half-tokens)

[^15]: [Reintroducing the SpaceParts Dataset — Tabular Editor Blog](https://tabulareditor.com/blog/reintroducing-the-spaceparts-dataset)

[^16]: [How to use metrics in Fabric Ontology — Microsoft Learn](https://learn.microsoft.com/en-us/fabric/iq/ontology/how-to-use-metrics)

[^17]: [How to use rules in Fabric Ontology — Microsoft Learn](https://learn.microsoft.com/en-us/fabric/iq/ontology/how-to-use-rules)

[^18]: [How to use the Ontology MCP server — Microsoft Learn](https://learn.microsoft.com/en-us/fabric/iq/ontology/how-to-use-ontology-mcp-server)

[^19]: [Equipping agents for the real world with Agent Skills — Anthropic Engineering](https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills)

[^20]: [Add an ontology as a source to a Fabric data agent — Microsoft Learn](https://learn.microsoft.com/en-us/fabric/data-science/data-agent-ontology-sources)

[^21]: [How to use the ontology graph — Microsoft Learn](https://learn.microsoft.com/en-us/fabric/iq/ontology/how-to-use-ontology-graph)

[^22]: [Unity Catalog Metric Views — Databricks Documentation](https://learn.microsoft.com/en-us/azure/databricks/business-semantics/metric-views/)

[^23]: [Apache Ossie (incubating) — Open Semantic Specification](https://ossie.apache.org/)

[^24]: [Palantir Foundry Ontology Overview — Palantir Documentation](https://www.palantir.com/docs/foundry/ontology/overview/)

[^25]: [Palantir Action Types Overview — Palantir Documentation](https://www.palantir.com/docs/foundry/action-types/overview/)
