# RxJS Knowledge Web

### Central navigation hub for our RxJS research and Construction Engine

> **GitHub + Markdown + Semantic Hyperlinks = Personal Knowledge Web**

Our knowledge is distributed across specialized repositories. This hub makes that knowledge navigable from one central place, without duplicating its content.

**Authors:** Hans Schenker and ChatGPT (OpenAI), collaborative knowledge engineering.  
**Baseline:** RxJS 7.8.2 for the Construction Engine; individual research repositories may have different version histories.  
**Established:** 2026-12-11.

## Mission

Each repository owns a distinct knowledge or implementation responsibility. Markdown documents describe the concepts, and Markdown hyperlinks establish navigable connections between them. Link descriptions explain the semantic relationships.

This hub is the central human-readable index for the CSE-related knowledge web, not a new runtime component, database or dependency of CSE. The detailed information remains in its respective repository.

## Start here

| Question | Entry point |
| --- | --- |
| What is RxJS as a computation model? | [RxJS from First Principles](https://github.com/hansschenker/rxjs-from-first-principles) |
| How do we complete the conceptual foundations of CSE? | [RxJS Conceptual Foundations](https://github.com/hansschenker/rxjs-cf) · [ADR-011](https://github.com/hansschenker/rxjs-cse-plan#adr-011--completion-of-the-conceptual-foundations) |
| What is our common reactive vocabulary? | [RxJS Vocabulary](https://github.com/hansschenker/rxjs-vocabulary) |
| How do we functionally parameterize reactive behavior? | [Functional Parameterization Model](https://github.com/hansschenker/rxjs-fpm) |
| How do we specify behavior? | [ROB-SN](https://github.com/hansschenker/rob-sn) |
| How do we represent and retrieve operator knowledge? | [OPS](https://github.com/hansschenker/rxjs-ops) · [Semantic Topology](https://github.com/hansschenker/rxjs-semantic-topology) · [RAG](https://github.com/hansschenker/rxjs-rag) |
| How do we express business intention? | [RIL](https://github.com/hansschenker/rxjs-ril) · [RIM](https://github.com/hansschenker/rxjs-rim) |
| How do we constrain an LLM's reactive interpretation? | [Structured Output](https://github.com/hansschenker/rxjs-structured-output) |
| How do we construct a reactive workflow? | [CSE](https://github.com/hansschenker/rxjs-cse) · [CSE Plan](https://github.com/hansschenker/rxjs-cse-plan) |
| How do we observe the executed workflow? | [DIM](https://github.com/hansschenker/rxjs-dim) · [Inspector](https://github.com/hansschenker/rxjs-inspector) |

## Repository index

Curated inventory: **40 repositories**, grouped by knowledge responsibility. The initial 37 were checked on 2026-12-11; rxjs-cf was added and its existence checked on 2026-12-12; rxjs-structured-output was added and its existence checked on 2026-12-13; rxjs-fpm was added and its initial documentation committed on 2026-12-14. This is not an exhaustive inventory of every personal GitHub repository, a dependency manifest, or a claim that each project is implemented and integrated.

### 1. Foundations and research

| Repository | Knowledge responsibility |
| --- | --- |
| [rxjs-inspired](https://github.com/hansschenker/rxjs-inspired) | Historical and intellectual foundations of Rx and RxJS. |
| [rxjs-from-first-principles](https://github.com/hansschenker/rxjs-from-first-principles) | The Reactive Computation Model and its first-principles teaching framework. |
| [rxjs-cf](https://github.com/hansschenker/rxjs-cf) | Conceptual Foundations (CF-01–CF-06): causality, consistency, composition algebra, global semantics, feedback, equivalence and correctness for CSE. |
| [rxjs-insights](https://github.com/hansschenker/rxjs-insights) | Consolidated conceptual insights from research and AI conversations. |
| [rxjs-knowledge](https://github.com/hansschenker/rxjs-knowledge) | Grouped historical RxJS notes and reference material. |

### 2. Vocabulary and classification

| Repository | Knowledge responsibility |
| --- | --- |
| [rxjs-vocabulary](https://github.com/hansschenker/rxjs-vocabulary) | Canonical vocabulary: Topology, Family, Strategy and Parameterization. |
| [rxjs-fpm](https://github.com/hansschenker/rxjs-fpm) | Functional Parameterization Model: semantically named unary functions, currying, partial application and composition of RxJS configuration responsibilities. |
| [rxjs-55-strategies](https://github.com/hansschenker/rxjs-55-strategies) | Reactive strategy families and their behavioral alternatives. |
| [rxjs-topology-policy](https://github.com/hansschenker/rxjs-topology-policy) | Relationship between reactive topology and execution policies. |

### 3. Notation and visualization

| Repository | Knowledge responsibility |
| --- | --- |
| [rxjs-rsn](https://github.com/hansschenker/rxjs-rsn) | RxJS Succinct Notation (RSN), a common notation for reactive concepts. |
| [rxjs-tdt](https://github.com/hansschenker/rxjs-tdt) | Typed Dataflow Topology: structural and typed workflow representations. |
| [rxjs-type-notation](https://github.com/hansschenker/rxjs-type-notation) | Compact notation for types and cardinality. |
| [rxjs-visual-grammar](https://github.com/hansschenker/rxjs-visual-grammar) | Visual vocabulary for explaining RxJS structures and behavior. |
| [rxjs-operator-supercard](https://github.com/hansschenker/rxjs-operator-supercard) | Integrated visual and semantic operator descriptions. |

### 4. Formal specification and verification

| Repository | Knowledge responsibility |
| --- | --- |
| [rob-sn](https://github.com/hansschenker/rob-sn) | Reactive Operator Behavior — Set Notation: state transitions and action policies. |
| [rxjs-formal-way](https://github.com/hansschenker/rxjs-formal-way) | Formal foundations for operators and compositional pipeline semantics. |
| [rxjs-operator-behavior-set-notation](https://github.com/hansschenker/rxjs-operator-behavior-set-notation) | Earlier exploration of operator behavior in set notation. |
| [rxjs-operator-mealy-tuples](https://github.com/hansschenker/rxjs-operator-mealy-tuples) | Mealy machine representation of operator behavior. |
| [rxjs-mealy-to-testcase](https://github.com/hansschenker/rxjs-mealy-to-testcase) | Derive test cases from formal behavioral specifications. |
| [rxjs-ltl](https://github.com/hansschenker/rxjs-ltl) | Temporal properties and verification obligations for reactive workflows. |
| [rxjs-bdd](https://github.com/hansschenker/rxjs-bdd) | Behavior-driven specification of reactive behavior. |

### 5. Semantic knowledge and retrieval

| Repository | Knowledge responsibility |
| --- | --- |
| [rxjs-ops](https://github.com/hansschenker/rxjs-ops) | Public API inventory and semantic knowledge templates. |
| [rxjs-operator-semantics](https://github.com/hansschenker/rxjs-operator-semantics) | Operator-specific semantic knowledge. |
| [rxjs-semantic-topology](https://github.com/hansschenker/rxjs-semantic-topology) | Typed semantic relationships and composition constraints between reactive concepts. |
| [rxjs-rag](https://github.com/hansschenker/rxjs-rag) | Retrieval of operator API, semantic knowledge and semantic topology for the Construction Engine. |

### 6. Reactive intention

| Repository | Knowledge responsibility |
| --- | --- |
| [rxjs-behavioral-language](https://github.com/hansschenker/rxjs-behavioral-language) | Controlled Reactive Gherkin and behavioral language research. |
| [rxjs-ril](https://github.com/hansschenker/rxjs-ril) | Reactive Intention Language: structured expression of business intention. |
| [rxjs-rim](https://github.com/hansschenker/rxjs-rim) | Reactive Intention Model: representation of the intended reactive behavior. |
| [rxjs-structured-output](https://github.com/hansschenker/rxjs-structured-output) | Schema-constrained LLM interpretation, candidate diagnostics and provider-independent adapters for reactive intention; SO-xx research. |
| [rxjs-semantic-grammar](https://github.com/hansschenker/rxjs-semantic-grammar) | Earlier semantic grammar research; refer to RIL and the CSE plan for the current Embedded DSL direction. |

### 7. Construction Engine

| Repository | Knowledge responsibility |
| --- | --- |
| [rxjs-cse](https://github.com/hansschenker/rxjs-cse) | Construction Engine: translate business intention into a semantically justified reactive workflow. |
| [rxjs-cse-plan](https://github.com/hansschenker/rxjs-cse-plan) | Architecture, roadmap, milestones and architectural decisions for CSE. |

### 8. Diagnostics, observation and replay

| Repository | Knowledge responsibility |
| --- | --- |
| [rxjs-dim](https://github.com/hansschenker/rxjs-dim) | Diagnostic Information Model: materialize notifications and enrich them with execution metadata. |
| [rxjs-inspector](https://github.com/hansschenker/rxjs-inspector) | Inspection of reactive behavior. |
| [rxjs-replay](https://github.com/hansschenker/rxjs-replay) | Recording and replay of reactive notification traces. |

### 9. Application architecture and experiments

| Repository | Knowledge responsibility |
| --- | --- |
| [rxjs-spa](https://github.com/hansschenker/rxjs-spa) | RxJS-first SPA architecture and functional reactive UI experiments. |
| [rxjs-scope](https://github.com/hansschenker/rxjs-scope) | Explicit subscription lifetime and scope management. |
| [rxjs-svg](https://github.com/hansschenker/rxjs-svg) | Reactive SVG examples, including animation and time-based behavior. |
| [rxjs-mario-782](https://github.com/hansschenker/rxjs-mario-782) | Modernized Mario example using RxJS 7.8.2; a candidate application case for reactive construction. |
| [rxjs-flyde](https://github.com/hansschenker/rxjs-flyde) | Visual reactive workflow and intention-editor exploration; optional research, not a required CSE feature. |

## Conceptual architecture

```mermaid
flowchart TD
    H["RxJS Knowledge Web<br/>Central navigation hub"]
    H --> F["Foundations and vocabulary"]
    H --> N["Notation and visualization"]
    H --> S["Formal specification"]
    H --> K["Semantic knowledge and retrieval"]
    H --> I["Reactive intention"]
    H --> C["Construction Engine"]
    H --> D["Diagnostics"]
    H --> A["Applications and experiments"]
    F -.-> S
    F -.-> K
    N -.-> S
    S -.-> K
    K -.-> C
    I -.-> C
    C -.-> D
    S -.-> D
    A -.-> I
    A -.-> D
```

Solid arrows indicate central navigation; dotted arrows illustrate conceptual relationships, not software imports or implemented integrations.

## Separation of responsibilities

| Repository | Responsibility |
| --- | --- |
| rxjs-knowledge-web | Navigate knowledge at repository level |
| rxjs-semantic-topology | Connect reactive semantic concepts |
| rxjs-rag | Retrieve machine-readable knowledge |
| rxjs-fpm | Compose semantic parameterizations for reactive behaviors |
| rxjs-cse | Apply knowledge to construct workflows |
| rxjs-dim | Represent observed reactive computation |

The Knowledge Web provides navigation for humans and LLMs. The Semantic Topology and RAG have their own machine-readable semantics and retrieval contracts. The Markdown hub does not replace either of them.

## Repository registration convention

**Agreed 2026-12-11: whenever we create a new repository related to RxJS CSE, we register it in this central hub. The index entry must be a direct Markdown hyperlink to the newly created GitHub repository.**

A new related repository is not considered fully documented until it has a central index entry. This is part of the repository creation workflow, not a separate task to postpone.

1. Create the repository and document its distinct responsibility.
2. Add a row in the appropriate knowledge dimension of this README. Use the canonical GitHub repository URL, not a former repository name or a link to a different repository.
3. Include a concise explanation of why it belongs in the knowledge web. Add a new knowledge dimension only when needed.
4. In the new repository README, include a backlink to this central hub and contextual links to related repositories.
5. Check that links refer to existing repositories, avoid duplicates, update the index count if maintained, and commit the documentation changes.
6. Report the repository and hub updates. If permissions or a missing repository prevent registration, report the incomplete step rather than silently omitting it.

### Markdown entry template (in the hub)

```markdown
| [repository-name](https://github.com/hansschenker/repository-name) | Distinct knowledge responsibility and relationship to CSE. |
```

### Backlink template (in each new repository)

```markdown
## Related Repositories

- [RxJS Knowledge Web](https://github.com/hansschenker/rxjs-knowledge-web) — central navigation hub for our interconnected RxJS repositories.
```

Add contextual hyperlinks where they help explain a concept. The hub is not the only navigation path; local semantic links remain valuable.

```text
Central Hub         -> Knowledge Repository
Knowledge Repository -> Central Hub
Knowledge Repository -> Related Knowledge Repository
```

### Maintenance

Use this README as the canonical repository-level index. When a repository is renamed, update its canonical link here and correct affected contextual links as appropriate. Retain historical research where useful, labeling it as such rather than implying it is current architecture. Do not copy all repository content into the hub.

The initial index does not assert that all older repositories already contain backlinks. Add those gradually as their documentation is revisited. New CSE-related repositories should follow the convention immediately.

## Working principle

**One repository per knowledge responsibility. One central hub for navigation. Semantic hyperlinks connect the knowledge.**

No build process or additional software is required.
