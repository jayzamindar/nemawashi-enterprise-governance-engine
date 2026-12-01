# Nemawashi: Enterprise Multi-Agent Governance Engine

[![CI Pipeline](https://github.com/jayzamindar/nemawashi-enterprise-governance-engine/actions/workflows/ci.yml/badge.svg)](https://github.com/jayzamindar/nemawashi-enterprise-governance-engine/actions/workflows/ci.yml)
[![Release v1.1.0](https://img.shields.io/badge/Release-v1.1.0-blue.svg)](https://github.com/jayzamindar/nemawashi-enterprise-governance-engine/releases/tag/v1.1.0)
[![Python 3.12+](https://img.shields.io/badge/Python-3.12%2B-3776AB.svg)](https://www.python.org/downloads/)
[![Coverage 90.07%](https://img.shields.io/badge/Coverage-90.07%25-brightgreen.svg)](docs/PRODUCTION_READINESS_REPORT.md)
[![LangGraph](https://img.shields.io/badge/Orchestrator-LangGraph-purple.svg)](https://github.com/langchain-ai/langgraph)
[![Pydantic v2](https://img.shields.io/badge/Data_Contracts-Pydantic_v2-red.svg)](https://docs.pydantic.dev/)
[![FastAPI](https://img.shields.io/badge/API_Gateway-FastAPI-009688.svg)](https://fastapi.tiangolo.com/)
[![Gemini 2.5 Flash](https://img.shields.io/badge/LLM-Gemini_2.5_Flash-4285F4.svg)](https://ai.google.dev/)
[![Multi-Cloud AWS & Azure](https://img.shields.io/badge/Cloud-AWS_%26_Azure-FF9900.svg)](docs/DEPLOYMENT_AWS.md)

An enterprise-grade governance engine that implements **Nemawashi** (根回し) — the authentic Japanese organizational consensus-building process — across autonomous agent swarms before any production, financial, or sensitive cloud infrastructure mutation occurs.

---

## What This Project Does & Why It Matters

- **The Problem (Unchecked Autonomous Agent Risk):** Autonomous AI agents (DevOps, SRE, FinOps, Data bots) can hallucinate, misunderstand blast radius, or act on prompt-injected inputs—risking unilateral production outages, runaway GPU/cloud spend, dropped databases, or wide-open `0.0.0.0/0` security groups.
- **The Solution (Automated Nemawashi 根回し Pre-Execution Boardroom):** `nemawashi-governance-engine` acts as a zero-trust, deterministic-first pre-execution gatekeeper. Before any high-stakes infrastructure, financial, or security mutation executes, every proposal must pass deterministic policy rules (`EnterpriseRulesConfig`), clear a sequential 4-stakeholder + Consensus Arbiter deliberation circle (**Security Guardian**, **Compliance Arbiter**, **FinOps Arbiter**, **SRE Sentinel**, and **Consensus Arbiter**) exchanging frozen `StructuredAgentVote` contracts on a LangGraph `StateGraph`, pass bounded cost/revision checks or cryptographic Human-in-the-Loop (`POST /resume`) sign-off, and record a tamper-evident SHA-256 hash-chained audit entry.

### Real-World Enterprise Use Cases

| Use Case | Governance Risk Addressed | How Nemawashi Enforces Control |
|---|---|---|
| **1. Autonomous Cloud & Kubernetes Operations** | Risky instance terminations, unapproved region failovers, or wide-open `0.0.0.0/0` firewall rules. | Deterministic `policy_precheck_node` blocks prohibited actions/targets immediately; `SRESentinelAgent` enforces canary & rollback guardrails. |
| **2. Automated FinOps & Cost Optimization** | Runaway GPU/compute scaling proposals exceeding monthly team budgets. | `FinOpsArbiterAgent` flags budget overruns (`MITIGATE`), routing to `CostOptimizationAgent` to propose right-sized/spot alternatives before re-evaluation. |
| **3. Database & Schema Migrations** | Destructive DDL changes (`DROP`/`TRUNCATE`) without verified backups or compliance review. | `ComplianceArbiterAgent` and `SRESentinelAgent` require backup/rollback parameters and escalate high-blast-radius changes for human sign-off. |
| **4. IAM & Zero-Trust Security Changes** | Wildcard permissions, privilege escalation, or secret exposure in infrastructure changes. | `SecurityGuardianAgent` vetoes or flags privileged mutations, escalating via `_state_hmac` to cryptographic `POST /resume` security reviewers. |

---

## Executive Summary & Verified Engineering Scorecard (`v1.1.0` / `v1.3.1` Governance Standard)

In enterprise Japanese leadership, *Nemawashi* (根回し) refers to laying groundwork, building informal alignment, and establishing cross-functional consensus prior to executing a high-stakes initiative. Applied to autonomous agent swarms (DevOps, SRE, FinOps, Data Bots), **Nemawashi enforces zero unilateral action**:
- No single bot can unilaterally scale expensive GPU clusters, drop databases, open firewall ports `0.0.0.0/0`, or modify IAM roles.
- Every proposal must clear a sequential circle of specialized stakeholder personas (**Security Guardian**, **Compliance Arbiter**, **FinOps Arbiter**, **SRE Sentinel**, and **Consensus Arbiter**), each accumulating upstream context and proposing concrete mitigations.
- Deliberation is governed by frozen, strongly-typed `StructuredAgentVote` contracts (`ConfigDict(extra="forbid", frozen=True)`) on a LangGraph `StateGraph` with monomorphic `Annotated` reducers.

| Verification Dimension | Verified Metric / Gate | Status | Evidence Artifact |
|---|---|---|---|
| **Release Tag & Standard** | `v1.1.0` + `v1.3.1` Governance Parity | Certified | [PRODUCTION_READINESS_REPORT.md](docs/PRODUCTION_READINESS_REPORT.md) |
| **Automated Test Suite** | `100 passed` across 11 test suites (`pytest-timeout=15s`) | 100% Pass | [tests/](tests/) |
| **Code Coverage Gate** | `90.07%` (`--cov-fail-under=90` enforced) | Passed | [pyproject.toml](pyproject.toml) |
| **Source Package Scope** | `20` Python source files (`mypy src/` strict clean, `ruff` clean) | Verified | [src/nemawashi/](src/nemawashi/) |
| **Remediation Backlog** | `11/11` (`REM-001`–`REM-011`, `0` open tickets) | 100% Mitigated | [AUDIT_REMEDIATION_LOG.md](AUDIT_REMEDIATION_LOG.md) |
| **CI/CD & Container Parity** | Live GitHub Actions CI + `python:3.12-slim` (`UID 10001`) | Passing | [.github/workflows/ci.yml](.github/workflows/ci.yml) |
| **Cloud Deployment Targets** | AWS (EC2 Free Tier + ECS Fargate/EFS) & Azure (ACA + AKS) | Ready | [DEPLOYMENT_AWS.md](docs/DEPLOYMENT_AWS.md) \| [DEPLOYMENT_AZURE.md](docs/DEPLOYMENT_AZURE.md) |

---

## Annotated Repository Structure

```text
Nemawashi-Governance-Engine/
├── GEMINI.md                              # Master Engineering Constitution (v1.3.1, synced w/ CLAUDE.md & .cursorrules)
├── CLAUDE.md                              # Claude Code synchronized Principal Architect Constitution (v1.3.1)
├── .cursorrules                           # Cursor synchronized Principal Architect Constitution (v1.3.1)
├── Enterprise_Blueprint.md                # Master Production Elevation Blueprint, 10 DoD Tenets & Section 4 Reference
├── AUDIT_REMEDIATION_LOG.md               # Forensic Audit, REM-001..REM-011 Tickets & Section 3 FinOps Ledger
├── BUILD_PROMPTS.md                       # 10 Deterministic Self-Contained Build Prompts (BUILD-PROMPT-01..10)
├── PROJECT_MAP.md                         # Compact (<60-line) Repository Index
├── CHEATSHEET.md                          # Principal AI Architect & Security Screen-Share Cheatsheet
├── modular_prompt.md                      # Centralized Stakeholder Prompt Registry synchronized with prompts/
├── pyproject.toml                         # PEP 517/621 metadata, dependencies, ruff/mypy/pytest-timeout/cov config
├── requirements.txt                       # Core & dev Python dependency lock list
├── Dockerfile                             # Non-root (UID 10001) python:3.12-slim container image (/health probe)
├── docker-compose.yml                     # Local container stack (gateway + test profile)
├── docker-compose.prod.yml                # Hardened production override (ENVIRONMENT=production, 2048m ceiling)
├── .env.example                           # Environment variable template (GEMINI_API_KEY, NEMAWASHI_*)
├── .github/workflows/ci.yml               # GitHub Actions CI (ruff, mypy, pytest --cov-fail-under=90, Docker verify)
├── src/nemawashi/                         # Core Governance Engine Package (20 Python source files)
│   ├── __init__.py                        # Package version and root exports
│   ├── main.py                            # FastAPI gateway (/health, /ready, /resume HMAC gate, 10MB cap) & Rich CLI
│   ├── core/
│   │   ├── models.py                      # Frozen Pydantic v2 contracts (AgentProposal, StructuredAgentVote, AuditRecord)
│   │   ├── state.py                       # NemawashiState TypedDict + monomorphic Annotated reducers
│   │   ├── graph.py                       # LangGraph StateGraph topology, consensus_router, & _state_hmac checkpoints
│   │   ├── engine.py                      # NemawashiEngine facade (evaluate_proposal, resume_proposal w/ FileLock)
│   │   └── cache.py                       # SemanticProposalCache (hashlib.sha256 embeddings, 24h TTL, FileLock)
│   ├── agents/
│   │   ├── base.py                        # BaseGovernanceAgent (Gemini response_schema, XML sanitize, circuit breakers)
│   │   ├── security.py                    # SecurityGuardianAgent (zero-trust, ingress, IAM, secret exposure)
│   │   ├── compliance.py                  # ComplianceArbiterAgent (GDPR, HIPAA, PCI-DSS, SOC 2)
│   │   ├── finops.py                      # FinOpsArbiterAgent (budget thresholds & cost-mitigation rules)
│   │   ├── reliability.py                 # SRESentinelAgent (blast radius, canary, rollback rules)
│   │   ├── arbiter.py                     # ConsensusArbiterAgent (vote synthesis, risk score, HITL escalation)
│   │   └── optimizer.py                   # CostOptimizationAgent (immutable model_copy spot/storage rightsizing)
│   ├── audit/
│   │   └── ledger.py                      # commit_chained_audit_ledger_node (SHA-256 JSONL, FileLock, 500MB/30d rotation)
│   └── policies/
│       ├── policy_engine.py               # Fail-closed EnterpriseRulesConfig evaluator (NFKC + casefold)
│       └── enterprise_rules.json          # Declarative prohibited actions, sensitive targets & cost thresholds
├── prompts/                               # Modular Stakeholder System Prompts (path-traversal isolated)
│   ├── security_stakeholder.md            # Security Guardian persona prompt (PER-03)
│   ├── compliance_stakeholder.md          # Compliance & Legal Arbiter persona prompt (PER-04)
│   ├── finops_stakeholder.md              # FinOps Arbiter persona prompt (PER-05)
│   └── sre_stakeholder.md                 # SRE Sentinel persona prompt (PER-06)
├── tests/                                 # 11 Automated Test Suites (100 passed, 90.07% coverage)
│   ├── test_agents.py                     # Stakeholder agent evaluation & token accounting
│   ├── test_audit_chain.py                # SHA-256 chained ledger integrity, rotation & tamper detection
│   ├── test_cache.py                      # Semantic cache hit/miss, SHA-256 determinism, TTL & rules_hash
│   ├── test_e2e_scenarios.py              # End-to-end multi-round deliberation & HITL scenarios
│   ├── test_gateway_auth.py               # FastAPI /resume HMAC, TTL, nonce replay, 10MB limit & FileLock concurrency
│   ├── test_gemini_schema.py              # OpenAPI 3.0 response_schema sanitization & offline fallback
│   ├── test_langgraph_routing.py          # StateGraph conditional routing & watchdog circuit breaker
│   ├── test_models.py                     # Frozen Pydantic v2 contracts, proposal_id regex & ActionType
│   ├── test_optimizer.py                  # Immutable CostOptimizationAgent rightsizing
│   ├── test_policy_engine.py              # Fail-closed EnterpriseRulesConfig & NFKC homoglyph defense
│   └── test_state_reducers.py             # Monomorphic append_vote reducer & deep-copy invariants
├── docs/                                  # Architecture, Requirements, Deployment & ADR Specifications
│   ├── ARCHITECTURE.md                    # C4 System Context, State Reducers & Persistence Architecture (v1.3.1)
│   ├── MANUAL_TESTING_GUIDE.md            # Copy-Pasteable QA & Verification Runbook (PowerShell & Bash)
│   ├── TRD.md                             # Technical Requirements: Schemas, State Channels, Crypto Formulas
│   ├── PRD.md                             # Product Requirements: Goals, KPIs, Scope, Compliance
│   ├── URD.md                             # User Requirements: Personas, RACI, Use Cases (UC-01..UC-08)
│   ├── IMPLEMENTATION_PLAN.md             # Phased TDD Engineering Roadmap & Verification Gates
│   ├── PRODUCTION_READINESS_REPORT.md     # Production Gate Report (GO: 100/100 Tests, 90.07% Coverage)
│   ├── DEPLOYMENT_AWS.md                  # AWS EC2 Free Tier & ECS Fargate + EFS Deployment Guide
│   ├── DEPLOYMENT_AZURE.md                # Azure Container Apps (ACA) & AKS Deployment Guide
│   ├── PROMPT.md                          # Original Engineering Prompt Archive
│   ├── Repo_Baseline_AuditReport.md       # Baseline Forensic Repository Audit Report
│   └── adr/                               # Architecture Decision Records (ADR-001 through ADR-006)
│       ├── ADR-001-deepseek-architecture-notes.md
│       ├── ADR-002-qwen-compliance-audit.md
│       ├── ADR-003-llama-review-notes.md
│       ├── ADR-004-sequential-nemawashi-consensus.md
│       ├── ADR-005-monomorphic-state-reducers.md
│       └── ADR-006-async-hmac-hitl-gateway.md
├── audit_logs/                            # Runtime JSONL SHA-256 chained audit ledger (NEMAWASHI_AUDIT_LOG_DIR)
├── cache/                                 # Runtime semantic vector cache JSON (NEMAWASHI_CACHE_DIR)
└── storage/suspended_states/              # Runtime _state_hmac HITL checkpoints (NEMAWASHI_STATE_DIR)
```

---

## System Architecture Flow & Visual Walkthrough

### `1a.` End-to-End LangGraph System Architecture Flow

```mermaid
flowchart LR
    N0["0. Proposal Intake<br/>(NemawashiEngine / CLI)"] --> N1["1. T001 intake_proposal_node<br/>(Frozen Pydantic v2)"]
    N1 --> N2["2. T002 policy_precheck_node<br/>(NFKC + EnterpriseRulesConfig)"]
    N2 --> N3["3. T003 semantic_cache_check_node<br/>(SHA-256 Cosine >= 0.95, 24h TTL)"]
    N3 --> N4["4. T004 security_stakeholder_node"]
    N4 --> N5["5. T005 compliance_stakeholder_node"]
    N5 --> N6["6. T006 finops_stakeholder_node"]
    N6 --> N7["7. T007 reliability_stakeholder_node"]
    N7 --> N8["8. T008 arbiter_synthesis_node<br/>(ConsensusArbiterAgent)"]
    N8 --> N9{"9. T009 consensus_router<br/>(Watchdog current_round > max_rounds)"}
    N9 --> N10["10. T010 cost_optimization /<br/>deliberation_revision /<br/>interactive_human_gatekeeper<br/>(/resume HMAC + <=300s TTL + nonce)"]
    N9 --> N11["11. T011 commit_chained_audit_ledger_node<br/>(SHA-256 JSONL Chain + FileLock)"]
    N10 --> N11
```

### `1b.` LangGraph Node & Pipeline Task Table (`T001`–`T011`)

| Task ID | LangGraph Node / Router | Source Module | Execution Mode | Enforced Security / Consensus Invariant |
|---|---|---|---|---|
| `T001` | `intake_proposal_node` | [`core/graph.py`](src/nemawashi/core/graph.py), [`core/models.py`](src/nemawashi/core/models.py) | Deterministic | Validates frozen `AgentProposal` (`extra="forbid"`, `proposal_id` regex `^[a-zA-Z0-9_-]{1,128}$`, bounded parameters). |
| `T002` | `policy_precheck_node` | [`policies/policy_engine.py`](src/nemawashi/policies/policy_engine.py) | Deterministic | Fail-closed `EnterpriseRulesConfig` (`CatalogNotFoundError`) + Unicode NFKC + `.strip().casefold()` normalization. |
| `T003` | `semantic_cache_check_node` | [`core/cache.py`](src/nemawashi/core/cache.py) | Deterministic | `hashlib.sha256` vector similarity ($\ge 0.95$), 24h TTL pruning, `rules_hash` binding, `FileLock`; bypassed when `current_round > 1`. |
| `T004` | `security_stakeholder_node` | [`agents/security.py`](src/nemawashi/agents/security.py), [`agents/base.py`](src/nemawashi/agents/base.py) | Dual-Mode (Gemini / Offline) | Zero-trust/IAM/secret review; `<untrusted_proposal_data>` XML stripping; sanitized `response_schema`; `append_vote` reducer. |
| `T005` | `compliance_stakeholder_node` | [`agents/compliance.py`](src/nemawashi/agents/compliance.py), [`agents/base.py`](src/nemawashi/agents/base.py) | Dual-Mode (Gemini / Offline) | GDPR/HIPAA/PCI-DSS/SOC 2 review; inherits upstream `stakeholder_votes` via `StructuredAgentVote` only. |
| `T006` | `finops_stakeholder_node` | [`agents/finops.py`](src/nemawashi/agents/finops.py), [`agents/base.py`](src/nemawashi/agents/base.py) | Dual-Mode (Gemini / Offline) | Budget & cost-mitigation review; enforces `MAX_SESSION_TOKEN_BUDGET` (500,000) & `DAILY_API_COST_LIMIT_USD` (\$10.00). |
| `T007` | `reliability_stakeholder_node` | [`agents/reliability.py`](src/nemawashi/agents/reliability.py), [`agents/base.py`](src/nemawashi/agents/base.py) | Dual-Mode (Gemini / Offline) | Blast radius, canary & rollback review; accumulates tokens/cost via `accumulate_tokens` & `accumulate_costs`. |
| `T008` | `arbiter_synthesis_node` | [`agents/arbiter.py`](src/nemawashi/agents/arbiter.py) | Deterministic | Synthesizes 4 frozen votes into `Resolution` (`verdict`, composite risk score, `requires_revision` when `current_round < max_rounds`). |
| `T009` | `consensus_router` | [`core/graph.py`](src/nemawashi/core/graph.py) | Deterministic | Evaluates `current_round > max_rounds` first (watchdog VETO); dispatches VETO, CostOpt, Revision, HITL, or Ledger. |
| `T010` | `cost_optimization_agent_node` / `deliberation_revision_node` / `interactive_human_gatekeeper_node` | [`agents/optimizer.py`](src/nemawashi/agents/optimizer.py), [`core/graph.py`](src/nemawashi/core/graph.py), [`main.py`](src/nemawashi/main.py) | Deterministic | `model_copy` optimization; slate reset (`{}`) + `policy_precheck_node` re-entry; or `_state_hmac` suspend + `POST /resume` HMAC/TTL/nonce. |
| `T011` | `commit_chained_audit_ledger_node` | [`audit/ledger.py`](src/nemawashi/audit/ledger.py) | Deterministic | Sole terminal node preceding `END`; acquires `FileLock`, seals SHA-256 JSONL block with `vote_history`, enforces 500MB/30d rotation. |

### `1c.` Main Orchestration Walkthrough & 4-Bullet Live Screen-Share Guide

`build_nemawashi_graph()` in [`src/nemawashi/core/graph.py`](src/nemawashi/core/graph.py) compiles the deterministic `StateGraph(NemawashiState)` invoked by `NemawashiEngine` in [`src/nemawashi/core/engine.py`](src/nemawashi/core/engine.py). Every execution enters `intake_proposal_node`, clears deterministic policy pre-checks (`policy_precheck_node`), checks the Round-1 semantic cache (`semantic_cache_check_node`), traverses the 4 sequential stakeholder nodes, synthesizes a `Resolution` in `arbiter_synthesis_node`, and routes via `consensus_router` to either immediate VETO, bounded cost optimization/revision, asynchronous HITL suspension, or the terminal SHA-256 ledger (`commit_chained_audit_ledger_node`).

**Live Screen-Share Guide (4 Code Touchpoints):**
1. **State Reducers & Immutability:** Open [`src/nemawashi/core/state.py`](src/nemawashi/core/state.py) and [`src/nemawashi/core/models.py`](src/nemawashi/core/models.py) to inspect `append_vote` (rejects `list`/`tuple` with `TypeError` and deep-copies) and `ConfigDict(extra="forbid", frozen=True)`.
2. **Graph Topology & Watchdog:** Open `consensus_router` and `build_nemawashi_graph()` in [`src/nemawashi/core/graph.py`](src/nemawashi/core/graph.py) to show `current_round > max_rounds` evaluated first and `deliberation_revision_node` resetting `stakeholder_votes`/`stakeholder_map` back into `policy_precheck_node`.
3. **Gemini Schema Sanitization & Prompt Isolation:** Open [`src/nemawashi/agents/base.py`](src/nemawashi/agents/base.py) to trace `sanitize_untrusted_text()` (`<untrusted_proposal_data>`), `clean_gemini_schema()` (`ALLOWED_GEMINI_FIELDS`), and the token/cost circuit breakers.
4. **Cryptographic HITL & Chained Ledger:** Open [`src/nemawashi/main.py`](src/nemawashi/main.py) (`POST /resume` canonical JSON HMAC + `<= 300s` TTL + nonce) and [`src/nemawashi/audit/ledger.py`](src/nemawashi/audit/ledger.py) (`FileLock` + SHA-256 JSONL chain).

### `1d.` Consensus & HITL Lifecycle State Machine

```mermaid
stateDiagram-v2
    [*] --> Intake: 0. Submit AgentProposal
    Intake --> PolicyPrecheck: 1. intake_proposal_node
    PolicyPrecheck --> ImmediateVeto: 2. Policy Fail / CatalogNotFoundError
    PolicyPrecheck --> SemanticCacheCheck: 3. Policy Pass (round == 1)
    PolicyPrecheck --> ConsensusCircle: 4. Policy Pass (round > 1)
    SemanticCacheCheck --> ChainedLedger: 5. Cache Hit (cosine >= 0.95)
    SemanticCacheCheck --> ConsensusCircle: 6. Cache Miss
    ConsensusCircle --> ArbiterSynthesis: 7. Collect 4 StructuredAgentVote
    ArbiterSynthesis --> ChainedLedger: 8. UNANIMOUS_CONSENSUS / CONDITIONAL_ALIGNMENT
    ArbiterSynthesis --> RevisionLoop: 9. CONDITIONAL_ALIGNMENT (requires_revision) / CostOpt
    RevisionLoop --> PolicyPrecheck: 10. Slate Reset & Round Increment
    ArbiterSynthesis --> ImmediateVeto: 11. CONSENSUS_VETO / current_round > max_rounds
    ArbiterSynthesis --> SUSPENDED_HITL: 12. HUMAN_IN_THE_LOOP_ESCALATION (_state_hmac)
    SUSPENDED_HITL --> RESUMED: 13. POST /resume (HMAC-SHA256, <=300s TTL, nonce)
    RESUMED --> ChainedLedger: 14. Apply Operator Decision
    ImmediateVeto --> ChainedLedger: 15. execution_permitted = False
    ChainedLedger --> [*]: 16. Sealed SHA-256 JSONL Block
```

### `1e.` End-to-End Sequence Diagram

```mermaid
sequenceDiagram
    participant Caller as Caller / Operator
    participant Engine as NemawashiEngine
    participant PolicyCache as PolicyEngine & SemanticProposalCache
    participant Circle as Stakeholder Circle (4 Agents + Gemini/Offline)
    participant Arbiter as ConsensusArbiterAgent
    participant HITL as HITL Gatekeeper (/resume)
    participant Ledger as ChainedAuditLedger

    Caller->>Engine: 0. evaluate_proposal(AgentProposal)
    Engine->>PolicyCache: 1. evaluate_proposal_policies(proposal)
    alt Policy Violation or Catalog Missing
        PolicyCache-->>Engine: 2. policy_passed = False (Fail-Closed VETO)
        Engine->>Ledger: 3. commit_chained_audit_ledger_node(execution_permitted=False)
    else Policy Passed (Round 1)
        PolicyCache->>PolicyCache: 4. lookup(SHA-256 embedding, rules_hash, TTL <= 24h)
        alt Cache Hit (cosine >= 0.95)
            PolicyCache-->>Engine: 5. Restore Resolution & stakeholder_votes
            Engine->>Ledger: 6. commit_chained_audit_ledger_node(cache_hit=True)
        else Cache Miss
            Engine->>Circle: 7. Security -> Compliance -> FinOps -> SRE (StructuredAgentVote)
            Circle-->>Arbiter: 8. 4 frozen votes + token/cost usage
            Arbiter-->>Engine: 9. Resolution verdict & risk score
            alt HUMAN_IN_THE_LOOP_ESCALATION
                Engine->>HITL: 10. save_suspended_state(_state_hmac) & suspend to END
                Caller->>HITL: 11. POST /resume (HMAC-SHA256, <=300s TTL, nonce)
                HITL->>Engine: 12. resume_proposal() under per-proposal_id FileLock
                Engine->>Ledger: 13. commit_chained_audit_ledger_node(human_approval)
            else Consensus / VETO
                Engine->>Ledger: 14. commit_chained_audit_ledger_node(vote_history + SHA-256 link)
            end
        end
    end
    Ledger-->>Caller: 15. Return sealed AuditRecord & execution_permitted
```

### `1f.` Adaptive Color-Coded 5-Tier Governance & Execution Graph

```mermaid
flowchart TD
    G0["0. Inbound AgentProposal<br/>(Validated Frozen Pydantic v2)"] --> G1["1. policy_precheck_node<br/>(NFKC + EnterpriseRulesConfig)"]

    G1 -->|2. Policy Fail / Catalog Missing| V1["2. immediate_policy_veto_node<br/>(Fail-Closed Structural VETO)"]
    G1 -->|3. Policy Pass, Round 1| C1["3. semantic_cache_check_node<br/>(SHA-256 Cosine >= 0.95, 24h TTL)"]
    G1 -->|4. Policy Pass, Round > 1| S1["4. Security -> Compliance -> FinOps -> SRE<br/>(Sequential Stakeholder Circle)"]

    C1 -->|5. Cache Hit| L1["10. commit_chained_audit_ledger_node<br/>(SHA-256 JSONL + FileLock)"]
    C1 -->|6. Cache Miss| S1

    S1 --> A1["7. arbiter_synthesis_node & consensus_router<br/>(Watchdog current_round > max_rounds)"]

    A1 -->|8a. UNANIMOUS_CONSENSUS / Aligned| L1
    A1 -->|8b. Budget MITIGATE / Revision Loop| R1["9a. cost_optimization_agent_node &<br/>deliberation_revision_node (Slate Reset)"]
    R1 -->|9b. Re-enter Policy Pre-Check| G1
    A1 -->|8c. HUMAN_IN_THE_LOOP_ESCALATION| H1["9c. interactive_human_gatekeeper_node<br/>(_state_hmac + POST /resume HMAC/TTL/nonce)"]
    H1 -->|9d. Operator Decision| L1
    A1 -->|8e. CONSENSUS_VETO / Watchdog| V1
    V1 --> L1

    classDef tierFast fill:#1b5e20,color:#ffffff,stroke:#0d3b10,stroke-width:2px;
    classDef tierCircle fill:#0d47a1,color:#ffffff,stroke:#082c66,stroke-width:2px;
    classDef tierHitl fill:#e65100,color:#ffffff,stroke:#993500,stroke-width:2px;
    classDef tierVeto fill:#b71c1c,color:#ffffff,stroke:#7f0000,stroke-width:2px;

    class C1,L1 tierFast;
    class G0,G1,S1,A1 tierCircle;
    class R1,H1 tierHitl;
    class V1 tierVeto;
```

**Governance Tier Color Legend (`v1.3.1` Semantic Color Harmony):**
- **`#1b5e20` (Emerald Green) — Tier 1/2 Auto-Cleared Consensus & Cache Fast-Path:** `UNANIMOUS_CONSENSUS` or `semantic_cache_check_node` hit (`cosine >= 0.95`, valid `rules_hash`) routing straight to `commit_chained_audit_ledger_node`.
- **`#0d47a1` (Deep Blue) — Tier 3 Sequential Multi-Agent Consensus Circle:** 4 domain personas (`Security`, `Compliance`, `FinOps`, `SRE`) + `ConsensusArbiterAgent` exchanging frozen `StructuredAgentVote` contracts under token/cost circuit breakers (`500,000` tokens / `\$10.00` daily limit).
- **`#e65100` (Amber/Orange) — Tier 4/5 Bounded Revision Loop & Asynchronous HITL Gatekeeper:** `cost_optimization_agent_node` + `deliberation_revision_node` (slate reset + `policy_precheck_node` re-entry) OR `interactive_human_gatekeeper_node` (`_state_hmac` checkpoint + `POST /resume` HMAC-SHA256, `<= 300s` TTL, single-use `nonce`).
- **`#b71c1c` (Alert Red) — Fail-Closed Policy Pre-Check VETO & Round Watchdog:** `immediate_policy_veto_node` triggered by `EnterpriseRulesConfig` violation, `CatalogNotFoundError`, `CONSENSUS_VETO`, or `current_round > max_rounds` watchdog -> terminal chained ledger record with `execution_permitted=False`.

---

## Verified Technology Stack & Tooling Inventory

Every dependency below is verified directly against [`pyproject.toml`](pyproject.toml):

| Package | Version Constraint | Category | Role in Nemawashi |
|---|---|---|---|
| `langgraph` | `>=0.2.0` | Runtime | Stateful `StateGraph` orchestration with `Annotated` monomorphic reducers |
| `google-genai` | `>=0.1.0` | Runtime | Live Gemini SDK with sanitized `response_schema` constrained decoding |
| `pydantic` | `>=2.0.0` | Runtime | Frozen (`extra="forbid", frozen=True`) inter-agent, policy, ledger & gateway models |
| `rich` | `>=13.7.0` | Runtime | Terminal UI for interactive CLI governance demo |
| `fastapi` | `>=0.110.0` | Runtime | Async non-blocking HTTP gateway (`/health`, `/ready`, `/resume`, 10MB middleware) |
| `uvicorn` | `>=0.28.0` | Runtime | ASGI server running `nemawashi.main:app` on port `8000` |
| `filelock` | `>=3.16.0` | Runtime | Cross-platform POSIX/Windows per-operation `FileLock` |
| `python-dotenv` | `>=1.0.0` | Runtime | `.env` configuration loader (`GEMINI_API_KEY`, `NEMAWASHI_*`) |
| `pyyaml` | `>=6.0.0` | Runtime | YAML config and container/CI manifest support |
| `pytest` | `>=8.0.0` | Runtime / Dev | Core test runner |
| `pytest-asyncio` | `>=0.23.0` | Dev / CI | Async FastAPI / LangGraph test support |
| `pytest-timeout` | `>=2.3.0` | Dev / CI | Per-test thread timeout guard (`timeout = 15`, `timeout_method = "thread"`) |
| `pytest-cov` | `>=5.0.0` | Dev / CI | Coverage reporting & `--cov-fail-under=90` gate |
| `ruff` | `>=0.4.0` | Dev / CI | Static linting and code formatting |
| `mypy` | `>=1.8.0` | Dev / CI | Strict static type checking across `src/` |

---

## Security & Engineering Invariants

| Architectural Invariant | Implementation Mechanism | Enterprise Guarantee | Source Reference |
|---|---|---|---|
| **Zero Consensus Amnesia** | `typing.Annotated[List[StructuredAgentVote], append_vote]` | Monomorphic reducer strictly rejects collections with `TypeError` and deep-copies inputs; upstream votes can never be overwritten. | [`state.py`](src/nemawashi/core/state.py) |
| **Bounded Execution Watchdog** | `consensus_router` evaluates `current_round > max_rounds` first | Circuit breaker trips instantly when deliberation iterations exceed ceiling, halting runaway agent loops and preventing API token exhaustion. | [`graph.py`](src/nemawashi/core/graph.py) |
| **Zero Conversational Chatter** | `StructuredAgentVote(ConfigDict(extra="forbid", frozen=True))` | Eliminates free-form natural language strings between agents; all inter-agent reviews are structured, strongly typed, and deterministic. | [`models.py`](src/nemawashi/core/models.py) |
| **Prompt Injection Delimiting** | Enclosed within `<untrusted_proposal_data>` blocks | LLMs are instructed to treat proposal content strictly as untrusted external data, neutralizing embedded prompt overrides or jailbreaks. | [`base.py`](src/nemawashi/agents/base.py) |
| **Cross-Platform Mutex Concurrency** | `filelock.FileLock(f"{target_path}.lock", timeout=10.0)` | Serializes concurrent ledger commits, vector cache I/O, and HITL `resume_proposal` transitions across threads/processes on POSIX and Windows. | [`ledger.py`](src/nemawashi/audit/ledger.py) |
| **Semantic Cache Vote Lineage** | `CacheEntry` stores `resolution` and `stakeholder_votes` mapping | Restores historical votes and sets `cache_hit = True` in `AuditRecord` on vector hit ($\ge 0.95$), saving 100% of LLM costs while preserving auditability. | [`cache.py`](src/nemawashi/core/cache.py) |
| **Cryptographic HITL Callback** | `POST /resume` enforces `hmac.compare_digest` on canonical JSON | Non-blocking execution suspension with state disk HMAC verification (`_state_hmac`), TTL ($\le 300\text{s}$), nonce anti-replay, and `^[a-zA-Z0-9_-]{1,128}$` validation. | [`main.py`](src/nemawashi/main.py) |
| **Cloud-Native Volume Portability** | Configurable runtime paths (`NEMAWASHI_AUDIT_LOG_DIR`, etc.) | Docker containers run under unprivileged user (`UID 10001`), binding persistent state to host EBS/EFS or Azure Files volumes. | [`Dockerfile`](Dockerfile) |
| **Zero-Cost Dual Execution** | Live Gemini 2.5 Flash with deterministic offline fallback | Runs fully live when `GEMINI_API_KEY` is present; seamlessly falls back to deterministic rule-based evaluation in CI/CD without API spend. | [`GEMINI.md`](GEMINI.md) |

---

## Multi-Model Adversarial Engineering & Verification Board

Production-grade AI governance architectures cannot rely on single-model consensus or unvalidated code generation. Every architectural contract, state transition, cryptographic boundary, and failure mode in the Nemawashi Governance Engine was subjected to **multi-model adversarial red-teaming** prior to production release.

All critical vulnerabilities identified during this review process have been systematically mitigated, documented in our [ADR Catalog](docs/adr/ADR-001-deepseek-architecture-notes.md), and permanently guarded behind our baseline of **100 automated regression tests** (90.07% coverage).

| Model & Role | Adversarial Audit Focus | Critical Finding Caught & Hardened | Verification Artifact |
|---|---|---|---|
| **Gemini 2.5 Flash**<br>*(Lead Architect & TDD Builder)* | StateGraph topology, Pydantic v2 contracts, dual-mode `response_schema`, Docker & CI/CD orchestration. | Engineered monomorphic `append_vote` reducers (`TypeError` on collection injection), `current_round > max_rounds` circuit breaker, and non-root `python:3.12-slim` containerization. | [`GEMINI.md`](GEMINI.md)<br>[`docs/TRD.md`](docs/TRD.md)<br>[`Dockerfile`](Dockerfile) |
| **DeepSeek R1**<br>*(Hostile Logic & State-Machine Auditor)* | Multi-round revision loops, state mutation leakage, and consensus race conditions. | Caught stale `stakeholder_votes` and `stakeholder_map` surviving across revision rounds; enforced round-scoped slate reset in `deliberation_revision_node` plus mandatory post-revision `policy_precheck_node` re-evaluation. | [`tests/test_langgraph_routing.py`](tests/test_langgraph_routing.py)<br>[`ADR-001`](docs/adr/ADR-001-deepseek-architecture-notes.md) |
| **Qwen 2.5 Coder**<br>*(Python 3.12 Concurrency & Protocol Reviewer)* | File-level mutex locking, `FileLock` deadlock/timeout edge cases, and Pydantic v2 serialization. | Hardened `ledger.py` and `cache.py` with cross-platform `FileLock`, graceful `filelock.Timeout` exception handling, and semantic cache vote-lineage preservation (`CacheEntry` with restored `stakeholder_votes`). | [`tests/test_audit_chain.py`](tests/test_audit_chain.py)<br>[`tests/test_cache.py`](tests/test_cache.py)<br>[`ADR-002`](docs/adr/ADR-002-qwen-compliance-audit.md) |
| **Cohere North**<br>*(Enterprise CISO & Compliance Auditor)* | Prompt injection vectors, directory traversal, suspended state tampering, and SOC 2 / ISO 27001 auditability. | Enforced `<untrusted_proposal_data>` XML delimiters in Gemini prompts, `Path.is_relative_to()` prompt containment guards, `^[a-zA-Z0-9_-]{1,128}$` `proposal_id` regex validation, and `_state_hmac` disk integrity seals. | [`tests/test_gateway_auth.py`](tests/test_gateway_auth.py) |
| **Llama Auto-Debugger**<br>*(Chaos & Failure-Mode QA Engineer)* | Malformed HTTP headers, signature truncation/whitespace attacks, and corrupted checkpoint recovery. | Generated adversarial test vectors for malformed `X-Nemawashi-Signature` headers (unsupported prefixes, truncated hex, whitespace), replay prevention, and corrupted suspended state recovery. | [`tests/test_gateway_auth.py`](tests/test_gateway_auth.py)<br>[`ADR-003`](docs/adr/ADR-003-llama-review-notes.md) |

---

## Master Documentation & Governance Navigation Index

All technical contracts, specifications, and architecture decisions adhere to our document precedence hierarchy:

```text
GEMINI.md (Workspace Constitution & Source of Truth, synced w/ CLAUDE.md & .cursorrules)
   │
   ├── Enterprise_Blueprint.md (Master Production Blueprint & 10 DoD Tenets)
   │      ├── PROJECT_MAP.md (Repository File-to-Responsibility Index)
   │      ├── BUILD_PROMPTS.md (Deterministic Build Playbook)
   │      ├── AUDIT_REMEDIATION_LOG.md (Forensic Ticket Registry REM-001..REM-011 & FinOps Ledger)
   │      └── modular_prompt.md (Stakeholder Prompt Registry)
   │
   ├── docs/ARCHITECTURE.md (C4 Context, Reducers, Sequence & Persistence Architecture)
   ├── docs/TRD.md (Technical Requirements: Schemas, State Channels, Mutex, HMAC)
   │      └── docs/PRD.md (Product Requirements: Goals, KPIs, Scope, Compliance)
   │             └── docs/URD.md (User Requirements: Personas, RACI, Use Cases, UAC)
   │
   ├── docs/PRODUCTION_READINESS_REPORT.md (Production Gate Report: GO / 100-of-100)
   ├── docs/IMPLEMENTATION_PLAN.md (Phased Engineering Blueprint)
   ├── docs/DEPLOYMENT_AWS.md (AWS EC2 Free Tier & ECS Fargate + EFS Guide)
   ├── docs/DEPLOYMENT_AZURE.md (Azure Container Apps & AKS Deployment Guide)
   └── docs/adr/ (Architecture Decision Records ADR-001..006)
```

### Hyperlinked Navigation Table

| Category | Document | Scope & Description |
|---|---|---|
| **Constitution** | [GEMINI.md](GEMINI.md) \| [CLAUDE.md](CLAUDE.md) \| [.cursorrules](.cursorrules) | Synchronized `v1.3.1` Master Handbooks (architectural invariants, locked stack, & handover protocols). |
| **Blueprint** | [Enterprise_Blueprint.md](Enterprise_Blueprint.md) | Master production blueprint, 10 DoD tenets, phased remediation roadmap, & `v1.3.1` reference. |
| **Repository Map** | [PROJECT_MAP.md](PROJECT_MAP.md) | Compact architectural index mapping every directory, module, and test suite. |
| **Build Playbook** | [BUILD_PROMPTS.md](BUILD_PROMPTS.md) | Ordered, self-contained build prompts (`BUILD-PROMPT-01` through `BUILD-PROMPT-10`). |
| **Audit Log** | [AUDIT_REMEDIATION_LOG.md](AUDIT_REMEDIATION_LOG.md) | Sequential forensic remediation tickets (`REM-001`–`REM-011`, 0 open) & Section 3 FinOps ledger. |
| **Prompt Registry** | [modular_prompt.md](modular_prompt.md) | Centralized index of all active stakeholder prompts in [`prompts/`](prompts/) and loading guards. |
| **Cheatsheet** | [CHEATSHEET.md](CHEATSHEET.md) | 45-second screen-share hook, symbol lookup, top 3 trade-offs, & 12 architect Q&As. |
| **Architecture** | [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | C4 System Context, LangGraph `NemawashiState` reducers, sequence flow & JSONL persistence. |
| **QA Runbook** | [docs/MANUAL_TESTING_GUIDE.md](docs/MANUAL_TESTING_GUIDE.md) | Copy-pasteable PowerShell & Bash verification runbook (CLI, scenarios, `/resume` HMAC, 10MB cap). |
| **PRR Gate** | [docs/PRODUCTION_READINESS_REPORT.md](docs/PRODUCTION_READINESS_REPORT.md) | Production Readiness Review & Test Verification Report — **GO (100/100 Tests, 90.07% Coverage)**. |
| **TRD** | [docs/TRD.md](docs/TRD.md) | Exact Pydantic v2 models, LangGraph state channels, routing matrices, and cryptographic formulas. |
| **PRD** | [docs/PRD.md](docs/PRD.md) | Product vision, quantifiable SLAs/KPIs, functional epics, and NFR budgets. |
| **URD** | [docs/URD.md](docs/URD.md) | 9 Actor personas, RACI governance matrix, operational use cases (UC-01 to UC-08), and UAC-01 to UAC-12. |
| **Roadmap** | [docs/IMPLEMENTATION_PLAN.md](docs/IMPLEMENTATION_PLAN.md) | Phased TDD engineering roadmap, vulnerability mitigation matrix, and test verification gates. |
| **AWS Deployment** | [docs/DEPLOYMENT_AWS.md](docs/DEPLOYMENT_AWS.md) | Production deployment on AWS EC2 Free Tier (`t2.micro` / `t3.micro`) and serverless AWS ECS Fargate + EFS. |
| **Azure Deployment** | [docs/DEPLOYMENT_AZURE.md](docs/DEPLOYMENT_AZURE.md) | Production deployment on Azure Container Apps (ACA) and AKS with ACR, Azure Files (`UID 10001`), and Key Vault. |
| **Containers & CI** | [Dockerfile](Dockerfile) \| [docker-compose.yml](docker-compose.yml) \| [docker-compose.prod.yml](docker-compose.prod.yml) \| [.github/workflows/ci.yml](.github/workflows/ci.yml) | Non-root (`UID 10001`) `python:3.12-slim` image, local/prod compose stacks, and GitHub Actions CI pipeline. |
| **ADR-001** | [docs/adr/ADR-001-deepseek-architecture-notes.md](docs/adr/ADR-001-deepseek-architecture-notes.md) | DeepSeek R1 hostile logic & state-machine revision loop audit notes. |
| **ADR-002** | [docs/adr/ADR-002-qwen-compliance-audit.md](docs/adr/ADR-002-qwen-compliance-audit.md) | Qwen 2.5 Coder concurrency, `FileLock`, and cache lineage audit notes. |
| **ADR-003** | [docs/adr/ADR-003-llama-review-notes.md](docs/adr/ADR-003-llama-review-notes.md) | Llama Auto-Debugger chaos & malformed HMAC header edge-case notes. |
| **ADR-004** | [docs/adr/ADR-004-sequential-nemawashi-consensus.md](docs/adr/ADR-004-sequential-nemawashi-consensus.md) | Sequential Nemawashi consensus topology and bounded deliberation design. |
| **ADR-005** | [docs/adr/ADR-005-monomorphic-state-reducers.md](docs/adr/ADR-005-monomorphic-state-reducers.md) | Monomorphic `Annotated` state reducers and zero consensus amnesia guarantee. |
| **ADR-006** | [docs/adr/ADR-006-async-hmac-hitl-gateway.md](docs/adr/ADR-006-async-hmac-hitl-gateway.md) | Asynchronous HMAC-SHA256 HITL gateway, canonical JSON, and anti-replay design. |

---

## 3-Command Quickstart & FastAPI Gateway

### Option 1: Local Setup via `uv` (Fastest)

```bash
# 1. Create virtual environment and install dependencies
uv venv .venv && source .venv/bin/activate  # On Windows: .venv\Scripts\activate
uv pip install -r requirements.txt && uv pip install -e .

# 2. Run the locked test suite (100/100 automated tests passing, 90.07% coverage)
pytest tests -v

# 3. Launch the interactive Rich terminal console demo (or pass --serve for FastAPI)
python -m nemawashi.main
python -m nemawashi.main --serve
```

### Option 2: Docker Compose (Local & Production Runtime)

```bash
# 1. Configure environment file with a secure webhook secret
cp .env.example .env

# 2. Build and launch the local container in detached mode
docker compose up -d --build

# Or launch with the hardened production override (ENVIRONMENT=production, 2048m memory ceiling, required secret)
NEMAWASHI_WEBHOOK_SECRET=$(openssl rand -hex 32) docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d --build

# 3. Verify health/readiness probes and open interactive API documentation
curl http://localhost:8000/health
curl http://localhost:8000/ready
# Open in browser: http://localhost:8000/docs
```

### Option 3: Containerized Test Suite Verification

```bash
# Execute complete test suite inside isolated Linux container
docker compose --profile test run --rm test
```

---

## Verification Test Matrix

The engine is backed by **100 automated unit, integration, and scenario tests** across 11 test suites with 100% pass rate and **90.07% code coverage**:

```text
============================= test session starts ==============================
collected 100 items

tests/test_agents.py .........                                           [  9%]
tests/test_audit_chain.py ........                                       [ 17%]
tests/test_cache.py ........                                             [ 25%]
tests/test_e2e_scenarios.py ......                                       [ 31%]
tests/test_gateway_auth.py .......................                       [ 54%]
tests/test_gemini_schema.py ...                                          [ 57%]
tests/test_langgraph_routing.py ............                             [ 69%]
tests/test_models.py ...........                                         [ 80%]
tests/test_optimizer.py ....                                             [ 84%]
tests/test_policy_engine.py .........                                    [ 93%]
tests/test_state_reducers.py .......                                     [100%]

============================== 100 passed ======================================
```

---

## Architectural Boundaries & Production Scaling Path

- **Current Design Boundary (Single-Writer `FileLock` + JSONL):** Nemawashi v1.1.0 deliberately avoids external database dependencies by using POSIX/Windows `filelock.FileLock` over a chained SHA-256 JSONL ledger (`nemawashi_ledger.jsonl`), local semantic vector cache, and HMAC-signed suspended state files. In cloud deployments (AWS ECS Fargate + EFS or Azure Container Apps + Azure Files), run **1 active writer replica** (`desiredCount: 1` / `max-replicas: 1`) mounted to persistent shared storage (`UID 10001`).
- **Multi-Pod Horizontal Scaling Path:** Scaling beyond a single active gateway replica requires migrating the chained ledger, semantic cache, and HITL checkpoint store from local `FileLock`-guarded files to a distributed ACID backend (e.g., PostgreSQL with advisory locks or DynamoDB conditional writes) while keeping the FastAPI `/resume` nonce cache in Redis.

---

## License & Governance

Licensed under the Apache License, Version 2.0. Built for enterprise autonomous agent governance under SOC 2 Type II, ISO/IEC 27001, and GDPR compliance architectures.
