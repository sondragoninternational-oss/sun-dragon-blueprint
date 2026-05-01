# MASTER BLUEPRINT: SUN DRAGON INTERNATIONAL – DIGITAL PRODUCT AUTOMATION (v1.0.0)

**STATUS:** FULLY CONSOLIDATED & FROZEN (PHASE 1 + PHASE 2 REVISION LOOP)  
**ENVIRONMENT:** Google Cloud Shell | n8n Enterprise | Shopify Admin API

---

## 1  Infrastructure & Sovereignty

| Item | Detail |
|------|--------|
| **Execution** | Google Cloud Shell Terminal |
| **Activation** | Set `N8N_LICENSE_ACTIVATION_KEY` as an environment variable (**do not commit keys**) |
| **CLI Tools** | `n8n license:info` (verify) • `n8n license:clear` (reset) |
| **Task Runners** | External mode, image version ≥ **1.111.0** |

---

## 2  Governing Policy

* **Sovereign Authority:** the human engineer retains final decision; automation is an assistant.  
* **Safety Lock:** maximum Shopify state ⇒ `status: draft`, `published: false`.  
* **Resource Boundary:** least-privilege (`write_products` only); secrets live in environment variables.  
* **Memory Purity:** only *approved* records may enter style memory.

---

## 3  Full Workflow Map

`INTAKE → VALIDATE → MEMORY FETCH → CONTEXT BUILD → AI GENERATE → POLICY GUARD → NORMALIZE → HUMAN GATE → DECISION ROUTE → SHOPIFY UPSERT → STOP`

### 3.1  Policy Guard & Human Gate
* **Policy Guard:** JS Code Node blocks keywords (“publish”, “live”, “shipping”, “guaranteed”).  
* **Human Gate:** Wait Node *(On Form Submitted)* creates `$execution.resumeUrl` for review / edit.

---

## 4  Detailed Execution Logic

### 4.1  INTAKE & VALIDATION
* Fields: `request_id`, `requester_name`, `brand_family`, `goal`, `audience`, `category`, `tone`, `language`.  
* Blocks: non-digital requests, direct publish commands, or sensitive keywords.

### 4.2  MEMORY & CONTEXT (Phase 1.4)
* Fetch last 10 records where `approved = true`.  
* Merge Request + Memory + Safety Rules + JSON Schema.

### 4.3  AI DRAFT (Phase 1.5)
* **System Prompt:** “Draft generator/editor only. No publishing. No absolute claims. Digital only.”  
* **Output:** strict JSON (Title 8–90 chars, Price `0.00`, etc.).

### 4.4  POLICY GUARD (Phase 1.6)
* Rejects forbidden words and enforces price regex `^[0-9]+\.[0-9]{2}$`.

### 4.5  NORMALIZATION (Phase 1.7)
* Map `full_description → body_html`, `tags → tags_csv`.

### 4.6  HUMAN APPROVAL GATE (Phase 1.8)
* Engineer reviews via `$execution.resumeUrl` → **Approve / Needs Revision / Reject**.

### 4.7  REVISION LOOP (Phase 2.1–2.2)
* Max 2 rounds (`MAX_REVISION_ROUNDS = 2`). Each revision re-runs Policy Guard + Human Gate.

### 4.8  SHOPIFY UPSERT (Phase 1.9)
* **REST** `POST /products.json` (create) / `PUT /products/{id}.json` (update).  
* Force `{"status":"draft","published":false}`; verify `published_at == null`.

---

## 5  Database Schema (7 Tables)

1. **product_requests** – intake + status  
2. **ai_draft_versions** – V1/V2 history  
3. **policy_review_logs** – automation blocks  
4. **human_review_logs** – decisions & reasons  
5. **style_memory_records** – curated approved data  
6. **shopify_draft_links** – internal ↔ Shopify IDs  
7. **workflow_audit_events** – full node trail

---

## 6  Runbook & Rollback

| Step | Action |
|------|--------|
| **Pre-flight** | verify `N8N_LICENSE_ACTIVATION_KEY`, Shopify credentials |
| **Test Suite** | execute **T01-T15** covering success, block, revision, error paths |
| **Verify** | confirm product appears *Draft* & *Unpublished* in Shopify |
| **Rollback** | stop workflow → delete Shopify test product → `n8n license:clear` |

---

## 7  Final Engineering Assertion

**System Sovereignty = Human Sign-off + Audit Trail + Locked Draft Output**

```text
MAX_REVISION_ROUNDS = 2
SHOPIFY_STATUS_LOCKED = "draft"
