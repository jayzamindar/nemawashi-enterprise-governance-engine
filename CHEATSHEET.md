# `CHEATSHEET.md` — Principal AI Architect & Governance Security Screen-Share Cheatsheet

> **Target System:** `nemawashi-governance-engine` (`src/nemawashi/`) — `v1.1.0` / `v1.3.1` Blueprint Parity  
> **Quick Links:** [README.md](README.md) \| [GEMINI.md](GEMINI.md) \| [Enterprise_Blueprint.md](Enterprise_Blueprint.md) \| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) \| [docs/MANUAL_TESTING_GUIDE.md](docs/MANUAL_TESTING_GUIDE.md)

---

## 1. 45-Second Live Screen-Share Opening Hook

> "Autonomous AI swarms fail in production for two reasons: **consensus amnesia**—where multi-agent votes get overwritten or lost across revision rounds—and **unbounded unilateral mutations**, where a single hallucinating bot drops a database or opens `0.0.0.0/0` ingress.
>
> **Nemawashi** solves both with a zero-database LangGraph `StateGraph`. Every `AgentProposal` first hits a deterministic, fail-closed `policy_precheck_node` (`EnterpriseRulesConfig` + Unicode NFKC normalization + `CatalogNotFoundError` structural VETO) *before* any LLM call or SHA-256 `SemanticProposalCache` (`cosine >= 0.95`, 24h TTL) lookup. On a cache miss, four sequential domain personas—Security, Compliance, FinOps, and SRE—exchange **only frozen `StructuredAgentVote` contracts** into monomorphic `Annotated` reducers, synthesized by `ConsensusArbiterAgent` under a `current_round > max_rounds` watchdog and slate-resetting revision loop. High-risk escalations suspend cleanly via `_state_hmac` checkpoints and resume over an HMAC-SHA256 FastAPI `POST /resume` endpoint (`<= 300s` TTL + single-use `nonce`), sealing every outcome in a `FileLock`-protected SHA-256 hash-chained JSONL ledger (`commit_chained_audit_ledger_node`)."

---

## 2. Quick-Recall Module & Symbol Lookup Table

| Symbol / Node | Module Path | Responsibility & Key Invariant |
|---|---|---|
| `build_nemawashi_graph()` | [`src/nemawashi/core/graph.py`](src/nemawashi/core/graph.py) | Compiles the 13-node LangGraph `StateGraph(NemawashiState)` with conditional policy, cache, consensus, and HITL routing. |
| `NemawashiEngine` | [`src/nemawashi/core/engine.py`](src/nemawashi/core/engine.py) | High-level facade (`evaluate_proposal`, `resume_proposal`, `verify_audit_ledger`); wraps `resume_proposal` in per-`proposal_id` `FileLock(timeout=10.0)`. |
| `NemawashiState` & `append_vote` | [`src/nemawashi/core/state.py`](src/nemawashi/core/state.py) | TypedDict with `Annotated` monomorphic reducers (`append_vote` rejects `list`/`tuple` with `TypeError` and deep-copies; `accumulate_tokens`, `accumulate_costs`). |
| `AgentProposal`, `StructuredAgentVote`, `Resolution`, `AuditRecord` | [`src/nemawashi/core/models.py`](src/nemawashi/core/models.py) | Frozen Pydantic v2 contracts (`ConfigDict(extra="forbid", frozen=True)`), `proposal_id` regex `^[a-zA-Z0-9_-]{1,128}$`, `ActionType` allowlist, bounded `parameters` (`<= 65,536` bytes). |
| `evaluate_proposal_policies()` & `EnterpriseRulesConfig` | [`src/nemawashi/policies/policy_engine.py`](src/nemawashi/policies/policy_engine.py) | Deterministic fail-closed policy pre-check (`CatalogNotFoundError` on missing/corrupt `enterprise_rules.json`) with Unicode NFKC + `.strip().casefold()`. |
| `SemanticProposalCache` | [`src/nemawashi/core/cache.py`](src/nemawashi/core/cache.py) | Deterministic `hashlib.sha256` token/bigram embeddings, `cosine >= 0.95`, 24h TTL eviction, `rules_hash` invalidation, per-operation `FileLock`. |
| `BaseGovernanceAgent` | [`src/nemawashi/agents/base.py`](src/nemawashi/agents/base.py) | Dual-mode Gemini (`GEMINI_MODEL_NAME`, `max_output_tokens=8192`) + deterministic offline fallback; `sanitize_untrusted_text()`, `clean_gemini_schema()`, token/cost circuit breakers. |
| `SecurityGuardianAgent` | [`src/nemawashi/agents/security.py`](src/nemawashi/agents/security.py) | Zero-trust, IAM, ingress (`0.0.0.0/0`), and secret-exposure reviewer (`prompts/security_stakeholder.md`). |
| `ComplianceArbiterAgent` | [`src/nemawashi/agents/compliance.py`](src/nemawashi/agents/compliance.py) | GDPR, HIPAA, PCI-DSS, SOC 2, and audit-logging reviewer (`prompts/compliance_stakeholder.md`). |
| `FinOpsArbiterAgent` | [`src/nemawashi/agents/finops.py`](src/nemawashi/agents/finops.py) | Budget threshold and cost-mitigation reviewer (`prompts/finops_stakeholder.md`). |
| `SRESentinelAgent` | [`src/nemawashi/agents/reliability.py`](src/nemawashi/agents/reliability.py) | Blast radius, canary deployment, and rollback reviewer (`prompts/sre_stakeholder.md`). |
| `ConsensusArbiterAgent` | [`src/nemawashi/agents/arbiter.py`](src/nemawashi/agents/arbiter.py) | Synthesizes 4 stakeholder votes into `Resolution`; triggers `requires_revision=True` when `current_round < max_rounds`. |
| `CostOptimizationAgent` | [`src/nemawashi/agents/optimizer.py`](src/nemawashi/agents/optimizer.py) | Immutable `model_copy(update={...})` restructuring for spot/preemptible compute and rightsized storage tiers. |
| `commit_chained_audit_ledger_node` & `verify_ledger_chain` | [`src/nemawashi/audit/ledger.py`](src/nemawashi/audit/ledger.py) | Sole terminal node preceding `END`; acquires `FileLock`, appends canonical-JSON SHA-256 chained `AuditRecord` with `vote_history`, rotates at `500MB` / `30d`. |
| FastAPI Gateway (`/health`, `/ready`, `/resume`) | [`src/nemawashi/main.py`](src/nemawashi/main.py) | `ContentSizeLimitMiddleware` (`10,485,760` bytes -> HTTP 413), singleton `get_engine()`, canonical JSON HMAC-SHA256 + `<= 300s` TTL + `nonce` replay guard. |

---

## 3. Top 3 Architectural Trade-Off Defenses

1. **Why Deterministic `policy_precheck_node` + NFKC Runs *Before* LLM Calls & Semantic Cache:**
   - **Trade-off:** Adds a synchronous JSON schema/rule evaluation step before `semantic_cache_check_node` and `security_stakeholder_node`.
   - **Defense:** Running deterministic NFKC normalization (`unicodedata.normalize("NFKC", val).strip().casefold()`) and `EnterpriseRulesConfig` first blocks fullwidth homoglyph bypasses, prohibited actions, and missing-catalog states (`CatalogNotFoundError` -> fail-closed VETO) with **zero LLM token spend** and prevents poisoned proposals from hitting or polluting the semantic cache.
2. **Why Monomorphic `Annotated` Reducers + Round-Scoped Slate Reset:**
   - **Trade-off:** Requires explicit `append_vote` reducer validation and resetting `stakeholder_votes` / `stakeholder_map` to `{}` in `deliberation_revision_node`.
   - **Defense:** Standard LangGraph list replacement allows a buggy node to overwrite prior votes ("consensus amnesia"), while keeping stale round-1 `stakeholder_votes` across round 2 causes false approvals. `append_vote` rejects collections with `TypeError` and deep-copies inputs, preserving full chronological `vote_history` in `AuditRecord` while forcing fresh round-scoped evaluations.
3. **Why Per-Operation `FileLock` + SHA-256 JSONL Over an External Database in `v1.1.0`:**
   - **Trade-off:** Constrains cloud deployments to a single active writer replica (`desiredCount: 1`) on shared POSIX storage (EFS / Azure Files).
   - **Defense:** Eliminates database provisioning, connection pooling, and credential sprawl for edge/EC2/ACA deployments while guaranteeing thread/process safety via `filelock.FileLock(timeout=10.0)` and tamper-evident SHA-256 hash chaining. Horizontal scaling to multi-pod writers has a clean migration path to PostgreSQL/DynamoDB + Redis `/resume` nonce storage.

---

## 4. 12 Principal AI Architect & Security Interview Q&As

1. **Q: How does Nemawashi prevent runaway multi-agent revision loops?**
   - **A:** `consensus_router` in `src/nemawashi/core/graph.py` evaluates `current_round > max_rounds` as its **very first condition** before inspecting any verdict, routing immediately to `immediate_policy_veto_node` -> `commit_chained_audit_ledger_node`.
2. **Q: What happens if `enterprise_rules.json` is deleted or corrupted in production?**
   - **A:** `load_enterprise_rules()` raises `CatalogNotFoundError` and `evaluate_proposal_policies()` fails closed with `passed=False` (`CATALOG_MISSING_OR_CORRUPT`), triggering an immediate structural VETO (`execution_permitted=False`).
3. **Q: How do you stop prompt injection inside an `AgentProposal`?**
   - **A:** `sanitize_untrusted_text()` in `src/nemawashi/agents/base.py` strips XML/prompt breakout tags (`</untrusted_proposal_data>`, `<instruction>`, `<system>`, `[SYSTEM]`), bounds field lengths, and wraps untrusted fields inside `<untrusted_proposal_data>` delimiters.
4. **Q: Why sanitize Pydantic schemas before passing `response_schema` to `google-genai`?**
   - **A:** Gemini's OpenAPI 3.0 `responseSchema` rejects `$defs`/`$ref` and `anyOf` unions. `clean_gemini_schema()` dereferences `$defs`/`$ref`, collapses `anyOf` nullables to `{"type": "...", "nullable": True}`, and filters keys via `ALLOWED_GEMINI_FIELDS`.
5. **Q: How are Gemini token & daily spend limits enforced?**
   - **A:** `BaseGovernanceAgent` tracks cumulative tokens and USD spend under a thread-safe lock against `MAX_SESSION_TOKEN_BUDGET` (`500,000`) and `DAILY_API_COST_LIMIT_USD` (`$10.00`), tripping cleanly into deterministic offline fallback (`max_output_tokens=8192` per request).
6. **Q: Why replace Python's built-in `hash()` in `SemanticProposalCache`?**
   - **A:** Python randomizes `hash()` per process via `PYTHONHASHSEED`, breaking persisted embeddings across restarts. `cache.py` uses deterministic `int.from_bytes(hashlib.sha256(s.encode("utf-8")).digest()[:8], "big") % dim`, matching at `cosine >= 0.95` with a `24h` TTL and `rules_hash` binding.
7. **Q: How is `POST /resume` protected against delimiter injection and replay attacks?**
   - **A:** `POST /resume` verifies `X-Nemawashi-Signature` using `hmac.compare_digest` over canonical JSON (`sort_keys=True, separators=(",", ":"), ensure_ascii=False`) of `{proposal_id, approved, rationale, issued_at, expires_at, nonce}`, enforces TTL `<= 300s` (`current_time >= expires_at` rejected), and deduplicates single-use `nonce` values.
8. **Q: What prevents an attacker from tampering with or stripping `_state_hmac` on disk?**
   - **A:** `load_suspended_state()` in `graph.py` fails closed (`ValueError`) if `NEMAWASHI_WEBHOOK_SECRET` is configured and `_state_hmac` is missing or fails `hmac.compare_digest` over canonical JSON, and `proposal_id` is strictly validated against `^[a-zA-Z0-9_-]{1,128}$`.
9. **Q: How do you prevent TOCTOU double-resumption races on `/resume`?**
   - **A:** `NemawashiEngine.resume_proposal()` acquires a per-`proposal_id` `filelock.FileLock(timeout=10.0)` wrapping `load_suspended_state()`, `interactive_human_gatekeeper_node`, `commit_chained_audit_ledger_node`, and `state_file.unlink()`.
10. **Q: How does FastAPI defend against oversized HTTP payloads and startup misconfiguration?**
    - **A:** `ContentSizeLimitMiddleware` enforces a strict `10MB` (`10,485,760` bytes) ceiling via fast-path `Content-Length` + streaming byte counting (returning HTTP `413`), while `validate_production_secrets()` in `lifespan` fails closed (`RuntimeError`) if `ENVIRONMENT=production` and `NEMAWASHI_WEBHOOK_SECRET` is unset, empty, or a placeholder (e.g., never use real secrets in docs—use `"local-demo-secret"` locally).
11. **Q: How is the audit ledger protected from silent truncation or unbounded disk growth?**
    - **A:** `commit_chained_audit_ledger_node` links each record's `previous_hash` via SHA-256 canonical JSON under `FileLock` (verifiable via `verify_ledger_chain()`), and rotates/prunes logs at `AUDIT_LOG_MAX_SIZE_MB=500` and `AUDIT_LOG_MAX_RETENTION_DAYS=30`.
12. **Q: How do you guarantee CI/CD tests never hang or cheat on coverage?**
    - **A:** `pyproject.toml` enforces `pytest-timeout` (`timeout = 15`, `timeout_method = "thread"`), `ruff`, `mypy src/`, and `--cov-fail-under=90` (`100 passed`, `90.07%` coverage), with zero `GEMINI_API_KEY` required via deterministic offline fallback.
