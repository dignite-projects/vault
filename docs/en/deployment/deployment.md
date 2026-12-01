```json
//[doc-seo]
{
    "Description": "Deploy the Dignite Vault host: database, original-file storage, signing certificate, string encryption, OCR and AI providers, Docker, reverse proxy and migrations."
}
```

# Deployment

This page covers what a host operator configures to run the Dignite Vault host: the database, the storage for original files, the signing certificate, the OCR and AI providers, the Docker layout and, if there is one, the reverse proxy. Per-feature settings are on each feature's page.

> Dignite Vault outputs Markdown and structured metadata to downstream consumers (RAG platforms, business systems, MCP clients). It does **not** ship a vector database, an embedding pipeline or a chat platform; those belong to the downstream side.

## Topology

```text
Dignite Vault host (ASP.NET Core)
  ├─► SQL Server ─── application data: documents, types and fields, identity, OpenIddict,
  │                  background jobs, event outbox and inbox, notifications
  ├─► BLOB storage ─ original files (Blob Management container "vault-extract-files"),
  │                   parse layouts and older originals (container "extract-documents")
  ├─► LLM provider ─ classification, field extraction, segmentation, titles (IChatClient)
  └─► OCR provider ─ Vision-LLM (default) / PaddleOCR sidecar / Azure Document Intelligence

  egress: REST API · MCP server · distributed events · CSV / XLSX download
```

Dignite Vault's state lives in two places: the relational database and the BLOB storage that holds each document's original file. Back them up together. Downstream consumers keep their own storage (vector database, business aggregates, search index).

## Connection Strings

The shipped host uses SQL Server through EF Core, with one connection string:

```json
"ConnectionStrings": {
  "Default": "Server=YOUR_DB_SERVER;Database=Extract;User ID=YOUR_USER;Password=__SET_FROM_SECRETS__;TrustServerCertificate=true"
}
```

Source the password from the platform's secret store (Azure Key Vault, AWS Secrets Manager, environment variables injected by the orchestrator), not from `appsettings.Production.json`. The schema itself is provider-agnostic; see [Database Portability](#database-portability).

The host also carries Vault Index, which is under development. Its tables (`VaultIndex*`) use their own connection string, `VaultIndex`; without one they go into the `Default` database. **That database must be SQL Server 2025 or Azure SQL**: Index stores its vectors in a `vector(1024)` column, and `--migrate-database` fails on an older SQL Server. Its [keyword search](../egress/index-search.md#search) also needs the Full-Text Search component, which LocalDB and the plain `mssql/server` container image lack: the `FullTextSearch` migration creates the index only where the component is installed, and without it search runs on vectors alone and the host logs a warning. To add it to a database migrated before the component was installed, run that migration's SQL (`src/Dignite.Vault.Extract.Host/Migrations/VaultIndex/*_FullTextSearch.cs`) against it once, then restart the host. If `Default` is an older SQL Server, point `VaultIndex` at a 2025 database:

```json
"ConnectionStrings": {
  "Default": "...",
  "VaultIndex": "Server=YOUR_SQL2025_SERVER;Database=VaultIndex;User ID=YOUR_USER;Password=__SET_FROM_SECRETS__;TrustServerCertificate=true"
}
```

### Vault Index ingestion

Index indexes a document when Extract releases it (`DocumentReadyEto`) and follows its later recycle-bin, reclassification and deletion events. It needs an embedding model, configured in [`Vault:Index`](../configuration/ai-provider.md#embedding-model-index); without one it indexes nothing. On the first `--migrate-database` with a model, every layer that has never been indexed gets a backfill of its Ready documents, queued at low priority behind Extract's own jobs. After the model is changed, `--migrate-database` also starts or resumes the rebuild for the new one in every layer; see [Changing the model](../configuration/ai-provider.md#changing-the-model).

`Vault:IndexIngestion` bounds the work:

| Key | Default | Description |
| --- | --- | --- |
| `MaxMarkdownLength` | `2000000` | Longest Markdown indexed, in characters. A longer document ends failed rather than cut |
| `MaxChunksPerDocument` | `5000` | Most chunks one document may produce; above it the document ends failed |
| `EmbeddingBatchSize` | `32` | Chunks sent to the embedding model per call |
| `MaxFailedAttempts` | `5` | Transient failures (a model timeout, a database blip) before a document ends failed. A later Ready event indexes it again |
| `ClaimTimeout` | `00:30:00` | How long one index job holds a document. An older claim is taken as abandoned by a crashed process |
| `BackfillPageSize` | `200` | Document ids one backfill step enqueues, at most 1000 |

## Original File Storage

Every document's original file, and the file of each sub-document cut out of a bundle by its pages, is kept by [Dignite Blob Management](https://github.com/dignite-projects/abp-modules) in the managed container `vault-extract-files`, by id: the document's `FileOrigin.FileId` names it. Text extraction reads it, re-parse reads it again, and the document detail page downloads it, so losing it breaks those features for every stored document.

- The file follows its document: it goes to the recycle bin with it, keeping its bytes, comes back with a restore, and is deleted for good, bytes and all, when the document is.
- It counts toward the tenant's Blob Management storage (`BlobManagement.StorageSize`). An upload that would exceed it is refused with `BlobManagement:StorageQuotaExceeded`; a tenant with `BlobManagement.Enable` switched off cannot upload, read or delete document files. A bundle's page cut stores those pages a second time: when Blob Management refuses it, the sub-document is created without a file of its own, from its text, like a constituent that has no pages.
- Blob Management detects the type from the bytes and reconciles it with the file name's extension: a file whose bytes are not what its extension says is refused with `Dignite.Abp.BlobStoring:ContentTypeMismatch`.
- **Whoever holds `BlobManagement.Containers` reads every document's file.** It is Blob Management's management permission: its page lists every managed container, `vault-extract-files` included, and downloads any file in it, whatever Extract's [document-type permissions](../configuration/document-type-permissions.md) and ownership rules say. Grant it only to those who may read every document of the tenant.
- Users cannot rename or delete a file on that page. An OAuth client granted `BlobManagement.Container.Files` on `vault-extract-files` can, and a document whose file was removed that way reports it missing (`Extract:DocumentNoSourceBlob`).

The host installs `Dignite.Abp.BlobManagement.Application` and `.EntityFrameworkCore` and declares the container (the shipped host does, in `VaultExtractHostModule.ConfigureEfCore`):

```csharp
options.Containers.Configure(DocumentFileConsts.ContainerName, container =>
{
    container.UseBlobManagementContainer();
    container.UseAnyPreset(preset =>
        preset.MaxSizeInMegabytes = (int)Math.Ceiling(DocumentConsts.MaxUploadFileBytes / (1024d * 1024d)));
});
```

Use the "any" preset: the images preset would store a JPEG or PNG as WebP, and the parse reads the original.

Extract's own container `extract-documents` holds each document's parse layout (`layout/{id}`), and the originals of documents stored before the move to Blob Management, which name their file by `FileOrigin.BlobName`. Until they move, those are read from it and deleted from it with their document.

### Moving Older Files to Blob Management

`--migrate-database` moves them. In every layer (the Host and each tenant) that still has a document naming its file by `BlobName`, it queues a low-priority background job, which the running host then works through a page of 50 documents at a time. For each document, recycle-bin ones included, it:

1. reads the blob and checks its bytes against the SHA-256 recorded at upload (`FileOrigin.ContentHash`);
2. stores them as a new file in `vault-extract-files`, which Blob Management verifies against the same hash and counts for the document's owner;
3. points the document at the new file, in one transaction under the document's write lock, after checking that the document still names the same blob; a document in the recycle bin gets its file in the recycle bin;
4. once that has committed, deletes the blob, unless another document still names it.

Two documents can name one blob: a sub-document spawned while `FileOrigin` was required (#481, on the way to 0.3.0), or given its source's file by that change's backfill script, names its source's blob, and #487 kept it so. Each of the two gets a file of its own in `vault-extract-files`, and the blob is deleted when the last of them has moved. A permanent delete keeps such a blob for the document that still names it in the same way.

A file that cannot be moved stays where it is, still read from `extract-documents`, and the job logs a warning naming the document and the reason:

| Reason | Meaning |
|---|---|
| `FileMissing` | The blob is not in the container. |
| `ContentChanged` | Its bytes do not match the recorded hash. |
| `Refused` with a code | Blob Management refused them: the tenant's storage is full (`BlobManagement:StorageQuotaExceeded`), Blob Management is switched off for it, or the bytes are not what the file name's extension says (`Dignite.Abp.BlobStoring:ContentTypeMismatch`). |

Once the cause is fixed, the next `--migrate-database` tries again; a file already moved is not read again. Back up the BLOB storage before the first run: the bytes of a moved file live only in `vault-extract-files` afterwards.

A failure in the middle of one document leaves a copy behind rather than losing one. A host that stops between steps 2 and 3 leaves the new file in `vault-extract-files` with no document naming it, still counted toward the owner's storage, and the next run copies the blob again. A blob that cannot be deleted at step 4 is logged (`could not be deleted`) and stays in `extract-documents`, unread. Search the log for `could not be moved` as well as `was not moved`: the first is a failure the job did not expect, logged as an error with its exception.

Both containers use the storage provider beneath. The shipped host configures the **file system provider** as the default for every container, under `<content root>/App_Data/blobs`:

```csharp
Configure<AbpBlobStoringOptions>(options =>
{
    options.Containers.ConfigureDefault(container =>
    {
        container.UseFileSystem(fileSystem =>
        {
            fileSystem.BasePath = Path.Combine(
                hostingEnvironment.ContentRootPath, "App_Data", "blobs");
        });
    });
});
```

For production, either put that directory on durable, backed-up storage (a persistent volume in a container deployment), or replace the provider with one of ABP's other providers (Azure, AWS, MinIO, database, and so on) in `VaultExtractHostModule.ConfigureEfCore`. Several host instances must share the same storage.

> The Docker Compose layout below mounts the named volume `vault-extract_appdata` at `/app/App_Data`, so original files survive a recreated container. Any other container deployment needs the same: without a volume, the files are lost with the container.

## Authentication and Signing Certificate

The host is its own OpenIddict authorization server. Development mode generates temporary certificates; production needs a real signing certificate:

```bash
dotnet dev-certs https -v -ep openiddict.pfx -p <your-certificate-passphrase>
```

Place `openiddict.pfx` in the host's working directory and configure:

```json
"AuthServer": {
  "Authority": "https://your-host.example.com",
  "SwaggerClientId": "VaultExtract_Swagger",
  "CertificatePassPhrase": "<your-certificate-passphrase>"
}
```

`CertificatePassPhrase` should also come from the secret store. For token lifetimes, encryption credentials and rotation, see ABP's [Configuring OpenIddict for Production](https://abp.io/docs/latest/Deployment/Configuring-OpenIddict#production-environment).

## String Encryption Key

ABP encrypts some stored values (for example tenant connection strings) with `StringEncryption:DefaultPassPhrase`. **Never change it after data has been written**: encrypted values become unreadable.

```json
"StringEncryption": {
  "DefaultPassPhrase": "<a strong random passphrase, never rotated>"
}
```

`appsettings.secrets.json`, `appsettings.Production.json` and `appsettings.Staging.json` are git-ignored; create them at deploy time and never commit them. `appsettings.Development.json` is committed and holds no secrets. The host excludes `appsettings.secrets.json` from `dotnet publish`, so a developer's local overrides never reach a deployed server.

## Data Protection Keys

ASP.NET Core Data Protection signs and encrypts the login cookies, the antiforgery tokens and the one-time links a [submission](../documents/submitting-content.md) uploads its files with. The host keeps its key ring in the `Default` database (table `AppDataProtectionKeys`, created by the migrations), so every host instance uses the same keys: a link one instance issued is accepted by another, and a restarted container keeps its users signed in. Nothing needs configuring.

The keys are stored unencrypted, readable by anyone who can read that table. To encrypt them at rest, add a key protector (for example `ProtectKeysWithCertificate`) to `ConfigureDataProtection` in `VaultExtractHostModule`. Upgrading from a version that kept the keys on each machine signs everyone out once.

## Multi-Tenancy

The shipped host runs with multi-tenancy enabled (`VaultExtractHostModule.IsMultiTenant = true`). The Host and each tenant are separate layers: each defines its own document types and fields and sees only its own documents (see [Document Types and Fields](../documents/document-types.md)). `--migrate-database` migrates and seeds the Host database, then seeds every tenant (migrating a tenant's own database first when it has a separate connection string).

## OCR Provider

The host enables exactly **one** OCR engine ([comparison](../text-extraction/text-extraction.md#ocr--choosing-an-engine)):

- **Vision-LLM** (the shipped default): uses a vision-capable chat model through a keyed `IChatClient`; no sidecar. Strongest for phone photos, thermal receipts and image-only PDFs. See [Vision-LLM OCR](../text-extraction/ocr-vision-llm.md).
- **PaddleOCR**: a local Docker sidecar on CPU; data never leaves the network. See [PaddleOCR](../text-extraction/ocr-paddleocr.md).
- **Azure Document Intelligence**: a cloud service for workloads whose data may leave the network. See [Azure Document Intelligence](../text-extraction/ocr-azure-document-intelligence.md).

Switching means changing the provider module in `VaultExtractHostModule`'s `[DependsOn]` together with the matching `<ProjectReference>` in `src/Dignite.Vault.Extract.Host/Dignite.Vault.Extract.Host.csproj`. Switching to or from Vision-LLM also adds or removes the keyed vision `IChatClient` registration in `ConfigureAI`.

## AI Provider

The keyed `IChatClient` registrations and model selection are described in [AI Provider](../configuration/ai-provider.md). Provider credentials are host configuration only: they never reach the Application or Domain layer, and end customers never configure them. Vault Index's embedding and rerank models are registered by the host too; see [Embedding model](../configuration/ai-provider.md#embedding-model-index).

## Distributed Event Bus

The host configures ABP's transactional outbox and inbox on its `DbContext`, but references no message broker. Without one, distributed events are handled in process. To deliver [integration events](../egress/integration-events.md) to a separate consumer, add an ABP event bus provider (RabbitMQ, Kafka, Azure Service Bus, and so on) to the host.

## Background Jobs

The pipeline and Vault Index run as ABP background jobs stored in the database. The slow stages have workers of their own, so a scan's OCR or a long contract's field extraction never holds up the documents behind it in another stage:

| Worker | Jobs |
| --- | --- |
| `VaultExtract:Parse` | Text extraction |
| `VaultExtract:Classification` | Classification, sub-document segmentation, cabinet suggestion |
| `VaultExtract:FieldExtraction` | Field extraction |
| `VaultIndex:Documents` | Indexing and backfill |
| `VaultIndex:Compile` | Summary compilation |
| ABP's default worker | Everything else: reprocessing dispatchers, cleanups, other modules' jobs |

Each worker runs up to `Vault:BackgroundJobs:MaxParallelJobExecutionCount` jobs at a time, 4 unless set. A worker takes its next jobs once the whole batch has finished, so a long job delays only the jobs behind it in its own worker. The model clients' concurrency limit and retries apply on top ([AI Provider](../configuration/ai-provider.md#retries-timeouts-and-throttling)).

The workers and their jobs are locked with SQL Server application locks on the `Default` database, as are ABP's event outbox and inbox, so several host instances can share the databases and each job still runs on one of them. Jobs of one document can run at the same time (text extraction queues classification and the cabinet suggestion together), so each takes the lock `VaultExtract:Document:<id>` around its writes to the document, never around a model call. Every instance needs the same `MaxParallelJobExecutionCount`: at 1, ABP locks each worker as a whole, above 1 it locks each job, and the two do not exclude each other.

## Docker

The repository builds two images: the host (`Dockerfile`, published by CI) and the SPA (`angular/Dockerfile.local`, an nginx image of the prebuilt bundle). `etc/build/build-images-locally.ps1` builds both locally. Run the host image once with `--migrate-database` against the databases before starting it.

The database is yours to provide: SQL Server 2025 or Azure SQL, with full-text search installed for `VaultIndex`. To host the engine in a container, `etc/docker/sqlserver-fts/Dockerfile` adds full-text search to the official SQL Server 2025 image; it is the image the Aspire AppHost runs. The whole stack on one machine, for development, is the [Aspire AppHost](../get-started/local-development.md#running-everything-with-the-aspire-apphost).

## Reverse Proxy

Skip this section if clients reach the host directly (Kestrel itself, or a load balancer that already forwards WebSockets).

The operator UI's notification bell opens a **WebSocket** to `/signalr-hubs/notifications` ([Operator Notifications](../egress/operator-notifications.md)). A WebSocket starts as an ordinary HTTP request with `Upgrade: websocket` and `Connection: Upgrade` headers, and many reverse proxies do not forward those two by default, so the handshake fails.

Nothing breaks when that happens: SignalR falls back to Server-Sent Events and then to long polling, and notifications still arrive, because the inbox (`/api/notification-center/notifications`) is the source of truth. The cost is higher latency and more open requests per signed-in user. Treat the proxy setting as part of a correct deployment, not as an outage fix.

This applies to the default install, where the host runs the Notification Center and serves the hub. In a split deployment the notification service serves the hub, so the proxy in front of that service needs the setting instead. See [Two ways to install the host](../egress/operator-notifications.md#two-ways-to-install-the-host).

nginx (the `map` goes in the `http` block):

```nginx
map $http_upgrade $connection_upgrade {
    default upgrade;
    ''      close;
}

server {
    # ...
    location /signalr-hubs/ {
        proxy_pass         http://<host-address>;
        proxy_http_version 1.1;
        proxy_set_header   Upgrade    $http_upgrade;
        proxy_set_header   Connection $connection_upgrade;
        proxy_set_header   Host       $host;
        proxy_cache        off;
        proxy_buffering    off;
        proxy_read_timeout 100s;
    }
}
```

For any other proxy or gateway, make sure `/signalr-hubs/` passes the `Upgrade` and `Connection` headers (IIS needs the WebSocket Protocol feature) and check that product's WebSocket documentation.

The browser connects to the host directly from the SPA's origin, so `App:CorsOrigins` must list that origin; the REST API needs it already. After deploying, check it with the "Operator notifications" section of the [deployment checklist](deployment-checklist.md): the WebSocket request to `/signalr-hubs/notifications` must return `101 Switching Protocols`.

The MCP endpoint's rate limiter also needs to know about the proxy; see [Reverse Proxy Client IPs](../egress/mcp-server.md#reverse-proxy-client-ips).

## Migrations

EF Core migrations live under `src/Dignite.Vault.Extract.Host/Migrations/` (Vault Index's under `Migrations/VaultIndex/`, applied to the database its connection string resolves to). Apply them, and seed the initial data (the `admin` user, the `DocumentManager` and `Viewer` operator roles in the Host and in each tenant, and the OpenIddict clients), by running the host once with `--migrate-database`:

```bash
cd src/Dignite.Vault.Extract.Host
dotnet run --migrate-database
```

The process migrates, prints `Migration completed.` and exits; start the host normally afterwards. `migrate-database.ps1` runs the same command, and the Compose layout's `db-migrator` service does the same in a container. There is no separate DbMigrator project.

**Upgrade with the old version stopped.** Background jobs are stored by name, and an instance that takes a queued job whose name it does not know abandons it at once, with no retry (ABP's `BackgroundJobWorker` marks it `IsAbandoned`). An instance of the previous version that still runs therefore abandons every job the new version queues under a name it lacks: the jobs `--migrate-database` queues (moving older files to Blob Management, Vault Index's backfill) and, in a release that renames its jobs, every document's pipeline jobs. The new version abandons the old names the same way. Stop every instance of the old version, run `--migrate-database`, then start the new version. Jobs an old instance abandoned anyway stay in `AbpBackgroundJobs` and can be queued again. The window ends when the last old instance stopped, so that a job the new version itself abandoned on a real error is not run again (times are UTC):

```sql
UPDATE AbpBackgroundJobs SET IsAbandoned = 0, NextTryTime = GETUTCDATE()
WHERE IsAbandoned = 1
  AND LastTryTime >= '<when the upgrade started, UTC>'
  AND LastTryTime < '<when the last old instance stopped, UTC>'
  AND (JobName LIKE 'VaultExtract.%' OR JobName LIKE 'VaultIndex.%');
```

Releases that need more than a schema migration say so in `CHANGELOG.md`. The 0.3.x → 0.5.x field-storage change has its own runbook: [Field Architecture v2 → v3 Migration](field-architecture-v3-migration.md).

## Verifying a Release

When deploying to a new environment, upgrading a critical dependency, or shipping a change to the core pipeline, work through the [deployment checklist](deployment-checklist.md). Treat it as a per-release ticket template: copy the relevant sections and tick the boxes as you verify.

## Database Portability

SQL Server is the host baseline, but the schema is **provider-agnostic**: it uses ordinary relational columns (typed columns and `nvarchar(max)`), no native JSON column type and no provider-specific index DDL, so it applies on SQL Server, PostgreSQL and other relational providers.

Layer-scoped uniqueness — document types `(TenantId, TypeCode)`, fields `(TenantId, DocumentTypeId, Name)` and cabinets `(TenantId, Name)` — is enforced in the domain layer by `DocumentTypeManager`, `FieldDefinitionManager` and `CabinetManager`, **not** by a soft-delete-filtered unique index ([#304](https://github.com/dignite-projects/vault/issues/304)). That removes two portability blockers: a provider-specific `HasFilter("IsDeleted = 0")` literal, and reliance on SQL Server treating `NULL`s as equal in a unique index for Host rows (`TenantId IS NULL`), which PostgreSQL does not do by default. Layer scoping comes from ABP's `IMultiTenant` filter, so the same key is allowed in the Host and in a tenant while a duplicate within one layer is rejected.

The accepted trade-off is a race between the check and the insert: two concurrent creates of the same key could both pass the check. That is acceptable for these low-frequency, admin-managed entities.

## See Also

- [Installation](../get-started/installation.md) — adding the modules to your own ABP host
- [Local Development](../get-started/local-development.md) — running on a developer machine
- [Deployment Checklist](deployment-checklist.md) — release smoke tests
- [Observability](observability.md) — OpenTelemetry export
- [Options and Features](../configuration/options.md) — every configuration section in one place
