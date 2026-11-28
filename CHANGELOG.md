# Changelog

All notable changes to `n8n-hubspot-docusign-pandadoc-contract-lifecycle-tracker` will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [v1.0.0] - 2026-11-29

### Added
- **Contract Lifecycle Tracker Workflow (`workflow.json`):** Added `POST /webhook/contract-lifecycle` ingress with constant-time secret verification (`crypto.timingSafeEqual`) and normalization for DocuSign and PandaDoc `sent`, `viewed`, `declined`, and `countersigned` events.
- **Signed PDF Metadata Extraction & Deal Stage Mapping:** Added extraction of signed PDF metadata (`document_title`, `page_count`, `pdf_sha256`, `signers_count`, `signer_roles`) and environment-driven HubSpot deal stage mapping.
- **Countersigned Onboarding Handoff & Sandbox Gate:** Added `SANDBOX_MODE=true` dry-run mode, conditional onboarding webhook dispatch on countersignature, and optional zero-PII Slack notifications.
- **Repository Documentation & Examples:** Added `README.md`, `DISCLAIMER.md`, `LICENSE`, `.env.example`, `.gitignore`, and `examples/sample-output.md`.