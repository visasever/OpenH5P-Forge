# OpenH5P-Forge

Self-hosted, privacy-first conversion engine and REST API for turning static internal documentation (PDF, DOCX, Markdown) into schema-validated interactive `.h5p` packages.

> **Status:** Early Architecture / Grant Proposal Stage (NLnet / Open Internet Stack).  
> **License:** AGPL-3.0

---

## Why This Exists

Organizations, schools, and NGOs keep valuable onboarding guides and SOPs in static documents. Turning them into interactive training modules usually requires either tedious manual authoring or uploading internal files to proprietary cloud SaaS platforms. 

OpenH5P-Forge solves this by running entirely on your own infrastructure: it strips personally identifiable information (PII) locally before processing, structures content into a documented intermediate JSON format, and builds valid `.h5p` archives compatible with Moodle, WordPress, Drupal, and Open edX.

---

## Architecture & Processing Pipeline

```text
[PDF / DOCX / MD] 
       │
       ▼
1. Document Parser (PyMuPDF / python-docx / markdown-it-py)
       │
       ▼
2. Local PII Redactor (Microsoft Presidio / spaCy + Regex)
       │
       ▼
3. Intermediate JSON Representation
       │
       ├──► [Default] Deterministic Rule-Based Structuring
       └──► [Optional] Local LLM Adapter (Ollama / vLLM endpoint)
       │
       ▼
4. H5P Builder & Schema Validator (jsonschema)
       │
       ▼
[Valid .h5p Archive: Question Set / Branching Scenario]
```

### Core Components
* **Ingestion Layer:** Extracts clean text, heading hierarchy, and tables from PDF, DOCX, and Markdown.
* **Local PII Redaction:** Deterministic anonymization pass that masks names, emails, phone numbers, and internal IDs locally before any downstream structuring.
* **H5P Builder & Validator:** Packages `h5p.json`, `content.json`, and required library metadata into a compliant ZIP container, validating against official H5P `semantics.json` schemas.
* **Pluggable Inference Adapter:** Optional connector for self-hosted open-weight models (Ollama, vLLM) to draft quiz questions or branching paths inside private/air-gapped networks. Works completely without an LLM via rule-based extraction.

---

## Intermediate JSON Format (Draft)

Before generating H5P-specific structures, documents are normalized into a clean intermediate schema:

```json
{
  "schema_version": "0.1.0",
  "source": {
    "filename": "sop_onboarding_v2.pdf",
    "pii_redacted": true,
    "redacted_entities_count": 4
  },
  "target_h5p_type": "H5P.QuestionSet",
  "sections": [
    {
      "id": "sec_01",
      "heading": "Access Control & Security",
      "raw_text": "All new staff members must enable 2FA before accessing internal repositories.",
      "generated_items": [
        {
          "type": "multichoice",
          "question": "What must be enabled before accessing internal repositories?",
          "options": [
            { "text": "Two-factor authentication (2FA)", "correct": true },
            { "text": "Public SSH keys only", "correct": false }
          ]
        }
      ]
    }
  ]
}
```

---

## Planned Milestones

* **M1 — Ingestion & PII Pipeline:** REST API spec (OpenAPI), parsers for PDF/DOCX/MD, and local PII redaction module with unit tests.
* **M2 — H5P Core & Validator:** Deterministic `.h5p` archive generator for *Question Set* and *Branching Scenario*, validated against official H5P JSON schemas and tested in Moodle & WordPress.
* **M3 — Pluggable Local LLM Adapter:** Connectors for Ollama and vLLM with structured JSON output enforcement and non-AI rule-based fallback.
* **M4 — Packaging & v1.0 Release:** Single-command `docker-compose` deployment, integration test suite, and full documentation.

---

## Quick Start (Planned Target UX)

```bash
git clone https://github.com<your-username>/openh5p-forge.git
cd openh5p-forge
docker-compose up -d
```

Convert a document via REST API:

```bash
curl -X POST http://localhost:8000/api/v1/convert \
  -F "file=@./docs/handbook.pdf" \
  -F "h5p_type=question_set" \
  -F "redact_pii=true" \
  --output handbook.h5p
```

---

## Author

**Oleksandr Shustov** — Full-Stack & Automation Developer  
Website: [ainstudio.com.ua](https://ainstudio.com.ua)
