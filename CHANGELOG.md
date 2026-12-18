# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- **Field validation rules.** A field carries up to 10 checks its value must pass, each a one-line description and a
  JavaScript expression over the field's value (`value`) and the other fields it names (`inputs`, bound by field id),
  returning `true`, `false` or `[false, "detail"]`. They are evaluated in code, in a sandboxed Jint engine per rule
  (strict mode, 200,000 statements, 250 ms, 16 MB, no host objects), whenever field extraction, an operator's edit or
  submitted content writes the document's values, and a rule that does not hold sets the blocking
  `FieldValidationWarning` with the rule's description. A rule whose value or input is absent is skipped; one that
  throws or returns anything else counts as failing. `FieldDefinitionDto`, `CreateFieldDefinitionDto` and
  `UpdateFieldDefinitionDto` gain `validationRules` (`null` on update keeps them), and type packs move to **version 3**
  with each field's `validationRules`, inputs named by field name; version 1 and 2 packs still import. Deleting a field
  another field's rule reads is refused until that rule changes. New error codes `Extract:TooManyFieldValidationRules`,
  `Extract:InvalidFieldValidationRule`, `Extract:InvalidFieldValidationRuleInput`, `Extract:UnparsableFieldValidationRule`
  and `Extract:FieldReadByValidationRule`. A field with several failed rules shows one line per rule on the detail page.
  See [Validation Rules](docs/en/documents/document-types.md#validation-rules).

- **Drafting and trying validation rules.** `IFieldValidationRuleDraftAppService` (`/api/vault-extract/field-validation-rule-draft`)
  drafts a saved field's rules with the structured LLM client, from a requirement in words (`draft`) or from the checks
  the field's description states (`draft-from-prompt`, at most 10), and tries rules not yet saved on one document's
  stored values (`test`), returning each rule's outcome and detail without calling a model. A draft is returned only
  when it passes the checks saving applies; the model sees the type's fields and their value schemas, never document
  content. All three need `FieldDefinitions.Create` or `.Update`; trying also needs read access to the document, which
  must be of the field's type (new error code `Extract:FieldValidationRuleTestDocumentOfAnotherType`). An expression
  that closes the parenthesis it is evaluated in to add a statement (`true); (false`), or that is a function rather than
  its result (`() => ...`), is now refused as not one expression. The field editor of `@dignite/ng.vault-extract` gains
  a **Validation rules** section that edits, drafts and tries them, and the package exports
  `FieldValidationRuleDraftService` and `FieldValidationRuleOutcome`. See [Drafting and Trying Rules](docs/en/documents/document-types.md#drafting-and-trying-rules).

- **Submitting processed content.** A caller that converted, classified and extracted a document itself submits the
  result instead of the file: `POST /api/vault-extract/documents/submit` (`IDocumentAppService.SubmitAsync`) and the
  MCP tool `vault_extract_submit_document`, the MCP server's first write tool. The Markdown becomes the document's text
  and its `<!-- PageBreak -->` lines its pages; a declared type and field values complete classification and field
  extraction without a model call; whatever is left out runs on the server. The document has the usual lifecycle and
  integration events, no original file (`DocumentDto.FileOrigin` and `DocumentListItemDto.FileOrigin` are `null`, and
  are now declared nullable), and `DocumentDto.TextOrigin = Submitted` (`Parsed` for every other document).
  Needs the upload right for the type plus the new `VaultExtract.Documents.Submit` permission. The MCP tool asks the
  user to confirm first: through the client (elicitation over a Multi Round-Trip Request) where it can, otherwise by
  refusing until `userConfirmed=true`. `vault_extract_list_document_types` takes `includeExtractionSchema` and then
  gives each field its value schema and extraction prompt. The Markdown and the original file can instead be uploaded
  with one-time links (`POST .../documents/submission-uploads`, MCP `vault_extract_create_submission_upload`, which
  returns the `curl` command) and named by id; a submitted original is kept as an upload keeps its file, under the same
  type, size and duplicate checks. The links are Dignite Blob Management upload tickets: **a host installs
  `Dignite.Abp.BlobManagement.Application`, `.HttpApi` and `.EntityFrameworkCore` (a migration adds its two tables) and
  declares the managed container `vault-extract-submissions`**; until Blob Management has a stable release its packages come
  from abp-modules' GitHub Packages feed (`GITHUB_PACKAGES_TOKEN` to restore). See
  [Submitting Processed Content](docs/en/documents/submitting-content.md).

- **Host instances share the Data Protection key ring.** The host keeps it in the `Default` database
  (`Microsoft.AspNetCore.DataProtection.EntityFrameworkCore`, table `AppDataProtectionKeys`, a new migration) instead
  of on each machine, so a login cookie, an antiforgery token or a submission upload link issued by one instance is
  accepted by another, and a restarted container keeps its keys. Upgrading signs everyone out once. See
  [Data Protection Keys](docs/en/deployment/deployment.md#data-protection-keys).

- **The operator UI marks submitted documents.** The list and the detail page badge a document whose text a client
  submitted (`DocumentListItemDto` gains `TextOrigin` too), the file preview says such a document has no original file,
  and re-parse is no longer offered on one that has none (the server refused it). The Angular proxies are regenerated
  (`DocumentTextOrigin`, `SubmissionFileKind`, and the submit and upload-link methods).

- **A submission without its original file is checked for duplicates by its text.** The hash of the stored text is
  kept on the document (`SubmittedTextHash`, a new column with an index), and the caller's own earlier submission of the
  same text is refused with `Extract:DocumentSubmittedTextDuplicate` (`…InRecycleBin` when it is in the recycle bin) and
  the existing document's id, as an upload is refused for a file the caller uploaded before. A submission that brings
  its original is checked by the file's hash, as before.

- **Markdown files are read with their pages.** `.md` / `text/markdown` goes to a Markdown engine beside the Parse
  router instead of the MarkItDown catch-all; page metadata written the way Azure Document Intelligence writes it
  (`<!-- PageBreak -->`, `PageHeader`, `PageFooter`, `PageNumber`) becomes pages and page furniture. The Parse
  evaluation scores a client's Markdown for the corpus documents (`VAULT_PARSE_EVAL_CLIENT_MARKDOWN`). See
  [Parse Evaluation](docs/en/text-extraction/parse-evaluation.md#scoring-a-clients-markdown).

- **Chunking templates.** An index profile can chunk a document type as a whole document (while it fits the chunk
  size), by table row (each data row with its header and heading path) or by page of the file, besides by headings and
  by tokens: RAGFlow's `one`, `table` and `presentation` methods. On the evaluation set, a profile per type (short
  documents whole, tabular ones by row) raised passage MRR@10 from 0.959 to 0.979 and table questions from 0.875 to
  0.958; the default stays by headings. See [Index Profiles](docs/en/deployment/index-status.md#index-profiles).

- **Search hits carry their pages.** Every Index chunk records the pages of the document's file its text was read from,
  and search hits, reads, the MCP tools, the chunk view and the retrieval test show them (`firstPage`, `lastPage`).
  Extract's `DocumentIntegrationDto` gains `Pages`, the ranges of the Markdown read from each page (the shape of Azure
  Document Intelligence's `pages[].spans`), from the layout the parse kept; Index finds each chunk in the Markdown and
  takes the pages of what it found. dotnet/extensions#7904, which would let the chunker report its source elements, is
  unreleased with no date, so Index locates the chunks itself; when that lands, the locating step goes. See
  [Index Search](docs/en/egress/index-search.md#pages).

- **A Select field rides with its option's label.** Index reads the document type's field definitions
  (`GetFieldDefinitionsAsync`) when it syncs a document with field values, and puts a Select field's option label in
  front of the chunks instead of the stored option value: a question names "承認済み", not `st_02`. Existing documents
  change on their next sync; a label renamed later does too. See
  [Index Search](docs/en/egress/index-search.md#field-values).

- **`IDocumentIntegrationService.GetFieldDefinitionsAsync(documentTypeId)`** returns a document type's field
  definitions, as stored, to an in-process consumer with no user: name, display name, field type and its
  configuration (Select options, DateTime input mode, CKEditor content format, Table columns), display order and
  flags, archived fields included, in the current tenant's layer. A consumer that projects `ExtractedFields` itself
  no longer has to guess a field's type from the shape of its JSON. See
  [In-Process Integration](docs/en/egress/in-process-integration.md#field-definitions).

- **Index chunks carry their document's field values.** Index puts Extract's `extractedFields` (text, numbers, dates
  and lists of them, as `name: value` lines, 600 characters at most) in front of every chunk in what is embedded and
  what the reranker reads, so a question that names a document only by a field value, such as a tenant or a vendor,
  finds the passage that answers it. On the evaluation set, search with rerank went from 0.957 to 0.973 passage MRR@10,
  and the new entity questions from 0.947 to 1.000. Changed values re-embed the same chunks on the next sync. The
  `VaultIndex` migration `IndexedDocumentFieldContext` adds a nullable column; existing documents get their values on
  their next sync (a rebuild from the status page does it at once). See
  [Index Search](docs/en/egress/index-search.md#field-values).

- **Show a passage in its file.** The Vault Index chunk view and retrieval test mark chunks that hold a table or a
  figure and link each one to Extract's file preview, which opens a PDF on the layout view with the chunk's regions
  outlined and scrolled to (or at its first page when there are no regions). The preview reads them from its link:
  `/vault-extract/documents/{id}/file?regions=page,left,top,width,height;…` or `?page=N`. See
  [The Chunk View](docs/en/deployment/index-status.md#the-chunk-view).

- **Search hits outline their text on the page.** Every Index chunk now records where on its pages its text was read
  (`regions`: boxes from the page's top-left corner in fractions of the page, Amazon Textract's `BoundingBox` shape)
  and whether it holds a table or a figure (`content`, flags). Search hits, chunk reads, the chunk view and the
  retrieval test return both. Extract's `DocumentIntegrationDto` gains `Regions`, the page region of each element of
  the Markdown from the layout the parse kept; Index joins the regions under each chunk's range into a few boxes
  (RAGFlow keeps one box per source item on a chunk, `position_int`; Vault's items can be single table cells). Only
  pages the PDF engine read from the text layer have regions; a page read by a vision model has its page number only.
  The `VaultIndex` migration `ChunkRegions` adds two nullable columns; existing chunks get their content on their next
  sync and their regions on the next sync whose document has a current layout (a rebuild from the status page does
  both). See [Index Search](docs/en/egress/index-search.md#regions).

- **Index as an Agent Framework knowledge source.** `Dignite.Vault.Index.AgentFramework` provides
  `VaultIndexTextSearch`, the search behind Agent Framework's `TextSearchProvider` (before every run or as a
  `vault_search_passages` tool), with passages wrapped as untrusted document data, an optional rerank-score floor, and
  long conversations cut to their latest text. `Dignite.Vault.Index.HttpApi.Client` adds dynamic HTTP client proxies
  (`RemoteServices:VaultIndex`), so the same search works against a remote host. See
  [Index Search](docs/en/egress/index-search.md#agent-framework-agents).

- **Search can say it has no answer.** The Index evaluation set (version 5) gains 20 questions no document answers, and
  a new abstention measurement compares their top scores with the answerable ones'
  (`Evaluation/abstention-2026-11-17.md`): with `BAAI/bge-reranker-v2-m3` the best hit scores a median 0.98 for an
  answerable question and 0.006 for an unanswerable one. `Vault:IndexSearch:MinRerankScore` (off by default) drops
  reranked hits below a floor, so such a search returns none; at 0.05 it turned away 17 of 20 unanswerable questions
  and dropped 6 of 127 answerable ones, mostly cross-language. `rerankScore` is now documented as comparable across
  searches with one model, and the MCP search tool tells agents that a best hit far below 0.1 usually means no answer.
  See [Index Search](docs/en/egress/index-search.md).

- **Sub-documents of a PDF bundle get their pages as a file of their own.** When a container is a PDF with a current
  layout, each part that owns its pages (at least 80% of each page's text, and at least 80% of its own text on them)
  is cut out of the bundle into its own PDF (`bundle (p2-3).pdf`): it downloads, previews, has a layout and field
  sources like an uploaded document, and its pages are read from the bundle's parse (no second OCR). Parts sharing a
  page, embedded documents and non-PDF bundles keep the slice seed and no file. New columns
  `VaultDocumentSegments.FirstPage` / `LastPage` (migration `DocumentSegmentPages`); new `ParsePageCopier` in
  `Dignite.Vault.Parse.Abstractions`, implemented by `Dignite.Vault.Parse.Pdf`. This reverses the #487 follow-up's
  "the slice split stays the permanent design" for the case where the cut is cheap now: the layout already holds
  every page's parse. See [Sub-Documents](docs/en/documents/sub-documents.md#what-a-sub-document-is).

- **Where each field value was found.** Field extraction now also asks the model to quote, per field, the passages it
  read the value from (up to three, verbatim), and locates them in the Markdown: exactly, or ignoring width, case,
  spacing and Markdown/table markup (the approach of google/langextract). `DocumentDto.fieldSources` gives the ranges
  (`{ "<field>": [{ "offset", "length" }] }`), and the layout endpoint's new `fields` places them on the page as the
  regions of the paragraphs and table cells they cover. A Markdown correction clears the ranges; a re-extraction
  writes them again. New column `VaultDocuments.FieldSources` (migration `DocumentFieldSources`, default `{}`); the
  extraction response schema gains a required `sources` object. See
  [REST API](docs/en/egress/rest-api.md#reading-a-document). The **Layout** view of a PDF lists the fields beside the
  pages and outlines where each value was read when it is pointed at or clicked; the Angular proxies carry
  `DocumentDto.fieldSources`.

- **Layout view of a PDF** (`@dignite/ng.vault-extract`). The file preview of a PDF has a **Layout** switch that draws
  the pages with pdf.js (`pdfjs-dist`, a new dependency of the library, loaded only when the switch is turned on) and
  outlines every region the parse read, coloured by kind; pointing at one shows its text. Its worker runs on the main
  thread, so a host needs no worker asset. The Angular proxies are regenerated against the ABP 11 host for it: every
  call now sends an `Accept` header, `DocumentService.upload` takes `FormData`, and `getLayout` is new. See
  [Documents](docs/en/documents/documents.md#reviewing-a-document).

- **Document layout** (modules and shipped host). A parse now keeps the document tree it produced — sections, headings,
  lists, tables with merged cells, images with their OCR text, and the page region every element was read from — as the
  blob `layout/{documentId}`, and `GET /api/vault-extract/documents/{id}/layout` (`IDocumentAppService.GetLayoutAsync`)
  serves it as JSON with `current`, false once an operator has corrected the Markdown. A sub-document seeded from its
  slice, or a document parsed before this release until it is re-parsed, has none (`Extract:DocumentNoLayout`). `ExtractionDocumentJson`
  (`Dignite.Vault.Parse.Abstractions`) reads and writes the tree, which `Microsoft.Extensions.Documents` cannot
  serialize itself. The Angular client proxies are not regenerated yet. See
  [REST API](docs/en/egress/rest-api.md).

- **Vault Parse's document tree** (`Dignite.Vault.Parse.Abstractions`, `Dignite.Vault.Parse`). The first step of moving
  Parse onto `Microsoft.Extensions.DocumentExtraction`: `ExtractionDocumentMarkdown` renders the Markdown Vault stores from
  a `Microsoft.Extensions.Documents.ExtractionDocument`, `MarkdownDocumentReader` reads Markdown into one, and
  `ParseElementRoles` / `ParseContentProperties` / `ParseDocumentMetadata` name the conventions (list items, code,
  quotes, page headers and footers, provider, language, completeness). A table that spans rows or columns renders as an
  HTML table, and an indented block is kept as written (in engine output it continues a footnote). Every digital
  document of the parse evaluation corpus reads and renders back to the same scores.
- **Vault Index reuses its model results** (module). A chunk's enrichment and a section's or the document's summary
  are kept for a day in the host's distributed cache (ABP `IDistributedCache`, per tenant), keyed by the model, the
  instructions and the exact text read, so a document re-indexed after a small edit, re-synced after its job failed part
  way, or recompiled after some summaries failed asks the model only for what changed or failed. Only results that
  passed their checks are kept: an unreadable answer or a summary with an invented number is asked for again. The index
  and compile jobs log how many they reused. See
  [Index chat model](docs/en/configuration/ai-provider.md#index-chat-model-vaultindex).
- **Aspire AppHost for local development** (`src/Dignite.Vault.AppHost`). `dotnet run --project src/Dignite.Vault.AppHost`
  builds SQL Server 2025 with full-text search (`etc/docker/sqlserver-fts`), creates the `VaultExtract` and `VaultIndex`
  databases in a persistent container, runs `--migrate-database`, then starts the host and the SPA, with the Aspire
  dashboard showing every resource's console output and the host's traces and metrics. See
  [Local Development](docs/en/get-started/local-development.md#running-everything-with-the-aspire-apphost).
- **Vault Index embedding model switch** (shipped host and SPA). Changing `Vault:Index:EmbeddingModelId` no longer
  fails every changed document with `VaultIndex:EmbeddingModelChanged`: Index builds a new generation of vectors in the
  background from the chunks it holds (no pull from Extract, no re-chunking, no enrichment or summary calls), search
  keeps reading the old generation, and switches once every document with chunks is in the new one; the old vectors
  are then deleted. The new host keys `Vault:Index:PreviousEmbeddingModelId`, `PreviousEmbeddingEndpoint`,
  `PreviousEmbeddingApiKey` and `PreviousEmbeddingDimensions` keep the old model registered (under
  `VaultIndexConsts.PreviousEmbeddingGeneratorKey`), so search embeds queries with it and documents changed meanwhile
  stay findable; without it search is refused with `VaultIndex:EmbeddingModelChanged` until the switch, which is now
  the only place that code is raised. The rebuild starts with the first document synced after the change or the
  first `--migrate-database`, which also resumes one that stopped; configuring the old model back abandons it. The
  status summary adds `servingModelAvailable` and the `building*` progress fields, shown on the status page, and runs
  add the trigger `ModelChange` (4). The vector dimension stays 1024. Index migration `ModelSwitch` (a unique building
  generation per layer, and an index on `VaultIndexedDocuments (TenantId, GenerationId)`). See
  [Changing the model](docs/en/configuration/ai-provider.md#changing-the-model).
- **Vault Index summary operations** (shipped host and SPA). The index status page shows where each document's
  summaries stand (pending, current, out of date) with their compile time, LLM tokens and note, and counts the
  documents with summaries. **Recompile** (`POST /api/vault-index/status/documents/{id}/recompile`, permission
  `VaultIndex.Status.Rebuild`) compiles them again; it is refused without a chat model
  (`VaultIndex:ChatModelUnavailable`) or when the type does not compile summaries (`VaultIndex:SummariesOff`). The
  profile estimate counts about the model calls compiling would take. See
  [Index Status and Evaluation](docs/en/deployment/index-status.md#the-status-page).
- **Vault Index type catalog** (shipped host). `GET /api/vault-index/catalog` and the MCP tool `vault_index_catalog`
  list the documents of one type that the caller can read, ordered by title and paged (at most 50), each with its
  document summary where the type compiles summaries; `fieldFilters` narrow it as they narrow search. It is built
  when read, within the caller's read scope, so a caller who reads only their own uploads sees only those, and a
  deleted or binned document leaves it at once. Field values stay with Extract's `vault_extract_search_documents`.
  See [Index Search](docs/en/egress/index-search.md#catalog).
- **Vault Index section and document summaries** (shipped host and SPA; off by default). An index profile can have an
  LLM summarize each document along its outline: one sentence per section, from its own text and its subsections'
  summaries, and a short summary of the whole document. The outline returns them (`documentSummary`, and `summary` on
  each node, over REST and `vault_index_outline`, where they are wrapped as untrusted text) only while they were built
  from exactly the chunks it shows; they are compiled by a low-priority job after each sync and are stored as an
  artifact of the document. A summary that states a number its text does not is not kept, and a document whose text
  sits under one top heading is summarized from that heading's text and subsections, not from its one sentence. Needs Index's chat model; the rebuild estimate counts the documents to compile. Index
  migration `Summaries` (`Compilation` on `VaultIndexProfiles`, `Language` on `VaultIndexedDocuments`, token counts and
  a note on `VaultIndexArtifacts`, and one artifact per document and template). On the evaluation set an LLM picking
  the answering section from the outline was right 99% of the time with summaries and 76% with titles alone (93%
  against 13% where article headings have no caption), for about 3 model calls per document. See
  [Index Search](docs/en/egress/index-search.md#outline).
- **Vault Index chunk enrichment** (shipped host and SPA; off by default). An index profile can have an LLM add to
  each chunk a few keywords (in the keyword index) and the questions it answers (in the keyword index and in what is
  embedded); search results do not show them, the chunk view does. Needs `Vault:Index:ChatModelId`, Index's chat
  model on Extract's endpoint, which also writes the summaries above; without it the switches are disabled. One call per 10 chunks; a failed call leaves its
  chunks unenriched and is noted on the run, whose LLM tokens the status page shows. The rebuild estimate counts the
  enrichment calls. Index migrations `Enrichment` (`Keywords` and `Questions` on `VaultIndexChunks`, `Enrichment` on
  `VaultIndexProfiles`) and `EnrichmentFullText` (both columns in the full-text index, where Full-Text Search is
  installed). On the evaluation set it lifts the fused ranking but not reranked search. See
  [AI Provider](docs/en/configuration/ai-provider.md#index-chat-model-vaultindex).
- **Vault Index profiles and table-aware chunking** (shipped host and SPA). **Index profiles** sets, per document
  type or as the layer default, how documents are chunked (by headings or by tokens, chunk size, overlap). Before
  saving it shows what the change would rebuild (documents, chunks, the embedding tokens they last took); saving
  queues that rebuild in the background at low priority. REST under `/api/vault-index/profiles`, permission
  `VaultIndex.Profiles`. Tables written as HTML, as Azure Document Intelligence writes them, are now indexed as tables:
  before, DataIngestion's Markdown reader dropped them with all their text. A heading-chunked table stays whole with
  its surrounding text, and a large one is split by rows repeating its header. Documents indexed earlier with HTML
  tables are re-chunked on their next rebuild. New dependency `HtmlAgilityPack`. See
  [Index Status and Evaluation](docs/en/deployment/index-status.md#index-profiles).
- **Vault Index chunk view and retrieval test** (shipped host and SPA). From the index status page, **Chunks** shows
  what a document was cut into, and **Disable** takes a noisy chunk out of search, outline and read for everyone; the
  mark follows the chunk's text across rebuilds and ends when the text changes. **Retrieval test** runs a query as
  search does and lists every candidate with its keyword and vector rank, fused rank and rerank score, with the leg
  weights, candidate counts and rerank settable for one run. New permission `VaultIndex.Status.ManageChunks`, REST
  under `/api/vault-index/chunks` and `POST /api/vault-index/search-test`, and the Index migration `ChunkDisable`
  (an `IsDisabled` column on `VaultIndexChunks` and `VaultIndexChunkVectors`). See
  [Index Status and Evaluation](docs/en/deployment/index-status.md#the-chunk-view).
- **Vault Index field filters** (shipped host). Search takes `fieldFilters` (REST `fieldFilters[i].name / value /
  min / max`, MCP `vault_index_search.fieldFilters`) with `documentTypeCode`, and then returns passages only from the
  documents whose extracted fields meet every condition, as Extract's document list reads them. Conditions met by
  more than 10,000 documents are refused with `VaultIndex:FieldFilterTooBroad`. For modules in the same host, Extract
  adds `IDocumentAppService.GetIdsByFieldsAsync`, which returns the ids of the documents the calling user may read
  whose fields match, whatever their lifecycle status, so a document sent back to review after its release still
  matches at its released version; it is not a REST endpoint or MCP tool. See
  [Index Search](docs/en/egress/index-search.md#search) and
  [In-Process Integration](docs/en/egress/in-process-integration.md#filtering-by-extracted-fields-getidsbyfieldsasync).
- **Vault Index reranking** (shipped host). With `Vault:Index:RerankModelId` set (for example
  `BAAI/bge-reranker-v2-m3` on SiliconFlow; endpoint and key default to `Vault:Extract`'s), search reorders its
  leading 30 fused candidates with the rerank model over the Cohere / Jina rerank API, and falls back to the fused
  order when the call fails. Search results gain `reranked` and each hit `rerankScore`. On the evaluation set it lifts
  the passage-level MRR from 0.832 to 0.974. `Vault:IndexSearch` (`KeywordWeight`, `VectorWeight`,
  `RerankCandidateCount`) tunes the ranking; the weights stay equal by default. New packages-to-be
  `Dignite.Vault.Index.Abstractions` (`IReranker`) and `Dignite.Vault.Index.Reranking.Http`. See
  [AI Provider](docs/en/configuration/ai-provider.md#rerank-model-index).
- **Vault Index status page and retrieval evaluation** (shipped host and SPA). Under Vault Index → Index Status the
  host SPA shows the index summary (documents by state, chunks, the serving and configured embedding models, the
  keyword index), the indexed documents within the operator's read scope with their failures and runs, and a
  Rebuild that re-indexes one document from its current text. New permissions `VaultIndex.Status` and
  `VaultIndex.Status.Rebuild` (granted to the seeded `admin` by `--migrate-database`), REST under
  `/api/vault-index/status`, and the Angular library `@dignite/ng.vault-index` (built with the host, not published
  yet). The first evaluation set and its runner measure Hit@k and MRR for the fused search and each leg; the
  baseline is in [Index Status and Evaluation](docs/en/deployment/index-status.md#measuring-retrieval).
- **Vault Index search, outline and read** (shipped host), over REST (`GET /api/vault-index/search`,
  `/documents/{id}/outline`, `/read`) and MCP (`vault_index_search`, `vault_index_outline`, `vault_index_read` on the
  same `/mcp` endpoint as Extract's tools). Search fuses a Japanese full-text leg and an exact vector leg by
  reciprocal rank; outline returns a document's heading tree; read returns the stored text behind a chunk or section
  pointer, capped and announced when cut. Results are limited to the caller's Extract read scope, resolved per call;
  each call needs `VaultIndex.Search` and Extract's `VaultExtract.Documents`. Documents in the recycle bin or being
  reclassified are excluded. The Index migrations `Retrieval` and `FullTextSearch` add the hidden flag, the cited
  title and the full-text index; the latter is created only where Full-Text Search is installed, and without it
  search runs on vectors alone. A role needs `VaultIndex.Search` granted: `--migrate-database` grants it to the
  seeded `admin` role. See [Index Search](docs/en/egress/index-search.md).
- **Vault Index ingestion** (shipped host; Index is still unpackaged). A document released by Extract
  (`DocumentReadyEto`) is chunked by its heading tree, embedded, and written to `VaultIndexChunks` and the new
  `VaultIndexChunkVectors` (`vector(1024)`) in one transaction; recycle-bin, reclassification and deletion events
  follow it. A redelivered or concurrent event never starts a second job on the same document, and unchanged text is
  not embedded again. The embedding model is new host configuration, `Vault:Index` (`EmbeddingModelId`,
  `EmbeddingDimensions`, optional `EmbeddingEndpoint` / `EmbeddingApiKey` that default to `Vault:Extract`'s); the
  committed `appsettings.json` asks for `text-embedding-3-small` at 1024 dimensions. Without a model Index indexes
  nothing. On SiliconFlow use `BAAI/bge-m3` with `EmbeddingDimensions` set to `""`. `Vault:IndexIngestion` bounds
  the work. The first `--migrate-database` with a model backfills each layer's Ready documents. See
  [AI Provider](docs/en/configuration/ai-provider.md#embedding-model-index) and
  [Deployment](docs/en/deployment/deployment.md#vault-index-ingestion).
- **In-process contracts for a module that derives data from documents in the same host** (the groundwork for
  Vault Index). See [In-Process Integration](docs/en/egress/in-process-integration.md).
  - `IDocumentIntegrationService` (`Dignite.Vault.Extract.Documents.Integration`), an ABP integration service for
    ingestion with no user: `FindReadyAsync(id)` returns a Ready document's Markdown, field values, type id, owner,
    title and language, or `null`; `GetReadyIdsAsync` walks the Ready documents' ids by keyset cursor. It returns
    only what `DocumentReadyEto` announces (Ready, typed, not a container), is not exposed over HTTP, and is not
    behind the `VaultExtract.Enable` feature.
  - `IDocumentAppService.GetReadScopeAsync()`, for serving a signed-in user: the user's read scope as
    `DocumentReadScopeDto { Version, IsUnrestricted, DocumentTypeIds, OwnerId }`, the same scope the operator list,
    export and MCP search narrow by. In-process only: the REST controller implements it explicitly, so it adds no
    endpoint and no Angular proxy method.
  - `DocumentAccessScope` exposes `DocumentTypeIds` and `OwnerId`, and `IDocumentRepository` has
    `GetReadyIdsAsync`. A host or test that implements `IDocumentRepository` itself must add it.
- **Vault Index module skeleton** in `modules/vault.index/` (no features yet, and no packages: its projects are
  `IsPackable=false` until P0 is complete). The shipped host now depends on it, so **`--migrate-database` creates six
  `VaultIndex*` tables** through a second migrations context. They use the new `VaultIndex` connection string and fall
  back to `Default` without one; see [Connection Strings](docs/en/deployment/deployment.md#connection-strings) for the
  database Index's later storage will need. A module can now pack as a pre-release while the line is stable
  (`VaultPrereleaseModule` in `common.props`); Index uses it until `Microsoft.Extensions.DataIngestion` is stable.
- **`Vault:Extract:ReasoningEffort`** (shipped host): `None`, `Low`, `Medium`, `High` or `ExtraHigh`, sent as
  `reasoning_effort` on every call through `ChatOptions.Reasoning` unless the caller sets its own. A reasoning model
  spends its reasoning tokens out of the output cap that field extraction and Vision-LLM OCR size for their visible
  output; set `None` for `gpt-6-luna`. Unset sends nothing, and the committed `appsettings.json` does not set it.

- **Host: `Vault:Extract:VisionOcrDisableThinking`.** `true` sends `enable_thinking: false` with every request of the
  vision client, through the OpenAI SDK's JSON patch on the request the adapter starts from, so the caller's output cap
  and temperature still go out. A hybrid vision model on SiliconFlow thinks by default otherwise, and `ReasoningEffort`
  does not reach it there. Default `false`. The recommended vision model on SiliconFlow is now
  `deepseek-ai/DeepSeek-V4.1-Flash` with this switch on: on photographed payslips it read 94.8% of the values and
  looped once in 30 runs (p90 45 s), where `Qwen/Qwen3-VL-32B-Instruct` read 82.7% and looped 16 times (p90 181 s). See
  [Choosing a Vision Model](docs/en/text-extraction/ocr-vision-llm.md#choosing-a-vision-model).

### Changed

- **Microsoft.Extensions.AI 11.1.0.** `Microsoft.Extensions.AI`, `.Abstractions`, `.OpenAI` and `.Evaluation*` move to
  11.1.0, and `Microsoft.Extensions.DocumentExtraction.Abstractions`, `Microsoft.Extensions.Documents.Abstractions` and
  `Microsoft.Extensions.DataIngestion*` to `11.1.0-preview.1.26607.12`; the document packages are still pre-release and
  have no API change in this release. A consumer host references these at the same versions or later.

- **The extraction model no longer reports validation warnings.** The field-extraction call asks for values and
  sources only, and `FieldValidationWarning` comes from validation rules alone. A check written into a field's
  description no longer produces a warning (see the deploy note). Measured on a 114-row bank statement extracted
  correctly, the model warned on 4 of 19 runs, and on 14 of 19 when asked in a separate call, and caught 4 of 9 real
  mismatches; the same checks in code warned on none of 103 runs and caught all. An operator's edit now judges again
  the rules that read a value it changed, so a value corrected to pass clears its warning; before, only dismissing
  did. Submitted values are held to the rules too.

- **A long table is extracted in excerpts, so it is complete instead of cut off.** When the rows of the tables in a
  document's Markdown run past what one answer is sized for (half of `MaxFieldExtractionOutputTokens` at 4 tokens a
  character: 2,048 characters at the default), the type's `Table` fields are read in excerpts, one call each, a few in
  parallel: cut only between lines, preferably at a table's edge, with a table's header shown to an excerpt that
  starts inside it and the lines across a cut between lines of text shown to both sides. An excerpt whose answer has
  fewer rows than its recognised tables hold is read again in halves and the fuller reading kept. The rows are joined
  in document order without deduplication, and one last call extracts the other fields; it is not given the joined
  rows, which validation rules check in code. A single answer cut off inside a `Table` field is redone this way too. The
  measured 114-row statement now comes back with every row on Qwen3-30B-A3B-Instruct and DeepSeek-V3 (five of five
  runs after the last change), at about three times the input tokens of one call (30,000 to 38,000) and the same
  output (about 10,000). A `Table` field rule that reorders the rows (reversing a newest-first statement) applies
  only to a table that fits in one answer; a table read in excerpts keeps the document's order, which a validation
  rule can check. An excerpt still unread after a second call leaves the `Table` fields with their
  earlier values and the document with `FieldExtractionIncomplete`. See
  [Long Tables](docs/en/documents/document-types.md#long-tables).

- **Documents keep their files in Blob Management.** An upload's original, a submitted original and a page-range
  sub-document's cut are stored by Dignite Blob Management in the managed container `vault-extract-files`
  (`DocumentFileConsts.ContainerName`), by id: `FileOrigin.FileId`, a new column (migration `Added_FileOrigin_FileId`).
  The file goes to the recycle bin with its document (a sub-document withdrawn by a re-parse or reclassification too),
  comes back with a restore, and is deleted for good with it; it counts toward the tenant's `BlobManagement.StorageSize`,
  and a file whose bytes are not what its extension says is refused (`Dignite.Abp.BlobStoring:ContentTypeMismatch`).
  A page-range cut Blob Management refuses (over the quota, or switched off for the tenant) leaves that sub-document
  without a file of its own, seeded from its text. **Whoever holds `BlobManagement.Containers` can list and download
  every document file**, whatever the document-type permissions say: grant it only to those who may read every document.
  **Every host now installs `Dignite.Abp.BlobManagement.Application` and `.EntityFrameworkCore`** (no longer only to
  take submissions) **and declares the container `vault-extract-files` with the "any" preset**; without it, uploads fail.
  Files stored before name theirs by `FileOrigin.BlobName` in `extract-documents`, and `--migrate-database` moves
  them: in every layer that has any, it queues a low-priority job that copies each file into `vault-extract-files`,
  verified against the hash recorded at upload, points the document at it, and only then deletes the old blob, once
  no other document names it (recycle-bin documents included, with their file in the recycle bin). A sub-document
  spawned under #481 can name its source's blob; a permanent delete now keeps such a blob for the other document too. A file that cannot be moved stays where it is,
  still readable, with a logged reason; the next `--migrate-database` tries it again. A permanent delete that read a
  document before its file moved deletes nothing and fails with a concurrency conflict (`409`); calling it again
  deletes the document and its new file. `FileOriginDto` is unchanged. See
  [Original File Storage](docs/en/deployment/deployment.md#original-file-storage) and
  [Moving Older Files](docs/en/deployment/deployment.md#moving-older-files-to-blob-management).

- **BREAKING (`Document.Markdown`): an image is written as Azure Document Intelligence writes a figure.** The text
  read from an embedded image sits in a `<figure>` block, its caption in a `<figcaption>`, instead of between the
  `*[Image OCR p:N]*` and `*[End OCR]*` lines; see
  [Text Extraction](docs/en/text-extraction/text-extraction.md#markdown-first-contract). The old lines followed neither
  Microsoft convention (MarkItDown writes `*[Image OCR]` … `[End OCR]*`, one emphasis span) and put the page into the
  Markdown; the block now maps one to one onto the shared tree's image element (`Text` inside, `AlternativeText` as the
  caption), and its page stays in the tree's source references. A PDF figure's caption line and a DOCX/PPTX picture's
  alt text are now the image's `AlternativeText` (`GET .../documents/{id}/layout` shows it) and the figure's
  `<figcaption>`, instead of a paragraph above it. Figures are numbered (`<figure id="fig-1">`, the HTML `id`), so a
  sub-document cut cannot land on an earlier figure the LLM folded into the text, and a `<figure>` in a code block is
  code. Figures Azure Document Intelligence finds were kept as raw HTML
  before; they are now images like any other engine's, so classification and sub-document segmentation see them.
  `ImageOcrMarkup` is replaced by `FigureMarkup`, and `MarkdownDocumentReader.ReadInto` no longer takes the document.
- **The product is called Dignite Vault** (shipped host, Angular host app, docs). The host's `AppName` — the browser tab
  title, the sign-in page, the footer and the home page of the SPA — is `Dignite Vault` in English, `文書活用` in Japanese,
  `文枢` in Simplified Chinese and `文樞` in Traditional Chinese. Vault Extract and Vault Index stay the names of the
  modules: the menu group, the `VaultExtract.Enable` feature, the packages. Localization and text only; no EF migration
  and no change to the REST, MCP or EventBus contracts.
- **A scanned page inside a digital PDF is read by OCR** (`Dignite.Vault.Parse.Pdf`). The PDF engine judges each page's
  text layer — none, characters no font maps to text, a broken font encoding, scan noise (RAGFlow's rules) — and reads
  such a page, or one PdfPig cannot parse, with the host's OCR engine as a one-page PDF, onto that page. Before, a
  scanned page came through only as an embedded figure (and not at all when its image was JBIG2 or JPX), a garbled page
  as its garble, and an unparsable page was skipped. A PDF with no usable page still goes whole to the OCR engine. New
  options `PdfExtractor:OcrPagesWithoutText` (default `true`) and `PdfExtractor:MaxOcrPagesPerPdf` (default `30`); each
  such page is one OCR call. See [Text Extraction](docs/en/text-extraction/text-extraction.md#digital-extraction--engines-picked-per-file).
- **The PDF engine reads layout** (`Dignite.Vault.Parse.Pdf`). Every element of a PDF's document tree refers to its region
  of the page, and a drawn table's cells to theirs. A two-column body reads column after column instead of line by line
  across the columns, and is no longer taken for a table. A drawn table keeps its merged cells (stored as an HTML
  table), a table cut by a page break is joined into one with its repeated header dropped, and a cell wrapped between
  CJK characters is joined without a space. Clipping paths are no longer read as table rules. On the parse evaluation
  corpus: `report` text similarity 0.935 → 0.994 and heading recall 0 → 1, `pricelist` cell header recall 0.42 → 1,
  `invoice` 0.95 → 1. See [Text Extraction](docs/en/text-extraction/text-extraction.md#digital-extraction--engines-picked-per-file).
- **Vault Parse runs on `Microsoft.Extensions.DocumentExtraction`** (breaking for code that calls Parse or adds an
  engine). Every engine is a `DocumentExtractionClient` that returns a `Microsoft.Extensions.Documents` document tree:
  the PDF engine one section per page, the PowerPoint engine one per slide, the vision-LLM engine one per transcribed
  page. `ParseRoutingClient` is registered as `DocumentExtractionClient` and sends each file to the engine that reads it,
  and a PDF without text to the OCR engine; Extract's parse job injects it and stores the Markdown rendered from the
  tree. Removed: `ITextExtractor`, `TextExtractionContext`, `TextExtractionResult`, `NativePayload`,
  `IMarkdownTextProvider`, `DefaultTextExtractor`, `MarkdownProviderPriorities`, and the `Dignite.Vault.Parse.Ocr`
  package (`IOcrProvider`, `OcrOptions`, `OcrResult`); a host that references that package drops the reference.
  Renamed: `ElBrunoMarkdownProvider` → `ElBrunoExtractionClient`, `VisionLlmOcrProvider` → `VisionLlmOcrClient`,
  `PaddleOcrProvider` → `PaddleOcrClient`, `AzureDocumentIntelligenceOcrProvider` → `AzureDocumentIntelligenceOcrClient`.
  A custom engine derives from `ParseExtractionClient` or `ParseOcrClient`; see
  [Adding a custom engine](docs/en/text-extraction/text-extraction.md#adding-a-custom-ocr--digital-engine). Module and
  package names, configuration sections and the egress are unchanged. The Markdown scores the same on the parse
  evaluation corpus; it can differ from before in blank lines, the leading spaces of table cells, and nested list
  items, now indented to their parent's content instead of three spaces per level.
- **The parse job no longer archives an engine's native output** to the blob `extraction-native/{documentId}`, and
  `Document.ExtractionMetadata` loses its `NativePayloadManifest` (and `DocumentConsts.MaxNativePayloadArchiveBytes`
  goes). Existing rows read with the manifest ignored, and a permanent delete still removes the blob of an earlier
  parse. The engines keep their native answer on the tree's `RawRepresentation` (Azure's `AnalyzeResult`, the PaddleOCR
  sidecar's JSON), which Extract does not store.
- **Background jobs run in parallel, on a worker per slow stage** (modules and shipped host). Extract gives text
  extraction, classification (with segmentation and the cabinet suggestion) and field extraction workers of their
  own, and Index its indexing and its summary compilation, so a scan's OCR or a long contract's field extraction no
  longer holds up every other job in the host. Each worker runs up to `Vault:BackgroundJobs:MaxParallelJobExecutionCount`
  jobs at a time (4 unless set; every instance needs the same value). The host takes ABP's locks as SQL Server
  application locks on the `Default` database (`DistributedLock.SqlServer`), so several host instances can share the
  databases and each job, and each outbox batch, runs on one of them. Jobs of one document that now run at the same
  time take the document's lock around their writes, so they no longer fail each other's save; scope reconciliation
  skips a document a field extraction re-judged meanwhile, and a summary compilation of chunks replaced while it ran
  no longer overwrites the newer one. See [Background Jobs](docs/en/deployment/deployment.md#background-jobs).

- **Environment variables and command-line arguments override `appsettings.secrets.json`** (shipped host). ABP adds
  the secrets file after them, so it used to win; the host now adds them again after it. The secrets file still
  supplies whatever the environment leaves unset.
- **The host's OpenTelemetry export honours the standard `OTEL_EXPORTER_OTLP_*` variables**: when
  `OTEL_EXPORTER_OTLP_ENDPOINT` is set, the exporter reads the endpoint, protocol and headers from them and
  `OpenTelemetry:Otlp` is not applied, and `OTEL_SERVICE_NAME` names the service.
- **Removed: the containerized stack in `etc/docker/`** (`docker-compose.yml`, `run-docker.ps1`, `stop-docker.ps1`,
  `dynamic-env.json`) and the `aspire-dashboard` service of the root `docker-compose.yml`. Its Azure SQL Edge database
  cannot hold Vault Index's vector column; the AppHost replaces both. The images and `etc/build` stay.
- **Model calls retry, time out and throttle in one place** (shipped host). Every chat client, embedding model and the
  reranker run on `Microsoft.Extensions.Http.Resilience`'s standard pipeline, one per provider client: a concurrency
  limit, a total and a per-attempt timeout, retries that honour `Retry-After` (five, from 5 s up to 2 min, so a
  tokens-per-minute limit gets past its window), and a circuit breaker. The OpenAI SDK no longer retries on its own and
  `HttpClient.Timeout` is off. The new sections `Vault:Resilience:Llm`, `Vault:Resilience:Embedding` and
  `Vault:Resilience:Rerank` override the defaults with `HttpStandardResilienceOptions`' names. `AddVaultIndexHttpReranker`
  now returns the reranker's `IHttpClientBuilder`, so a host adds its own pipeline to it. See
  [Retries, timeouts and throttling](docs/en/configuration/ai-provider.md#retries-timeouts-and-throttling).
- **BREAKING: every package targets .NET 11 and ABP 11.** All projects move to `net11.0`, ABP 11.0
  (11.0.0), EF Core 11, `Microsoft.Extensions.AI` 11.0.1 and
  `Microsoft.Extensions.DataIngestion` 11.0.1 previews. A consumer host must target .NET 11 as well. EF Core 11 emits SQL
  for compatibility level 160, so `Default` needs SQL Server 2022 or later; `VaultIndex` still needs 2025. Neither
  database schema changes. A host that runs `dotnet ef` needs `Microsoft.EntityFrameworkCore.Design` in its startup
  project, which EF Core 11's Tools package no longer brings. The Angular packages stay on `@abp/ng.*` `~10.7.1` for
  now: `@dignite/ng.flex-fields` and `@dignite/ng.notification-center` declare `@abp/ng.core ~10.7.0` as a peer.
- **Classification, sub-document detection and cabinet suggestion call `IChatClient` directly.** They used
  `Microsoft.Agents.AI`'s `ChatClientAgent` only for `RunAsync<T>`; `GetResponseAsync<T>` is the same structured-output
  call, so prompts and results are unchanged. The `Microsoft.Agents.AI` package is gone from the module, and a host no
  longer needs to register its ActivitySource and Meter; the agent-level `invoke_agent` span is gone, the chat span
  stays. See [Observability](docs/en/deployment/observability.md).
- **BREAKING (shipped host deployment): the database behind `VaultIndex` must be SQL Server 2025 or Azure SQL.**
  The `Ingestion` migration creates a `vector(1024)` column, and `--migrate-database` fails on SQL Server 2022 or
  older. `VaultIndex` falls back to `Default`, so a deployment whose `Default` is an older SQL Server must set a
  `VaultIndex` connection string to a 2025 database before upgrading. LocalDB 2025 (version 17) works. See
  [Connection Strings](docs/en/deployment/deployment.md#connection-strings).
- **`Dignite.Vault.Extract.Application` depends on `Markdig.Signed` instead of `Markdig`** (1.3.2, same API and
  code). Microsoft's ingestion packages use the signed build, and the two ship the same `Markdig.dll`, so a host
  carrying both gets whichever copy wins. A host that references `Markdig` itself switches to `Markdig.Signed`.
- **The shipped host defaults to `gpt-6-luna`, and its `max_tokens` rewrite is opt-in.** OpenAI shuts down
  `gpt-4o-mini-2024-07-18` on 14 January 2027 and names `gpt-6-luna` as the replacement, so the committed
  `appsettings.json` uses it for all four model ids. The host rewrote every request's `max_completion_tokens` to
  `max_tokens` for SiliconFlow, including on the OpenAI default, whose reasoning models refuse `max_tokens` with a
  400. The rewrite now runs only with `Vault:Extract:UseLegacyMaxTokens: true`. **A SiliconFlow deployment must set
  it**: without it, field extraction and Vision-LLM OCR fall back to SiliconFlow's own cap of about 4,096 output
  tokens. See [AI Provider](docs/en/configuration/ai-provider.md#provider-wiring-extract).

- **Correcting the Markdown of a Ready document re-fires `DocumentReadyEto`** (`POST /api/vault-extract/documents/{id}/markdown`
  without `reprocess`). It fired nothing before (#555), so a consumer kept the text it had pulled; it now behaves
  like an operator field edit. A document that is not Ready fires nothing until it reaches Ready, and with
  `reprocess` the event still fires once, when re-extraction brings the document back to Ready. Subscribers that
  already treat `DocumentReadyEto` as an upsert need no change.

- **BREAKING (NuGet): the text-extraction stack is its own product, Vault Parse (#716, phase 2).** It moved to
  `modules/vault.parse/` and its packages, namespaces and module classes are renamed. Configuration is unchanged:
  the `VisionLlmOcr`, `PdfExtractor`, `OpenXmlExtractor`, `PaddleOcr` and `AzureDocumentIntelligence` sections keep
  their names, as do the keyed vision chat client (`"extract-vision-ocr"`) and every Extract error code. Migration for
  a host: swap the package references and the `[DependsOn]` types, and replace the `using` lines.

  | Before | After |
  | --- | --- |
  | `Dignite.Vault.Extract.Abstractions` (namespace `…Abstractions.Parse`: `ITextExtractor`, `TextExtractionContext`, `TextExtractionResult`, `NativePayload`, `ImageOcrMarkup`) | `Dignite.Vault.Parse.Abstractions` (namespace `Dignite.Vault.Parse`). `Dignite.Vault.Extract.Abstractions` keeps the ETOs |
  | `Dignite.Vault.Extract.Parse` / `VaultExtractParseModule` | `Dignite.Vault.Parse` / `VaultParseModule` |
  | `Dignite.Vault.Extract.Parse.Pdf` / `VaultExtractParsePdfModule` | `Dignite.Vault.Parse.Pdf` / `VaultParsePdfModule` |
  | `Dignite.Vault.Extract.Parse.OpenXml` / `VaultExtractParseOpenXmlModule` | `Dignite.Vault.Parse.OpenXml` / `VaultParseOpenXmlModule` |
  | `Dignite.Vault.Extract.Parse.ElBrunoMarkItDown` / `VaultExtractParseElBrunoMarkItDownModule` | `Dignite.Vault.Parse.ElBrunoMarkItDown` / `VaultParseElBrunoMarkItDownModule` |
  | `Dignite.Vault.Extract.Ocr` / `VaultExtractOcrModule` | `Dignite.Vault.Parse.Ocr` / `VaultParseOcrModule` |
  | `Dignite.Vault.Extract.Ocr.VisionLlm` / `VaultExtractVisionLlmOcrModule` | `Dignite.Vault.Parse.Ocr.VisionLlm` / `VaultParseVisionLlmOcrModule` |
  | `Dignite.Vault.Extract.Ocr.PaddleOcr` / `VaultExtractPaddleOcrModule` | `Dignite.Vault.Parse.Ocr.PaddleOcr` / `VaultParsePaddleOcrModule` |
  | `Dignite.Vault.Extract.Ocr.AzureDocumentIntelligence` / `VaultExtractAzureDocumentIntelligenceModule` | `Dignite.Vault.Parse.Ocr.AzureDocumentIntelligence` / `VaultParseAzureDocumentIntelligenceModule` |

  Namespaces follow the package names (`Dignite.Vault.Extract.Parse.*` → `Dignite.Vault.Parse.*`,
  `Dignite.Vault.Extract.Ocr.*` → `Dignite.Vault.Parse.Ocr.*`). `Dignite.Vault.Extract.Application` now depends on
  `Dignite.Vault.Parse.Abstractions` only, never on the orchestrator. The old package IDs get no further releases and
  are marked deprecated on nuget.org, pointing at their replacements. Vault Parse shares the repository version.
- **New host option `Vault:ExtractBehavior:MaxFieldExtractionOutputTokens`** (default `16384`): the most output tokens
  a field-extraction call asks the structured model for. Set it to that model's maximum output tokens. See Fixed below.
- **Module dependency rules are checked in CI** (`etc/scripts/check-module-references.mjs`): `vault.parse` references
  nothing else in the repository, `vault.extract` never references `vault.index`, and `vault.index` may reach Extract
  only through `Abstractions` / `Application.Contracts` / `HttpApi.Client`.

- **Repository layout (#716, phase 1)** — no change for package consumers: every NuGet PackageId, namespace and
  npm package name is the same. For contributors: the module moved from `core/` to `modules/vault.extract/`, the
  host from `host/src` to `src/Dignite.Vault.Extract.Host/`, `host/etc` to `etc/`, and the Angular library to its
  own workspace in `modules/vault.extract/angular/`. The solution is now `Dignite.Vault.slnx`. All Angular
  workspaces are npm workspaces of the root `package.json`: run `npm install` once at the repository root, not
  inside `angular/`.
- **ABP Framework `10.7.1`** (was `10.7.0`) and LeptonX Lite `5.7.1` (was `5.7.0`), on both sides: every `Volo.Abp.*`
  package and every `@abp/ng.*` package.
- **abp-modules `10.7.6`** (was `10.7.1`), on both sides: `Dignite.Abp.FlexFields.*`, `Dignite.Abp.AspNetCore.Mcp`,
  `Dignite.Abp.Notifications.*`, `Dignite.NotificationCenter.*` and `@dignite/ng.flex-fields`,
  `@dignite/ng.flex-fields-ckeditor`, `@dignite/ng.notification-center`. What reaches Dignite Vault:
  - MCP tool results are no longer `\u`-escaped. Non-ASCII text (Japanese, Chinese) and `<`, `>`, `&` reach the MCP
    client as written, so a document body or a title is several times shorter for the model. The parsed JSON is
    unchanged, so a client that parses it needs no change. `PromptBoundary` still encodes `<` inside the content it
    wraps, so the `<document>` / `<field>` boundary holds as before.
  - A rich-text (CKEditor) field keeps `mailto:` and `tel:` links; before, they lost their `href`.
  - The CKEditor `Full` toolbar has left, center and right alignment for HTML fields.
- **Extension points for a host that subclasses the module.** `DocumentPipelineRunManager.PersistAndDeriveAsync` and
  `CabinetReadAppService.CheckReadPolicyAsync` are `protected virtual` (they were `private`), and
  `DocumentTypePackAppService` has a protected `BackgroundJobManager` property. No constructor changed.
- **CI runs the `Ocr.PaddleOcr` and `Ocr.AzureDocumentIntelligence` test projects.** The host does not wire either
  provider, but both packages are published, so their tests now gate a release.

### Fixed

- **A field-extraction answer cut off at the output limit no longer empties the document's fields.** A `Table` field
  over a long table (a 114-row bank statement) could run the model past `MaxFieldExtractionOutputTokens`; the cut-off
  JSON did not parse, every field came back empty (dates, balances and bank name too), the empty set replaced the
  document's values, and the document went Ready. Now the fields that finished before the cut are written, the others
  keep the values the document had (a table is never stored with only its first rows), and the document gets the
  blocking `FieldExtractionIncomplete` review reason, which so far meant only "too long to send". The schema asks for
  short fields first and tables last, then for warnings before the quoted sources, so a provider that writes in schema
  order loses the fewest fields; an answer cut off only in its sources counts as complete. A schema with a `Table`
  field now always asks for the full `MaxFieldExtractionOutputTokens`, where before the table was budgeted like a
  number. See [Answers Cut Off at the Output Limit](docs/en/documents/document-types.md#answers-cut-off-at-the-output-limit).

- **A searchable scan on a page at `/Rotate 90` or `270` is no longer read twice.** The full-page scan under the
  page's OCR text layer was measured by its own sides, which are swapped on such a page, so it missed the coverage
  bar: it went to the OCR engine as a figure, and the page's text came out twice in the Markdown.

- **Sub-documents and layouts (from the refactor review).**
  - A bundle part is cut by page only when reading it from those pages moves at most 40 characters into or out of it.
    Before, up to a fifth of a part could move: the tail of one document (its total, its signature) at the top of the
    next one's first page went to the next document, and field extraction ran on the wrong text. Such parts keep
    their slices.
  - A re-parse that is refused (no text) or fails no longer overwrites the layout of the text that stays.
  - Clearing a document's fields (a reclassification, a turn into a container) clears their sources too.
  - A sub-document spawn that fails deletes the pages it cut, so no file is left behind if no retry comes.
  - Two runs spawning the same sub-document at once no longer share its cut file: the one that failed could delete
    the file the other's sub-document was being saved with. Each attempt now cuts under a name of its own.
  - The "no layout" and "cannot re-parse a sub-document" messages describe sub-documents cut by page correctly.
- **Classification and field extraction (from the refactor review).**
  - A type code the model was not offered is no classification: the document goes to review, as for an answer with
    an untrustworthy confidence. The job looked the code up in the whole layer, so a model that made one up, or a
    document whose text asked to be filed as another type, could land outside the candidates the job chose.
  - A field schema over `MaxFieldSchemaPromptLength` at extraction time (a host that lowered the ceiling after the
    types were configured) now ends the run Failed instead of being retried for days: the call-site check throws
    `InvalidDataException`, which marks a permanent failure, not `InvalidOperationException`.
  - The code suggestion on the document-type and field creation forms (`ISlugSuggestionAppService`) needs
    `DocumentTypes.Create` or `FieldDefinitions.Create`, checked in the method. It asked for
    `Documents.ConfirmClassification`, so a schema admin without document rights got no suggestion.
  - The MCP type schema lists at most 200 fields per type (`MaxDocumentTypeFields`), and
    `vault_extract_list_document_types` at most 1,000 per call (`MaxDocumentTypeListFields`), filled in typeCode
    order; the field count of a type is not capped when it is configured, so the payload had no ceiling. A cut type
    reports `fieldsTruncated` and `fieldCount`, and the tool's new `documentTypeCode` parameter returns one type
    alone.
  - A quoted passage found more than once in the Markdown gives its field no source (`fieldSources`). A bare value
    quoted without the words around it ("1", "13,200") was placed at its first occurrence, which could be anywhere.
    A verbatim quote found once is placed there, whatever looser variants the text also holds.
- **PDF reading (from the refactor review).**
  - One page PdfPig cannot parse no longer fails the whole PDF: PdfPig runs a page's content stream when the page is
    taken, outside the per-page guard. The page is dropped and the document marked incomplete.
  - A line repeated at the page edge is dropped as a running header or footer only when its numbers are the same on
    every page or a page number. Per-page subtotals and ledger rows at the top or bottom of each page were dropped.
    One stray line of the same shape (a bare number above a bare page number) now stays by itself; it made every
    page keep its page number.
  - A line of a document's own text, or of a picture's transcription, that reads as a figure marker (`*[Image OCR]*`,
    `*[End OCR]*`) is written with a backslash before its first `*`, which Markdown shows as the same text. It opened
    or closed a figure span no figure made, which sub-document detection then read.
  - An HTML table cell keeps text its entities encode as angle brackets (`p &lt; 0.05`): tags are removed before the
    entities are decoded.
  - A table that starts the next page under a different header row is a table of its own, not the previous one's
    continuation. A header is read from the rows the way Python's `csv.Sniffer.has_header` reads it (a first row that
    differs from the rows under it, column by column), so a table of text cut by a page break, whose next page opens
    on a row of text like its header, is still joined.
  - An embedded image whose pixel count is over `PdfExtractorOptions.MaxImagePixels` (default 89,478,485, Pillow's
    decompression-bomb limit) is skipped before it is decoded, and the document marked incomplete. A 140 KB PDF
    declaring a 12,000 × 12,000 raster of one colour took 1 GB to read.
  - A page in capitals or a table of contents with dot leaders is no longer taken for a garbled text layer and sent
    to OCR.
- **Vision-LLM OCR: images too large to decode.** An image the engine has to shrink is refused from its header when it
  declares more pixels than `VisionLlmOcr:MaxInputImagePixels` (new, default 89,478,485, the limit PDF images use):
  the engine throws `InvalidDataException`, so the parse run ends Failed without automatic retries, and a PDF or Office
  figure is dropped with the document marked incomplete. A 389 KB PNG of one grey level declaring 20,000 × 20,000
  pixels took 400 MB to shrink, and any user who can upload could send one. A JPEG or WebP is now decoded straight at
  a reduced size instead of at full size, and a scanned PDF page that would be over the cap at 300 dpi (an A0 drawing
  is 139 megapixels) is rendered at the resolution that fits it. See
  [Vision-LLM OCR](docs/en/text-extraction/ocr-vision-llm.md#images-too-large-to-decode).
- **Index chunking and pages (from the refactor review).**
  - With the by-page template, pages that arrive after the first indexing (a re-parse rendering the same Markdown)
    now re-chunk the document; before, it stayed chunked by headings.
  - A by-page cut that falls inside a table moves to the table's end. A cut inside an HTML table left rows the reader
    dropped.
  - A table row is no longer placed on the next table's pages when that table repeats the same header.
  - Placing chunks no longer scans to the end of the document for every line; the search stops at its reach.
  - A sync that cannot read the layout this time (Extract fails open) keeps the chunks' pages instead of clearing them.
    With the by-page template it also keeps the chunks: they were re-chunked by headings and re-embedded, and stayed so
    until the document's next event. Where the chunks were cut by page is now stored apart from the text's hash
    (`IndexedDocument.PageCutsHash`).
  - A zero-width space in a document's own text no longer keeps its line from being placed.
  - A summary compilation whose every model call the provider refused for good (a 4xx other than 408 and 429: a
    rejected key, an unknown model) ends without a retry and logs why; the next sync or rebuild compiles again. It
    was retried for days, every attempt making the same calls.
  - Vector candidates at the same distance (a document uploaded twice) are ordered by chunk id, as keyword candidates
    already were, so which of them makes the cut does not depend on the plan.
- **Index search (from the refactor review).**
  - A search no longer fails, or waits minutes, on the embedding model. The query is embedded through the HTTP client
    ingestion uses, whose retries are sized for a throttled bulk run and whose circuit breaker opens for every caller
    when a backfill reaches the provider's limit. Past `Vault:IndexSearch:QueryEmbeddingTimeout` (10 seconds), or when
    the model fails, the search answers from the keyword leg alone and says so: `vectorSearchFailed` on the REST
    result, the MCP search tool and the retrieval test. A search whose caller hangs up, or whose Agent Framework run is
    cancelled, now stops with it.
  - With `MinRerankScore` set, the retrieval test lists every candidate again, marks the ones search drops and shows
    the floor. It showed only the hits above it, so the floor could not be measured where the docs say to measure it.
  - Reading on from a chunk steps over a disabled chunk. `nextPointer` was `null` before one, as at the document's end.
  - Disabling a section's only chunk leaves the outline's other pointers where they were: the outline is numbered over
    disabled chunks too, and the section is left out with a gap in its siblings' numbers. Before, the sections after
    it moved up, so a `node:` pointer an agent already held read another section. Summaries are keyed the same way;
    their template version moves to 3, so summaries compiled before are out of date until recompiled (**Recompile**,
    or the next sync).
  - A host's own `IReranker` that answers with more or fewer scores than texts is a failed rerank: the fused order is
    kept. One score short made the search fail with an index error; a surplus was ignored.
  - A document over `MaxChunksPerDocument` fails before the enricher reads any chunk. It was counted after enrichment,
    so a spreadsheet of thousands of rows indexed by table row paid a model call for every ten rows and then failed.
  - A by-page cut no longer fails the document when its Markdown opens with an empty line and a page starts on a
    table line right after it.
  - A chunk longer than the 6,000 characters the enricher sends is followed by a note that it is cut, as summaries
    already mark theirs.

- **Index: a table with an empty cell no longer fails the document.** DataIngestion's Markdown reader
  (11.0.0-preview.1) throws `ArgumentNullException` on a table cell with no text (dotnet/extensions#7956), so every
  document with one failed indexing: 5 of 16 Ready documents in the local corpus, invoices and price lists among them.
  Index now holds such cells open with a zero-width space while the reader parses and drops it from the chunks; their
  text and search results are unchanged. Documents that failed this way index on their next sync or **Rebuild**.

- **Layout viewer (from the refactor review).**
  - A document without a layout shows the "no layout" notice instead of the error alert: the error body of the blob
    request is now read.
  - Turning the layout off and on, or leaving the page, while pages load no longer leaves pdf.js work running, nor
    lets an older load overwrite a newer one.
  - Layout regions can be reached and selected with the keyboard, and image badges keep dark text on their light fill.
  - A long PDF no longer holds a canvas for every page. Each page was drawn at full size and screen density, about
    20 MB for an A4 page on a high-density screen, so a bundle of a few hundred pages took gigabytes and could crash the
    tab. As pdf.js's own viewer does, only the pages near the view and the ten most recently seen are drawn, with their
    regions; the others are empty frames of their size.

- **A date field lost its value whenever the model wrote a time.** The field-extraction prompt named every `DateTime`
  field by its type, whatever its input mode, so the model answered a Date-mode field as `2026-11-20T00:00:00` and the
  date reader rejected it; the schema's pattern would have refused that, but SiliconFlow does not enforce patterns.
  A `DateTime` field is now named by its input mode (`Date`, `DateTime` or `Month`), and the instructions give the
  `Month` format too.
- **Extract's background jobs were stored under their args types' full names**, not the `VaultExtract.*` names the
  documentation gives: ABP reads `[BackgroundJobName]` from the args type, and Extract had put it on the job class. A
  rename or a namespace move of an args type would have stranded the jobs queued under the old name, which ABP
  abandons. See the deploy note.
- **A pipeline job executed a run that had ended or that a later attempt had superseded.** When an operator retried a
  failed parse while ABP still held the failed job for its own retry, both ran: the second to finish failed on the
  Markdown the first had written and left the document `Failed`, retried for two days. A job now runs its run only
  while the run has not ended and is the stage's latest attempt; a superseded run that never ended is marked
  `Skipped` ("Superseded by attempt N.").

- **`dotnet run --migrate-database` inside the repository migrated nothing** (shipped host) since the monorepo
  relayout. The migration service still carried the application template's "create the initial migration" step: it
  looked for `Migrations` under the solution's `src/`, found none (they are in the host project), asked the ABP CLI to
  scaffold one, and returned before migrating while still printing `Migration completed.` Outside the repository
  (a container) the step was skipped, so deployments were not affected. The step is removed; the command migrates and
  seeds.
- **A reranker that timed out failed the search** instead of falling back to the fused order. `HttpClient.Timeout`
  surfaces as a `TaskCanceledException`, which the fallback treated as the caller cancelling. Only the caller's own
  cancellation ends a search now.

- **Field extraction no longer fails because it asks the model for more output than the model allows.** The workflow
  estimates the worst-case output of the field schema and sent that estimate as the call's max tokens, uncapped. The
  estimate is large: the validation-warning allowance alone is about 67k tokens, and one Tags field at its default
  configuration adds about 103k. A provider refuses a request above its model's limit, so the call returned
  `400 Bad Request` on every retry and the document ended **Failed**. SiliconFlow refused DeepSeek-V3 at 177,664
  ("exceeded max_seq_len (163840)") for a type with a Tags field. OpenAI's `gpt-4o-mini` allows 16,384 completion
  tokens, less than the validation-warning allowance alone, so every field-extraction call against it asked for more
  than the model allows. The estimate is now sent only up to
  `Vault:ExtractBehavior:MaxFieldExtractionOutputTokens`. Documents already Failed this way recover with **Retry** on
  the document page, or `POST /api/vault-extract/documents/{id}/retry-pipeline` with `"pipelineCode": "field-extraction"`.
  `FieldExtractionWorkflow`'s constructor now also takes `IOptions<VaultExtractBehaviorOptions>`, so a host that
  subclasses it passes that through.
- **A provider's permanent refusal no longer sends the same request again for two days.** The parse (OCR),
  classification and field-extraction jobs failed the run and rethrew every exception for ABP's job retry. That is
  right for throttling, timeouts and server errors. A provider that refused the request itself (an HTTP 4xx other than
  408 or 429) refuses it on every retry, though, and each retry re-sent it; the self-test that found the max-tokens
  bug above saw four queued jobs of one document all re-run once the cause was fixed. Those jobs now fail the run and
  end, with a warning that names the status. The run stays **Failed** and **Retry** works as before, once the cause
  (configuration, a model limit) is fixed. The split follows the provider SDKs' own retry policies, which retry 408,
  429 and 5xx only. A failure without an HTTP status is retried as before.
- **A file that can never be parsed no longer retries for two days.** A corrupt or unsafe XLSX
  (`XlsxSafetyGuard`, a failed XLSX conversion) and a scanned PDF with more pages than `VisionLlmOcr:MaxPdfPages`
  fail the same way on every attempt, but carry no HTTP status, so the parse job kept retrying them. The pipeline
  jobs now also end on a `System.IO.InvalidDataException` anywhere in the failure
  (`ProviderFailureClassifier.IsInvalidInput`): the run stays **Failed** and **Retry** works once the file is
  replaced or the limit raised. `VisionLlmOcrProvider` throws `InvalidDataException` instead of
  `InvalidOperationException` for the page limit, which is what a custom caller catching that type sees change.
  Decided without a separate issue: no new public exception type was added, because the VisionLlm provider
  references only `Dignite.Vault.Parse.Ocr` and a shared type had no natural home. The cost is that an
  `InvalidDataException` caused by a truncated read also ends the run and needs one manual **Retry**.
- **A document an operator rejected can no longer come back as Ready.** `RejectReview` moved the document to
  **Failed**, but the lifecycle is re-derived from the pipeline runs and review reasons after many later actions
  (allowing a duplicate, editing fields, a field re-extraction, the schema cleanup jobs), and that derivation never
  looked at the rejection. A rejected document could therefore turn **Ready** and publish `DocumentReadyEto`. A
  still-rejected document now derives **Failed** wherever it would have derived **Ready** or **PendingReview**; a
  run in flight still shows **Processing**. Reclassifying or confirming the document resets the rejection and
  releases it, as before. Those later actions are still allowed on a rejected document; they just no longer change
  its status. Decided without a separate issue: the code already documented rejection as dominant and did not
  enforce it.
- **Sub-document detection no longer retries a provider's permanent refusal.** The segmentation job was left out
  of the rule above: an HTTP 4xx other than 408 or 429 from the structured model went back to ABP's retry loop. It
  now ends the detection the way a schema-drift answer does: a container gets the `SegmentationIncomplete` review
  reason, a concrete document skips figure routing and extracts normally. Re-parsing the document runs the split
  again once the cause is fixed.
- **One slow figure no longer fails the whole document.** A PDF, DOCX or PPTX with embedded images sends each image
  to the OCR provider, and a failed image is meant to be skipped with the result marked incomplete. A provider
  *timeout* escaped that rule, because it surfaces as a cancellation, and failed the parse run after the other
  figures had already been paid for. A timeout now skips the figure like any other figure failure;
  `extractionIsComplete` is `false` and the reason says how many figures were lost. A host or job shutdown still
  aborts the parse.
- **A PDF page with a drawn table grid, a picture and no text no longer fails the parse.** Such a page (an image-only
  form page, or one whose only text was a running header) threw `ArgumentOutOfRangeException` and took the whole
  document with it. It now renders its figure transcription.
- **A document uploaded with a declared type and no extractable text no longer reaches Ready with no fields.** The
  declared type was applied even when the parse produced no text, field extraction ran over an empty body, and
  the document was released. The declaration is now retracted and the document goes through automatic
  classification, which routes it to review like any other empty upload. Confirming a type by hand already refused
  a document without text.
- **A file ElBruno cannot convert is reported incomplete.** A corrupt `.html`, `.rtf` or `.epub` was stored as a
  complete, empty document. `extractionIsComplete` is now `false` with the reason "The file could not be converted
  (corrupt or unsupported format)", as it already was for a DOCX or PPTX that cannot be opened. A PDF is unaffected:
  an empty PDF result still falls back to whole-page OCR.
- **Turning a field's unique key off releases the documents it had parked.** Deleting the last unique-key field
  cleared the duplicate basis; switching `IsUniqueKey` off, in the field editor or through a `CreateOrUpdate` pack
  import, did not, so documents stayed blocked by a `DuplicateSuspected` that no schema backed any more. Both paths
  now queue the same cleanup. Documents parked this way before the upgrade are released by switching the flag on
  and off again, or by **Allow duplicate**.
- **The document page explains a document that is waiting because its body is too large for field extraction.**
  `reviewReasonDetails` had no item for `FieldExtractionIncomplete`, although the reason blocks Ready, so the page
  showed neither the reason nor "waiting for reviewer". The REST detail response now carries the item
  (`isBlocking: true`).
- **PaddleOCR and Azure Document Intelligence separate fallback paragraphs with `\n\n` on every platform.** They
  used the platform line ending, so the same file produced CRLF Markdown on Windows and LF on Linux. Linux
  deployments see no change.
- **A table nested inside a Word table cell is no longer dropped.** A Markdown cell cannot hold a table, so the
  nested table's text was left out of the Markdown, and the result was still reported complete. Each nested table,
  at any depth, is now rendered as its own table right after its host table, the way a picture inside a cell
  already was. Documents parsed before the upgrade get the missing text with **Re-parse**.
- **A damaged footnotes or endnotes part no longer fails the whole DOCX.** Body blocks were skipped one by one when
  malformed, but the notes pass was not guarded, so one bad note lost a document whose text had already been
  extracted. A note that cannot be read is now skipped; `extractionIsComplete` is `false` and the reason counts
  the notes lost.
- **Headings inside a picture's transcription in a PDF are left as the OCR provider wrote them.** The step that
  rejoins a heading the PDF text layer split across lines also ran over the transcription between the
  `*[Image OCR]*` markers and could join two of its headings into one.
- Smaller fixes: a pipeline run's status message is cut on a character boundary (a long provider error could end
  in half a surrogate pair), and the PaddleOCR HTTP response is disposed.

### Deploy note

- **Validation checks written into field descriptions stop producing warnings.** Rewrite each such check as a
  validation rule of its field (through the field API or a version 3 type pack) and remove the check from the
  description. `draft-from-prompt` drafts the rules from the description; try them on a processed document with `test`
  before saving. Warnings documents already hold stay until
  they are dismissed, re-extracted or corrected. The Extract migration `Added_Field_ValidationRules` adds the not-null
  `VaultFields.ValidationRules` column (default empty, read as no rules).

- **Figures in stored Markdown.** Documents parsed before this release keep the `*[Image OCR]*` lines in their
  Markdown, and classification and sub-document segmentation no longer read those as figures. **Re-parse** such a
  document to write its figures as `<figure>` blocks (it re-runs classification and re-splits its sub-documents). The
  re-parse also gives it the layout it lacks (see Document layout): its pages and regions in Index, its fields placed
  on the page, and a bundle's parts cut into files of their own pages.

- **Extract migrations `DocumentFieldSources` and `DocumentSegmentPages`.** Both add columns only:
  `VaultDocuments.FieldSources` (not null, default `'{}'`) and two nullable page columns on `VaultDocumentSegments`.
  Existing documents have no field sources until their fields are extracted again (re-extract or re-parse); existing
  sub-documents keep their slices. The `Default` and `VaultIndex` databases migrate in the same `--migrate-database` run.

- **Index chunk pages.** The Index migration `ChunkPages` adds two nullable columns to `VaultIndexChunks`. Chunks
  indexed before it have no pages until their document is synced again. The next event for the document places them
  without re-chunking or re-embedding; **Rebuild** on the index status page does it at once, re-embedding the document.
  Either needs the document's layout: one parsed before this release has none, and its chunks get pages only after it
  is re-parsed.

- **Index page cuts.** The Index migration `IndexedDocumentPageCuts` adds the nullable `PageCutsHash` to
  `VaultIndexedDocuments`. A document of a by-page profile indexed before it is chunked and embedded once more on its
  next sync, since the text hash no longer includes the pages.

- **Stop the old version before migrating.** An instance abandons, without retry, a queued job whose name it does not
  know. An instance of the previous version that still runs therefore abandons the jobs this version queues: every
  pipeline job (renamed, below) and the move of older files to Blob Management that `--migrate-database` queues. Stop
  every old instance, run `--migrate-database`, then start this version. To queue again jobs an old instance abandoned
  anyway, see [Migrations](docs/en/deployment/deployment.md#migrations).

- **Background job names.** Jobs queued before the upgrade carry the old names, and the new host abandons them. Let
  the queue drain first, or rename them in the `Default` database before starting the new host:

  ```sql
  UPDATE AbpBackgroundJobs SET JobName = CASE JobName
      WHEN 'Dignite.Vault.Extract.Documents.Cabinets.DocumentCabinetSuggestionJobArgs' THEN 'VaultExtract.DocumentCabinetSuggestion'
      WHEN 'Dignite.Vault.Extract.Documents.Pipelines.Classification.DocumentClassificationJobArgs' THEN 'VaultExtract.DocumentClassification'
      WHEN 'Dignite.Vault.Extract.Documents.Pipelines.FieldExtraction.DocumentFieldExtractionJobArgs' THEN 'VaultExtract.DocumentFieldExtraction'
      WHEN 'Dignite.Vault.Extract.Documents.Pipelines.Reprocessing.DocumentFieldReextractionDispatcherArgs' THEN 'VaultExtract.DocumentFieldReextractionDispatcher'
      WHEN 'Dignite.Vault.Extract.Documents.Pipelines.Parse.DocumentParseJobArgs' THEN 'VaultExtract.DocumentParse'
      WHEN 'Dignite.Vault.Extract.Documents.Pipelines.Reprocessing.DocumentReclassificationDispatcherArgs' THEN 'VaultExtract.DocumentReclassificationDispatcher'
      WHEN 'Dignite.Vault.Extract.Documents.Pipelines.Segmentation.DocumentSegmentationJobArgs' THEN 'VaultExtract.DocumentSegmentation'
      WHEN 'Dignite.Vault.Extract.Documents.Fields.Cleanup.DuplicateBasisCleanupArgs' THEN 'VaultExtract.DuplicateBasisCleanup'
      WHEN 'Dignite.Vault.Extract.Documents.Duplicates.DuplicateScopeReconciliationArgs' THEN 'VaultExtract.DuplicateScopeReconciliation'
      WHEN 'Dignite.Vault.Extract.Documents.Fields.Cleanup.FieldValidationWarningCleanupArgs' THEN 'VaultExtract.FieldValidationWarningCleanup'
      ELSE JobName END
  WHERE JobName LIKE 'Dignite.Vault.Extract.%';
  ```

- **Blob Management `10.7.7-preview.7`** (from `-preview.1`). The host migration `Upgraded_BlobManagement_Preview7`
  drops the directory name key, makes `BlobFileDescriptors.Hash` an optional 44-character column (the base64 of a
  checksum the uploader sent, no longer a hex digest of every upload) and changes two indexes. A database migrated
  before it may hold rows the migration cannot convert: run this first, then migrate. Only staged submission uploads
  live in these tables, and none of their old digests was a verified checksum.

  ```sql
  DELETE FROM BlobFileDescriptors WHERE IsDeleted = 1;            -- their bytes were already removed by the old version
  ALTER TABLE BlobFileDescriptors ALTER COLUMN Hash nvarchar(64) NULL;  -- still required here; the migration makes it optional
  UPDATE BlobFileDescriptors SET Hash = NULL;                     -- 64-character digests do not fit the new column
  ```

- **Document files move to Blob Management.** Back up the BLOB storage, then run `--migrate-database` as usual and
  keep the host running until its log shows `Document files moved to Blob Management` for every layer. Read any
  `was not moved` warning: the file stays in `extract-documents` and works, but the release that drops
  `FileOrigin.BlobName` will need it moved. A host that seeds its data elsewhere (its own DbMigrator) must load
  `VaultExtractApplicationModule` there for `LegacyDocumentFileMoveDataSeedContributor` to run; the jobs it queues
  are executed by the host, which holds the BLOB storage.

- **Several host instances** now share the job queue safely, but every instance must run this release (an older one
  takes no SQL Server locks) and have the same `Vault:BackgroundJobs:MaxParallelJobExecutionCount`.

## [0.6.0] - 2026-10-29

### Changed

- **abp-modules `10.7.1`** (was `10.7.0`), on both sides: `Dignite.Abp.FlexFields.*`, `Dignite.Abp.AspNetCore.Mcp`, `Dignite.Abp.Notifications.*`, `Dignite.NotificationCenter.*` and `@dignite/ng.flex-fields(-ckeditor)` / `@dignite/ng.notification-center` (and the lockfile). `Dignite.Abp.AspNetCore.Mcp` 10.7.1 adds the scope to the MCP endpoint's `401` challenge (`WWW-Authenticate: Bearer resource_metadata="…", scope="…"`, from `ScopesSupported`, which the host already sets), so a client that found no scope in the challenge no longer falls back to every scope the authorization server lists and gets refused. Nothing to configure.
- **`ModelContextProtocol.AspNetCore` 2.3.0** (was 2.1.0), which Dignite.Abp.AspNetCore.Mcp 10.7.1 requires, and with it **`Microsoft.Extensions.AI`, `.Abstractions` and `.OpenAI` 10.11.0** (were 10.9.0): the SDK needs `Microsoft.Extensions.AI.Abstractions` 10.11.0 or later, and the vision and extraction code share one version of the family. `Dignite.Vault.Extract.Mcp` no longer overrides the abstractions' version on its own. The test suites pass; the extraction against real vendors was not re-run for this bump.

### Fixed

- A refused upload no longer leaves an orphaned file in the `extract-documents` blob container. `UploadAsync` saved
  the bytes before it built the `Document`, so a caller the `FileOrigin` invariants rejected (for example a
  client-credentials token, which has no user name) got a 500 *after* the blob was written. The document is now
  built and validated first, and the blob is written only when it is valid. Such a caller is still refused.
- Document type pack import now rejects a field marked as a unique key whose field type has no query index
  (Table, CKEditor), with `Extract:FieldTypeNotUniqueKeyable`, the same as the field designer (#626). Before,
  a pack could set the flag the designer refuses.
- The local Docker setup (`host/etc/docker`) keeps uploaded original files: the API container mounts a named
  volume (`vault-extract_appdata`) at `App_Data`. `host/src/Dockerfile.local` now creates `App_Data` and `Logs`
  owned by the non-root app user; before, the container could not write either directory, so uploads failed.
- The ABP Studio installer's `AngularInstallationInfo.json` registers the real route: `DOCUMENTS_ROUTES` from
  `@dignite/ng.vault-extract/documents`, mounted at `vault-extract`.
- The host's startup errors for a missing LLM / VisionLlm model now point at `appsettings.secrets.json`
  (git-ignored) or environment variables, not at the tracked `appsettings.Development.json` or user-secrets.

## [0.5.0] - 2026-10-15

Third stable release of the channel, and the first since `0.3.2` on NuGet.org / npmjs. The 0.5.0 line moves field
storage onto the **`Dignite.Abp.FlexFields` kernel** (field architecture v3), rebuilds the **document permission core**
on ABP's resource-based authorization (per-type grants, uploader ownership, `Documents.ReadAll`), tidies the
**multi-stage event contract** (`DocumentTextExtractedEto`, `FieldsExtractedEto` retired), replaces re-classify with a
**re-parse from the original file**, adds **operator notifications** and a per-tenant on/off feature, moves the MCP
server onto the shared **`Dignite.Abp.AspNetCore.Mcp`** endpoint (`vault_extract_*` tool names), and lands on
**ABP Framework 10.7 / Angular 22**. The granular per-preview history, with the migration for every breaking entry, is
retained in the `0.5.0-preview.*` sections below; this section lists only what changed after `0.5.0-preview.17`.

> As a `0.y.z` release the exit contracts may still change — see [CONTRIBUTING → Versioning and releases](CONTRIBUTING.md#versioning-and-releases).
> **Upgrading from 0.3.x is breaking** on the REST, EventBus, MCP, permission and Angular contracts (each entry marked
> BREAKING below carries its migration) and needs the EF migrations of this line applied (`--migrate-database`).
> **A 0.3.x deployment that holds field values must run the field architecture v2 → v3 data migration first**: it
> ships only in `0.5.0-preview.1` / `0.5.0-preview.2`, which were published to GitHub Packages, not to NuGet.org —
> follow [the runbook](docs/en/deployment/field-architecture-v3-migration.md) on one of those builds, verify it, and
> only then move to 0.5.0. Skipping it loses every field value while the upgrade reports success (see `0.5.0-preview.4`).
> The Angular library is published as **`@dignite/ng.vault-extract`**; `@dignite/vault-extract` stops at `0.3.2`.

### Changed

- **abp-modules `10.7.0`, the first stable release, on both sides** (was `10.0.0-rc.29`). `Dignite.Abp.FlexFields.*`,
  `Dignite.Abp.AspNetCore.Mcp`, `Dignite.Abp.Notifications.*` and `Dignite.NotificationCenter.*` move to `10.7.0`,
  along with `@dignite/ng.flex-fields`, `@dignite/ng.flex-fields-ckeditor` and `@dignite/ng.notification-center` and
  the published Angular library's dependency pins. This lifts the last gate on a stable NuGet release: a stable
  `Dignite.Vault.Extract.*` no longer depends on a pre-release package (`NU5104`). No source change, no EF migration.
- **Restore no longer needs `GITHUB_PACKAGES_TOKEN`.** abp-modules `10.7.0` is published to nuget.org only (its
  GitHub Packages feed carries pre-releases), so `NuGet.Config` drops the `github` source and its mapping, and the
  duplicate `host/NuGet.Config` is removed; every package resolves from nuget.org.
- The stable npm publish step in `release.yml` treats "already published" as a soft skip, like the pre-release step, so
  a first publish bootstrapped by hand (npm Trusted Publishing cannot create a package) does not fail the release run.

## [0.5.0-preview.17] - 2026-10-14

The operator UI takes the product's own name: its URL prefix and navigation menu change from `documents` / Documents to `vault-extract` / Vault Extract. Angular and localization only; no EF migration and no change to the REST, MCP or EventBus contracts.

### Changed

- **BREAKING (Angular): the operator UI mounts at `vault-extract`, not `documents`, and its localization keys name their resource.**
  `documents` collides too easily with other systems, in both the menu label and the URL, so the module takes the
  product's own name. Hosts must mount `DOCUMENTS_ROUTES` at `path: 'vault-extract'` (`provideExtract()` registers its
  menu entries under that prefix). Routes: `documents/overview` → `vault-extract/overview`, `documents/list` →
  `vault-extract/documents`, `documents/types` → `vault-extract/document-types`, `documents/cabinets` →
  `vault-extract/cabinets`, `documents/recycle` → `vault-extract/documents-recycle-bin`; a document's detail and file
  preview move to `vault-extract/documents/:id` and `vault-extract/documents/:id/file`, and a type's fields page to
  `vault-extract/document-types/:typeId/fields`. Old `/documents/...` bookmarks stop resolving.
- **BREAKING (Angular + localization): `Menu:Documents` is now `Menu:VaultExtract`, and reads "Vault Extract" in every
  language** (it was Documents / 文档库 / ドキュメント / 文件庫). A host that overrode `Menu:Documents` to rebrand the menu
  must override the new key. The library's templates and services now write `VaultExtract::Key` instead of `::Key`,
  so they no longer depend on the host's default localization resource inheriting `VaultExtract`; a host that
  re-labelled a `VaultExtract` key through its own default resource must add the override to the `VaultExtract`
  resource itself.

## [0.5.0-preview.16] - 2026-10-12

Both sides move to ABP Framework 10.7.0 and abp-modules `10.0.0-rc.29`, with Angular 22 on the frontend. One EF migration, `Abp107_BackgroundJobsCompletionTime`: ABP 10.6's
background-jobs change adds a nullable `CompletionTime` column to `AbpBackgroundJobs` and replaces the index
`IX_AbpBackgroundJobs_IsAbandoned_NextTryTime` with `IX_AbpBackgroundJobs_ApplicationName_CompletionTime_IsAbandoned_NextTryTime`.
Additive, no data change; `StoreSuccessfulJobs` stays off, so the column is written only by jobs that fail.

### Changed

- **abp-modules `10.0.0-rc.29`, on both sides.** `Dignite.Abp.FlexFields.*`, `Dignite.Abp.AspNetCore.Mcp`,
  `Dignite.Abp.Notifications.*` and `Dignite.NotificationCenter.*` move from rc.28 to rc.29, along with
  `@dignite/ng.flex-fields`, `@dignite/ng.flex-fields-ckeditor` and `@dignite/ng.notification-center` and the
  published Angular library's dependency pins. FlexFields and Notification Center module references use the new
  `AbpFlexFields*Module` / `AbpNotificationCenter*Module` class names; namespaces and package names stay the same.
  `Microsoft.Extensions.FileProviders.Embedded` moves to `10.0.12` to meet the new packages' minimum.
  The CKEditor dependency moves to v49 with its Angular adapter v12. No additional EF migration.
- **Breaking - ABP Framework 10.7.0 (was 10.5.0).** Every `Volo.Abp.*` pin in `Directory.Packages.props` moves to
  10.7.0, so the published `Dignite.Vault.Extract.*` packages now depend on `Volo.Abp.* >= 10.7.0`: a consuming host
  must be on ABP 10.7.0 or later. abp-modules `10.0.0-rc.28` requires it (its packages depend on
  `Volo.Abp.* >= 10.7.0`). `Volo.Abp.AspNetCore.Mvc.UI.Theme.LeptonXLite` 5.5.0 -> 5.7.0 and
  `Volo.Abp.Studio.Client.AspNetCore` 2.2.7 -> 3.1.4 (host only, never published) move with it. No source change was
  needed to compile against 10.7.0.
- **abp-modules `10.0.0-rc.28`, .NET side.** `Dignite.Abp.FlexFields.*`, `Dignite.Abp.AspNetCore.Mcp`,
  `Dignite.Abp.Notifications.*` and `Dignite.NotificationCenter.*` move from rc.25 to rc.28. rc.28 renames the
  file-storing module to `Dignite.Abp.BlobStoring.Pipeline` / `.Imaging` (contributors for ABP 10.7's BLOB content
  pipeline); Dignite Vault uses neither the old nor the new packages and keeps `Volo.Abp.BlobStoring` as is.
- **Breaking - Angular 22, `@abp/ng.*` 10.7.0, TypeScript 6 (was Angular 21, 10.5.0, TypeScript 5.9).** The workspace
  follows ABP 10.7.0's Angular template: `@angular/*` 22.2, `@angular/cli` / `@angular/build` 22.2, `ng-packagr` 22.2,
  `typescript` 6.0.3, `@abp/ng.*` `~10.7.0`, `@abp/ng.theme.lepton-x` `~5.7.0`, `angular-eslint` 22. The published
  `@dignite/ng.vault-extract` now peers on `@angular/* ^22.0.0` and depends on `@abp/ng.* ~10.7.0`: a consuming
  Angular host must be on Angular 22 and ABP 10.7. Angular's v22 migrations were applied and then trimmed: the six components that declared no change-detection
  strategy now declare `OnPush` like the other fourteen (the migration inserts `ChangeDetectionStrategy.Eager`,
  which the workspace's `prefer-on-push-component-change-detection` lint rule rejects; their templates hold only
  reactive-form bindings and plain inputs), and the `$safeNavigationMigration()` wrappers and the
  extended-diagnostics suppression the migration adds were dropped, since the build needs neither. TypeScript 6
  deprecates `baseUrl`, so `tsconfig.base.json` drops it and its `paths` are relative to the file. `legacy-peer-deps` stays: `@abp/ng.theme.shared` 10.7 still
  depends on `ngx-datatable` 22 and `ng-bootstrap` 20, whose peer ranges stop before Angular 22.
- **abp-modules `10.0.0-rc.28`, Angular side.** `@dignite/ng.flex-fields`, `@dignite/ng.flex-fields-ckeditor` and
  `@dignite/ng.notification-center` move from rc.25 to rc.28, and the two flex-fields packages are now installed from
  npmjs.org under their `@dignite/*` names: the `npm:@dignite-projects/...` alias and the GitHub Packages registry
  lines in `angular/.npmrc` are gone (the `@dignite-projects` names no longer resolve there).
- `.github/dependabot.yml` now holds `Volo.Abp.*` at the 10.7 line, `Volo.Abp.Studio.Client.AspNetCore` below 3.1.5, and `@angular/*` at the 22 line.
- **GDPR erasure keeps its tenant sweep on ABP 10.7 (#698).** ABP 10.7's `GdprUserDataDeletionRequestedEto` carries a
  `TenantId`; the GDPR module's publisher sets it to the tenant the deletion was requested in, and the event bus runs
  the handler inside that tenant when it is set. That names the layer the request came from, not every layer the
  user's documents can sit in (one account can be a member of several tenants), so `GdprUserDataDeletionEventHandler`
  still sweeps the Host and every tenant and does not read the event's tenant. No behaviour change: the "drop the
  sweep on 10.7" note in the handler and in the docs is replaced by this decision, and a test pins that an event
  naming a tenant still reaches every layer.

### Fixed

- Pre-release Angular publishing keeps the `@dignite/ng.flex-fields` and `@dignite/ng.flex-fields-ckeditor`
  dependencies on npmjs instead of rewriting them to GitHub Packages aliases. Those aliases no longer resolve
  for the new abp-modules releases. The published Vault Extract preview package itself still uses the
  `@dignite-projects/ng.vault-extract` name on GitHub Packages.

## [0.5.0-preview.15] - 2026-10-10

The abp-modules libraries move to `10.0.0-rc.25` (File Explorer removed upstream; Dignite Vault never used it). No EF migration.

### Changed

- **abp-modules `10.0.0-rc.25`, on both sides.** `Dignite.Abp.FlexFields.*`, `Dignite.Abp.AspNetCore.Mcp`,
  `Dignite.Abp.Notifications.*` and `Dignite.NotificationCenter.*` move to `10.0.0-rc.25`, and the Angular pins
  `@dignite/ng.flex-fields`, `@dignite/ng.flex-fields-ckeditor` and `@dignite/ng.notification-center` move with them.
  rc.25 removes `Dignite.FileExplorer.*` from abp-modules and leaves file-storing with its core only; Dignite Vault
  does not use File Explorer, so this is a lockstep upgrade with no behaviour change and no EF migration.

## [0.5.0-preview.14] - 2026-10-09

The abp-modules libraries move to `10.0.0-rc.24`, and a host can now run operator notifications as a split deployment. No EF migration.

### Changed

- **abp-modules `10.0.0-rc.24`, on both sides.** `Dignite.Abp.FlexFields.*`, `Dignite.Abp.AspNetCore.Mcp`,
  `Dignite.Abp.Notifications.*` and `Dignite.NotificationCenter.*` move to `10.0.0-rc.24`, and the Angular pins
  `@dignite/ng.flex-fields`, `@dignite/ng.flex-fields-ckeditor` and `@dignite/ng.notification-center` move with them,
  so the wire shape stays the same on both ends. rc.23 made `INotificationDefinitionManager` asynchronous, so the one
  test that called it awaits `GetAsync` / `GetGroupsAsync`. rc.24 renames the notifications packages after ABP's own
  layout: the contracts are now `Dignite.Abp.Notifications.Abstractions`, and the plain `Dignite.Abp.Notifications` is
  the in-process implementation (the local publisher, the distributor and the delivery handlers).
  **`Dignite.Vault.Extract.Application` now references `Dignite.Abp.Notifications.Abstractions` and depends on
  `AbpNotificationsAbstractionsModule`**, where it referenced `Dignite.Abp.Notifications` and depended on
  `AbpNotificationsModule`. Left as it was, it would have pulled the distributor into every process that embeds
  Application, and a publisher using `Dignite.Abp.Notifications.Client` would then have distributed its notifications
  itself instead of sending them to the notification service. Its production code is otherwise unchanged.
  **Host impact:**
  - The Dignite Vault host as shipped does not change: `Dignite.NotificationCenter.Application` brings the
    implementation.
  - A host that embeds Application and installs neither the Notification Center nor `.Client` now resolves
    `NullNotificationPublisher`: each notification logs a warning and is dropped. Install one of the two to deliver.
  - The distribution background job is named `Dignite.Abp.Notifications.Distribute` (since rc.23), so jobs still
    queued under the old name (`Dignite.Abp.Notifications.NotificationDistributionJobArgs`) are not picked up after the
    upgrade. Dignite Vault sends each notification to one explicit recipient, which is distributed inline, so its own
    queue is normally empty; check that `AbpBackgroundJobs` holds no row under the old name before deploying.
  - No EF migration (`dotnet ef migrations has-pending-model-changes` reports none).
- **Operator notifications can run as a split deployment (optional).** A host may install
  `Dignite.Abp.Notifications.Client` and `Dignite.Abp.Notifications.EntityFrameworkCore` (or `.MongoDB`) instead of
  `Dignite.NotificationCenter.*`, map the `NotificationCenter` connection string to a notification service's
  database, and let that service own the inbox and the SignalR hub. The Dignite Vault host as shipped keeps the
  monolith install and does not change. In a split deployment the transaction in `DocumentNotificationDispatcher`
  holds only the outbox write of the publish request, not the inbox rows, which the service writes; the comment
  there said otherwise and now says both. See
  [Operator notifications](docs/en/egress/operator-notifications.md#two-ways-to-install-the-host) and the
  [deployment checklist](docs/en/deployment/deployment-checklist.md).

## [0.5.0-preview.13] - 2026-10-09

A tenant can now be switched off from Vault Extract with a feature, and the abp-modules libraries move to `10.0.0-rc.22`. No EF migration.

### Changed

- **abp-modules `10.0.0-rc.22`, on both sides.** `Dignite.Abp.FlexFields.*`, `Dignite.Abp.AspNetCore.Mcp`,
  `Dignite.Abp.Notifications` / `.SignalR` and `Dignite.NotificationCenter.*` move to `10.0.0-rc.22`, and the
  Angular pins `@dignite/ng.flex-fields`, `@dignite/ng.flex-fields-ckeditor` (`rc.17` before) and
  `@dignite/ng.notification-center` (`rc.21` before) move with them, so the wire shape stays the same on both ends.

### Added

- **`VaultExtract.Enable`, a feature that decides whether a tenant may use Vault Extract's application services.**
  A toggle feature, **on by default** and visible to clients. `[RequiresFeature]` sits on `VaultExtractAppService`,
  so every application service is gated at once, and with them the REST controllers and the MCP tools and
  resources, which only call those services. A host that wants Extract to be opt-in (Dignite.Cloud) overrides the
  default to `false` in its own `FeatureDefinitionProvider` and grants the feature per edition or tenant; a host
  without Feature Management changes nothing. The document pipeline is not gated: its background jobs and event
  handlers run without a signed-in user, so ABP is expected not to be able to resolve the Edition level of the
  feature for them (read from its implementation, not yet run with an edition-bearing token), and they never call
  an application service (a test pins that). By the same expectation, a token without a user behind it, such as an
  OAuth `client_credentials` service account, would be gated like everyone else once the feature is
  edition-granted; confirm that before relying on it. MCP
  `resources/list` treats a category whose service refuses as denied and still lists the others, so a downstream
  category registered after the built-in ones is not hidden for a tenant without the feature. No EF
  migration.
- **The SPA hides the Documents menu when the tenant does not have `VaultExtract.Enable`.** `provideExtract()` follows
  the feature in `application-configuration` (it changes on sign-in and tenant switch, so it is a stream, not a read
  at startup) and hides the Documents entry with its children; the host app's home page drops its Vault Extract card
  the same way. Only an explicit `false` hides: a server that does not define the feature yet, or a configuration with
  no `features`, keeps the menu. The routes are not guarded: a direct URL still opens the page, and the server refuses
  its calls. `EXTRACT_FEATURES` and `isExtractFeatureDisabled` are exported from `@dignite/ng.vault-extract` for hosts
  that build their own navigation.
- **Erases the uploader's name when ABP's GDPR module reports a user-data deletion request
  ([#698](https://github.com/dignite-projects/vault/issues/698)).** Application subscribes to
  `GdprUserDataDeletionRequestedEto` (new package reference `Volo.Abp.Gdpr.Abstractions`, LGPL-3.0-only) and replaces
  `FileOrigin.UploadedByUserName` with `[deleted user]` on every document the user uploaded, recycle bin included.
  Documents, `CreatorId` and the other audit columns are kept, and the update does not stamp the documents as modified
  (it does change the concurrency stamp, so a save that was already in flight fails instead of writing the old name
  back). The event carries only a user id, so the handler walks the Host and every tenant, each in its own unit of
  work. A tenant that fails is logged and skipped rather than thrown, so one broken tenant cannot make the event bus
  re-run Identity's own erasure; the price is that nothing retries it on its own, and the remedy is to publish the event
  again. Cancellation and a failure to list the tenants still fail the event. The event is published only by the
  commercial GDPR module, so on a host without it the handler never runs. Known limit: documents are found by
  `CreatorId`, which ABP leaves empty when a Host user uploads while acting inside a tenant, so those names stay. Once
  the publishing host has anonymized and deleted the account, nobody holds the owner arm on the user's documents: they
  stay reachable through role-level permissions or a per-type grant only. See
  [GDPR user-data erasure](docs/en/deployment/gdpr-user-data-erasure.md). No EF migration.

## [0.5.0-preview.12] - 2026-10-08

VisionLlm OCR shrinks a large image before the vision call ([#692](https://github.com/dignite-projects/vault/issues/692)): a large phone photo or screenshot no longer comes back with empty Markdown. New option `VisionLlmOcr:MaxImagePixels` (default `1500000`).

No EF migration, no new library: `Dignite.Vault.Extract.Ocr.VisionLlm` references `SkiaSharp` directly, at the version PDFtoImage already brings.

### Fixed

- **A large photo no longer comes back from VisionLlm OCR with empty Markdown
  ([#692](https://github.com/dignite-projects/vault/issues/692)).** The provider sent every image to the
  vision model as it was, and past roughly 1.5 megapixels the model wrote empty table rows until it hit the token
  limit; the repetition guard then discarded the page, and classification and field extraction ran on nothing. An
  image over the new `VisionLlmOcr:MaxImagePixels` (default `1500000`; `0` turns it off) is now scaled down before
  the call, with its EXIF rotation applied. PNG stays PNG, everything else becomes JPEG; an image within the
  budget is sent untouched, and one that cannot be read is sent as it is with a warning. Rasterized scanned-PDF
  pages (about 8.7 megapixels each) go through the same path. Only the copy sent to the model is smaller. Hosts
  must upgrade the package to get the fix. Documents already stored with empty Markdown can be repaired with the
  per-document re-parse (#660).

### Changed

- `Dignite.Vault.Extract.Ocr.VisionLlm` now references `SkiaSharp` directly (3.119.2, the version PDFtoImage
  already brings; no new library in the host). The VisionLlm provider tests now load the SkiaSharp native library.

## [0.5.0-preview.11] - 2026-10-07

Operator notifications ([#680](https://github.com/dignite-projects/vault/issues/680)): the uploader is told in the operator UI when a document needs review, fails, is rejected, or becomes Ready.

Adds one EF migration, `V680_AddNotificationCenter` (four new tables); run the host with `--migrate-database`. `Dignite.Vault.Extract.Application` gains one package dependency, `Dignite.Abp.Notifications` `10.0.0-rc.21`.

### Added

- **Operator notifications ([#680](https://github.com/dignite-projects/vault/issues/680)).** The uploader
  now gets an in-app notification (toolbar bell + inbox, live over SignalR) when their document needs review,
  fails, is rejected by an operator, or becomes Ready. `Dignite.Vault.Extract.Application` now turns the
  in-process `DocumentLifecycleStatusChangedEvent` into notifications through the
  [Dignite.Abp.Notifications](https://github.com/dignite-projects/abp-modules/tree/main/notifications)
  `10.0.0-rc.21` framework (a new package dependency of Application); the host adds the SignalR channel and the
  Dignite.NotificationCenter persistent inbox and REST API at `/api/notification-center`, and the Angular app
  adds `@dignite/ng.notification-center`. Sub-documents never notify. A failure to publish is
  logged and never affects the document. No new ETO and no event payload change; see
  [Operator notifications](docs/en/egress/operator-notifications.md).

### Deploy note

- **EF migration `V680_AddNotificationCenter`** creates four new tables (`NotifNotifications`,
  `NotifUserNotifications`, `NotifNotificationSubscriptions`, `NotifPushDevices`). It only adds tables. Run the
  host with `--migrate-database`. If a reverse proxy sits in front of the host, let it pass WebSocket upgrades on `/signalr-hubs/` (see [Deployment: Reverse proxy](docs/en/deployment/deployment.md#reverse-proxy); without it the bell still works, through a slower fallback).

## [0.5.0-preview.10] - 2026-10-04

The MCP server moves to the one Dignite modules share ([#671](https://github.com/dignite-projects/vault/pull/671)): `Dignite.Vault.Extract.Mcp` now contributes its tools and resources to `Dignite.Abp.AspNetCore.Mcp` (abp-modules `10.0.0-rc.19`) instead of hosting a server of its own, so a host can serve Vault Extract's tools next to other modules' on one `/mcp` endpoint. **Every tool name changes** - it now starts with `vault_extract_` - so MCP clients configured with the old names need the new ones; resource URIs are unchanged.

No EF migration. A host that wires MCP itself replaces `AddVaultExtractMcpDiscovery` with `AddAbpMcpAuthenticationDiscovery` and stops calling `MapMcp` (see the entries below).

### Changed

- **Breaking: every MCP tool name now starts with `vault_extract_`** (`vault_extract_search_documents`,
  `vault_extract_get_document`, `vault_extract_list_document_types`, `vault_extract_list_cabinets`); resource
  URIs keep their `vault-extract://` scheme. MCP clients configured with the old names (permission
  allow-lists, saved prompts) need the new ones.
- **`Dignite.Vault.Extract.Mcp` contributes to a shared MCP server instead of hosting its own.** Transport,
  the `/mcp` endpoint, `tools/list` permission filtering, the structured tool-error envelope and the RFC 9728
  discovery challenge now come from `Dignite.Abp.AspNetCore.Mcp` (abp-modules), the server other Dignite
  modules' tools share in one host; the C# SDK silently keeps only the first of two same-named tools, so each
  module owns a name prefix and the server refuses to start on a collision. The host no longer calls
  `MapMcp`; `AddVaultExtractMcpDiscovery` and `McpDiscoveryChallengeMarker` are replaced by
  `AddAbpMcpAuthenticationDiscovery`, and the rate limiter is attached through
  `AbpMcpServerOptions.EndpointConventions`. Downstream tools are added with
  `AddAbpMcpModule("vault_extract", …)` instead of `AddMcpServer().WithTools<T>()`.
- `resources/list` returns an empty list, rather than an authorization error, to a caller granted none of
  the categories - a refusal would also hide other modules' resources on the shared server.
- Discovery is now skipped when `App:SelfUrl` is unset, as it already was without `AuthServer:Authority`,
  instead of letting the SDK derive the advertised resource from the request's Host header.
- `ModelContextProtocol.AspNetCore` 1.4.1 → 2.1.0, the version the shared server is built against.
- `Dignite.Abp.AspNetCore.Mcp` and `Dignite.Abp.FlexFields.*` move to abp-modules `10.0.0-rc.19` together, so
  the two never mix releases of one repository.

### Fixed

- **A failed save in an MCP tool call no longer cuts the client's connection.** Through
  `Dignite.Abp.AspNetCore.Mcp` `10.0.0-rc.19`, each call's changes are saved before its result is written and
  rolled back on failure, so a save that fails (a unique index, a concurrency conflict) comes back as the
  call's structured error; before, it surfaced only after the result was already on the wire and aborted the
  response. Failures reported as tool results are now also logged, as they are over the REST API.

## [0.5.0-preview.9] - 2026-09-24

One fix to preview.8's field-type registration ([#667](https://github.com/dignite-projects/vault/pull/667)): the field types move from `provideExtract()` to `DOCUMENTS_ROUTES`, so a host that lazy-loads the documents route keeps flex-fields and the CKEditor adapter out of its initial bundle again (−111 kB transferred, measured on this repo's host app). No signature changes and nothing to wire; a host that wrapped `DOCUMENTS_ROUTES` to register the field types itself can drop that wrapper.

No EF migration, no server-side change and no deployment step.

### Changed

- **The document pages' field types are registered on `DOCUMENTS_ROUTES`, not in `provideExtract()`.** 0.5.0-preview.8 moved the registration into the library but put it in `provideExtract()`, at the root, which forced flex-fields and the CKEditor adapter into every host's initial bundle — for a host that lazy-loads the documents route, measured at +111 kB transferred (422.76 → 534.04 kB, +26%). `DOCUMENTS_ROUTES` is now one componentless parent route whose `providers` hold `provideFlexFields()`, `provideCKEditorFieldType()`, `provideTagsFieldType()` and a route-level `FieldTypeResolver` (the root one is `providedIn: 'root'` and reads the registry once, so it would never see types registered on a route); the existing routes are its children, at the same paths. `provideExtract()` goes back to adding the menu only. **Hosts:** nothing to do — neither function changes its signature, and the field types still need no host wiring. A host that wrapped `DOCUMENTS_ROUTES` to register the field types lazily itself can drop that wrapper. A field type registered by the host, at the root or on a route wrapping `DOCUMENTS_ROUTES`, is not visible on these pages, because a route's registration replaces its parents'; the server-side registry decides which types exist.

## [0.5.0-preview.8] - 2026-09-24

A follow-up to preview.7's flex-fields `10.0.0-rc.17` bump, which changed the host contract without saying so ([#666](https://github.com/dignite-projects/vault/pull/666)). CKEditor fields render as an editor again, which needs **two new `angular.json` entries in every host** (see the entry below). `provideExtract()` now registers every field type the editor needs, so hosts can drop their own `provideFlexFields()` / `provideCKEditorFieldType()` / `provideTagsFieldType()` calls. And the pre-release npm package on GitHub Packages installs again: preview.5 through .7 were published with a dependency spec npm refuses to parse.

No EF migration and no server-side change; the only deployment step is those `angular.json` entries, for a host that builds its own Angular app.

### Changed

- **`provideExtract()` now registers every field type the document field editor needs**: `provideFlexFields()`, `provideCKEditorFieldType()` and `provideTagsFieldType()`, which each host used to call itself in its application config. None of them is optional — the server offers CKEditor and Tags for every new field — and a host that left one out got an extracted-fields form that rendered those fields empty, with no console error. `@dignite/ng.vault-extract` now declares `@dignite/ng.flex-fields-ckeditor` as a dependency of its own, so installing the package is the whole install. **Downstream hosts:** you can delete your own `provideFlexFields()` / `provideCKEditorFieldType()` / `provideTagsFieldType()` calls; keeping them is harmless, since the field-type registry is keyed by type name.

### Fixed

- **CKEditor fields render as an editor again.** 0.5.0-preview.7's bump to flex-fields `10.0.0-rc.17` was listed as "No API change", but rc.17 stopped compiling third-party CSS into its packages: `@dignite/ng.flex-fields-ckeditor` and flex-fields' `Select` controls now fetch `ckeditor5.css` and `ng-zorro-antd-select.css` from the host by those literal names. This repo's `angular.json` declared neither, so the dev server answered both with the SPA's HTML fallback: a CKEditor field rendered as bare text with no border or toolbar, and every page with a field editor logged `[@dignite/ng.flex-fields] Could not load "ckeditor5.css"` and the same for `ng-zorro-antd-select.css`. `angular.json` now declares `ckeditor5` and turns the select entry into `inject: false` under the bundle name `ng-zorro-antd-select` (it was an injected `ng-zorro-antd-select.min`, which a production build emits under a content hash no fixed name can find). The `Tags` field control, which also renders an `nz-select`, now requests that bundle through flex-fields' `FlexFieldsStyleLoader` the way the kernel's `Select` does, since nothing injects it any more. **Downstream hosts:** an Angular library cannot add entries to your `angular.json`, so add both yourself — the exact entries are in the `@dignite/ng.vault-extract` README under *Required global styles*; if you copied this repo's `ng-zorro-antd-select.min` entry, replace it.
- **The pre-release npm package on GitHub Packages declares its `@dignite/*` dependencies in a form npm can parse again.** The release workflow rewrites each `@dignite/*` dependency to the alias form `npm:@dignite-projects/<name>@<range>` before publishing there, and did so even when the library's `package.json` already wrote it that way — which it has since flex-fields rc.16 is consumed from GitHub Packages. `@dignite-projects/ng.vault-extract` 0.5.0-preview.5, .6 and .7 were therefore published with `npm:@dignite-projects/ng.flex-fields@npm:@dignite-projects/ng.flex-fields@10.0.0-rc.17`, which npm rejects ("nested aliases not supported"). Entries already in alias form are now left alone. The `.tgz` attached to each release run was packed before the rewrite and was never affected; a host that consumes a GitHub Packages preview should move to the next one.

## [0.5.0-preview.7] - 2026-09-24

Two tracks. [#660](https://github.com/dignite-projects/vault/issues/660) replaces re-classify with a re-parse from the original file and lets an operator change a document's type in place — **breaking for an API caller of `rerecognize`** and **for a custom text extractor** (`TextExtractionResult.UsedOcr` / `FigureOcrCount` are gone); the migration for each is in its entry below. The rest is correctness: [#655](https://github.com/dignite-projects/vault/issues/655) scopes the upload-time content-hash dedup to the uploader, [#657](https://github.com/dignite-projects/vault/issues/657) stops an empty field submission from releasing an oversized document to Ready, and [#662](https://github.com/dignite-projects/vault/issues/662) stops a queued job for a deleted document from retrying for two days.

No EF migration and no deployment step is required; [#657](https://github.com/dignite-projects/vault/issues/657) carries one optional SQL check for documents already released by the old path.

### Added

- **Re-parse a document from its original file** ([#660](https://github.com/dignite-projects/vault/issues/660)). `POST /api/vault-extract/documents/{id}/reparse` (`IDocumentAppService.ReparseAsync`, the detail page's "重新解析") re-runs text extraction from the stored file, then classification and field extraction as for a fresh upload. It replaces the Markdown, title, language and extraction metadata together, always re-runs classification (an operator-confirmed type included), and withdraws every sub-document split from the old text so the new text is split from scratch: each withdrawn sub-document gets a `DocumentDeletedEto`, and the parent re-publishes `DocumentTextExtractedEto`. Refused on a sub-document (`Extract:DocumentReparseSubDocument` — re-parse its parent). Judged like a reclassification whose target the classifier picks: `Edit` on the document plus `ConfirmClassification` or `Documents.Upload`. Batch re-OCR stays out of scope (#396).
- **Change a document's type from the detail page** ([#660](https://github.com/dignite-projects/vault/issues/660)). An edit control beside the type assigns the chosen type as operator-confirmed and re-extracts fields for it, without re-parsing; the review banner's "Confirm classification" opens the same editor. No API change — it calls the existing manual classification.

### Removed

- **BREAKING — `POST /api/vault-extract/documents/{id}/rerecognize` (`IDocumentAppService.RerecognizeAsync`) is removed** ([#660](https://github.com/dignite-projects/vault/issues/660)). It re-ran classification on the existing text. Migration: to have the LLM classify a document again, call `POST .../reparse`, which also re-extracts the text; to change the type yourself, call `ReclassifyAsync`; batch reclassification is unchanged. The `Document:Rerecognize*` localization keys are gone with it.
- **BREAKING for custom text extractors — `TextExtractionResult.UsedOcr` and `TextExtractionResult.FigureOcrCount` are removed** ([#650](https://github.com/dignite-projects/vault/issues/650) follow-up). Nothing has read either since #650 dropped them from the text-extraction event, so every built-in provider was writing two values that were never consumed — and `FigureOcrCount` was only ever set by the PDF extractor, never by DOCX or PPTX, so it was never a complete count. Migration: a custom `ITextExtractor` / `IMarkdownTextProvider` that assigns either in its `TextExtractionResult` initializer stops compiling until those lines are deleted; there is no replacement — which provider produced the text is `ProviderName`, and a failed embedded-image OCR is reported through `IsComplete` / `IncompleteReason`.

### Changed

- **A withdrawn sub-document can no longer be restored** ([#660](https://github.com/dignite-projects/vault/issues/660)). `RestoreAsync` refuses a sub-document whose parent's segment ledger no longer routes it (`Extract:DocumentRestoreSuperseded`): one withdrawn by a re-parse, and also one retracted by the existing container→concrete reclassify, which could previously be restored as an orphan next to the document that replaced it. A sub-document the operator deleted themselves is still restorable.
- **The upload-time content-hash dedup is scoped to the uploader** ([#655](https://github.com/dignite-projects/vault/issues/655), follow-up to [#651](https://github.com/dignite-projects/vault/issues/651)). `UploadAsync` used to reject any file whose SHA-256 matched a document already in the tenant layer, whoever uploaded it — so a department uploading the same vendor invoice another department already holds was refused before [#651](https://github.com/dignite-projects/vault/issues/651)'s `Uploader` scope could apply, and the refusal carried the other user's `ExistingDocumentId`. It now rejects only a match on the caller's **own** documents (`Document.Duplicate`, or `Document.InRecycleBin` when that copy is in the recycle bin, which the caller can restore); a null `CurrentUser.Id` matches only a null `CreatorId`, so machine-identity uploads share one bucket. **Behaviour change:** a byte-identical file uploaded by a different user is now accepted, stored, parsed and classified as its own document and publishes `DocumentUploadedEto`, where it used to fail. For a type on the default `Layer` scope the only remaining cross-uploader duplicate detection is the field-fingerprint path, which exists only for types that have `IsUniqueKey` fields. `IDocumentRepository.FindByContentHashAsync` gains a required `Guid? creatorId` before the cancellation token — BREAKING for a downstream that calls or overrides it. The error codes are unchanged; the `Extract:DocumentDuplicate` / `Extract:DocumentInRecycleBin` messages now say the caller already uploaded the file, in all four resource files.
- **`Dignite.Abp.FlexFields.*` and `@dignite/ng.flex-fields` bumped to `10.0.0-rc.17`**, in lockstep across both sides. rc.17 makes the read-only DateTime view respect the field's `DateTime.InputMode`: under rc.16 every value rendered as date-time, so a Table column configured as Date showed a spurious `00:00` on the document detail page. Date / Month values now render as `yyyy-MM-dd` / `yyyy-MM`. No API change.

### Fixed

- **A pipeline job whose document was deleted while it waited now ends instead of retrying for two days** ([#662](https://github.com/dignite-projects/vault/issues/662)). Text extraction, classification and field extraction threw out of their Begin phase for a soft-deleted document, so ABP retried each such job with backoff until it abandoned it, and a document restored after that was stuck in Processing with a `Pending` run that `RetryPipelineAsync` refused. The job now marks its run `Failed` ("The document was deleted before this run could complete.") and returns; a restored document shows that failed run and is retried from the detail page. It matters more since #660, whose re-parse withdraws sub-documents that may still have work queued.
- **Headings and body text no longer render black in a dark theme.** The host's `angular.json` injected `ng-zorro-antd/style/index.min.css`, Ant Design's global reset, which hard-codes `color: rgba(0, 0, 0, .85)` on `body` and `h1`–`h6`. LeptonX inserts its theme bundles *before* `styles.css`, so at equal specificity the reset beat Bootstrap's own `body` / heading rules. Under a dark theme, every heading and every piece of text outside a card came out black: the document title, the *Extracted fields* and *Pipeline runs* card headers, and the list, field-definition, file-preview, overview and upload page titles. In every theme it also swapped LeptonX's font for Ant Design's system stack and turned links `#1890ff`. The entry is removed. Nothing needs it: the select stylesheet carries its own icon and motion rules, and Angular CDK 21 injects its own overlay styles. `@dignite/ng.flex-fields` already documents that hosts should not load this reset. **Downstream hosts:** if your `angular.json` copied this repo's `ng-zorro-antd` entries, delete the `ng-zorro-antd/style/index.min.css` one the same way.
- **The Tags field editor follows the host theme.** Its `nz-select` kept ng-zorro's light-only chrome, so it rendered as a white box with white-on-white typing in a dark theme. It now carries `.form-control`, so the theme's own input surface shows through, and it maps chips, the remove icon, the placeholder and the dropdown to `--bs-*` tokens. This is the same approach as the `Select` field type in `@dignite/ng.flex-fields`. **Visible in light themes too:** the control now matches the other inputs in the field editor (LeptonX input height and surface) instead of Ant Design's 32 px white box.
- **An empty field submission no longer releases an oversized document to Ready** ([#657](https://github.com/dignite-projects/vault/issues/657)). `UpdateExtractedFieldsAsync` cleared the blocking `FieldExtractionIncomplete` reason ([#491](https://github.com/dignite-projects/vault/issues/491)) unconditionally, and `UpdateExtractedFieldsInput.Fields` has no lower bound — so saving the field editor with nothing filled in released the document to `Ready` with zero field values and published `DocumentReadyEto`. The `MissingRequiredFields` re-evaluation beside it could not hold the gate, because that reason is not in `ReviewReasonPolicy.Blocking`, and a declined run is completed as `Succeeded`, so nothing downstream held it either. The edit path no longer touches the reason at all. One explicit act clears it: **`POST /api/vault-extract/documents/{id}/review/confirm-field-entry`** (`IDocumentAppService.ConfirmFieldEntryAsync`), judged by the `Review` rule beside `AllowDuplicateAsync` / `ResolveFieldValidationWarningsAsync` ([#635](https://github.com/dignite-projects/vault/issues/635)) — so `Documents.ConfirmClassification` or a per-type `Edit` grant admits it and the uploader's ownership arm does not. Declaring “none of this type’s fields apply” is that same call made without entering anything first; there is no separate verdict. A non-empty-payload guard was considered and rejected: entering one field of ten would still release partial data, and the real question — whether the operator is finished — cannot be read off the payload. **Behaviour change for operators:** completing an oversized document is now two steps, *Save* then *Confirm entry complete*; the detail page shows the second as its own CTA in the review banner, and it is the only one that asks for confirmation. Three localization keys are added in all four resource files (`Document:Review:ConfirmFieldEntry`, `Document:Review:ConfirmFieldEntry:Confirm`, `Document:Review:FieldEntryConfirmed`) and `Document:Review:Hint:FieldExtractionIncomplete` now describes both steps.

  **Not retroactive — one optional deployment check.** A document already released by the old path stays `Ready` with its empty field set; the cleared bit leaves no trace, so there is nothing to migrate. The closest signature is a Ready, classified document whose value bag is still empty:

  ```sql
  SELECT Id, TenantId, DocumentTypeId, CreationTime
  FROM   VaultDocuments
  WHERE  LifecycleStatus = 30        -- Ready
    AND  DocumentTypeId IS NOT NULL
    AND  FlexFields = N'{}'
    AND  IsDeleted = 0;
  ```

  This is a starting point, not a verdict: it also matches documents of a type that defines no fields, and documents whose extraction legitimately found none. Review the rows rather than acting on them in bulk — *Re-extract fields* on a document that should not have been released re-runs extraction and re-raises the reason if the body is still over the ceiling.

## [0.5.0-preview.6] - 2026-09-21

Two tracks. [#650](https://github.com/dignite-projects/vault/issues/650) tidies the multi-stage event contract: `FieldsExtractedEto` is retired and `OCRCompletedEto` becomes `DocumentTextExtractedEto`, both **breaking for an EventBus subscriber** — the migration for each is in its entry below. [#651](https://github.com/dignite-projects/vault/issues/651) makes duplicate detection configurable per document type (layer-wide or per uploader) and repairs the duplicate-review defects [#635](https://github.com/dignite-projects/vault/issues/635) left behind.

One deployment step: [#651](https://github.com/dignite-projects/vault/issues/651) ships an EF migration, `V651_AddDocumentTypeDuplicateScope` (a NOT NULL `int` column defaulting to `0`, which is the pre-#651 behaviour, so no existing type or document changes meaning on upgrade).

### Removed

- **BREAKING — `FieldsExtractedEto` (wire `VaultExtract.Document.FieldsExtracted`) is retired** ([#650](https://github.com/dignite-projects/vault/issues/650)). Migration: subscribe to `DocumentReadyEto`, which now also re-fires when an operator edits fields on an already-Ready document. Note the replacement is narrower: `FieldsExtractedEto` fired on every extraction — including the no-definitions clear path and for documents held in review (suspected duplicate, oversized body) — whereas `DocumentReadyEto` fires only for a Ready, non-container document. A consumer that mirrored field state for *every* document has no event-driven equivalent and must pull.
- **The localization key `Document:ReviewReason:NoViewableDuplicateCandidates` is removed** ([#651](https://github.com/dignite-projects/vault/issues/651)). It said one thing — "no matching document you can view" — for two situations the operator has to act on differently, which is the defect §7 exists to fix. Two keys replace it in all four resource files: `Document:ReviewReason:HiddenDuplicateCandidates` (takes the hidden count as `{0}`: matches exist outside your visibility, an administrator must resolve this) and `Document:ReviewReason:NoRemainingDuplicateCandidates` (nothing matches any more, you may confirm it is not a duplicate). A deployment that overrode the old key in its own resource must move the override to whichever of the two it meant.

### Changed

- **BREAKING — `OCRCompletedEto` renamed `DocumentTextExtractedEto`; wire `VaultExtract.Document.OCRCompleted` → `VaultExtract.Document.TextExtracted`; `UsedOcr` / `FigureOcrCount` removed** ([#650](https://github.com/dignite-projects/vault/issues/650)). Migration: rename the subscription. The two removed fields have no replacement on any egress surface — they were never persisted and had no known consumer.
- **`FieldExtractionService` constructor** — the `IDistributedEventBus` and `IClock` parameters are removed; the service no longer publishes anything ([#650](https://github.com/dignite-projects/vault/issues/650)). BREAKING for a subclass only: drop those two arguments from the `base(...)` call.
- **The duplicate-candidate query takes the detection scope as its own parameter** ([#651](https://github.com/dignite-projects/vault/issues/651)). `IDocumentRepository.FindDuplicateCandidatesAsync` gains `DuplicateDetectionScope detectionScope` and `Guid? subjectCreatorId` **before** the existing `DocumentAccessScope readScope`, which keeps its #635 meaning unchanged. The two are orthogonal and are applied in that order: detection scope answers "what counts as a duplicate", read scope answers "whose names may I show you" — the panel would otherwise list candidates under `Uploader` that never triggered the flag. BREAKING for a downstream that calls or overrides the method. `DocumentAppService.BuildDuplicateCandidatesAsync` returns `(List<DuplicateCandidateDto> Visible, int Hidden)` instead of a bare list, for the same issue's §7 below.
- **Constructors gained the new collaborators** ([#651](https://github.com/dignite-projects/vault/issues/651)): `FieldExtractionService` and `DocumentAppService` take a `DuplicateDetectionEvaluator`, `DocumentTypeAppService` takes a `DocumentTypeUpdater` and a `DuplicateScopeVerdictCalculator`, and `DocumentTypePackAppService` takes a `DocumentTypeUpdater`. BREAKING for a subclass only: add the arguments to the `base(...)` call.

- **BREAKING — `DocumentType.Update` takes a required `duplicateScope`** ([#651](https://github.com/dignite-projects/vault/issues/651)), restoring its original all-required shape. A default there would not merely pick a value for a new row — it **overwrites a persisted one**, so a save path whose author never noticed the parameter resets every `Uploader` type back to `Layer` and silently changes what counts as a duplicate across that type's whole corpus. The pack import did exactly that until it was caught. Migration: pass the type's current (or intended) scope explicitly. The **constructor keeps all its defaults**, with `duplicateScope` defaulting to `Layer`, and is not a break: it picks a value for a row that does not exist yet, where `Layer` is the documented product default — and requiring it would have forced `description` / `confidenceThreshold` / `priority` to lose their defaults too (an optional parameter may not precede a required one), breaking every consumer that constructs a type by its four identifying values over something unrelated. `DocumentType.SetDuplicateScope` is removed: the scope now moves only through a path that compares before and after.

- **A changed fingerprint now withdraws `DuplicateAllowed`, on every write path** ([#651](https://github.com/dignite-projects/vault/issues/651)). `Document.SetFieldFingerprint` returns `bool` (whether the value changed) and clears the operator's "not a duplicate" override whenever it did — an ordinal comparison of the normalized value, so `null` → `null` and equal → equal are no-ops. **This is a behaviour change beyond the manual-correction fix:** a *re-extraction* that lands on a different key now re-raises the duplicate flag on a document an operator had cleared, where before the override suppressed it forever. Re-extraction onto the same key still leaves the override standing, which is what #411 meant by "the decision survives re-extraction". The two paths that write `null` — extraction's no-definitions branch and #528's duplicate-basis cleanup — withdraw it too: a verdict about a key the type no longer has applies to nothing. The rule lives on the aggregate rather than at the four call sites, so a fifth one gets it for free. BREAKING for a downstream only in that the method's return type changed; callers ignoring it are source-compatible.

### Added

- **`DocumentReadyEto` re-announce from `UpdateExtractedFieldsAsync`** ([#650](https://github.com/dignite-projects/vault/issues/650)): an operator editing fields on an already-Ready document now re-publishes the event, so downstream consumers know to pull the updated fields.
- **The egress event contract page** `docs/en/egress/integration-events.md` ([#650](https://github.com/dignite-projects/vault/issues/650)).
- **Duplicate detection can be scoped per uploader** ([#651](https://github.com/dignite-projects/vault/issues/651)). `DocumentType` gains `DuplicateScope`, a `DuplicateDetectionScope` of `Layer` (0) or `Uploader` (1), carried on `CreateDocumentTypeDto` / `UpdateDocumentTypeDto` / `DocumentTypeDto` / `DocumentTypePackDto` (exported and imported, so a pack round-trips it). Until now detection was layer-wide with no way to say otherwise: in a tenant where several departments each keep their own copy of the same vendor invoice, the second upload was blocked at review every time. Under `Uploader` a fingerprint collides only with another document sharing the subject's `Document.CreatorId` — the same anchor [#635](https://github.com/dignite-projects/vault/issues/635)'s ownership arm uses, which derived sub-documents already inherit. **The enum's integer values are a frozen persisted + serialized contract.** Scoping by cabinet, department or anything else would be a third member, never a second axis.

  > **A null `CreatorId` matches only another null `CreatorId`** — equality on the anchor like any other value, with no fallback to layer-wide, which would apply the stricter rule to exactly the rows nobody asked to be stricter about. Note who those rows are: not only historical data, but **every machine-identity upload**, since `CreatorId` comes from `CurrentUser.Id` and a `client_credentials` caller has none. Under `Uploader`, all machine-ingested documents of a type therefore form one bucket. Intended, not a defect.

  > **Deployment:** one EF migration, `V651_AddDocumentTypeDuplicateScope`, adds a NOT NULL `int` column with default `0` to `VaultDocumentTypes`. `Layer = 0` is the pre-#651 behaviour, so **no existing type changes meaning and no existing document changes state on upgrade.**

- **Changing a type's duplicate scope reconciles the existing flags** ([#651](https://github.com/dignite-projects/vault/issues/651)). `DuplicateSuspected` is a persisted bit, not a computed view, so a switch leaves a stale half in **both** directions: narrowing (`Layer` → `Uploader`) leaves flagged documents parked under a rule the admin just retracted — an uploader cannot resolve one, because the panel now returns nothing for it and `DocumentAccessRule.Review` has no owner arm — and widening (`Uploader` → `Layer`) leaves unflagged documents that now collide with another uploader's copy. `DuplicateScopeReconciliationJob` (`VaultExtract.DuplicateScopeReconciliation`) is enqueued automatically on save, only when the value actually moved, and re-evaluates the type in keyset batches: per batch a narrow projection, then a collision aggregate restricted to that page's fingerprints, and a row load **only** for the documents whose verdict changes — so each batch is O(batch size) and a run is linear in the type's size, rather than one whole-type aggregate per batch. It is flag-only — no LLM call, no field value touched, no event published — which is what separates it from [#289](https://github.com/dignite-projects/vault/issues/289) bulk reprocessing and puts it in the [#528](https://github.com/dignite-projects/vault/issues/528) family instead. Recycle-bin documents are reconciled too (restoring one must not resurrect a retracted verdict); `DuplicateAllowed` documents are skipped entirely, and nothing here ever calls `Document.AllowDuplicate`. The job reads the type's setting at execution time, so two switches in quick succession converge on the later one.

  > **A switch in either direction can pull an already-Ready document back into review**, and its `DocumentReadyEto` has already been consumed downstream. There is no "un-Ready" event; this is existing semantics — re-extracting a Ready document does the same, and at-least-once consumers already tolerate it — but it is a real consequence, so the admin is shown it **before** saving: `IDocumentTypeAppService.GetDuplicateScopePreviewAsync` (`GET /api/vault-extract/document-types/{id}/duplicate-scope-preview?duplicateScope=…`, gated by `DocumentTypes.Update`) returns `willFlagCount` and `willClearCount` — how many **live** documents of the type would have the blocking duplicate reason set and cleared. Those are the real diff, produced by the same component the job then applies, run over every page under the prospective scope and counted instead of written; they are not a direction heuristic, because **both directions re-evaluate every fingerprinted document** and so both can flag as well as clear. (A narrowing switch flagging is not a corner case: the stored bit is a snapshot taken at each document's own extraction, so the *first* upload of a key sits unflagged — its twin did not exist yet — while the twin carries the flag, and re-evaluation gives the first one the verdict it would have today.) The preview reads only, but it does page the whole type while the admin waits.

- **A blocked uploader is told why their duplicate panel is empty** ([#651](https://github.com/dignite-projects/vault/issues/651) §7, repairing a defect [#635](https://github.com/dignite-projects/vault/issues/635) left on `main`). For an uploader who reaches documents only through the ownership arm, the pipeline detected layer-wide and set the blocking reason, the detail panel re-ran the query under their Read scope and returned nothing, and `Review`'s `OwnerArm: Never` meant they could not clear it either — a blocking reason with an empty explanation and no action. The `DuplicateSuspected` review-reason detail now also carries `hiddenDuplicateCandidateCount`, so the client can distinguish "nothing collides any more" (allow it) from "candidates exist, outside your visibility" (an administrator must resolve it). Computed only on the flagged branch, and only for a caller whose read scope is narrowed at all; both counts share the `MaxDuplicateCandidates` cap, so it is a floor rather than an exact total. No new endpoint.

### Fixed

- **A manual field correction now recomputes the duplicate fingerprint** ([#651](https://github.com/dignite-projects/vault/issues/651) §6, a pre-existing [#411](https://github.com/dignite-projects/vault/issues/411) defect independent of the scope setting). Across the whole repository the fingerprint was computed in exactly one place, the field-extraction write phase, so `DocumentAppService.UpdateExtractedFieldsAsync` left a corrected document hashed under the **wrong** value forever: the LLM reads invoice number `1284` where the document says `1234`, the operator fixes it, and the genuine re-upload carrying `1234` never collides with it. The edit now recomputes the fingerprint from the corrected values and, **only if it changed**, revokes any `DuplicateAllowed` override — the operator's "not a duplicate" verdict was about the old key values — and re-runs detection. An edit that touches no unique-key field does none of this. The decision itself moved into one `DuplicateDetectionEvaluator` shared by extraction, manual correction and reconciliation, so the three entry points cannot drift the way the pipeline and the panel did.

## [0.5.0-preview.5] - 2026-09-20

Rebuilds the document permission core on ABP's resource-based authorization ([#629](https://github.com/dignite-projects/vault/issues/629) → [#632](https://github.com/dignite-projects/vault/issues/632) → [#635](https://github.com/dignite-projects/vault/issues/635) → [#636](https://github.com/dignite-projects/vault/issues/636) → [#645](https://github.com/dignite-projects/vault/issues/645) → [#648](https://github.com/dignite-projects/vault/issues/648)). One rule now governs every documents-domain operation, and the operator UI follows the same pattern: **entry (`VaultExtract.Documents`) AND either the module-wide permission for that operation, the matching grant on the document's own type, or having uploaded it.**

Four contract breaks come with it — entry is required everywhere, `VaultExtract.Documents` stops meaning "read every document" (the new `Documents.ReadAll` does), `Documents.Restore` is removed in favour of `Documents.Delete`, and `VaultExtractPermissions.DocumentTypes.Resources` moves to `VaultExtractResourcePermissions`. Each BREAKING entry below carries its migration note, and two changes need a deployment step: the sub-document owner backfill under #635 and the duplicate Host-layer roles left behind by the seed defect in [#640](https://github.com/dignite-projects/vault/issues/640).

### Added

- **Per-document-type Read / Edit / Delete grants** ([#632](https://github.com/dignite-projects/vault/issues/632), completing the topic opened by [#629](https://github.com/dignite-projects/vault/issues/629)). Three resource permissions join `…DocumentType.Upload` on the `DocumentType` resource — `…DocumentType.Read`, `…DocumentType.Edit`, `…DocumentType.Delete` — all managed by the existing `VaultExtract.DocumentTypes.ManagePermissions`, so ABP's dialog simply renders four checkboxes. One rule governs all of them: **an operation on a document is authorized by `VaultExtract.Documents` (entry) AND either the module-wide permission for that operation OR the matching grant on the document's current type.** Entry gates both halves of the OR — a caller who may not open the documents area may not mutate documents in it either, which matters because handing out a per-type grant is gated by `DocumentTypes.ManagePermissions` alone, a permission unrelated to `Documents.*`. Restore joins the table without a fifth name: `RestoreAsync` is admitted by the `Delete` grant on the document's type — whoever may delete may undo ([#645](https://github.com/dignite-projects/vault/issues/645) then did the same at the role level, merging `Documents.Restore` into `Documents.Delete`; see its entry below). Reaching the recycle bin requires entry alone, and its rows are the caller's readable soft-deleted documents, own included ([#635](https://github.com/dignite-projects/vault/issues/635) — #632 had admitted by the Restore arm across the layer, `Documents.Restore` or a `Delete` grant on at least one type, while narrowing the rows by the read arm, so a `Delete`-grant-only caller was let into a bin the UI then reported as empty). `PermanentDeleteAsync` remains module-wide only. It is implemented once, in an application-layer `DocumentAccessChecker` that every enforcement point calls (`UploadAsync`'s inline OR from #629 moved onto it), because ABP's `ResourcePermissionChecker` has no module-wide fallback of its own. Reads are additionally narrowed at the query — the operator list, the data download, the MCP `search_documents` tool and the review-queue count all pass through the one shared `DocumentQueries.ApplyMetadataFilter` chain, so a page's total count is narrowed by the same predicate as its rows. The MCP read paths (`get_document` and the `vault-extract://documents/{id}` resources) fold the new authorization refusal into the "Document not found" answer they already give for a nonexistent or cross-tenant id, so a document outside the caller's read scope cannot be told apart from one that does not exist. `DocumentTypeDto.resourcePermissions` now carries all four keys. (#632 also gave `IDocumentTypeAppService.GetVisibleAsync` an optional `includeResourcePermissions` flag for the MCP paths; [#636](https://github.com/dignite-projects/vault/issues/636) removed it again before release in favour of `GetVisibleSummariesAsync` — see its entry below.) Grants still live in `AbpResourcePermissionGrants`, which has existed since the `Initial` migration — **no schema change and no EF migration is required**. See [the configuration page](docs/en/configuration/document-type-permissions.md).

  > **Untyped documents belong to no type**, so no per-type grant can ever cover one. Under #632 that meant only a `Documents.ReadAll` holder reached them; [#635](https://github.com/dignite-projects/vault/issues/635) adds the second arm that can — **the uploader** — which is what finally makes a failed classification reachable by the person who can fix it. Sub-documents carry their own type and are covered by it.

  > **The four resource-permission strings are frozen contracts from the first grant row onwards**, the same discipline the `Extract:*` error codes follow — they are persisted verbatim in the grant table.

  In the operator UI, the document list and the document detail page gate every per-document action by the same rule (delete, confirm, reclassify, re-recognize, re-extract, field and Markdown editing, reject, allow duplicate, resolve warnings) — [#635](https://github.com/dignite-projects/vault/issues/635) moved that judgment onto the server and the client now binds to the `rights` object on the row, see below. The Confirm / Reclassify type pickers list only the types the caller may assign, bulk-delete selection drops rows the caller may not delete, the **Needs review** toggle and quick link follow an Edit grant on any visible type, and the overview's statistics card renders only for a `Documents.ReadAll` holder — without it the request behind it is never made. Routes are unchanged; `Documents` still gates entry.

- **Per-document-type upload permissions** ([#629](https://github.com/dignite-projects/vault/issues/629)), built on ABP's resource-based authorization rather than a hand-written grant table. Two names are introduced: the standard permission `VaultExtract.DocumentTypes.ManagePermissions`, which gates who may hand out access, and the resource permission `Dignite.Vault.Extract.Documents.DocumentTypes.DocumentType.Upload`, granted per document type to a user or a role. A caller's type scope for upload is "every type of the layer if they hold `Documents.Upload`, otherwise the types they hold the `Upload` grant on", and the grant is enough on its own ([#645](https://github.com/dignite-projects/vault/issues/645) — #629 first gave the all-types half to `Documents.ConfirmClassification` and still required `Documents.Upload` beside the grant; see the upload entry under *Changed*). Grants live in `AbpResourcePermissionGrants`, which has existed since the `Initial` migration — **no schema change and no EF migration is required**. `DocumentTypeDto` gains a `resourcePermissions` dictionary reporting the caller's own grants on `GetVisibleAsync`, and `IDocumentTypeAppService.GetVisibleAsync` additionally admits `Documents.Upload` holders so an upload-only caller can see the list to pick from. Managing the grants goes through ABP's own resource-permission endpoints and dialog; nothing is added to `IDocumentTypeAppService`. See [the configuration page](docs/en/configuration/document-type-permissions.md). The document types list gained a **Permissions** row action (gated by `ManagePermissions`) that opens ABP's resource-permission dialog for the row's type, and the upload picker lists every type plus the untyped "Let AI classify" option for a `Documents.Upload` holder, and otherwise only the types the caller holds an `Upload` grant on, from which it requires a selection ([#645](https://github.com/dignite-projects/vault/issues/645); #629 first keyed this on `ConfirmClassification` and showed an empty state to an uploader granted no type, which the overview now answers with its read-only card).

  > **Both new strings are frozen contracts from the first grant row onwards**, the same discipline the `Extract:*` error codes follow — they are persisted verbatim in the grant table. The resource name must in particular stay equal to `typeof(DocumentType).FullName`, which a unit test asserts.

### Changed

- **Whoever uploaded a document may now read, edit and delete it** ([#635](https://github.com/dignite-projects/vault/issues/635)). The document permission core is rebuilt around one rule, stated once: **entry (`VaultExtract.Documents`) AND ( the module-wide permission for the operation OR the caller owns the document, where the rule allows it OR the matching per-type grant on the document's current type )**. The per-type `Read` / `Edit` / `Delete` grants keep their names and their rows and come to mean "over **other people's** documents of this type"; their display names say so. Two day-one failures fall out of the new arm: a principal holding entry plus an `Upload` grant — the exact shape [#629](https://github.com/dignite-projects/vault/issues/629) exists to express — could upload a document and then never see it again, and a document whose classification **failed** was invisible to every caller without a module-wide permission, so the documents that most need a human were the ones their uploader could not reach. Ownership is `Document.CreatorId`, ABP's audit property: **no new permission, no new frozen string, no schema change and no EF migration**. Derived sub-documents inherit their origin's owner from now on, so the sub-documents of a bundle reach the person who uploaded the bundle. Machine identities (a client-credentials token has no `sub`) never match the ownership arm. `DocumentListItemDto` and `DocumentDto` gain a `rights` object (`canRead` / `canEdit` / `canReview` / `canDelete` / `canRestore` / `canRetry`) decided by the same checker the endpoints enforce with, so the client binds actions to the answer instead of re-deriving the rule from the caller's grants — which is what made a document on an archived type come back with every action missing, and what could not express ownership at all. **No `creatorId` is exposed.** The application-layer helper is renamed `DocumentTypeAccessChecker` → `DocumentAccessChecker` to match what it now judges, and `DocumentAccessRule` / `DocumentAccessSubject` / `DocumentAccessScope` / `DocumentAccessMemo` join it; `DocumentMetadataFilter.ReadableDocumentTypeIds` becomes `ReadScope`. A downstream referencing any of them sees a compile-time break and no runtime change. See [the configuration page](docs/en/configuration/document-type-permissions.md).

  > **Retroactive by design.** A principal holding entry + `Upload` that today sees nothing after uploading will, after this release, see, edit and soft-delete **everything it has ever uploaded**. Nothing is granted that was not implied by "this principal uploaded this document"; if that is not the intent for a given role, remove its entry permission — revoking its upload rights (`Documents.Upload`, or its `Upload` grants) stops further uploads but does not retract ownership of what it already uploaded (see *No lock after submission* below).

  > **Deployment — backfill the owner of sub-documents split out before this version.** Sub-documents split out of a container before this release were spawned by a background job with no principal and so have no owner: their uploader sees the container but none of its contents. Any deployment that split containers before upgrading needs this once — module consumers run it against their own host's database, since no EF migration ships for it. It is idempotent (a second run updates 0 rows), and it loops because provenance chains can be deeper than one level:
  >
  > ```sql
  > -- Table name assumes the default VaultExtractDbProperties.DbTablePrefix ("Vault").
  > DECLARE @rows INT = 1;
  > WHILE @rows > 0
  > BEGIN
  >     UPDATE child
  >        SET child.[CreatorId] = parent.[CreatorId]
  >       FROM [VaultDocuments] AS child
  >      INNER JOIN [VaultDocuments] AS parent ON parent.[Id] = child.[OriginDocumentId]
  >      WHERE child.[CreatorId] IS NULL AND parent.[CreatorId] IS NOT NULL;
  >     SET @rows = @@ROWCOUNT;
  > END
  > ```

  > **Review is deliberately not an owner's right.** `AllowDuplicateAsync`, `ResolveFieldValidationWarningsAsync` and `RejectReviewAsync` carry exactly the same two permission names as the edit family and differ **only** in that the ownership arm is shut: they clear a blocking review reason, and a suspected duplicate or a field-validation warning exists precisely so that someone other than the uploader checks the uploader's work.

  In the operator UI, the client-side copy of the rule table is **deleted**: every per-row action on the document list, the document detail page and the recycle bin binds to the `rights` object the server sent with that row, so what the UI offers and what the endpoint admits can no longer drift — a document on an archived type now shows exactly the actions the API admits, and an uploader sees their own upload's actions including on an untyped document. The detail page's Retry button follows `rights.canRetry` rather than only whether the run is retryable, its Change-cabinet button follows `rights.canEdit`, and Reject / Allow duplicate / Resolve warnings follow `rights.canReview` while Confirm classification and Complete fields stay on `rights.canEdit`. What the client still decides for itself is the two questions that are about *types* rather than documents — which types it may assign, and whether it may review anything at all — and those move onto a single root-provided **`DocumentTypesStore`**: one `GetVisibleAsync` call per session, shared by the list, the detail page, the overview and the upload card, with "still loading" and "the fetch failed" answered once instead of by four per-component flag pairs. The recycle bin no longer needs the type list at all and no longer fetches it; it always queries the server and has one empty state, so the `Document:RecycleBin:NoRestoreRights` message is removed from all four localization resources. The type-management page is the store's invalidation site: every successful create, update, archive, restore or pack import, and every close of the resource-permission dialog, reloads it; and a failed fetch heals on the next page arrival or explicit Refresh, which retry it only when it failed. The detail page's own fetch no longer lets a refusal through ABP's global error modal: when a poll or reload is refused because a re-recognition moved the document out of the caller's read scope, the page says the document is no longer visible to them and returns to the list, while every other error is reported exactly as before. On the detail page, a mutation whose redacted response says the caller can no longer read the document — a reclassification into a type they may declare but not read — is never rendered or re-fetched: the page shows that the action succeeded and returns to the list; a document held by a blocking review reason that the caller may neither edit nor review says it is waiting for a reviewer; and a suspected duplicate with no candidate the caller may see says there is no matching document they can view.

- **An uploader may not *modify* their own document while it is held for review** ([#635](https://github.com/dignite-projects/vault/issues/635)). The ownership arm is three-valued, not a yes/no: an uploader may **always** read, delete and restore their own document, may **never** resolve its review, and may **not modify** it while it carries a blocking review reason other than `UnresolvedClassification` (`DuplicateSuspected`, `FieldExtractionIncomplete`, `FieldValidationWarning` — derived as "every blocking reason except classification", so one added later locks owners out by default). Closing only the three explicit review methods would not have held: the edit family clears the same bits as a side effect — an empty `UpdateExtractedFieldsAsync` body clears `FieldExtractionIncomplete` outright (#491's escape path) and releases the document to Ready, re-extraction replaces the whole validation-warning set and recomputes the duplicate fingerprint, and `ConfirmClassificationAsync` resets duplicate state even when reclassifying to the same type. A document blocked only on classification stays owner-editable, because confirming one's own upload is the intended act and the target type is judged by the `DeclareType` rule, which has no ownership arm at all. `rights.canEdit` / `rights.canRetry` come back false for a locked owner with no special case in the client.

- **The duplicate-candidate panel is narrowed by the caller's read scope, and an edit without read returns a redacted body** ([#635](https://github.com/dignite-projects/vault/issues/635)). `IDocumentRepository.FindDuplicateCandidatesAsync` takes a `DocumentAccessScope`: the panel names other documents by title and file name, and a shared `(type, fingerprint)` is not a permission to see whoever else uploaded one. The field-extraction pipeline passes `Unrestricted` explicitly — it only counts, and a duplicate the uploader may not see is still a duplicate. Separately, every method of the edit and review families returns the document's DTO, so an `Edit`-grant holder with no `Read` grant used to receive the whole Markdown, title, field values and file origin as the response body of a cabinet reassignment; `MapToDtoAsync` now returns **only the id and the rights** when `canRead` is false. The write still happens; what comes back is not the read the caller was refused.

  > `CabinetAppService.DeleteAsync` gains an **entry** assertion: it clears `CabinetId` on every document of the cabinet, recycle-bin ones included. It is deliberately not a row on the rule table — unassigning on cabinet deletion is the cabinet's lifecycle, and narrowing the cascade by a read scope would leave the documents the caller cannot reach pointing at a row that no longer exists, which is the state [#530](https://github.com/dignite-projects/vault/issues/530) removed.

- **No lock after submission** ([#635](https://github.com/dignite-projects/vault/issues/635)). Revoking an upload right — `Documents.Upload`, or an `Upload` grant — does not retract ownership of what was already uploaded, and nothing short of removing the entry permission stops an uploader from editing or soft-deleting their own document — including one that has already fired `DocumentReadyEto`. Approval workflows belong to the downstream consumer, which already handles `DocumentDeletedEto`. Stated, not solved.

- **BREAKING — entry (`VaultExtract.Documents`) is now required by every documents-domain operation** ([#635](https://github.com/dignite-projects/vault/issues/635)). `PermanentDeleteAsync`, `RetryPipelineAsync`, the four `DocumentReprocessingAppService` methods, `ExportAsync` and the untyped branch of `UploadAsync` used to declare their gate with an `[Authorize]` attribute (or, for the export, a class-level one plus a read scope that deliberately did not assert entry) and so asserted entry nowhere — `Documents.PermanentDelete` without `Documents` hard-deleted a document in an area the caller could not open. They are rows on the rule table now, and a principal holding one of those permissions **without** `VaultExtract.Documents` is refused where it was admitted before.

  > **Migration:** such a principal can only be produced by a programmatic `IPermissionManager` grant or a hand-edited store, so **no seeded role is affected**. ABP's permission dialog ticks the whole ancestor chain, not just the immediate parent (`findParentPermissions` walks `parentName` to the root and grants every name on the way), which matters because `Documents.Pipelines.Retry` and `Documents.Reprocessing.*` are **grandchildren** of `VaultExtract.Documents` — they hang off `Documents.Pipelines` and `Documents.Reprocessing`. Hand-made roles and OAuth clients holding `Documents.PermanentDelete`, `Documents.Pipelines.Retry`, `Documents.Reprocessing.*` or `Documents.Export` should still be checked once for the entry permission.

- **`RetryPipelineAsync` is reachable per-type and by owners** ([#635](https://github.com/dignite-projects/vault/issues/635)), revisiting [#632](https://github.com/dignite-projects/vault/issues/632)'s "module-wide only, by decision". Retry is a single-document operator action on the detail page — the same act as `RerecognizeAsync` beside it, which #632 already put on the `Edit` arm — and none of the reasons the remaining module-wide-only rows have (irreversible, admin-level bulk, whole-layer aggregate) applies to it. `Documents.Pipelines.Retry` keeps its meaning as the module-wide arm; an `Edit` grant on the document's type, or having uploaded it, now reaches it too. The detail page's retry button follows the row's `canRetry` instead of checking only whether the run is retryable.

- **`UpdateCabinetAsync` now requires `Edit`, not `Read`** ([#635](https://github.com/dignite-projects/vault/issues/635)). It calls `SetCabinet` + `UpdateAsync`, so filing a document is a write however it is described; leaving it on the Read rule meant a `Read` grant was no longer read-only. Assigning to a cabinet still additionally requires `Cabinets.Default`. Two smaller shape changes ride along: the **recycle bin** is admitted by entry alone and its rows are the caller's readable soft-deleted documents (it used to admit by the Restore arm and narrow by the Read arm — two different questions — so a `Delete`-grant-only caller was let into a bin the UI then reported as empty while it was not), and **`ExportAsync`** no longer refuses a type the caller holds no `Read` grant on but narrows the rows in the file by the same Read scope the screen runs, because after ownership that refusal could no longer distinguish "you may see nothing of this type" from "you may see your own". An unknown type **code** still loud-fails.

- **`IDocumentTypeAppService.GetVisibleAsync` loses its `includeResourcePermissions` flag; the MCP paths move to a new `GetVisibleSummariesAsync`** ([#636](https://github.com/dignite-projects/vault/issues/636)). The boolean let `false` skip ABP's `ResourcePermissionPopulator`, but it also leaked onto the REST contract as a `[FromQuery]` parameter whose empty-dictionary response meant "not asked", never documentable as "no grants" on a public surface. `GetVisibleAsync()` now regains its single meaning — always populated — and the three in-process MCP adapters (`DocumentTypeTools`, `DocumentTypeResources` ×2) call `GetVisibleSummariesAsync()` instead, which returns the new `DocumentTypeSummaryDto` (`id` / `typeCode` / `displayName` only, no `resourcePermissions` member at all, so the ambiguity cannot be expressed) and skips the populator structurally rather than by flag. Both AppService methods share the same visibility judgment through a `protected virtual GetVisibleEntitiesAsync`. `GetVisibleSummariesAsync` is not part of the REST contract — this repo has no conventional-controller auto-exposure for the Application(.Contracts) assembly, only the explicit `DocumentTypeController`, which implements it explicitly (off the controller's public action surface) purely to satisfy the C# interface. The Angular proxy is regenerated; `getVisible()` already called with no arguments everywhere in this codebase.

- **The MCP read paths (`get_document`, `vault-extract://documents/{id}`) no longer fold "no entry permission at all" into "Document not found"** ([#636](https://github.com/dignite-projects/vault/issues/636)). `DocumentResources` and `DocumentTools` each carried an identical `catch (EntityNotFoundException or AbpAuthorizationException) → McpException("Document not found")`, which correctly folds "does not exist" and "outside your per-type Read scope" (#632) but incorrectly also swallowed a caller holding no `Documents.Default` at all — an entry-wide fact unrelated to any specific id, now undiagnosable as anything but a wrong id. The fold moves to a new `IDocumentAppService.FindForCallerAsync(Guid id)`, which still asserts entry and throws `AbpAuthorizationException` for it (propagated uncaught by both adapters, same as the existing `search_documents` tool's authorization failures), and returns `null` — not-found, cross-tenant, and out-of-read-scope alike — only once entry is confirmed. Both adapters shrink to `FindForCallerAsync(id) ?? throw new McpException(...)` with no `catch`. `GetAsync` (the REST use case) keeps its own throwing contract unchanged.

- **BREAKING — `VaultExtractPermissions.DocumentTypes.Resources` moves to its own holder, `VaultExtractResourcePermissions`** ([#636](https://github.com/dignite-projects/vault/issues/636)). The per-document-type resource-permission family (a resource name plus the `Upload` / `Read` / `Edit` / `Delete` grants, #629/#632) only ever lived inside the class that models the standard permission tree because the names were related — it is never checked by name alone, never grantable from the ordinary permission grid, and its presence forced `VaultExtractPermissions.GetAll()` to filter it back out by string prefix for a reflection-based array with no production caller. Both are gone: the family moves verbatim to `Permissions.VaultExtractResourcePermissions`, and `GetAll()` is deleted along with `DocumentTypeResourcePermissions_Tests.GetAll_returns_standard_permissions_only`, the test that existed solely to guard it. **The four string values are unchanged to the character** — `VaultExtractResourcePermissions.Name` / `.Upload` / `.Read` / `.Edit` / `.Delete` are still the same persisted `AbpResourcePermissionGrants` contract; this is a compile-time rename of the C# holder, not a data migration.

  > **Migration:** any downstream code referencing `VaultExtractPermissions.DocumentTypes.Resources.*` sees a compile-time break and should switch to `VaultExtractResourcePermissions.*` — no runtime data is affected.

- **BREAKING — `VaultExtract.Documents` no longer means "read every document"; a new child `VaultExtract.Documents.ReadAll` does** ([#632](https://github.com/dignite-projects/vault/issues/632)). `VaultExtract.Documents` keeps its place as the permission-group parent and the SPA route gate, and now means only "may enter the documents area and work inside the caller's own type scope". The split is what makes a per-type `Read` grant expressible at all: `VaultExtract.Documents` was the gate on every read endpoint and on every SPA documents route, so every principal that can open the documents area held it and therefore saw every document of the layer, and a per-type `Read` hung off it alone would never have narrowed anyone. (ABP's `PermissionDefinition.Parent` is enforced by the permission-management dialog, which checks the parent with the child; `PermissionChecker` never consults it, so a permission granted programmatically through `IPermissionManager` can exist without its parent. The split rests on the route guard and the read gates, not on the parent rule.) The overview statistics endpoint moves to `ReadAll` too: a whole-layer aggregate has no per-type meaning.

  > **Migration:** any role, user or MCP OAuth client that holds `VaultExtract.Documents` and is expected to keep seeing every document must be granted **`VaultExtract.Documents.ReadAll`**. Without it the document list, the data download and the MCP `search_documents` tool return only the types the principal holds a per-type `Read` grant on, plus — since [#635](https://github.com/dignite-projects/vault/issues/635) — the documents the principal uploaded itself; for a principal with neither, nothing. The overview statistics card disappears. The seeded `DocumentManager` and `Viewer` roles gain `ReadAll` from `VaultExtractHostRoleDataSeedContributor`, applied idempotently on the next migration run, and `admin` receives it from the migrator's permission seed; **roles created by hand and MCP clients need the grant applied manually**, through the admin UI or `IPermissionManager`. No data is lost and nothing is deleted — visibility is restored the moment the grant is added.

- **Upload follows the pattern of every other document permission: `Documents.Upload` uploads into any type, the `Upload` grant into its one type on its own** ([#645](https://github.com/dignite-projects/vault/issues/645), reshaping [#629](https://github.com/dignite-projects/vault/issues/629)). `VaultExtract.Documents.Upload` means "upload into all document types", including an untyped upload that the classifier then assigns; the per-type `Upload` grant means "upload into this type" and no longer needs `Documents.Upload` beside it, so an ordinary uploader is configured as entry plus an `Upload` grant on each type they may upload into. `ConfirmClassification` leaves the upload path: a caller holding it without either upload right is refused every upload. An untyped upload still needs the role-level permission, for #629's reason — the classifier may land the document in any type, so a caller whose right is per type must name the type. `UploadAsync` now makes one judgment by the `Upload` rule (on the declared type, or on no type when untyped) after entry and the declared type's existence check, and before any business validation; the separate admission check and the declared-type check are gone. A reclassification's **target** type keeps its own rule, which now admits `ConfirmClassification` **or** `Documents.Upload` — someone who could have uploaded into any type may also move their document into any type — or the `Upload` grant on the target. `DocumentAccessRule`'s module-wide arm becomes a set (`ModuleWidePermissions`), of which that rule is the only one with two members.

  In the operator UI, the overview's upload card and the list's upload button appear for a caller holding `Documents.Upload` **or** an `Upload` grant on at least one visible type; both used to require `Documents.Upload` and so hid from exactly the ordinary uploader above. While the shared type store has not answered, a caller without `Documents.Upload` sees a neutral placeholder rather than either card; if the store fails, the upload card's "types could not be loaded" state and its retry; once it answers with no grant, the read-only card. The card offers the untyped option ("交由 AI 分类" / "Let AI classify") only with `Documents.Upload` and lists every type then, otherwise only the `Upload`-granted types. The confirm / reclassify pickers list every type for `ConfirmClassification` or `Documents.Upload`, otherwise only the `Upload`-granted types. `EXTRACT_PERMISSIONS.Documents.Restore` is removed from the Angular package.

  > **Not a breaking change against any released version.** In v0.3.x, v0.4.x and the v0.5.0 previews `Documents.Upload` alone admitted an untyped upload, and it does again. #629 had narrowed that on unreleased `main` — an untyped upload required `ConfirmClassification` — and that BREAKING entry is withdrawn: nothing released ever required it. Relative to the last release the change is additive: a `Documents.Upload` holder may also declare any type at upload (the declared type is [#623](https://github.com/dignite-projects/vault/issues/623), itself unreleased), and an `Upload` grant is a complete uploader. The seeded `DocumentManager` role keeps `ConfirmClassification` — it is an operator role that edits and reviews — and only the seed's comment explaining why changed.

- **BREAKING — `VaultExtract.Documents.Restore` is removed; restoring is `Documents.Delete`** ([#645](https://github.com/dignite-projects/vault/issues/645)). Whoever may delete may undo, now at the role level as well as the type level: the Restore rule is (`Documents.Delete`, the `Delete` grant, owner always) — the Delete rule's three values. The permission definition, the `VaultExtractPermissions.Documents.Restore` constant and the `Permission:Documents.Restore` localization key in the four resource files are gone. `Documents.Restore` had existed since v0.3.0.

  > **Migration:** grant **`VaultExtract.Documents.Delete`** to any role, user or OAuth client that needs to restore documents of every type, and drop references to the `VaultExtractPermissions.Documents.Restore` constant, which no longer compiles — or, in an Angular host, to `EXTRACT_PERMISSIONS.Documents.Restore`, which is gone from `@dignite/ng.vault-extract` too. A role holding `Documents.Restore` without `Documents.Delete` loses role-level restore and keeps restore of its own documents through ownership; a role holding `Documents.Delete` without `Documents.Restore` gains restore, which is the intended "whoever may delete may undo". Stored grant rows that still name `Documents.Restore` become inert — ABP ignores undefined permissions — so no data step is needed.

- **AI re-classification needs the right to assign any type** ([#648](https://github.com/dignite-projects/vault/issues/648)). `RerecognizeAsync` was judged by `Edit` on the document alone, but the classifier it re-runs may land the document in **any** type of the layer — so a caller holding only an `Upload` grant on one type could move their own document into a type they may not upload into, and a type-level `Edit` grant holder could push another user's document out of the type the grant was given on. It now makes the same pair of judgments a manual classification makes: `Edit` on the document, then `DeclareType` on the **empty subject**, which leaves only that row's role-level arm — `Documents.ConfirmClassification` or `Documents.Upload` — exactly as an untyped upload is judged. No new permission, no new rule, no schema change. A caller whose right to assign types is per type uses Confirm / Reclassify and names a type their `Upload` grant covers. `RetryPipelineAsync` is unchanged: a classification run exists only because an untyped upload or a re-classification started it, and both now require the role-level right. **Not breaking against v0.3.2**, where the method required `Documents.ConfirmClassification` outright. In the operator UI the detail page's **Re-recognize** button follows the same OR, and the per-reason review hints under the review banner now render only for a caller who may edit or review the document — an owner locked out for review was being told to do something they could not, beside the line saying to wait for a reviewer.

- **The role-level document permissions' display names pair with their type-level counterparts** ([#645](https://github.com/dignite-projects/vault/issues/645)). Display names only, in all four resource files; the permission names are frozen contracts and do not change. `Documents.ConfirmClassification` reads "Edit Documents of All Types" (编辑所有类型的文档), which is what it grants, instead of "Confirm Classification"; `Documents.Delete` reads "Delete Documents of All Types" (删除所有类型的文档); `Documents.Upload` reads "Upload into All Document Types" (上传到所有文档类型). Each now pairs with the per-type grant it is the all-types form of — "Edit / Delete All Documents of this Type", "Upload into this Document Type" — the way `Documents.ReadAll`'s "Read Documents of All Types" already did. ja and zh-Hant follow each file's existing wording of the type-level names.

### Fixed

- **Seed contributors now honour the tenant they seed for** ([#640](https://github.com/dignite-projects/vault/issues/640)). `VaultExtractHostRoleDataSeedContributor` ignored `DataSeedContext.TenantId`: `IdentityRole`'s `tenantId` constructor parameter defaults to `null`, so every tenant ever created added a duplicate `DocumentManager` / `Viewer` pair to the Host layer instead of getting its own, and the permission grants that followed were written against a role name the tenant layer had no row for. It now seeds inside `CurrentTenant.Change(context?.TenantId)` and constructs each role with that tenant id, matching ABP's own `IdentityDataSeeder`. `VaultExtractSampleDataSeedContributor` had the mirror defect — it documented itself as Host-layer-only but switched into the tenant scope anyway, so a tenant-scoped seed missed the Host-layer sample `Document` under its tenant-filtered lookup and inserted a second row under the same fixed primary key; it now returns early whenever `TenantId` is set and seeds explicitly under `CurrentTenant.Change(null)`. `VaultExtractHostDbMigrationService` now re-seeds every existing tenant after the Host seed (when multi-tenancy is enabled), so a tenant created before this fix — which never received its roles — gets them retroactively; re-running the migrator against an already-seeded tenant changes nothing.

  > **Deployment:** the duplicate Host-layer roles this bug already produced are data, not code, and are not cleaned up automatically — delete one `Viewer` and one `DocumentManager` from the Host layer by hand. Grants are keyed by role *name*, so whichever row survives keeps its permissions.

- **The provider-key search dropdown in the resource-permission dialog is no longer see-through on hover** ([#642](https://github.com/dignite-projects/vault/issues/642)). ABP's lookup component paints it with `--lpx-content-bg`, which LeptonX Lite never defines; the host stylesheet now bridges it to `--lpx-card-bg`, the theme's card surface.

## [0.5.0-preview.4] - 2026-09-04

Re-cuts `0.5.0-preview.3`, whose release run pushed the NuGet packages to GitHub Packages and then failed on the npm step, leaving no npm package and no GitHub Release. The content below is preview.3's, plus the workflow fix. **Nothing consumes `0.5.0-preview.3`; use this version.**

Closes out the field architecture v3 track opened in `0.5.0-preview.1`: the v2 storage is removed, and the four query guarantees the v3 switch had silently dropped are restored and tested on the live path. The Angular library is renamed to `@dignite/ng.vault-extract`.

### Changed

- **BREAKING — field architecture v2 storage is removed** ([#593](https://github.com/dignite-projects/vault/issues/593), closing [#558](https://github.com/dignite-projects/vault/issues/558)). The `VaultFieldDefinitions` and `VaultDocumentExtractedFields` tables are dropped, together with `FieldDefinition`, `DocumentExtractedField`, `IFieldDefinitionRepository`, and the one-shot `FieldArchitectureV3Migrator` that existed only to read them.

  > **Upgrading to this release requires the v3 data migration to have completed first.** The migrator reads the v2 tables; once they are gone there is no path from v2 data, and the failure is silent — a consumer that generates its own EF migration gets one containing both the v2 `DROP TABLE` and the v3 `CREATE TABLE`, applies it, and every field value is lost while the upgrade reports success. A deployment still on v2 must first take a `0.5.0-preview.1` or `0.5.0-preview.2` build, where v2 and v3 coexist, run the migration and verify it (see [the runbook](docs/en/deployment/field-architecture-v3-migration.md)), and only then move to this release. After this release the only rollback is a database restore.

- **BREAKING — the Angular library is renamed `@dignite/vault-extract` → `@dignite/ng.vault-extract`**, matching the `@dignite/ng.*` convention the sibling Angular packages already follow (`@dignite/ng.flex-fields`, `@dignite/ng.flex-fields-ckeditor`). The sub-entry-points move with it (`@dignite/ng.vault-extract/documents`, `/config`), as does the pre-release GitHub Packages name (`@dignite-projects/ng.vault-extract`). Consumers must update their `package.json` and every import site; `@dignite/vault-extract` on npmjs stops at `0.3.2` and receives no further releases.
- **`@dignite/ng.flex-fields` / `@dignite/ng.flex-fields-ckeditor` and `Dignite.Abp.FlexFields.*` bumped to `10.0.0-rc.14`**, in lockstep across both sides. rc.14 is what aligns the adapter package's range on its intra-repo sibling: `@dignite/ng.flex-fields-ckeditor` pinned `@dignite/ng.flex-fields` at a stale `^10.0.0-rc.4`, which let npm install a second, nested copy — two Angular DI identities for the module-scoped `FLEX_FIELD_TYPES` token, so field types registered against one copy silently failed to resolve from the other at runtime. The npm workspace alias to GitHub Packages (`npm:@dignite-projects/...`) is dropped now that the real `@dignite/*` packages are live on npmjs, closing the npmjs-availability blocker from [#577](https://github.com/dignite-projects/vault/issues/577).
- **The npm install no longer needs a registry credential.** With the alias gone, every dependency resolves from npmjs, so the `@dignite-projects` scope mapping and its `${GITHUB_TOKEN}` placeholder are removed from `angular/.npmrc` and the `PACKAGES_READ_TOKEN` drops out of both workflows' `npm ci`. The npm counterpart of [#595](https://github.com/dignite-projects/vault/pull/595), which did this for the .NET restore. Publishing a pre-release to GitHub Packages still authenticates, in the publish step's own config.
- **The dependency stack moves forward as a batch**: OpenTelemetry 1.13/1.15 → 1.18, EF Core tooling 10.0.2 → 10.0.11, `Microsoft.Extensions.AI` 10.6 → 10.9, `Microsoft.Agents.AI` 1.8 → 1.20, plus Fody, Source Link, Serilog, Markdig and the test stack (Test SDK 17.14 → 18.9, `xunit.runner.visualstudio` 3.1 → 4.0, NSubstitute 5.3 → 6.2). Three coupled groups are held back behind their own issues, because nothing a build or unit test reaches speaks to them: the MCP egress major (`ModelContextProtocol.AspNetCore` 1.3.0 → 2.2.0 — protocol and transport behaviour), text extraction (`MarkItDotNet` and the three packages pinned to the exact versions it pulls transitively, which only mean anything moved together), and PDF rasterisation (`PDFtoImage` 5.4.0 resolves SkiaSharp 4.150.1, not the 4.151.2 native assets it was paired with).
- **The unreferenced `ModelContextProtocol` central-package entry is removed.** Only `ModelContextProtocol.AspNetCore` is referenced anywhere in the repository, and it pulls `ModelContextProtocol.Core` transitively; the dead entry is what made a coupled-looking version pair split.

### Added

- **A build guard that fails when the published bundle imports a package the published `package.json` does not declare** ([#577](https://github.com/dignite-projects/vault/issues/577)). ng-packagr externalises every bare specifier it does not bundle but never checks that the externals are declared, so this class of defect is silent through build, `npm install`, and CI — it only surfaces when a consumer builds their own app. Runs in CI and as part of `npm run build:vault-extract`. Ported from the sibling `abp-modules` repo; it is what found the `@abp/ng.components` omission below.
- **A deployment runbook for the field architecture v2 → v3 data migration** ([#561](https://github.com/dignite-projects/vault/issues/561)), covering what the migrator is (module-level, additive, idempotent, one tenant layer per call), who invokes it, the measure / apply / migrate / verify sequence, four verification queries, and the rollback boundary. Required reading before taking this release — see the BREAKING entry above.

### Fixed

- **The pre-release npm publish failed on the dist-tag.** npm/cli rejects a prerelease version whose dist-tag is left at its default — the check is on whether `--tag` was passed at all, not on its value — so the release workflow's GitHub Packages step now passes `--tag latest` explicitly. `latest` is correct for that registry: it only ever receives pre-releases (stable goes to npmjs under the public `@dignite/*` name), so it tracks the newest preview and an unpinned install keeps resolving. The step was green through `0.5.0-preview.2` because the npm it installs has since picked up the check.
- **Field queries lost four of v2's fail-closed guards in the v3 switch** ([#593](https://github.com/dignite-projects/vault/issues/593)). `DocumentFieldQueryResolver` + `DocumentFlexFieldQueryExecutor` replaced `IDocumentRepository.GetFieldMatchedIdsAsync` without carrying over the rejections for a range filter on an unordered field type, a value that does not parse as its declared type, an offset-bearing `DateTime`, and a wholly empty filter. v2's integration tests kept passing throughout because they exercise `GetFieldMatchedIdsAsync` directly, which nothing on the live path calls — vouching for dead code while the path that runs went untested. All four guards are restored, expressed on `FlexFieldValueType` rather than a per-field-type switch, and the cases are ported onto the v3 path; each guard was mutation-tested before landing.
- **The Angular library did not declare `@abp/ng.components`**, which its bundle imports (`@abp/ng.components/extensible`) in five components. It is not reachable transitively: `@abp/ng.components` peer-requires `ng.core` / `ng.theme.shared` rather than being pulled in by them, so a consumer without their own direct dependency on it got an unresolvable specifier. The same shape as the `@dignite/ng.flex-fields` omission that opened #577.
- **The library declared no Angular peer dependencies at all.** `@angular/common` / `core` / `forms` / `platform-browser` / `router`, `rxjs`, `@ng-bootstrap/ng-bootstrap` and `@ngx-validate/core` are now declared as peers, stating the versions the library is actually built against instead of leaving a consumer to infer them.

## [0.5.0-preview.3] - 2026-09-04

**Partially published — do not use.** The release run pushed the NuGet packages to GitHub Packages and then failed publishing the npm package, so this version exists on one channel only and has no GitHub Release. Superseded by [0.5.0-preview.4], which carries the same changes plus the fix.

## [0.5.0-preview.2] - 2026-09-03

Re-cuts `0.5.0-preview.1` from a tagged commit. That preview was published by two separate `workflow_dispatch` runs, so its artifacts do not correspond to a single commit — the NuGet packages came from `e9f86ca0`, the npm package from `9aeac63d`, after the publish-reporting fix below. It also predates the Angular ABP upgrade, so the published library declared `@abp/ng.core: ~10.2.0` while the .NET stack was already on 10.5.0; a consumer could only reconcile that with an `overrides` entry, which suppresses the mismatch rather than resolving it. **Consumers pinning `0.5.0-preview.1` should move to this version.**

### Changed

- **The Angular ABP packages upgraded from 10.2.0 to 10.5.0** (#590), closing the last of [#558](https://github.com/dignite-projects/vault/issues/558)'s gates. The .NET side moved with field architecture v3; the Angular runtime stayed behind, below the `~10.5.0` peer range `@dignite/ng.flex-fields` declares. `@abp/ng.theme.lepton-x` moves to `~5.5.0` on its own version line. `legacy-peer-deps` stays: `@abp/ng.theme.shared` still pins `@swimlane/ngx-datatable@~22.0.0`, whose peer range stops at Angular 20 while this workspace is on 21 — a conflict upstream of ABP that no ABP version fixes.
- **The Angular container image packages the prebuilt SPA** instead of building it in the container ([#584](https://github.com/dignite-projects/vault/issues/584)). `docker-compose` points at `Dockerfile.local`, which is what `run-docker.ps1` already did; the container-side `npm ci` and with it the GitHub Packages credential requirement are gone, and the now-unused `angular/Dockerfile` is removed.

### Fixed

- **The npm publish step reported success on a failed publish.** It piped `npm publish` through `tee` under a shell with no `pipefail`, so the step's status was always `tee`'s. That is how a green run had in fact returned `E401`.

## [0.5.0-preview.1] - 2026-09-02

Two structural changes land together in this preview: **field architecture v3**, which replaces the hand-rolled field storage with the `Dignite.Abp.FlexFields` kernel, and the **Angular workspace migration** from Nx back to the Angular CLI. Both are breaking, which is why this opens a `0.5.0` line rather than continuing `0.4.x`.

> **This preview publishes to GitHub Packages only.** A stable release additionally requires `@dignite/ng.flex-fields` to exist on npmjs, which it does not yet — see [#577](https://github.com/dignite-projects/vault/issues/577). Consuming the preview npm package means adding the `@dignite-projects` scope to your `.npmrc`.

> **Upgrading is breaking on three axes**: the field storage schema (a data migration ships with it), the Angular library's own dependencies, and the workspace layout if you build from source. See the Changed entries below.

### Added

- **Operator correction of extracted Markdown** — an operator can now fix small OCR/parsing errors directly on a document, with an optional unified reprocess toggle that re-runs the downstream pipeline stages against the corrected text. Corrections are tracked through ABP's audit log rather than a separate history table (#555).
- **`Tags` field type** — Vault Extract's own open-vocabulary multi-value field type, replacing v2's `AllowMultiple` flag on a text field. Multi-value ordering is preserved by the JSON array itself rather than a separate `Order` column.
- **`Select` options projected into the LLM extraction schema as an `enum`** — closed-vocabulary fields now constrain model output structurally instead of relying on free-text prompt instructions.
- **`Month` as a third `DateTime` input mode**, alongside date and date-time.
- **Field-type metadata served to the client** — the Angular field designer no longer hardcodes which field types can be marked searchable; the server declares it, closing two searchability gaps where the UI and the server disagreed.
- **Pre-release Angular packages now publish to GitHub Packages** as `@dignite-projects/vault-extract`, mirroring the pre-release NuGet channel. Previously pre-release UI builds were compiled and then published nowhere (#577).

### Changed

- **BREAKING — field architecture v3: `FieldDefinition` + `DocumentExtractedField` replaced by the `Dignite.Abp.FlexFields` kernel** (#558, #559, #562). Field values now live in a JSON value bag on `Document` with a derived, rebuildable index table, instead of typed child rows. Field definitions become `Field : IFlexField`, carrying `FieldTypeName` + `Configuration` in place of the `FieldDataType` enum; `Prompt` becomes `Description`. The egress contract is unchanged — `ExtractedFields`, `FieldsExtractedEto` and the REST/MCP surfaces keep their shape. A row-level data migration ships with this release and runs from inside the module, so any host embedding the EF model runs the same code (#561).
- **BREAKING — the Angular field UI is rebuilt on `@dignite/ng.flex-fields`** generic host components, with a field-type picker and a per-type configuration panel. The library now declares `@dignite/ng.flex-fields` as a dependency, which consumers must be able to resolve.
- **BREAKING — the Angular workspace moved from Nx back to the Angular CLI** (#579). `angular.json` replaces `nx.json` and the per-project `project.json` files; the host app moved to `src/` at the workspace root and `apps/` is gone; the library moved from `packages/` to `projects/`. This matches every sibling Angular project. Proxy generation returns to the standard `abp generate-proxy -t ng`, and `@abp/nx.generators` is dropped. Only affects building from source — the published package's shape is unchanged.
- **ABP upgraded from 10.2.0 to 10.5.0** across the .NET stack, which the flex-fields kernel requires.
- **Per-field-type behaviour consolidated into an extensible registry** (#564), replacing four independent string ladders that each had to be updated when a field type was added. The founding commit had already missed one of them, silently disabling duplicate detection for `Select` fields marked as a unique key.

### Fixed

- **`release.yml` never authenticated against GitHub Packages** — the .NET restore passed the built-in `GITHUB_TOKEN`, which grants `packages:read` only for packages published by this repository, and the `npm ci` step had no credential at all. The first release attempt after the flex-fields dependency landed would have failed `E401`. Commit `4309740c` had fixed exactly this in `ci.yml` and did not reach `release.yml`.
- **Deployment scripts broken by the Nx removal** — `run-docker.ps1` still invoked `npx nx build host` after Nx was uninstalled, so the documented deployment command failed at the frontend prebuild. `build-images-locally.ps1` also called an `npm run build:prod` script that has never existed in this repository.
- **The Angular library did not declare its flex-fields dependency** — the built bundle emitted a bare `@dignite/ng.flex-fields` import with nothing in the package metadata to resolve it (#577).
- **v3 migration correctness**, found by running it against a real database rather than only under test: the migrator now opens its own unit of work, always rebuilds the derived index (an "already migrated" shortcut could skip the one step that had not finished while reporting success), and iterates tenants so a host-only pass no longer leaves tenant-layer data on v2. Soft-deleted v2 field definitions are migrated too.
- **Field-rename value-bag migration scoped to its own document type**, instead of touching same-named fields under other types.
- **A permission gap and a v1 document-type-pack import failure** surfaced while cutting the admin surface over to v3.
- **GitHub Packages auth wired into the host Docker build**, and a real PAT used for cross-repo package reads in CI.

### Security

- **MCP tenant-scoped reads gated behind a fail-closed admission seam** (#524). An explicit `tenantId` on an MCP read is now checked against an admission seam that denies by default, closing a path where a caller could address another tenant's documents. Present in the shipped 0.3.0–0.3.2 line; tracked publicly as GHSA-x36r-v84w-cg8h.

## [0.3.2] - 2026-08-23

Patch release for the 0.3.x stable line. This release closes a silent field-extraction truncation on large multi-value fields (a production bank-statement document lost the tail of a transcribed table with no error signal), and fixes a cluster of vision-LLM OCR and PDF ruling-line issues surfaced by the same document — LaTeX-table / layout-annotation cleanup, no-content-refusal normalization, and stacked per-row table-box detection.

### Fixed

- **Field extraction silently truncating large multi-value fields** — `FieldExtractionWorkflow` never set `ChatOptions.MaxOutputTokens`, so SiliconFlow silently applied its own ~4096-token default completion cap; even once sized (CJK-aware, since field values preserve the document's original wording and `DefaultLanguage` defaults to Japanese), the OpenAI SDK serializes it as `max_completion_tokens`, which SiliconFlow's endpoint doesn't recognize and silently ignores instead of erroring. A `DelegatingHandler` on the host's SiliconFlow `HttpClient` now rewrites the outgoing request body to the legacy `max_tokens` field it does understand; a response cut off at the limit (`FinishReason.Length`) also now logs a distinct warning instead of degrading with no diagnosable signal.
- **Chat-client HTTP hangs from stale pooled connections** — the host's OpenAI-compatible `HttpClient` now bounds `PooledConnectionLifetime` to 5 minutes and raises `NetworkTimeout` to 300s (with the SDK's own 100s `HttpClient.Timeout` disabled, since it was silently overriding `NetworkTimeout` back down to 100s), closing a failure mode where a NAT/proxy-dropped idle connection hung every request that reused it for the full timeout before ABP's retry loop re-queued the job.
- **VisionLlm OCR: LaTeX tables and leaked layout annotations** — a vision LLM (observed on Qwen3-VL), trained heavily on academic document datasets, still rendered line-item tables as `\begin{tabular}` and occasionally leaked an internal bounding-box HTML comment into the transcription, despite the prompt requiring GitHub-Flavored Markdown and forbidding both. `VisionLlmOutputGuard` now deterministically rewrites `\begin{tabular}` blocks to GFM tables and strips HTML comments, the same fix pattern as the existing code-fence stripper (#448).
- **VisionLlm OCR: single-page running-header/footer judgment** — the prompt now asks the model to judge boilerplate by position and style rather than by confirmed repetition (a single-page call can never confirm repetition across pages), closing a case where a page-bottom confidentiality line and page number survived transcription.
- **VisionLlm OCR: no-content refusals inlined as transcribed text** — despite the prompt asking for no output at all on an unreadable image, the model sometimes returned an English refusal sentence instead, which was then treated as real content and occasionally misjudged by sub-document segmentation as a standalone document (observed on two purely decorative images in a bank-statement PDF). `VisionLlmOutputGuard.LooksLikeNoContentRefusal` now normalizes a detected refusal to an empty result, length-gated so real (longer) transcriptions can never be misclassified; the segmentation prompt also now treats a confirmed-empty embedded-image OCR result as never a standalone document.
- **PDF ruling-line grid detection missed stacked per-row table boxes** — some report engines (observed on a Japanese bank-statement PDF) draw a table's grid as many small per-row rectangles rather than continuous ruling lines, which `DetectGrids` silently dropped, falling back to the less reliable whitespace-heuristic path and mis-clustering rows. `ChainStackedRowBoxes` / `ChainCollinearVerticalSegments` chain these leftover shapes into valid rule candidates.

### Changed

- **`SlugSuggestionAppService` moved off the `Structured` keyed chat client onto `TitleGenerator`** — `Structured` is now reserved for classification and field extraction, the accuracy-sensitive callers where mis-output is user-visible, so it stays pinned to a strong model rather than trimming cost; slug suggestion's single-shot, prompt-unique-per-call shape matches `TitleGenerator`'s existing usage instead.

## [0.3.1] - 2026-07-17

Patch release for the 0.3.x stable line. This release tightens field-schema cleanup and prompt-budget guards, hardens MCP client-IP handling behind trusted proxies, fixes delete guards around recycle-bin documents, restores stable NuGet symbol validation by embedding PDBs, and adds operator bulk-delete selection to the document list and recycle bin.

### Added

- **Bulk document delete selection** — the operator document list and recycle bin now support multi-row selection and bulk delete actions, with localized selection/status text (#534).

### Changed

- **Release packaging** — NuGet packages now embed portable PDBs in the assemblies instead of shipping separate `.snupkg` symbol packages, avoiding NuGet.org symbol-validation failures while preserving Source Link step-in support.

### Fixed

- **Field-definition cleanup** — deleting field definitions now removes orphaned field-validation warnings and duplicate-basis cleanup is schema-aware, so fields with matching codes in different document types are not crossed (#528).
- **Field-schema prompt budgets** — schema prompt-budget validation now applies per document type and accounts for the actual cascade restore fields (#468).
- **Cabinet and document-type deletion** — cabinet deletion unfiles recycle-bin documents and uses set-based cleanup; document-type delete guards now count recycle-bin documents instead of allowing a type with retained documents to be removed (#530, #531).

### Security

- **MCP forwarded client IP handling** — the host now trusts forwarded client IPs only through explicitly configured proxies and normalizes trusted proxy address forms, keeping rate-limit identity stable behind supported reverse proxies (#469).

## [0.3.0] - 2026-07-14

Second stable release of the channel. The 0.3.0 line adds **field validation warnings** as a first-class extraction output, brings **multi-tenancy** to the host (tenant administration, tenant-correct background jobs, and a tenant-scoped MCP surface), broadens **ingestion** to born-digital formats, deepens **OpenXML / PDF** structure extraction, repositions the **export** flow onto the document list, and puts a **size ceiling on every text that crosses an LLM boundary**. The MCP egress returns to **OAuth-only** and becomes additively extensible by downstream modules. The granular per-preview history is retained in the `0.3.0-preview.*` sections below.

> As a `0.y.z` release the exit contracts may still change — see [CONTRIBUTING → Versioning and releases](CONTRIBUTING.md#versioning-and-releases). Upgrading from 0.2.0 is backward-compatible at the package level, but deployments must apply the new EF Core migrations (tenant management, `PendingReview`, and the field-validation-warning table) before running the new binaries.

### Added

- **Field validation warnings** — field extraction now returns, in one structured LLM response, the extracted value **and** strongly-typed validation warnings. Warnings persist as a `Document` child collection, raise a new blocking review reason (`FieldValidationWarning`) that withholds `DocumentReadyEto`, surface on the REST detail and in the operator UI, and are cleared by a clean re-extraction or an explicit operator "mark resolved" action. Generic and business-type-independent — the channel presets no domain rules; architecturally the fourth instance of the `DuplicateSuspected` blocking-review pattern (#527).
- **Multi-tenancy in the host** — the host application now includes ABP Tenant Management (EF mapping, migration, and Angular routes) so host operators can administer tenants from the deployed UI (#522). The MCP egress accepts an optional `tenantId` on `search_documents` / `get_document` / `list_document_types` / `list_cabinets` and returns tenant-scoped resource URIs, preserving the selected layer as clients follow MCP links (#519 and follow-ups).
- **Digital upload formats** — accept CSV / TSV, DOCX, plain-text, and XLSX uploads through the same pipeline as scans and PDFs (#471).
- **The MCP surface is additively extensible by downstream modules** — a downstream ABP module appends its own tools via `AddMcpServer().WithTools<T>()` and its own `resources/list` categories via `VaultExtractMcpOptions.ResourceListContributors`, without forking; the open-source surface stays strictly single-tenant (#475, #476). Cabinets are exposed as a discovery resource and `search_documents` can scope to one (#473); `search_documents` results carry explicit `totalCount` / `truncated` (#445).
- **Document-type configuration packs** — export a document type with its field definitions as a portable pack and import it into another layer or deployment, driven from the operator UI with local shape validation, a preview, and create-and-update / create-only reconciliation (#444, #513).
- **"Data Download" export** — the export flow is repositioned onto the document list, defaults to all of the type's fields, filters by extracted field values, and adds an "export current view" toolbar action (#414, #496); an extracted-field-value filter is available on the operator document list (#415).
- **Field-definition prompts accept Markdown with an AI-polish action** — a Markdown prompt editor and an AI "polish" endpoint; the former prompt-length cap is dropped (#447).
- **`DocumentLifecycleStatus.PendingReview`** — a document whose pipelines have run as far as they can but that still carries a blocking review reason derives to `PendingReview` instead of `Processing`, giving the operator UI an honest, non-spinner status without changing the egress gate (#510).

### Changed

- **A size ceiling now bounds every text crossing an LLM boundary** (#491). Field extraction and segmentation **gate** above the ceiling — reaching a terminal review state rather than extracting from a truncated prefix, and never rethrowing an oversized body into the job-retry loop; classification / title / cabinet suggestion and the MCP document body **truncate** surrogate-safely and announce the cut. Prompt ceilings are host configuration (`VaultExtractBehaviorOptions`); the MCP egress ceiling is a compile-time `const`.
- **Document pipeline background jobs run in the document's tenant context** — parse, classification, field extraction, segmentation, and cabinet-suggestion jobs no longer leak through ambient or missing tenant state, with regression coverage across the reprocessing dispatch paths (#521).
- **One figure format across PDF and OpenXML** — OpenXML figure transcriptions are wrapped in the same `ImageOcrMarkup` markers the PDF path emits, so downstream sees a single figure representation (#480).
- **Deeper OpenXML structure extraction** — DOCX custom-style heading levels (#316), footnotes / endnotes (#315), and per-instance figure walking (#322); PPTX group-transform / layout-inherited reading order and group scale composition (#313, #456); `mc:AlternateContent` shapes no longer silently skipped (#319); heading resolution and figure traversal memoized per document (#458, #318).
- **Build / packaging** — SourceLink, deterministic CI builds, and NuGet symbol packages; NuGet and npm license metadata aligned with the LGPL-3.0-only LICENSE.

### Fixed

- **Concurrent-upload deadlock** — documents uploaded concurrently no longer deadlock in the pipeline (#533).
- Non-BOM legacy-encoded `.csv` / `.tsv` / `.txt` no longer decode as UTF-8 and land in `Document.Markdown` as U+FFFD garbage (#493).
- Restore the embedded-document route that the segmentation rework left detected-but-unroutable, as a Markdown slice (#494); restore the sub-document delete guard on both delete paths (#508).
- Field extraction is scheduled transactionally at classification completion, closing a premature-`Ready` race, and a reused pipeline run clears its stale status message on retry (#527).
- DOCX note-body hyperlinks resolved against the owning `FootnotesPart` / `EndnotesPart` (#457); the #268 completeness signal trips when the PDF lattice path drops an out-of-grid fragment (#450 follow-up); multi-level chart category axes and blank leaf category labels (#321).
- Angular: serialize document-list `fieldFilters` into bindable query params (#415); dark-theme-aware document-detail cabinet text color.

### Removed

- **The static MCP `X-Api-Key` authentication channel** (added in 0.2.0, hardened in #431–#435) — `/mcp` is OAuth-only again. Guided OAuth and the OAuth client-credentials grant cover both interactive and headless clients, so a standing pre-shared secret is redundant; a leftover `Mcp:ApiKey` configuration section is now inert and ignored (#514).
- The export-template layer, superseded by the document-list-driven "Data Download" export (#499); unused lerna tooling from the build (#503).

### Security

- The gitignored `appsettings.secrets.json` no longer leaks into `dotnet publish` output (#502).
- Within the line, the MCP API-key channel was first promoted to a real ASP.NET Core authentication scheme and hardened — per-IP rate limiting, SHA-256 hash-at-rest keys, and a least-privilege service-account seed (#431, #433, #434, #435) — and then retired in favour of OAuth-only `/mcp` (#514, see Removed); the granular history is in the preview sections below.

## [0.3.0-preview.4] - 2026-07-13

Fourth preview of the 0.3.0 line. Headline work: tenant administration is enabled in the host application, document pipeline background jobs now preserve the tenant context they were scheduled for, and the tenant-scoped MCP URI surface has been tightened after review. As a `0.y.z` pre-release the exit contracts may still change — see [CONTRIBUTING → Versioning and releases](CONTRIBUTING.md#versioning-and-releases).

### Added

- **Tenant Management host module** — the host app now includes ABP Tenant Management, its EF Core mapping / migration, and Angular routes so host operators can administer tenants from the deployed host UI (#522).
- **Pipeline job tenant-context persistence tests** — regression coverage now guards that document pipeline jobs keep the tenant context they were scheduled with, including follow-on reprocessing dispatch paths (#521).

### Fixed

- **Background-job tenant context** — parse, classification, field extraction, segmentation, and cabinet-suggestion jobs now execute in the document's tenant context instead of leaking through ambient or missing tenant state (#521).
- **Tenant-scoped MCP URI cleanup** — explicit-tenant resource URI helpers now use shared constants and normalized formatting so document, document-type, and cabinet links stay consistent across tools and resources (#519 follow-up).

## [0.3.0-preview.3] - 2026-07-13

Third preview of the 0.3.0 line. Headline work: the MCP egress can now carry an explicit tenant scope across tools and resource URIs, so host-side operators and automation can stay in the selected layer without relying on ambient context alone. As a `0.y.z` pre-release the exit contracts may still change — see [CONTRIBUTING → Versioning and releases](CONTRIBUTING.md#versioning-and-releases).

### Added

- **Tenant-scoped MCP reads** — `search_documents`, `get_document`, `list_document_types`, and `list_cabinets` accept an optional `tenantId` and return tenant-scoped resource URIs when supplied. Document, document-type, and cabinet resources now also expose explicit-tenant URI templates, preserving the selected tenant as clients follow MCP links.
- **MCP tenant-scope contract tests** — tool-schema and resource-template tests guard that `tenantId` stays visible to MCP clients while the internal service provider parameter remains hidden.

## [0.3.0-preview.2] - 2026-07-12

Second preview of the 0.3.0 line. Headline work: the MCP egress returns to **OAuth-only** (the static `X-Api-Key` channel is removed); a new **`PendingReview`** lifecycle status separates "blocked on a review reason" from "still processing"; and the document-type **configuration-pack** import/export flow is now driven from the operator UI. As a `0.y.z` pre-release the exit contracts may still change — see [CONTRIBUTING → Versioning and releases](CONTRIBUTING.md#versioning-and-releases).

### Added

- **`DocumentLifecycleStatus.PendingReview`** — a document whose pipelines have run as far as they can but that still carries a blocking review reason (`UnresolvedClassification` / `DuplicateSuspected` / `FieldExtractionIncomplete`) now derives to `PendingReview` instead of falling back to `Processing`, giving the operator UI an honest, non-spinner status. The egress gate is untouched — only the transition to `Ready` fires `DocumentReadyEto`, so `PendingReview` withholds downstream release exactly as `Processing` did; document statistics gain a matching `PendingReviewCount` bucket (#510).
- **Document-type configuration-pack import/export UI** — the #444 config-pack backend (export a document type with its field definitions as a portable pack; import into another layer or deployment) is now driven from the operator Angular app: "Export All" / per-type export, and an import modal with local shape validation, a preview of the types and field counts, create-and-update / create-only reconciliation, and a created / updated / skipped result panel (#444, #513).

### Removed

- **The static MCP `X-Api-Key` authentication channel** (added in 0.2.0 via #428, hardened in #431–#435) — `/mcp` is OAuth-only again. Both Claude and ChatGPT / OpenAI Codex now complete Guided OAuth with the pre-registered `client_id` (#281), and a headless / service client uses the OAuth client-credentials grant, so a standing pre-shared secret is redundant — building it had reinvented a machine credential OpenIddict already ships. The `/mcp` IP rate limiter (#433) and the #278 OAuth discovery are unaffected; a leftover `Mcp:ApiKey` configuration section is now inert and ignored (#514).

## [0.3.0-preview.1] - 2026-07-11

First preview of the 0.3.0 line, opening the post-0.2.0 development cycle. Headline work: broadened ingestion (digital upload formats) and deeper OpenXML / PDF structure extraction; the document-list-driven **Data Download** export with extracted-field filtering; portable document-type **packs**; and two MCP fronts — a downstream-extensible surface (#475) and a size ceiling on every text crossing an LLM boundary (#491). As a `0.y.z` pre-release the exit contracts may still change — see [CONTRIBUTING → Versioning and releases](CONTRIBUTING.md#versioning-and-releases).

### Added

- **Digital upload formats** — accept CSV / TSV, DOCX, plain-text, and XLSX uploads through the same pipeline as scans and PDFs (#471).
- **The MCP surface is now additively extensible by downstream modules** — a downstream ABP module (e.g. a commercial edition layered on the channel) appends its own tools via `AddMcpServer().WithTools<T>()` and its own `resources/list` categories via `VaultExtractMcpOptions.ResourceListContributors` (`IMcpResourceListContributor`), without forking. The built-in document-type and cabinet categories become the first two contributors, and fail-closed grant semantics are preserved bit-for-bit. The open-source surface stays strictly single-tenant — cross-tenant capability, if any, lives entirely in downstream editions with per-call authorization (#475, #476).
- **MCP cabinet discovery and cabinet-scoped search** — cabinets are exposed as a discovery resource and `search_documents` can scope to one (#473).
- **MCP `search_documents` result truncation is explicit** — the response carries `totalCount` / `truncated`, at parity with `list_document_types` (#445).
- **Document-type configuration packs** — export a document type with its field definitions as a portable "pack" and import it into another layer or deployment (#444).
- **Field-definition prompts accept Markdown with an AI-polish action** — a Markdown prompt editor and an AI "polish" endpoint; the former prompt length cap is dropped (#447).
- **"Data Download" export surface** — the export flow is repositioned onto the document list, defaults to all of the type's fields, filters by extracted field values, and adds an "export current view" toolbar action (#414, #496).
- **Extracted-field-value filter on the operator document list** (#415).
- **A full ABP integration test for the MCP API-key channel** — a key-authenticated service-account principal resolves permissions through the real ABP permission checker (granted → search returns rows; ungranted → fail-closed `AbpAuthorizationException`) (#432).

### Changed

- **A size ceiling now bounds every text crossing an LLM boundary** (#491). Field extraction and segmentation **gate** above the ceiling — where the sought value can sit anywhere, the job reaches a terminal review state (`FieldExtractionIncomplete` / `SegmentationIncomplete`) rather than silently extracting from a truncated prefix, and never rethrows an oversized body into the job-retry loop; the decline is surfaced to LLM-facing readers. Classification / title / cabinet suggestion and the MCP document body **truncate** surrogate-safely and announce the cut. Prompt ceilings are host configuration (`VaultExtractBehaviorOptions`); the MCP egress ceiling is a compile-time `const`.
- **One figure format across PDF and OpenXML** — OpenXML figure transcriptions are wrapped in the same `ImageOcrMarkup` markers the PDF path emits, so downstream sees a single figure representation (#480).
- **Deeper OpenXML structure extraction** — DOCX heading levels resolved from custom styles (basedOn chain + style `outlineLvl`, with explicit `outlineLvl=9` cancelling a heading) (#316); DOCX footnotes / endnotes surfaced in Markdown (#315); DOCX figures walked per picture instance for grouped multi-image + text-box caption precision (#322); PPTX group-transform / layout-inherited offsets and group ext/chExt scale composed into reading order (#313, #456); `mc:AlternateContent` PPTX shapes no longer silently skipped (#319). Custom-style heading resolution and DOCX figure traversal are memoized per document (#458, #318).
- **Build / packaging** — SourceLink, deterministic CI builds, and NuGet symbol packages; NuGet and npm license metadata aligned with the LGPL-3.0-only LICENSE.

### Fixed

- Non-BOM legacy-encoded `.csv` / `.tsv` / `.txt` no longer decode as UTF-8 and land in `Document.Markdown` as U+FFFD garbage (#493).
- Restore the embedded-document route that the segmentation rework left detected-but-unroutable — as a Markdown slice (#494).
- Restore the sub-document delete guard on both delete paths (#508).
- DOCX note-body hyperlinks resolved against the owning `FootnotesPart` / `EndnotesPart` (#457); the #268 completeness signal trips when the PDF lattice path drops an out-of-grid fragment (#450 follow-up); multi-level chart category axes and blank leaf category labels (#321).
- Angular: serialize document-list `fieldFilters` into bindable query params (#415); dark-theme-aware document-detail cabinet text color.

### Removed

- The export-template layer, superseded by the document-list-driven "Data Download" export (#499).
- Unused lerna tooling from the build (#503).

### Security

- **The MCP API-key channel is now a real authentication scheme** (#431), replacing the path-scoped middleware. A valid key authenticates via an ASP.NET Core `AuthenticationHandler` (engaged by the cookie `ForwardDefaultSelector`, keeping the endpoint's bare scheme-free `RequireAuthorization()`), so its principal flows through ABP `UseDynamicClaims` — **disabling or deleting the mapped service-account user now revokes the key on the next request**, at parity with a Bearer user (previously revocation was config-removal-only).
- **MCP API-key channel hardening** (follow-ups to #428 / #430): the `/mcp` endpoint is now **rate-limited** per client IP — covering both the API-key channel and the OAuth discovery `401` path — and a present-but-invalid key raises a rate-limited security `Warning` (source IP + header name, never the value) (#433). API keys can be configured as a **SHA-256 `KeyHash`** (hash-at-rest) instead of plaintext, so a config/secret-store leak no longer exposes usable keys (#435). An opt-in host seed (`Mcp:ApiKey:SeedServiceAccounts`) **enforces least privilege** on each configured service account — applying exactly the `VaultExtract.Documents` grant and failing startup if the account is missing, over-privileged, or holds any role (#434).
- The gitignored `appsettings.secrets.json` no longer leaks into `dotnet publish` output (#502).

## [0.2.0] - 2026-07-01

First stable release of the 0.2.0 line. Headlined by the rebrand to **Dignite Vault Extract**, the container / sub-document model, and a major expansion of structure-aware text extraction (PDF / DOCX / PPTX). The granular per-preview history is retained in the `0.2.0-preview.*` sections below.

> **Upgrading from 0.1.0 is breaking**: NuGet package IDs and namespaces moved to the `Dignite.Vault.Extract.*` prefix, the Angular library is now `@dignite/vault-extract`, and the C# module / type prefix is `VaultExtract`. See the Changed entries below. As a `0.y.z` release the exit contracts may still change — see [CONTRIBUTING → Versioning and releases](CONTRIBUTING.md#versioning-and-releases).

### Added

- **Container & sub-document model** — a document can be recognised as a *container* and segmented into derived sub-documents, with full provenance across the MCP and Angular egress and `OriginDocumentId` on the events (#346, #347, #351, #354, #360, #363, #371, #375).
- **Structure-aware text extraction** — embedded raster/image extraction from digital PDF, DOCX, and PPTX via `IOcrProvider` / OpenXML; column-aware PDF reading order; digital-layer and lattice (ruled) table reconstruction into Markdown tables; PDF font size/weight → Markdown headings; running header/footer stripping; skip the full-page scan background of searchable / sandwich PDFs; and figure OCR markers kept as egress provenance annotations (#301, #311, #308, #323, #307, #314, #309, #324, #310, #326, #329, #340, #403, #383, #381, #450).
- **Static API-key fallback authentication for the `/mcp` egress**, alongside OpenIddict Bearer and the OAuth discovery flow, for clients that cannot run the dynamic OAuth flow (#430, closes #428). MCP discovery is now a one-call `AddExtractMcpDiscovery(...)` extension (#422).
- **Duplicate re-upload detection** via field fingerprint, gating `DocumentReadyEto` (#411).
- Angular: live pipeline status on document detail via interim polling (#442); render LongText extracted-field values as Markdown (#418); document AI overview statistics with cabinet / document-type overview cards and an upload-first home page (#333, #341, #335, #342, #332, #339).

### Changed

- **BREAKING — package identifiers renamed to the `Dignite.Vault.Extract.*` prefix**, and the Angular library is published as `@dignite/vault-extract` (#370, #382).
- **BREAKING — C# type and module prefix unified from `Extract` to `VaultExtract`** (`VaultExtractDomainModule`, `VaultExtractDbContext`, `VaultExtractErrorCodes`, …), matching the `Dignite.Vault.Extract` namespace and ABP convention. Namespaces, the `Extract` extraction *verb*, and every serialized contract (error codes `Extract:*`, DB table prefix, config sections, blob container, localization resources) are unchanged (#438).
- Rebranded the UI to the DIGNITE badge; reduced to four supported languages and aligned the localization files to a common layout.
- OCR recognition language is now provider-specific; removed the dead central `VaultExtractOcrOptions` layer (#441).
- Enforce document-type layer-scoped uniqueness in the application layer (#304).

### Fixed

- PDF reading-order and table reconstruction hardening: band-aware ordering, robustness to narrow gutters / sparse / empty columns, and key-value tables under titles / stamps (#407, #446 and related).
- Unwrap stray Markdown code fences from VisionLlm OCR so tables render (#448).
- Block deleting a source that still has live sub-documents, and harden the orphan read path (#391).
- Keep document titles / headings out of the OCR running-header exclusion (#409).
- Escape source-text Markdown metacharacters in generated output (#320, #337).
- Angular: dark-theme-aware document detail, home context panel, and upload drop-zone; reason-aware review banner with a complete-fields action; localize `ExportFormat` / `FieldDataType` list labels; persist list filters / paging in the URL.

### Removed

- Legacy Angular document-upload route and dead segmentation fields (#390).
- Dead central OCR options layer (#441) and the `pack-all.ps1` packaging script.

### Security

- Bumped Angular to 21.2 and patched dev-dependency CVEs (#425).

## [0.2.0-preview.4] - 2026-06-26

### Changed

- **Unified the C# type and module name prefix from `Extract` to `VaultExtract`**, matching the `Dignite.Vault.Extract` namespace and ABP's own convention (`Volo.Abp.Identity` → `AbpIdentity*Module`) — `VaultExtractDomainModule`, `VaultExtractApplicationModule`, `VaultExtractDbContext` / `IVaultExtractDbContext`, `VaultExtractErrorCodes`, `VaultExtractPermissions`, and the `ConfigureVaultExtract` / `AddVaultExtractMcpDiscovery` / `UseVaultExtractMcpApiKey` extension methods, among others. **Breaking for consumers that reference the module or type names directly** — update `[DependsOn(typeof(ExtractXxxModule))]`, `IExtractDbContext`, and any base-class references to the `VaultExtract*` names. Namespaces, the `Extract` extraction *verb* (`ExtractedField` / `ITextExtractor` / `FieldExtraction*`), and every serialized contract (error codes `Extract:*`, DB table prefix, config sections, blob container, localization resources) are unchanged (#438).
- The release workflow now emits the npm UI tarball alongside the NuGet packages in a single run, so each release produces both backend and frontend artifacts.

## [0.2.0-preview.3] - 2026-06-26

### Added

- **Static API-key fallback authentication for the `/mcp` egress** — a path-scoped fallback that runs alongside OpenIddict Bearer and the #278 OAuth discovery flow, for clients that cannot run the dynamic OAuth flow but can send a static header (OpenAI Codex, ABP AI Management). Constant-time key match maps to a least-privilege service-account principal, `RequireHttps` is enforced, and it fails open on a miss so Bearer + discovery are untouched. Disabled by default (empty `Mcp:ApiKey:Keys`) (#430, closes #428).
- **MCP discovery wiring is now a reusable one-call extension** — the #278 OAuth Protected Resource Metadata discovery flow (RFC 9728) moved from the host into the `Dignite.Vault.Extract.Mcp` egress module and is exported as `IServiceCollection.AddExtractMcpDiscovery(...)`, so any host deploying the MCP egress enables discovery with a single call instead of re-authoring the authorization result handler (#422).

### Changed

- Bumped Angular to 21.2 and patched dev-dependency CVEs (#425).

## [0.2.0-preview.2] - 2026-06-25

Preview of the 0.2.0 line. This release rebrands the project to **Dignite Vault Extract** and is dominated by the container / sub-document model and a major expansion of structure-aware text extraction (PDF / DOCX / PPTX). As a `0.y.z` pre-release the exit contracts may still change — see [CONTRIBUTING → Versioning and releases](CONTRIBUTING.md#versioning-and-releases).

### Changed

- **BREAKING — package identifiers renamed to the `Dignite.Vault.Extract.*` prefix** (consolidating the earlier `Dignite.DocumentAI` → `Dignite.Extract` cutover, #370 / #382). NuGet package IDs and namespaces moved, and the Angular library is now published as `@dignite/vault-extract`. Downstream consumers must update package references, `using` directives, and npm dependencies.
- Rebranded the UI to the DIGNITE badge — new logos and favicons, restored default ABP typography (removed the ProstoOne font).
- Collapsed the review queue into a list filter + detail remediation flow (#395).
- Enforce document-type layer-scoped uniqueness in the application layer (#304).

### Added

- **Container & sub-document model** — a document can now be recognised as a *container* and segmented into derived sub-documents, with full provenance on the MCP and Angular egress:
  - Container document concept and born-digital container segmentation (#346, #347, #351).
  - Route embedded figures to derived sub-documents and persist them as Scenario B candidates (#306, #344, #345); parent-aware figure gate (#365, #369); unified figure routing + born-digital segmentation (#371, #375).
  - Sub-document discovery by `OriginDocumentId` and a "view sub-documents" container filter (#354, #360, #363).
  - Retract sub-documents when a container is reclassified, and emit `DocumentReclassifiedToContainerEto` on type→container re-recognition (#349, #352, #355, #362).
- **Structure-aware text extraction**:
  - Extract embedded raster images from digital PDFs via `IOcrProvider` (#301, #311).
  - DOCX embedded-image extraction + OpenXML-to-Markdown structural rebuild (#308, #323).
  - PPTX embedded images, charts, tables & speaker-notes extraction via OpenXML (#307, #314).
  - Column-aware PDF reading order via PdfPig document-layout analysis (#310, #326); reconstruct digital-layer tables into Markdown tables (#329, #340).
  - Map PDF font size/weight to Markdown headings and carry bold/italic runs into emphasis (#403); strip running headers/footers and page numbers (#383); keep figure OCR markers as egress provenance annotations (#381); skip the full-page scan background of searchable / sandwich PDFs (#309, #324).
- Duplicate re-upload detection via field fingerprint, gating the `DocumentReadyEto` event (#411).
- Document AI overview statistics (#333, #341) with cabinet and document-type overview cards (#335, #342) and an upload-first home page (#332, #339).
- Initial EF Core database migration for the host.

### Fixed

- PDF reading-order and table reconstruction: band-aware ordering so prose around tables isn't scrambled, key-value tables under titles / stamps, paragraph reconstruction in loosely-leaded PDFs, and stop digital-PDF tables linearizing when wrapped by body text (#407 and related).
- Escape source-text Markdown metacharacters in generated output (#320, #337).
- Keep document titles / headings out of the OCR running-header exclusion (#409).
- Block deleting a source that still has live sub-documents and harden the orphan read path; exclude soft-deleted rows from the sub-document unique index (#391).
- i18n: add the field-extraction pipeline label and complete the zh-Hant / ja pipeline keys.
- Angular: persist list filters / paging in the URL, restore return-navigation from document detail, and update footer branding.

### Removed

- Legacy Angular document-upload route.
- Dead fields from the segmentation subsystem (#390).

[Unreleased]: https://github.com/dignite-projects/vault/compare/v0.6.0...HEAD
[0.6.0]: https://github.com/dignite-projects/vault/compare/v0.5.0...v0.6.0
[0.5.0]: https://github.com/dignite-projects/vault/compare/v0.5.0-preview.17...v0.5.0
[0.5.0-preview.17]: https://github.com/dignite-projects/vault/compare/v0.5.0-preview.16...v0.5.0-preview.17
[0.5.0-preview.16]: https://github.com/dignite-projects/vault/compare/v0.5.0-preview.15...v0.5.0-preview.16
[0.5.0-preview.15]: https://github.com/dignite-projects/vault/compare/v0.5.0-preview.14...v0.5.0-preview.15
[0.5.0-preview.14]: https://github.com/dignite-projects/vault/compare/v0.5.0-preview.13...v0.5.0-preview.14
[0.5.0-preview.13]: https://github.com/dignite-projects/vault/compare/v0.5.0-preview.12...v0.5.0-preview.13
[0.5.0-preview.12]: https://github.com/dignite-projects/vault/compare/v0.5.0-preview.11...v0.5.0-preview.12
[0.5.0-preview.11]: https://github.com/dignite-projects/vault/compare/v0.5.0-preview.10...v0.5.0-preview.11
[0.5.0-preview.10]: https://github.com/dignite-projects/vault/compare/v0.5.0-preview.9...v0.5.0-preview.10
[0.5.0-preview.9]: https://github.com/dignite-projects/vault/compare/v0.5.0-preview.8...v0.5.0-preview.9
[0.5.0-preview.8]: https://github.com/dignite-projects/vault/compare/v0.5.0-preview.7...v0.5.0-preview.8
[0.5.0-preview.7]: https://github.com/dignite-projects/vault/compare/v0.5.0-preview.6...v0.5.0-preview.7
[0.5.0-preview.6]: https://github.com/dignite-projects/vault/compare/v0.5.0-preview.5...v0.5.0-preview.6
[0.5.0-preview.5]: https://github.com/dignite-projects/vault/compare/v0.5.0-preview.4...v0.5.0-preview.5
[0.5.0-preview.4]: https://github.com/dignite-projects/vault/compare/v0.5.0-preview.3...v0.5.0-preview.4
[0.5.0-preview.3]: https://github.com/dignite-projects/vault/compare/v0.5.0-preview.2...v0.5.0-preview.3
[0.5.0-preview.2]: https://github.com/dignite-projects/vault/compare/v0.5.0-preview.1...v0.5.0-preview.2
[0.5.0-preview.1]: https://github.com/dignite-projects/vault/compare/v0.3.2...v0.5.0-preview.1
[0.3.2]: https://github.com/dignite-projects/vault/compare/v0.3.1...v0.3.2
[0.3.1]: https://github.com/dignite-projects/vault/compare/v0.3.0...v0.3.1
[0.3.0]: https://github.com/dignite-projects/vault/compare/v0.2.0...v0.3.0
[0.3.0-preview.4]: https://github.com/dignite-projects/vault/compare/v0.3.0-preview.3...v0.3.0-preview.4
[0.3.0-preview.3]: https://github.com/dignite-projects/vault/compare/v0.3.0-preview.2...v0.3.0-preview.3
[0.3.0-preview.2]: https://github.com/dignite-projects/vault/compare/v0.3.0-preview.1...v0.3.0-preview.2
[0.3.0-preview.1]: https://github.com/dignite-projects/vault/compare/v0.2.0...v0.3.0-preview.1
[0.2.0]: https://github.com/dignite-projects/vault/compare/v0.1.0...v0.2.0
