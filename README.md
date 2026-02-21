## judgment-structure-core
Core architecture for externalizing AI decision logic using Ontology, DSL, and Behavior Trees.

Most AI platforms are built around one question: **How do we make the model smarter?**
Accuracy. Speed. Automation.

This repository is built around a different question:

> **Where does judgment reside?**
> In the model? In code? Or in implicit operational rules?

**Decision-Oriented Signal Platform (DOSP)** proposes a structural answer:

* Do not center the model.
* Center **judgment**.
* **Externalize** judgment from the model into explicit, auditable structures.

This README explains the core design and how the three layers—**Ontology**, **DSL**, and **Behavior Trees**—work together to build decision systems that are **explainable, auditable, and fail-closed by design**.

---

## Why This Exists

In conventional ML systems, judgment typically ends up embedded in:

* model weights
* threshold logic
* application code
* operational rules

This leads to recurring failures in real deployments:

* **Unclear ownership:** who decided the criteria, and when?
* **No separation of concerns:** explanation (how computed) vs justification (why acceptable)
* **High change cost:** small policy changes require code changes
* **Weak auditability:** diffs show implementation changes, not decision changes
* **Fail-open drift:** systems keep acting under uncertainty

DOSP’s principle is simple:

> **Judgment must not be a side effect of computation.**
> **Judgment must be managed as a first-class structure.**

---

## Core Architecture (Three Layers)

| Layer             | Responsibility                       | What it externalizes                                   |
| ----------------- | ------------------------------------ | ------------------------------------------------------ |
| **Ontology**      | Fixes semantic boundaries            | “What does *Visit* / *VIP* / *High Risk* mean?”        |
| **DSL**           | Declares decision rules as contracts | “When X holds, do Y.”                                  |
| **Behavior Tree** | Defines execution topology           | “In what order do we evaluate, branch, and fall back?” |

Together, these layers enable:

* complete **externalization of judgment**
* separation of **Explanation** vs **Justification**
* institutionalized **fail-closed** execution
* full **auditability** (what, why, when, who)
* safe and accountable **automation**

---

## Conceptual Pipeline

### Conventional (model-centric)

```
Data → Model → Score → Threshold → Action
```

### DOSP (judgment-centric)

```
Data → Signal → Decision Structure → Action
```

The model does not disappear. Its role changes:

* **Old:** model = decision maker
* **New:** model = signal generator

Final decisions are made by **external structures** (DSL + Behavior Tree), grounded in **fixed semantics** (Ontology).

---

## Repository Contents (Suggested Structure)

You can adapt this layout, but this is the intended separation of concerns:

```
.
├─ ontology/
│  ├─ concepts.md
│  ├─ definitions.yaml
│  └─ examples/
├─ contracts/
│  ├─ rules/                # DSL decision contracts
│  │  ├─ high_value_user.yaml
│  │  └─ ...
│  └─ schemas/              # validation schemas for contracts
├─ behavior_trees/
│  ├─ trees/
│  │  ├─ offer_decision.tree
│  │  └─ ...
│  └─ examples/
├─ signals/
│  ├─ specs/
│  └─ providers/
├─ docs/
│  ├─ philosophy.md
│  ├─ auditability.md
│  └─ fail_closed.md
└─ README.md
```

---

## Ontology: Fix Meaning Boundaries

Ontology defines what categories mean before any rule is written.

Example definitions (illustrative):

* **Visit** → Stay inside facility geofence for 3 continuous minutes
* **Zone Roaming** → Transition between two different zone IDs within 10 minutes
* **High Purchase Intent** → intent score ≥ 0.8 over the last 24h
* **VIP Tier** → top 5% purchase amount over the last 90 days
* **Anomaly** → deviation > 3σ from 8-week moving average
* **High Risk** → risk score ≥ 0.7 AND consecutive negative signals

Without fixed ontology:

* signal meanings drift across teams
* KPIs change retroactively
* model updates change semantics
* justification becomes impossible
* audits fail

**Ontology is the coordinate system of the decision world.**

---

## DSL: Decision Contracts (Not “Config”)

Decisions should not be embedded in code.

Instead, DOSP writes decisions as **Decision Contracts**:

```yaml
rule: high_value_user
when:
  - signal: purchase_intent
    op: ">="
    value: 0.8
then:
  action: issue_voucher
```

Why this matters:

* readable to non-engineers
* auditable diffs represent **judgment changes**
* versionable + approvable
* validatable before execution
* compatible with **fail-closed**

> **DSL = Decision Contract**
> Not a configuration file.

---

## Behavior Trees: Make Execution Topology Explicit

Even with Ontology and DSL, one question remains:

> **In what order are decisions evaluated?**

In practice, decision logic is multi-stage:

* VIP?
* intent high?
* risk acceptable?
* distribution limits reached?
* exceptions?

Order matters. If implicit, opacity returns.

Behavior Trees encode order, branching, and fallback structurally:

```text
Selector
 ├─ Check High Intent
 │   └─ Issue Offer
 └─ Check Medium Intent
     └─ Log Only
```

Behavior Trees provide:

* explicit evaluation order
* visible branching + fallback
* termination rules
* fail-closed propagation
* reusable subtrees

---

## Operational Principles

### Fail-Closed by Default

If required signals are missing, invalid, or uncertain beyond policy:

* **do not act**
* produce an auditable reason
* keep the system safe

### Separate Explanation vs Justification

* **Explanation:** how signals were computed (model/provider responsibility)
* **Justification:** why the action was taken (ontology + DSL + BT responsibility)

### Auditable Everything

The system should be able to answer:

* What ontology definition applied?
* What rule was evaluated?
* In what order?
* Where did the execution stop?
* Who changed what and when?

---

## Getting Started (Minimal)

1. Define ontology boundaries under `ontology/`
2. Write decision contracts under `contracts/rules/`
3. Assemble execution topology under `behavior_trees/trees/`
4. Connect signal providers under `signals/providers/`
5. Run evaluation: **Signals → BT execution → Action**

> This repo is architecture-first: treat rules and trees as versioned assets.

---

## Example: “Offer Issuance” Policy (Conceptual)

**Goal:** issue a voucher only when intent is high and risk is acceptable; otherwise fallback to logging.

* Ontology defines *High Intent*, *High Risk*, *Visit*, etc.
* DSL declares rules
* Behavior Tree defines evaluation order and fallback paths

Result:

* decisions are not buried in model weights or code
* policy evolution is auditable and reviewable
* uncertain cases fail-closed

---

## Roadmap (Optional)

* Contract schemas + CI validation
* Signed approvals for decision contracts
* BT visualization tooling
* Audit log format + replay
* Simulation harness for policy changes
* Policy diff reports (“risk tolerance changed from 0.8 → 0.7”)

---

## License

Choose an appropriate license (e.g., MIT / Apache-2.0) and add it here.
