---
name: azure-storage
description: "Azure Storage Services and official Azure Storage SDKs (Rust azure_storage_blob, azure_identity, .NET, Java, Python, TypeScript, Go) with Microsoft Entra ID authentication. USE FOR: Rust azure_storage_blob, BlobClient, BlobServiceClient, Azure Storage SDK, Entra ID auth, managed identity, blob storage, upload/download blobs, storage accounts. DO NOT USE FOR: SQL databases, Cosmos DB (use azure-prepare), Event Hubs or Service Bus (use azure-messaging)."
license: MIT
metadata:
  author: Microsoft
  version: "1.2.1"
---

# Azure Storage Services

## Blob Storage — Rust SDK Quick Reference

> Condensed from **azure-storage-blob-rust**. Full patterns (container ops,
> blob properties, RBAC permissions)
> in the **azure-storage-blob-rust** plugin skill if installed.

### Install
```bash
cargo add azure_storage_blob@1 azure_identity@1 azure_core@1 tokio
```
Use `@1` so Cargo resolves the latest **stable** `1.x` release (`cargo search` and `cargo info` display `-beta` prereleases as the top version even when stable `1.x` exists — do **not** pin `-beta` versions or deprecated `0.x` crates: `azure_storage`, `azure_storage_blobs`, `azure_sdk_for_rust`). Keep default features and verify `Cargo.toml` contains no `-beta` versions after `cargo add`.

### Quick Start
Rust has no `DefaultAzureCredential`; use `ManagedIdentityCredential` for Azure production and `DeveloperToolsCredential` for local development:

```rust
use std::sync::Arc;
use azure_core::credentials::TokenCredential;
use azure_core::http::{RequestContent, Url};
use azure_identity::{
    ManagedIdentityCredential, ManagedIdentityCredentialOptions, UserAssignedId,
    // DeveloperToolsCredential,
};
use azure_storage_blob::BlobServiceClient;

// Azure production (system-assigned managed identity):
let credential: Arc<dyn TokenCredential> = ManagedIdentityCredential::new(None)?;
// User-assigned managed identity:
// let credential: Arc<dyn TokenCredential> = ManagedIdentityCredential::new(Some(
//     ManagedIdentityCredentialOptions {
//         user_assigned_id: Some(UserAssignedId::ClientId(client_id)),
//         ..Default::default()
//     },
// ))?;
// Local dev only (az login / azd auth login):
// let credential: Arc<dyn TokenCredential> = DeveloperToolsCredential::new(None)?;

// Preferred: BlobServiceClient -> blob_client (or 3-arg BlobClient::new(blob_url, Some(credential), None)?)
let service_client = BlobServiceClient::new(Url::parse(account_url)?, Some(credential), None)?;
let blob_client = service_client.blob_client("my-container", "my-blob.txt");

// Upload (2 args in 1.x — no overwrite or content_length positional args)
blob_client.upload(RequestContent::from(b"hello".to_vec()), None).await?;

// Download
let response = blob_client.download(None).await?;
let etag = response.properties.etag;
let bytes = response.body.collect().await?;
```

### Best Practices
- **Entra ID by default**: Default to the official `azure_storage_blob` + `azure_identity` SDK with Microsoft Entra ID (`TokenCredential`) only; avoid adding unrequested raw HTTP (`reqwest`), connection-string, shared-key, or SAS fallback paths unless explicitly required by the user (e.g., cross-cloud sovereign access or User Delegation SAS).
- **Reuse clients**: `BlobServiceClient`, `BlobContainerClient`, and `BlobClient` are thread-safe — share them across async tasks.
- **Least-privilege RBAC**: Assign **Storage Blob Data Contributor** for read/write access (or **Storage Blob Data Reader** for read-only).
- **`#[non_exhaustive]` safety**: End SDK options struct literals with `..Default::default()` and include `_` wildcard arms when matching SDK enums.
- **Offline tests**: For unit/integration tests without Azure access, wrap `BlobClient` / `BlobContainerClient` behind a thin injectable async trait/test double around the SDK client.

### Non-Obvious Patterns

Conditional upload (create-if-missing and optimistic concurrency via ETag):
```rust
use azure_core::http::{Etag, RequestContent};
use azure_storage_blob::models::BlobClientUploadOptions;

// Create-if-missing (fails with 409 Conflict if blob already exists)
let create_opts = BlobClientUploadOptions {
    if_none_match: Some(Etag::from("*")),
    ..Default::default()
};
let result = blob_client.upload(RequestContent::from(data.to_vec()), Some(create_opts)).await?;
let new_etag = result.etag;

// Optimistic concurrency update (fails with 412 Precondition Failed on ETag mismatch)
let update_opts = BlobClientUploadOptions {
    if_match: Some(expected_etag),
    ..Default::default()
};
let result = blob_client.upload(RequestContent::from(data.to_vec()), Some(update_opts)).await?;
```

Typed error handling (`StorageError::try_from` requires an owned `azure_core::Error`):
```rust
use azure_core::http::StatusCode;
use azure_storage_blob::StorageError;
use azure_storage_blob::models::StorageErrorCode;

match blob_client.download(None).await {
    Ok(resp) => { /* use resp */ }
    Err(err) => {
        let status = err.http_status();
        let storage_err = StorageError::try_from(err).ok();
        match (status, storage_err.as_ref().and_then(|e| e.error_code.as_ref())) {
            (Some(StatusCode::NotFound), _) | (_, Some(StorageErrorCode::BlobNotFound)) => { /* 404 */ }
            (Some(StatusCode::PreconditionFailed), _) | (_, Some(StorageErrorCode::ConditionNotMet)) => { /* 412 */ }
            (Some(StatusCode::Conflict), _) | (_, Some(StorageErrorCode::BlobAlreadyExists)) => { /* 409 */ }
            _ => { /* propagate other errors */ }
        }
    }
}
```

## Services

| Service | Use When | MCP Tools | CLI |
|---------|----------|-----------|-----|
| Blob Storage | Objects, files, backups, static content | `azure__storage` | `az storage blob` |
| File Shares | SMB file shares, lift-and-shift | - | `az storage file` |
| Queue Storage | Async messaging, task queues | - | `az storage queue` |
| Table Storage | NoSQL key-value (consider Cosmos DB) | - | `az storage table` |
| Data Lake | Big data analytics, hierarchical namespace | - | `az storage fs` |

## MCP Server (Preferred)

When Azure MCP is enabled:

- `azure__storage` with command `storage_account_list` - List storage accounts
- `azure__storage` with command `storage_container_list` - List containers in account
- `azure__storage` with command `storage_blob_list` - List blobs in container
- `azure__storage` with command `storage_blob_get` - Download blob content
- `azure__storage` with command `storage_blob_put` - Upload blob content

**If Azure MCP is not enabled:** Run `/azure:setup` or enable via `/mcp`.

## CLI Fallback

```bash
# List storage accounts
az storage account list --output table

# List containers
az storage container list --account-name ACCOUNT --output table

# List blobs
az storage blob list --account-name ACCOUNT --container-name CONTAINER --output table

# Download blob
az storage blob download --account-name ACCOUNT --container-name CONTAINER --name BLOB --file LOCAL_PATH

# Upload blob
az storage blob upload --account-name ACCOUNT --container-name CONTAINER --name BLOB --file LOCAL_PATH
```

## Storage Account Tiers

| Tier | Use Case | Performance |
|------|----------|-------------|
| Standard | General purpose, backup | Milliseconds |
| Premium | Databases, high IOPS | Sub-millisecond |

## Blob Access Tiers

| Tier | Access Frequency | Cost |
|------|-----------------|------|
| Hot | Frequent | Higher storage, lower access |
| Cool | Infrequent (30+ days) | Lower storage, higher access |
| Cold | Rare (90+ days) | Lower still |
| Archive | Rarely (180+ days) | Lowest storage, rehydration required |

## Redundancy Options

| Type | Durability | Use Case |
|------|------------|----------|
| LRS | 11 nines | Dev/test, recreatable data |
| ZRS | 12 nines | Regional high availability |
| GRS | 16 nines | Disaster recovery |
| GZRS | 16 nines | Best durability |

## Service Details

For deep documentation on specific services:

- Blob storage patterns and lifecycle -> [Blob Storage documentation](https://learn.microsoft.com/azure/storage/blobs/storage-blobs-overview)
- File shares and Azure File Sync -> [Azure Files documentation](https://learn.microsoft.com/azure/storage/files/storage-files-introduction)
- Queue patterns and poison handling -> [Queue Storage documentation](https://learn.microsoft.com/azure/storage/queues/storage-queues-introduction)

## SDK Quick References

For building applications with Azure Storage SDKs, see the condensed guides:

- **Blob Storage**: [Python](references/sdk/azure-storage-blob-py.md) | [TypeScript](references/sdk/azure-storage-blob-ts.md) | [Java](references/sdk/azure-storage-blob-java.md) | [Rust](references/sdk/azure-storage-blob-rust.md)
- **Queue Storage**: [Python](references/sdk/azure-storage-queue-py.md) | [TypeScript](references/sdk/azure-storage-queue-ts.md)
- **File Shares**: [Python](references/sdk/azure-storage-file-share-py.md) | [TypeScript](references/sdk/azure-storage-file-share-ts.md)
- **Data Lake**: [Python](references/sdk/azure-storage-file-datalake-py.md)
- **Tables**: [Python](references/sdk/azure-data-tables-py.md) | [Java](references/sdk/azure-data-tables-java.md)

For full package listing across all languages, see [SDK Usage Guide](references/sdk-usage.md).

## Azure SDKs

For building applications that interact with Azure Storage programmatically, Azure provides SDK packages in multiple languages (.NET, Java, JavaScript, Python, Go, Rust). See [SDK Usage Guide](references/sdk-usage.md) for package names, installation commands, and quick start examples.
