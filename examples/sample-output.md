# Sample Execution & Sanitized Output Reference

This document illustrates a sanitized sandbox execution of `n8n-hubspot-docusign-pandadoc-contract-lifecycle-tracker` using synthetic test identifiers (`zzz_TEST_` prefix).

---

## 1. Sample Inbound Countersigned Webhook Payload (`POST /webhook/contract-lifecycle`)

```json
{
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
}