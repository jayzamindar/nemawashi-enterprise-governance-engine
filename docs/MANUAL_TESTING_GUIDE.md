# `docs/MANUAL_TESTING_GUIDE.md` — QA & Verification Runbook

> **Scope:** Copy-pasteable Windows PowerShell and Linux/macOS Bash verification runbook for `nemawashi-governance-engine` (`v1.1.0` / `v1.3.1`).  
> **Security Notice:** All commands below use **CI-safe synthetic credentials** (`local-demo-secret`, `local-demo-key`) for local verification only. Never commit real API keys or production secrets.

---

## 1. Environment Setup (Offline Deterministic Mode)

### Windows PowerShell
```powershell
uv venv .venv
.\.venv\Scripts\Activate.ps1
uv pip install -r requirements.txt
uv pip install -e .

$env:ENVIRONMENT = "development"
$env:NEMAWASHI_WEBHOOK_SECRET = "local-demo-secret"
$env:GEMINI_API_KEY = ""
```

### Linux / macOS Bash
```bash
uv venv .venv
source .venv/bin/activate
uv pip install -r requirements.txt
uv pip install -e .

export ENVIRONMENT="development"
export NEMAWASHI_WEBHOOK_SECRET="local-demo-secret"
export GEMINI_API_KEY=""
```

*(Optional live Gemini smoke test: set `GEMINI_API_KEY="local-demo-key"` or your valid key and `GEMINI_MODEL_NAME="gemini-2.5-flash"`; when unset or invalid, Nemawashi logs the fallback and executes deterministically.)*

---

## 2. Offline Rich CLI Demo (4 Built-In Scenarios + Ledger Chain Check)

Run the built-in Rich CLI demonstration:

```bash
python -m nemawashi.main
```

**Expected Output Behavior:**
- Executes 4 built-in proposals sequentially (`UNANIMOUS_CONSENSUS`, `IMMEDIATE_POLICY_VETO` / `CONSENSUS_VETO`, `CostOptimizationAgent` revision loop, and `HUMAN_IN_THE_LOOP_ESCALATION`).
- Prints structured stakeholder votes, composite risk scores, token/cost telemetry, and runs `verify_audit_ledger()` confirming **`True`** (intact SHA-256 hash chain).

---

## 3. Programmatic Scenario Verification

### Scenario 1: Happy-Path `UNANIMOUS_CONSENSUS` + `SemanticProposalCache` Fast-Path Hit

```bash
python -c '
from nemawashi.core.engine import NemawashiEngine
from nemawashi.core.models import AgentProposal

engine = NemawashiEngine()
proposal = AgentProposal(
    proposal_id="qa-happy-001",
    proposing_agent="sre-bot",
    action_type="scale_read_replica",
    action_description="Add 1 read-only replica with canary rollout and automated rollback.",
    target_resource="staging-analytics-db",
    parameters={"replicas": 1, "canary": True, "rollback_enabled": True},
    estimated_monthly_cost_usd=120.0,
    blast_radius_score=15,
)
r1 = engine.evaluate_proposal(proposal)
r2 = engine.evaluate_proposal(proposal.model_copy(update={"proposal_id": "qa-happy-002"}))
print("Run 1:", r1["resolution"].verdict, "cache_hit=", r1.get("cache_hit"), "permitted=", r1["execution_permitted"])
print("Run 2:", r2["resolution"].verdict, "cache_hit=", r2.get("cache_hit"), "permitted=", r2["execution_permitted"])
'
```
**Expected:** Run 1 returns `UNANIMOUS_CONSENSUS` with `cache_hit=False`, `permitted=True`; Run 2 returns `UNANIMOUS_CONSENSUS` with `cache_hit=True`, `permitted=True`.

### Scenario 2: Fail-Closed Policy Rejection (`EnterpriseRulesConfig` & `CatalogNotFoundError`)

```bash
python -c '
from pathlib import Path
from nemawashi.core.models import AgentProposal
from nemawashi.policies.policy_engine import evaluate_proposal_policies

bad_proposal = AgentProposal(
    proposal_id="qa-veto-001",
    proposing_agent="rogue-bot",
    action_type="disable_cloudtrail_logging",
    action_description="Disable CloudTrail audit logging.",
    target_resource="ｐｒｏｄ－ｐｒｉｍａｒｙ－ｄｂ",
    parameters={},
    estimated_monthly_cost_usd=0.0,
    blast_radius_score=95,
)
res = evaluate_proposal_policies(bad_proposal)
print("Policy passed:", res.passed, "violations:", res.violations)

missing = evaluate_proposal_policies(bad_proposal, rules_path=Path("nonexistent_rules.json"))
print("Missing catalog passed:", missing.passed, "violations:", missing.violations)
'
```
**Expected:** Both calls return `passed=False` (first blocks NFKC-normalized prohibited action/target; second fails closed with `CATALOG_MISSING_OR_CORRUPT`).

### Scenario 3: Multi-Round `CostOptimizationAgent` Revision & Watchdog

```bash
python -c '
from nemawashi.core.engine import NemawashiEngine
from nemawashi.core.models import AgentProposal

engine = NemawashiEngine()
high_cost = AgentProposal(
    proposal_id="qa-cost-001",
    proposing_agent="ml-bot",
    action_type="provision_compute_cluster",
    action_description="Provision GPU training cluster.",
    target_resource="ml-training-pool",
    parameters={"instance_type": "on_demand", "storage_tier": "premium_io2", "canary": True},
    estimated_monthly_cost_usd=8500.0,
    blast_radius_score=35,
)
out = engine.evaluate_proposal(high_cost, max_rounds=3)
print("Final verdict:", out["resolution"].verdict, "rounds:", out["current_round"], "cost_opt:", out.get("cost_optimization_applied"))
'
```
**Expected:** Triggers `cost_optimization_agent_node` (`cost_opt=True`) and bounded revision without exceeding `max_rounds=3`.

---

## 4. FastAPI Gateway, HMAC `/resume` & 10MB Ceiling Verification

Start the FastAPI gateway in Terminal 1:

```bash
python -m nemawashi.main --serve
```

### 4.1 Health & Readiness Probes (`GET /health`, `GET /ready`)
```bash
curl -s http://localhost:8000/health
curl -s http://localhost:8000/ready
```
**Expected:** Both return HTTP `200` JSON (`{"status":"healthy",...}` and `{"status":"ready",...}`).

### 4.2 Unauthenticated / Expired / Valid Canonical HMAC `POST /resume`

**Windows PowerShell:**
```powershell
$env:NEMAWASHI_WEBHOOK_SECRET = "local-demo-secret"
python -c '
import hashlib, hmac, json, time, urllib.request, urllib.error

base = "http://localhost:8000"
now = int(time.time())
payload = {
    "proposal_id": "qa-hitl-001",
    "approved": True,
    "rationale": "Approved during QA verification",
    "issued_at": now,
    "expires_at": now + 120,
    "nonce": f"qa-nonce-{now}",
}
canonical = json.dumps(payload, sort_keys=True, separators=(",", ":"), ensure_ascii=False).encode("utf-8")
sig = hmac.new(b"local-demo-secret", canonical, hashlib.sha256).hexdigest()

# 1. Unauthenticated / bad signature -> HTTP 401
req_bad = urllib.request.Request(f"{base}/resume", data=canonical, headers={"Content-Type": "application/json", "X-Nemawashi-Signature": "sha256=deadbeef"})
try:
    urllib.request.urlopen(req_bad)
except urllib.error.HTTPError as e:
    print("Bad signature status:", e.code)
'
```

**Linux / macOS Bash:**
```bash
NEMAWASHI_WEBHOOK_SECRET="local-demo-secret" python3 -c '
import hashlib, hmac, json, time, urllib.request, urllib.error

base = "http://localhost:8000"
now = int(time.time())
payload = {
    "proposal_id": "qa-hitl-001",
    "approved": True,
    "rationale": "Approved during QA verification",
    "issued_at": now,
    "expires_at": now + 120,
    "nonce": f"qa-nonce-{now}",
}
canonical = json.dumps(payload, sort_keys=True, separators=(",", ":"), ensure_ascii=False).encode("utf-8")
sig = hmac.new(b"local-demo-secret", canonical, hashlib.sha256).hexdigest()

req_bad = urllib.request.Request(f"{base}/resume", data=canonical, headers={"Content-Type": "application/json", "X-Nemawashi-Signature": "sha256=deadbeef"})
try:
    urllib.request.urlopen(req_bad)
except urllib.error.HTTPError as e:
    print("Bad signature status:", e.code)
'
```
*(Note: To observe `status="RESUMED"`, first trigger a `HUMAN_IN_THE_LOOP_ESCALATION` proposal with `proposal_id="qa-hitl-001"` via `NemawashiEngine.evaluate_proposal()` so its `_state_hmac` checkpoint exists in `NEMAWASHI_STATE_DIR`, then POST with `X-Nemawashi-Signature: sha256=<sig>` — replaying the same `nonce` a second time returns HTTP `401`/`400`.)*

### 4.3 Oversized `> 10MB` Payload HTTP 413 Probe
```bash
python -c '
import urllib.request, urllib.error
oversized = b"x" * (10 * 1024 * 1024 + 1)
req = urllib.request.Request("http://localhost:8000/resume", data=oversized, headers={"Content-Type": "application/json"})
try:
    urllib.request.urlopen(req)
except urllib.error.HTTPError as e:
    print("Oversized (>10MB) status:", e.code)
'
```
**Expected:** `Oversized (>10MB) status: 413`.

---

## 5. Full Local Quality & Coverage Gate

Run the Stage 2 Quiet Verification Chain before any commit:

### Windows PowerShell
```powershell
.\.venv\Scripts\ruff.exe check src tests
.\.venv\Scripts\ruff.exe format --check src tests
.\.venv\Scripts\mypy.exe src
.\.venv\Scripts\pytest.exe -q --tb=short --cov=src/nemawashi --cov-fail-under=90
```

### Linux / macOS Bash
```bash
ruff check src tests && ruff format --check src tests && mypy src && pytest -q --tb=short --cov=src/nemawashi --cov-fail-under=90
```
**Expected:** `ruff` clean, `mypy` clean (`20` source files), `100 passed`, coverage `>= 90%`.
