# n8n-hubspot-docusign-pandadoc-contract-lifecycle-tracker

**Contract lifecycle automation workflow in n8n that tracks envelope/document sent, viewed, declined, and countersigned webhooks from DocuSign and PandaDoc, updates HubSpot deal stages, extracts signed PDF metadata, and triggers downstream onboarding handoffs.**

```
+-----------------------+       +----------------------------------------+       +-----------------------+
|  DocuSign Connect /   | ----> |  n8n Contract Lifecycle Tracker        | ----> |  HubSpot Deals CRM    |
|  PandaDoc Webhooks    |       |  1. Auth & Provider Event Normalization |       |  - Deal stage updates |
|  (sent, viewed,       |       |  2. Signed PDF Metadata & SHA-256      |       |  - Contract & PDF     |
|   declined, completed) |       |  3. Countersignature & Handoff Gate    |       |    properties         |
+-----------------------+       +-------------------+--------------------+       +-----------------------+
                                                    |
                                                    v
                                      +-----------------------------+
                                      |  Onboarding Handoff & Slack |
                                      |  (Fired on countersigned)   |
                                      +-----------------------------+
```

---

## Contents

- [Why This Design](#why-this-design)
- [Architecture & Node Breakdown](#architecture--node-breakdown)
- [Prerequisites & Required Scopes / Credentials](#prerequisites--required-scopes--credentials)
- [Quick Start & Staged Go-Live Steps](#quick-start--staged-go-live-steps)
- [Configuration / Environment Variables & Parameters](#configuration--environment-variables--parameters)
- [Data / Payload / Field / Assertion Reference](#data--payload--field--assertion-reference)
- [Error Handling, Rate Limits & Edge Cases](#error-handling-rate-limits--edge-cases)
- [Troubleshooting](#troubleshooting)
- [Repository Layout](#repository-layout)
- [Author](#author)
- [⚠️ Disclaimer & Liability Limitation](#️-disclaimer--liability-limitation)
- [License](#license)

---

## Why This Design

Sales and revenue operations teams often rely on manual deal stage updates or unstandardized webhook handlers when contracts move through DocuSign or PandaDoc. When `sent`, `viewed`, `declined`, and `countersigned` events are handled inconsistently—or when onboarding kicks off before final countersignature—deals stall in the wrong stage, signed PDF metadata is lost, and implementation teams receive premature or missed handoffs.

| Operational Challenge | Ad-Hoc Automation Failure Mode | Architectural Solution in This Workflow |
| :--- | :--- | :--- |
| **Provider Payload Differences** | DocuSign Connect and PandaDoc emit distinct JSON structures and event names (`envelope-completed` vs. `document_completed`). | Normalizes both providers into a single canonical lifecycle model (`sent`, `viewed`, `declined`, `countersigned`) and resolves `hubspot_deal_id` across common top-level, nested, and custom-field paths. |
| **Premature Onboarding Handoffs** | Triggering client onboarding on `sent` or `viewed` creates kickoff tickets before countersignature completes. | Restricts onboarding handoff execution to `canonical_status === "countersigned"` behind `Gate: Countersigned Onboarding?` and `ENABLE_ONBOARDING_HANDOFF`. |
| **Missing Signed PDF Traceability** | Teams cannot verify which document version or SHA-256 fingerprint closed a deal. | Extracts `document_title`, `page_count`, `pdf_sha256`, and `signer_roles` into `signed_pdf_metadata` and writes key metadata fields onto the HubSpot deal. |
| **Configurable Pipeline Stage Mapping** | Hardcoded HubSpot stage IDs break across portals or custom pipelines. | Reads `HS_STAGE_CONTRACT_SENT`, `HS_STAGE_CONTRACT_VIEWED`, `HS_STAGE_CONTRACT_DECLINED`, and `HS_STAGE_COUNTERSIGNED` from environment variables with safe defaults. |
| **Accidental Live Writes & Handoffs** | Importing a contract workflow immediately mutates live deals or notifies onboarding systems during testing. | Defaults to `SANDBOX_MODE=true`, simulating HubSpot deal updates and onboarding handoffs until explicitly promoted. |

---

## Architecture & Node Breakdown

![Workflow Overview](assets/workflow-overview.png)

### Visual Flow Diagram (Mermaid)

```mermaid
flowchart TD
    A["Inbound E-Sign Webhook (POST)"] --> B["Normalize Contract Event & Extract PDF Meta"]
    B --> C{"Gate: Valid Contract Event?"}
    C -- "No (Auth / Event / Deal ID)" --> D["Build Invalid Webhook Rejection"]
    D --> E["Respond Invalid Webhook"]
    C -- "Yes" --> F["Build HubSpot Deal Update & Handoff Plan"]
    F --> G{"Gate: SANDBOX_MODE Active?"}
    G -- "True (Default)" --> H["Simulate Deal Update & Handoff (Sandbox)"]
    G -- "False (Live)" --> I["Update HubSpot Deal Stage & Metadata"]
    I --> J["Normalize HubSpot Deal Result"]
    J --> K{"Gate: Countersigned Onboarding?"}
    K -- "Yes" --> L["Trigger Onboarding Handoff Webhook"]
    K -- "No" --> M["Finalize Lifecycle & Alert State"]
    L --> M
    H --> M
    M --> N{"Gate: Emit Slack Notification?"}
    N -- "Yes" --> O["Notify Deal/Ops Channel (Slack)"]
    N -- "No" --> P["Respond Contract Lifecycle Outcome"]
    O --> P
```

### Stage-by-Stage Node Breakdown

1. **Triggers, Config & Event Normalization**
   - **`Inbound E-Sign Webhook`**: Exposes `POST /webhook/contract-lifecycle` with `responseMode: responseNode`.
   - **`Normalize Contract Event & Extract PDF Meta`**: Parses runtime flags from `$env`, verifies `X-Contract-Webhook-Secret` using `crypto.timingSafeEqual`, identifies `docusign` vs. `pandadoc` payloads, maps provider statuses into `sent`, `viewed`, `declined`, or `countersigned`, resolves `hubspot_deal_id`, and extracts signed PDF metadata (`document_title`, `page_count`, `pdf_sha256`, `signers_count`, `signer_roles`).
   - **`Gate: Valid Contract Event?`**: Rejects unauthorized requests (`401`), unsupported events (`400`), or events missing a `hubspot_deal_id` (`400`) via **`Build Invalid Webhook Rejection`** and **`Respond Invalid Webhook`**.

2. **Extraction, Stage Mapping & Handoff Planning**
   - **`Build HubSpot Deal Update & Handoff Plan`**: Builds the HubSpot `deal` property patch (`dealstage`, `contract_provider`, `contract_lifecycle_status`, `contract_last_event_at`, `contract_envelope_ref`, `signed_pdf_title`, `signed_pdf_sha256`, optional `signed_pdf_pages`, and `contract_countersigned_at` / `onboarding_handoff_status` on countersignature). Prepares `onboarding_handoff_payload` only when `canonical_status === "countersigned"` and `ENABLE_ONBOARDING_HANDOFF=true`.

3. **Sandbox Simulation, Live Writes, Retries/Fault Isolation & Reporting**
   - **`Gate: SANDBOX_MODE Active?`**: Routes dry-run executions to **`Simulate Deal Update & Handoff (Sandbox)`** when `true`.
   - **`Update HubSpot Deal Stage & Metadata` & `Normalize HubSpot Deal Result`**: Sends `PATCH https://api.hubapi.com/crm/v3/objects/deals/{dealId}` with `timeout: 15000` and `continueOnFail: true`, normalizing HTTP errors into `LIVE_CRM_UPDATE_FAILED` so downstream nodes can still report accurately.
   - **`Gate: Countersigned Onboarding?` & `Trigger Onboarding Handoff Webhook`**: Dispatches a JSON handoff payload to `ONBOARDING_HANDOFF_WEBHOOK_URL` (`timeout: 12000`, `continueOnFail: true`) when a contract is countersigned in live mode.
   - **`Finalize Lifecycle & Alert State` & `Notify Deal/Ops Channel (Slack)`**: Evaluates whether Slack alerting is enabled (`ENABLE_SLACK_ALERTS=true`) and triggered by a CRM write error, onboarding handoff error, or declined contract, then returns the JSON outcome via **`Respond Contract Lifecycle Outcome`**.

---

## Prerequisites & Required Scopes / Credentials

### Runtime & n8n Requirements
- **n8n Version:** `v1.40.0` or later (self-hosted or n8n Cloud with `crypto` enabled in Code nodes).
- **Pre-Run Checklist:**
  - Confirm `SANDBOX_MODE=true` before sending test webhooks.
  - Ensure `hubspot_deal_id` is passed in incoming DocuSign/PandaDoc webhook payloads (via metadata, custom fields, or top-level fields).
  - Create matching custom deal properties in HubSpot before enabling live writes.

### HubSpot, Onboarding & Slack Credentials
- **HubSpot Credential:** Private App or OAuth token (`YOUR_HUBSPOT_CREDENTIAL` / `YOUR_HUBSPOT_CREDENTIAL_ID`) with `crm.objects.deals.read`, `crm.objects.deals.write`, and `crm.schemas.deals.read`.
- **Recommended HubSpot Deal Properties:** `contract_provider`, `contract_lifecycle_status`, `contract_last_event_at`, `contract_envelope_ref`, `signed_pdf_title`, `signed_pdf_sha256`, `signed_pdf_pages`, `contract_countersigned_at`, `onboarding_handoff_status`.
- **Onboarding Endpoint & Slack (Optional):** HTTPS webhook URL (`ONBOARDING_HANDOFF_WEBHOOK_URL`) and bearer token (`ONBOARDING_HANDOFF_TOKEN`), plus a Slack credential (`YOUR_SLACK_CREDENTIAL` / `YOUR_SLACK_CREDENTIAL_ID`) with `chat:write` for `YOUR_SLACK_CHANNEL_NAME`.

---

## Quick Start & Staged Go-Live Steps

### Step 1: Configure Environment Variables
Copy `.env.example` to `.env` in your n8n runtime environment and set `CONTRACT_WEBHOOK_SECRET` and your HubSpot stage IDs while keeping `SANDBOX_MODE=true`.

### Step 2: Import Workflow & Attach Credentials
1. Open n8n and choose **Workflows → Import from File**, selecting `workflow.json`.
2. Attach `YOUR_HUBSPOT_CREDENTIAL` and (if enabled) `YOUR_SLACK_CREDENTIAL`.
3. Keep `SANDBOX_MODE=true` and activate the workflow.

### Step 3: Execute Sandbox Countersigned Test
Send a synthetic countersigned event using `zzz_TEST_` identifiers:

```bash
curl -X POST "https://your-n8n-instance.example/webhook/contract-lifecycle" \
  -H "Content-Type: application/json" \
  -H "X-Contract-Webhook-Secret: YOUR_CONTRACT_WEBHOOK_SECRET" \
  -d '{
    "provider": "pandadoc",
    "event": "document_completed",
    "hubspot_deal_id": "zzz_TEST_DEAL_5001",
    "document_id": "zzz_TEST_DOC_9001",
    "document_name": "zzz_TEST_Master_Services_Agreement_Signed.pdf",
    "completed_at": "2026-11-28T18:00:00.000Z",
    "signed_pdf_metadata": {
      "title": "zzz_TEST_Master_Services_Agreement_Signed.pdf",
      "page_count": 8,
      "sha256": "0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef"
    },
    "signers": [
      { "role": "customer_signatory", "signed_at": "2026-11-28T17:55:00.000Z" },
      { "role": "countersigner", "signed_at": "2026-11-28T18:00:00.000Z" }
    ]
  }'
```

Confirm that the response returns `"ok": true`, `"sandbox_mode": true`, `"canonical_status": "countersigned"`, `"should_trigger_onboarding": true`, and `"live_crm_mutation_executed": false`.

### Step 4: Controlled Live Cutover
1. Confirm custom deal properties exist in HubSpot and stage IDs in `.env` match your HubSpot deal pipeline.
2. Set `SANDBOX_MODE=false` in `.env` and restart n8n.
3. Send a synthetic test event against a dedicated staging/test deal and verify both the HubSpot deal update and onboarding handoff payload before removing the test deal.

---

## Configuration / Environment Variables & Parameters

| Variable | Type | Default | Required | Behavior |
| :--- | :--- | :--- | :--- | :--- |
| `SANDBOX_MODE` | Boolean | `true` | Yes | Prevents live HubSpot deal PATCH calls and live onboarding webhook calls when `true`. |
| `ENABLE_ONBOARDING_HANDOFF` | Boolean | `true` | Yes | Enables onboarding handoff payload dispatch when a contract reaches `countersigned`. |
| `CONTRACT_WEBHOOK_SECRET` | String | — | Recommended | Expected `X-Contract-Webhook-Secret` header value; checked via `crypto.timingSafeEqual`. |
| `ONBOARDING_HANDOFF_WEBHOOK_URL` | URL | `https://onboarding.example.invalid/webhook/client-handoff` | Conditional | Target webhook URL receiving `CONTRACT_COUNTERSIGNED_ONBOARDING_READY` payloads. |
| `ONBOARDING_HANDOFF_TOKEN` | String | — | Conditional | Bearer/header token sent in `X-Contract-Handoff-Token` to the onboarding webhook. |
| `HS_STAGE_CONTRACT_SENT` | String | `contractsent` | No | HubSpot deal stage internal ID assigned when `canonical_status === "sent"`. |
| `HS_STAGE_CONTRACT_VIEWED` | String | `contractsent` | No | HubSpot deal stage internal ID assigned when `canonical_status === "viewed"`. |
| `HS_STAGE_CONTRACT_DECLINED` | String | `closedlost` | No | HubSpot deal stage internal ID assigned when `canonical_status === "declined"`. |
| `HS_STAGE_COUNTERSIGNED` | String | `closedwon` | No | HubSpot deal stage internal ID assigned when `canonical_status === "countersigned"`. |
| `ENABLE_SLACK_ALERTS` | Boolean | `false` | No | Sends deal/ops notifications to `YOUR_SLACK_CHANNEL_NAME` on failures or declined contracts. |

---

## Data / Payload / Field / Assertion Reference

### Canonical Contract Lifecycle Mapping

| Provider Event Examples (`DocuSign` / `PandaDoc`) | Canonical Status | Default HubSpot Stage | Triggers Onboarding Handoff? |
| :--- | :--- | :--- | :--- |
| `envelope-sent`, `recipient_sent`, `document_sent`, `sent` | `sent` | `contractsent` (`HS_STAGE_CONTRACT_SENT`) | No |
| `envelope-viewed`, `recipient_viewed`, `document_viewed`, `viewed` | `viewed` | `contractsent` (`HS_STAGE_CONTRACT_VIEWED`) | No |
| `envelope-declined`, `document_declined`, `declined`, `voided` | `declined` | `closedlost` (`HS_STAGE_CONTRACT_DECLINED`) | No |
| `envelope-completed`, `document_completed`, `countersigned`, `completed`, `signed` | `countersigned` | `closedwon` (`HS_STAGE_COUNTERSIGNED`) | Yes (when enabled) |

### Signed PDF Metadata Schema

```json
{
  "document_title": "zzz_TEST_Master_Services_Agreement_Signed.pdf",
  "page_count": 8,
  "pdf_sha256": "0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef",
  "signers_count": 2,
  "signer_roles": ["customer_signatory", "countersigner"]
}
```

---

## Error Handling, Rate Limits & Edge Cases

- **Missing Deal Identifier (`400`):** If `hubspot_deal_id` cannot be resolved from the payload or custom fields, the workflow rejects the request with HTTP `400` (`MISSING_HUBSPOT_DEAL_ID`) rather than guessing or creating orphan deals.
- **Unsupported Event Names (`400`):** Unrecognized provider event strings return HTTP `400` (`UNSUPPORTED_CONTRACT_EVENT:<raw_event>`).
- **Downstream CRM or Onboarding Errors:** Both `Update HubSpot Deal Stage & Metadata` and `Trigger Onboarding Handoff Webhook` use `continueOnFail: true` so a transient failure on one step still allows lifecycle state evaluation, Slack alerting (if enabled), and structured error reporting.
- **Repeated Webhook Deliveries:** E-signature platforms sometimes retry webhooks on slow responses; configure your HubSpot deal workflows and downstream onboarding receiver to be idempotent on `envelope_reference` + `canonical_status` + `pdf_sha256`.

---

## Troubleshooting

| Symptom | Likely Cause | Fix |
| :--- | :--- | :--- |
| Webhook returns HTTP `401` (`UNAUTHORIZED_CONTRACT_WEBHOOK_SECRET`) | Missing or mismatched `X-Contract-Webhook-Secret` header. | Configure DocuSign Connect / PandaDoc webhook headers to send the exact `CONTRACT_WEBHOOK_SECRET` value. |
| Webhook returns HTTP `400` (`MISSING_HUBSPOT_DEAL_ID`) | Payload did not include `hubspot_deal_id` in expected fields or custom properties. | Pass `hubspot_deal_id` in the webhook body, metadata object, or custom field before sending to n8n. |
| Countersigned event does not trigger onboarding handoff | `ENABLE_ONBOARDING_HANDOFF` is `false`, or the event status normalized to something other than `countersigned`. | Verify `ENABLE_ONBOARDING_HANDOFF=true` and confirm the incoming event maps to `countersigned`. |
| HubSpot deal stage update fails with `400` or `404` | Deal ID does not exist or stage internal ID in `HS_STAGE_*` is invalid for the deal's pipeline. | Confirm the deal ID and update `HS_STAGE_CONTRACT_SENT`, `HS_STAGE_CONTRACT_VIEWED`, `HS_STAGE_CONTRACT_DECLINED`, and `HS_STAGE_COUNTERSIGNED` to valid stage IDs. |
| No live changes appear in HubSpot | `SANDBOX_MODE` is still `true`. | Complete sandbox verification first, then set `SANDBOX_MODE=false` and restart n8n. |

---

## Repository Layout

```text
n8n-hubspot-docusign-pandadoc-contract-lifecycle-tracker/
├── workflow.json                 # Importable n8n contract lifecycle workflow for DocuSign & PandaDoc
├── README.md                     # Full architectural documentation, schemas, setup & troubleshooting guide
├── DISCLAIMER.md                 # Standalone liability limitation & CRM automation risk disclaimer
├── LICENSE                       # MIT License (© 2026 dhRobin Systems)
├── CHANGELOG.md                  # Semantic changelog starting at v1.0.0
├── .env.example                  # Sanitized environment configuration template
├── .gitignore                    # Ignores local secrets, .env files, test artifacts & OS files
└── examples/
    └── sample-output.md          # Sanitized sample countersigned event & sandbox output payload
```

---

## Author

**DH Robin Systems**  
- Website: [https://dhrobinsystems.com](https://dhrobinsystems.com)  
- GitHub: [https://github.com/dhrobinsystems](https://github.com/dhrobinsystems)  
- LinkedIn: [https://linkedin.com/in/dhrobin](https://linkedin.com/in/dhrobin)  
- Portfolio: [https://behance.net/dhrobinsystems](https://behance.net/dhrobinsystems)  
- Contact: [robin@dhrobinsystems.com](mailto:robin@dhrobinsystems.com)

---

## ⚠️ Disclaimer & Liability Limitation

Use at your own risk. The code, workflows, and scripts provided in this repository (`n8n-hubspot-docusign-pandadoc-contract-lifecycle-tracker`) are for educational and architectural demonstration purposes.

- **No Liability:** The author and dhRobin Systems assume no responsibility or liability for any direct, indirect, incidental, or consequential damages resulting from the use, misuse, or deployment of these scripts and workflows.
- **CRM Data, Lead Routing & Alerting Risks:** CRM automation carries inherent risks. Misconfigured filters, incorrect property mappings, bad API calls, or aggressive polling can produce wrong SLA alerts, reassign lead ownership to the wrong people, overwrite CRM data, exhaust API rate limits, flood Slack channels, or cause leads to be missed or mis-routed. Always verify write/mutation behavior and test safely before running against live records.
- **User Responsibility:** You are solely responsible for compliance with applicable laws, regulations, and contracts, including data-protection and privacy rules (such as GDPR, CCPA, and CASL), employment and workplace-monitoring rules that may apply to rep-level performance reporting, API rate limits, and the terms of service of HubSpot, Slack, n8n, and any other provider you connect. You are also solely responsible for proper testing in a safe/staging environment before connecting any scripts to production environments, live CRM data, or live notification channels.

Full text: [DISCLAIMER.md](DISCLAIMER.md) · Licensed under the MIT License.

---

## License

MIT © 2026 dhRobin Systems · Provided as-is, see the disclaimer.
