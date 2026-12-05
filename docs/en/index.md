```json
//[doc-seo]
{
    "Description": "Documentation of Dignite Vault, the ABP modules that turn scans, photos, PDFs and Office files into Markdown, classified types and extracted fields, and make their text searchable, for downstream systems."
}
```

# Dignite Vault

**Dignite Vault** turns content requiring IDP (Intelligent Document Processing) — scans, photos, PDF images, Office files and digital documents — into trustworthy structured data: **Markdown**, a classified **document type**, and **field values** extracted by a schema you define. It hands that data to downstream consumers (RAG platforms, business systems, AI clients) over a REST API, an MCP server and distributed events, and finds the text of those documents again by wording or meaning.

It is three products in one repository, sharing one version:

- **Vault Parse** reads a file into a document tree and renders it as Markdown. Its OCR and digital engines are `Microsoft.Extensions.DocumentExtraction` clients behind one routing client ([Text Extraction](text-extraction/text-extraction.md)).
- **Vault Extract** is the channel: upload, classification, field extraction, the review queue and the egress. Most pages here describe it.
- **Vault Index** chunks and indexes every document Extract releases, and serves passages back as evidence, never a generated answer ([Index Search](egress/index-search.md)). It is not published as packages yet; this repository's host includes it.

They are [ABP Framework](https://abp.io) application modules (ABP 11, .NET 11, Angular 22), licensed under LGPL-3.0-only.

```text
scans · photos · PDFs · Office files          content a caller already processed
        │                                                  │ (submit)
        ▼                                                  │
  text extraction ──► classification ──► field extraction ──► Ready
  (Markdown, OCR)     (document type)    (your fields)
        │
        ├─► REST API · MCP server · distributed events · CSV / XLSX download
        │       ├─► RAG platforms
        │       ├─► finance / CLM / HR / ERP systems
        │       └─► Claude Desktop, Cursor and other MCP clients
        │
        └─► Vault Index: chunks + vectors + full-text ──► search · outline · read (REST, MCP)
```

## What It Does and Does Not Do

- **Markdown first.** Every document becomes Markdown, the one text payload of every egress. Headings and tables survive, so downstream chunkers and LLMs can use them.
- **You define the schema.** Dignite Vault ships no document types and no business fields. Administrators define types and fields per layer (the Host, and each tenant separately); the channel classifies and extracts by them.
- **A trusted signal.** A document is published as Ready only when nothing needs review: a confirmed type, no suspected duplicate, no unresolved field problem. Everything else waits in an operator review queue.
- **Providers are host configuration.** The LLM and OCR providers and their keys are configured by whoever deploys the host, never by end users.
- **A channel, not an application.** Vault Index returns passages with their source, not answers. RAG Q&A, chat, approval workflows and business records (contracts, invoices) are out of scope: they belong to the downstream systems that consume the egress.

## Where to Start

| You want to… | Read |
| --- | --- |
| Run this repository on your machine | [Local Development](get-started/local-development.md) |
| Add the modules to your own ABP application | [Installation](get-started/installation.md) |
| Define what gets extracted | [Document Types and Fields](documents/document-types.md) |
| Operate the review queue | [Documents and Review](documents/documents.md) |
| Send content you already processed | [Submitting Processed Content](documents/submitting-content.md) |
| Integrate a downstream system | [Integration Events](egress/integration-events.md), [REST API](egress/rest-api.md) |
| Connect an AI client | [MCP Server](egress/mcp-server.md) |
| Search the text of documents | [Index Search](egress/index-search.md), [Index Status and Evaluation](deployment/index-status.md) |
| Deploy to production | [Deployment](deployment/deployment.md), [Deployment Checklist](deployment/deployment-checklist.md) |

## Documentation Map

### Get Started

- [Installation](get-started/installation.md) — packages, module dependencies, database, host configuration and the Angular UI
- [Local Development](get-started/local-development.md) — running the repository's host and SPA, sidecars, tests, troubleshooting

### Documents

- [Documents and Review](documents/documents.md) — uploading, lifecycle statuses, review reasons, operator actions, recycle bin
- [Document Types and Fields](documents/document-types.md) — the Host and tenant layers, field types, duplicate detection, validation rules, type packs
- [Submitting Processed Content](documents/submitting-content.md) — a document an AI client or business system processed itself: its Markdown, type and field values, which skip OCR, classification and field extraction
- [Sub-Documents](documents/sub-documents.md) — splitting bundles and embedded documents
- [Cabinets](documents/cabinets.md) — the manual filing dimension

### Text Extraction

- [Text Extraction](text-extraction/text-extraction.md) — the Markdown-first contract, digital-document providers, OCR provider choice
- [Vision-LLM OCR](text-extraction/ocr-vision-llm.md) — the default: a vision-capable chat model for photos, receipts and image-only PDFs
- [PaddleOCR](text-extraction/ocr-paddleocr.md) — a local OCR sidecar
- [Azure Document Intelligence](text-extraction/ocr-azure-document-intelligence.md) — cloud OCR (`prebuilt-layout`)
- [Parse Evaluation](text-extraction/parse-evaluation.md) — extraction quality on a corpus with ground truth, and the baseline CI holds it to

### Pipeline

- [Classification](pipeline/classification.md) — how documents are assigned a type, and declared types
- [Reprocessing](pipeline/reprocessing.md) — batch re-classification and re-extraction, single-document re-parse
- [Pipeline Runs](pipeline/pipeline-runs.md) — run history, retries and the review UI's payloads

### Egress

- [REST API](egress/rest-api.md) — reading documents and field values, filters, the endpoint reference
- [MCP Server](egress/mcp-server.md) — resources and search tools for AI clients, OAuth discovery, tenant scope
- [Index Search](egress/index-search.md) — hybrid keyword and vector search, outlines, type catalogs and pointer reads over REST and MCP, within each caller's read scope
- [Integration Events](egress/integration-events.md) — the distributed event contract, the Ready gate, delivery semantics
- [In-Process Integration](egress/in-process-integration.md) — reading Ready documents and a user's read scope from a module in the same host
- [Data Download](egress/data-download.md) — CSV / XLSX download of the document list
- [Operator Notifications](egress/operator-notifications.md) — in-app notifications for the uploader (not part of the egress contract)

### Configuration

- [AI Provider](configuration/ai-provider.md) — the keyed chat clients, model choice, behavior limits
- [Per-Document-Type Permissions](configuration/document-type-permissions.md) — per-type grants, ownership and the module-wide permissions
- [Options and Features](configuration/options.md) — every configuration section, the feature and the permission tree

### Deployment and Operations

- [Deployment](deployment/deployment.md) — database, file storage, certificates, Docker, reverse proxy, migrations
- [Deployment Checklist](deployment/deployment-checklist.md) — per-release smoke tests
- [Observability](deployment/observability.md) — OpenTelemetry export
- [Index Status and Evaluation](deployment/index-status.md) — the index status page, chunk view, retrieval test and index profiles, rebuilding a document, and measuring retrieval quality
- [GDPR User-Data Erasure](deployment/gdpr-user-data-erasure.md) — erasing the uploader's name on request
- [Field Architecture v2 → v3 Migration](deployment/field-architecture-v3-migration.md) — upgrading a 0.3.x deployment that holds field values

## Design Decisions and Changes

These pages describe the current behavior. Every release's changes, including breaking ones and their migrations, are in [CHANGELOG.md](https://github.com/dignite-projects/vault/blob/main/CHANGELOG.md). Older design decisions were written up in [GitHub Issues](https://github.com/dignite-projects/vault/issues), which remain as their record.

## See Also

- [ABP Framework Documentation](https://abp.io/docs/latest)
- [Dignite abp-modules](https://github.com/dignite-projects/abp-modules) — FlexFields, the shared MCP server, Notifications and Blob Management, which Dignite Vault builds on
