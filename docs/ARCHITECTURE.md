# `docs/ARCHITECTURE.md` — Nemawashi Enterprise System Architecture (`v1.3.1`)

> **Document Role:** Canonical system topology, C4 Context & Container architecture, LangGraph monomorphic reducer contracts, end-to-end sequence flow, and `FileLock` + SHA-256 JSONL persistence specification for `nemawashi-governance-engine`.  
> **Parent Governance:** [GEMINI.md](../GEMINI.md) \| [Enterprise_Blueprint.md](../Enterprise_Blueprint.md) \| [README.md](../README.md)

---

## 1. C4 System Context & Container Architecture

The Nemawashi Governance Engine operates as a single-writer, zero-database containerized service (`python:3.12-slim`, `UID 10001`) exposing an async FastAPI ingress gateway (`/health`, `/ready`, `/resume`) and a Rich CLI entrypoint (`python -m nemawashi.main`), backed by deterministic `FileLock`-synchronized JSON/JSONL storage volumes.

```mermaid
flowchart TD
    C0["0. Autonomous Agent Swarm / CLI Caller<br/>(Submits Frozen AgentProposal)"] --> C1["1. FastAPI Ingress Gateway & CLI<br/>(src/nemawashi/main.py — 10MB Cap, /health, /ready, /resume)"]
    C1 --> C2["2. NemawashiEngine Facade<br/>(src/nemawashi/core/engine.py — Singleton StateGraph)"]
    C2 --> C3["3. Deterministic Policy & Semantic Cache<br/>(policy_engine.py + cache.py — NFKC, SHA-256 Cosine >= 0.95)"]
    C3 --> C4["4. Sequential Nemawashi Consensus Circle<br/>(Security -> Compliance -> FinOps -> SRE -> Arbiter)"]
    C4 -->|5. Live Mode when GEMINI_API_KEY set| C5["5. Google Gemini API<br/>(google-genai, GEMINI_MODEL_NAME, response_schema)"]
    C4 -->|6. Offline Fallback / Circuit Breaker| C6["6. Deterministic Rule-Based Evaluator<br/>(100% CI/CD Uptime, Budget/Cost Guard)"]
    C2 --> C7["7. Chained SHA-256 JSONL Ledger<br/>(NEMAWASHI_AUDIT_LOG_DIR + FileLock)"]
    C2 --> C8["8. Encrypted-HMAC HITL Checkpoints<br/>(NEMAWASHI_STATE_DIR + _state_hmac)"]
    C3 --> C9["9. Semantic Vector Cache Store<br/>(NEMAWASHI_CACHE_DIR + 24h TTL)"]
    C10["10. Human Operator / Webhook Signer<br/>(POST /resume — HMAC-SHA256, <=300s TTL, nonce)"] --> C1

    classDef tierFast fill:#1b5e20,color:#ffffff,stroke:#0d3b10,stroke-width:2px;
    classDef tierCircle fill:#0d47a1,color:#ffffff,stroke:#082c66,stroke-width:2px;
    classDef tierHitl fill:#e65100,color:#ffffff,stroke:#993500,stroke-width:2px;
    classDef tierVeto fill:#b71c1c,color:#ffffff,stroke:#7f0000,stroke-width:2px;

    class C3,C7,C9 tierFast;
    class C0,C1,C2,C4,C5,C6 tierCircle;
    class C8,C10 tierHitl;
```

---

## 2. LangGraph `NemawashiState` & Monomorphic `Annotated` Reducers

Defined in [`src/nemawashi/core/state.py`](../src/nemawashi/core/state.py), `NemawashiState` enforces **Zero Consensus Amnesia** by binding all append-only and cumulative channels to monomorphic `typing.Annotated` reducers:

| State Channel | Type Annotation | Reducer Function | Invariant Enforced |
|---|---|---|---|
| `votes` | `Annotated[list[StructuredAgentVote], append_vote]` | `append_vote` | Strictly rejects `list`/`tuple` with `TypeError`; deep-copies each `StructuredAgentVote` so upstream votes are never overwritten or mutated across rounds. |
| `audit_ledger` | `Annotated[list[AuditRecord], append_ledger_record]` | `append_ledger_record` | Appends sealed `AuditRecord` entries monotonically without dropping historical records. |
| `prompt_tokens` | `Annotated[int, accumulate_tokens]` | `accumulate_tokens` | Monotonically sums input tokens across all stakeholder turns for `MAX_SESSION_TOKEN_BUDGET` (`500,000`) enforcement. |
| `completion_tokens` | `Annotated[int, accumulate_tokens]` | `accumulate_tokens` | Monotonically sums output tokens (`max_output_tokens=8192` per Gemini request). |
| `total_cost_usd` | `Annotated[float, accumulate_costs]` | `accumulate_costs` | Monotonically sums per-turn USD spend for `DAILY_API_COST_LIMIT_USD` (`$10.00`) circuit breaking. |
| `stakeholder_votes` / `stakeholder_map` | `dict[str, StructuredAgentVote]` / `dict[str, str]` | Round-scoped replacement | Reset to `{}` by `deliberation_revision_node` on every round increment to prevent stale votes from leaking across rounds. |

---

## 3. End-to-End Deliberation & HITL Sequence Flow

```mermaid
sequenceDiagram
    participant Caller as Caller / Operator
    participant Gateway as FastAPI Gateway (main.py)
    participant Engine as NemawashiEngine (engine.py)
    participant Policy as PolicyEngine (policy_engine.py)
    participant Cache as SemanticProposalCache (cache.py)
    participant Circle as Stakeholder Circle (base.py + 4 Agents)
    participant Arbiter as ConsensusArbiterAgent (arbiter.py)
    participant Ledger as ChainedAuditLedger (ledger.py)

    Caller->>Gateway: 0. Submit proposal or CLI invoke (<= 10MB body)
    Gateway->>Engine: 1. evaluate_proposal(AgentProposal)
    Engine->>Policy: 2. policy_precheck_node (NFKC + EnterpriseRulesConfig)
    alt Policy Fail or CatalogNotFoundError
        Policy-->>Engine: 3. policy_passed = False -> immediate_policy_veto_node
        Engine->>Ledger: 4. commit_chained_audit_ledger_node(execution_permitted=False)
    else Policy Pass (Round 1)
        Engine->>Cache: 5. semantic_cache_check_node (SHA-256 Cosine >= 0.95, 24h TTL)
        alt Cache Hit
            Cache-->>Engine: 6. Restore Resolution & stakeholder_votes
            Engine->>Ledger: 7. commit_chained_audit_ledger_node(cache_hit=True)
        else Cache Miss
            Engine->>Circle: 8. Security -> Compliance -> FinOps -> SRE
            Circle-->>Arbiter: 9. 4 frozen StructuredAgentVote + UsageMetadata
            Arbiter-->>Engine: 10. Resolution (verdict, risk_score, requires_revision)
            alt HUMAN_IN_THE_LOOP_ESCALATION
                Engine->>Engine: 11. save_suspended_state(_state_hmac) & suspend to END
                Caller->>Gateway: 12. POST /resume (HMAC-SHA256, <=300s TTL, nonce)
                Gateway->>Engine: 13. resume_proposal() under per-proposal_id FileLock
                Engine->>Ledger: 14. commit_chained_audit_ledger_node(human_approval)
            else Consensus / VETO
                Engine->>Ledger: 15. commit_chained_audit_ledger_node(vote_history)
            end
        end
    end
    Ledger-->>Caller: 16. Sealed AuditRecord + execution_permitted
```

---

## 4. `FileLock` & SHA-256 Hash-Chained JSONL Persistence Architecture

Nemawashi v1.1.0 is intentionally database-free, relying on deterministic local persistence with dynamic environment-variable path resolution:

1. **Chained Audit Ledger (`NEMAWASHI_AUDIT_LOG_DIR`, default `audit_logs/nemawashi_ledger.jsonl`):**
   - `commit_chained_audit_ledger_node` in [`src/nemawashi/audit/ledger.py`](../src/nemawashi/audit/ledger.py) acquires a per-operation `filelock.FileLock(f"{ledger_path}.lock", timeout=10.0)` before reading the tail `record_hash` (`previous_hash`) and appending the next canonical-JSON (`sort_keys=True, separators=(",", ":"), ensure_ascii=False`) block.
   - Records preserve full multi-round `vote_history` lineage (`list[StructuredAgentVote]`) and enforce rotation/retention quotas (`AUDIT_LOG_MAX_SIZE_MB=500`, `AUDIT_LOG_MAX_RETENTION_DAYS=30`).
2. **Semantic Proposal Cache (`NEMAWASHI_CACHE_DIR`, default `cache/semantic_cache.json`):**
   - [`src/nemawashi/core/cache.py`](../src/nemawashi/core/cache.py) computes deterministic `hashlib.sha256` token/bigram embeddings, binds entries to the SHA-256 `rules_hash` of `enterprise_rules.json`, acquires a per-operation `FileLock`, and prunes expired (`>24h`) entries during `store()`.
3. **Suspended HITL Checkpoints (`NEMAWASHI_STATE_DIR`, default `storage/suspended_states/`):**
   - [`src/nemawashi/core/graph.py`](../src/nemawashi/core/graph.py) validates `proposal_id` against `^[a-zA-Z0-9_-]{1,128}$`, seals checkpoints with `_state_hmac` over canonical JSON, and requires `_state_hmac` validation (`hmac.compare_digest`) whenever `NEMAWASHI_WEBHOOK_SECRET` is configured.
   - `NemawashiEngine.resume_proposal()` wraps load, `interactive_human_gatekeeper_node`, `commit_chained_audit_ledger_node`, and `state_file.unlink()` inside a per-`proposal_id` `FileLock(timeout=10.0)` to eliminate TOCTOU races.
4. **Future Horizontal Scaling Path:**
   - Current cloud deployments (AWS ECS Fargate + EFS or Azure Container Apps + Azure Files) run a single writer replica (`desiredCount: 1`). Scaling to multi-pod active-active writers is a future architectural path requiring migration of the JSONL ledger, cache, and checkpoints to a distributed ACID store (e.g., PostgreSQL with advisory locks or DynamoDB conditional writes) plus a shared `/resume` nonce store (e.g., Redis).
