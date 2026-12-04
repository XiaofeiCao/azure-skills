# Blob Storage — Rust SDK Quick Reference

> Condensed reference for the official **`azure_storage_blob` 1.x** (`1.1.0+`) and **`azure_identity` 1.x** crates published by Microsoft (`azure-sdk` on crates.io).
> Do **not** use deprecated/unofficial community crates (`azure_storage`, `azure_storage_blobs`, `azure_sdk_for_rust`), and do **not** fall back to raw `reqwest` HTTP calls with SAS tokens, account keys, or connection strings.

## Install

```sh
cargo add azure_storage_blob azure_identity azure_core tokio
```

> Add `azure_core` when importing `azure_core::http::Url`, `RequestContent`, `Etag`, `StatusCode`, or `azure_core::error::ErrorKind` directly.

## Authentication & Client Construction

Rust does **not** have `DefaultAzureCredential`. Use `ManagedIdentityCredential` in Azure-hosted production and `DeveloperToolsCredential` for local development (`az login` / `azd auth login`), paired with RBAC role **`Storage Blob Data Contributor`** (read/write) or **`Storage Blob Data Reader`** (read-only).

Never use connection strings, account keys, or SAS tokens in production code — including optional env-var fallback branches or raw HTTP REST clients.

```rust
use std::sync::Arc;

use azure_core::credentials::TokenCredential;
use azure_core::http::Url;
use azure_identity::{
    DeveloperToolsCredential, ManagedIdentityCredential,
    ManagedIdentityCredentialOptions, UserAssignedId,
};
use azure_storage_blob::{BlobClient, BlobServiceClient};

fn build_credential(is_local_dev: bool, client_id: Option<String>) -> azure_core::Result<Arc<dyn TokenCredential>> {
    if is_local_dev {
        Ok(DeveloperToolsCredential::new(None)?)
    } else if let Some(id) = client_id {
        Ok(ManagedIdentityCredential::new(Some(ManagedIdentityCredentialOptions {
            user_assigned_id: Some(UserAssignedId::ClientId(id)),
            ..Default::default()
        }))?)
    } else {
        Ok(ManagedIdentityCredential::new(None)?)
    }
}

fn build_blob_client(
    account_url: &str,
    container: &str,
    blob: &str,
    credential: Arc<dyn TokenCredential>,
) -> Result<BlobClient, Box<dyn std::error::Error>> {
    let service_url = Url::parse(account_url)?;
    let service_client = BlobServiceClient::new(service_url, Some(credential), None)?;
    // Or construct a single BlobClient directly from a full blob URL:
    // BlobClient::new(Url::parse(blob_url)?, Some(credential), None)?
    Ok(service_client.blob_client(container, blob))
}
```

## Download Blob (Body & ETag)

```rust
use azure_core::http::Etag;

let response = blob_client.download(None).await?;
let etag: Option<Etag> = response.properties.etag;
let bytes: Vec<u8> = response.body.collect().await?.into();
```

## Upload Blob (Overwrite, Create-If-Missing, Optimistic Concurrency)

In `azure_storage_blob` 1.x, `BlobClient::upload` takes `(RequestContent, Option<BlobClientUploadOptions>)` — do **not** pass `overwrite` or `content_length` positional arguments.

```rust
use azure_core::http::{Etag, RequestContent};
use azure_storage_blob::models::BlobClientUploadOptions;

// Unconditional upload / overwrite
let result = blob_client
    .upload(RequestContent::from(data.to_vec()), None)
    .await?;
let new_etag: Option<Etag> = result.etag;

// Create only if blob does not exist (If-None-Match: *)
let create_opts = BlobClientUploadOptions {
    if_none_match: Some(Etag::from("*")),
    ..Default::default()
};
blob_client
    .upload(RequestContent::from(data.to_vec()), Some(create_opts))
    .await?;

// Conditional overwrite with optimistic concurrency (If-Match: <etag>)
let update_opts = BlobClientUploadOptions {
    if_match: Some(expected_etag),
    ..Default::default()
};
blob_client
    .upload(RequestContent::from(updated_data.to_vec()), Some(update_opts))
    .await?;
```

## Error Handling (`404` / `412` / `409`)

Convert HTTP `azure_core::Error` values into `StorageError` (`TryFrom` requires an owned `azure_core::Error`):

```rust
use azure_core::error::ErrorKind;
use azure_core::http::StatusCode;
use azure_storage_blob::StorageError;
use azure_storage_blob::models::StorageErrorCode;

match blob_client.download(None).await {
    Ok(response) => {
        let _etag = response.properties.etag;
        let _bytes: Vec<u8> = response.body.collect().await?.into();
    }
    Err(err) if matches!(err.kind(), ErrorKind::HttpResponse { .. }) => {
        let storage_err: StorageError = err.try_into()?;
        match (storage_err.status_code, storage_err.error_code.as_ref()) {
            (StatusCode::NotFound, _) | (_, Some(StorageErrorCode::BlobNotFound)) => {
                // Blob does not exist (404)
            }
            (StatusCode::PreconditionFailed, _) | (_, Some(StorageErrorCode::ConditionNotMet)) => {
                // ETag mismatch on If-Match / If-None-Match (412) — retry read-modify-write
            }
            (StatusCode::Conflict, _) | (_, Some(StorageErrorCode::BlobAlreadyExists)) => {
                // Resource already exists (409)
            }
            _ => return Err(storage_err.into()),
        }
    }
    Err(err) => return Err(err.into()),
}
```

## Offline Testing Pattern

Keep production code strictly on `azure_storage_blob` + `azure_identity`. For offline unit and integration tests without Azure access, wrap `BlobClient` / `BlobContainerClient` behind a thin async trait (an injectable wrapper/test double around the SDK client) rather than switching to raw `reqwest` HTTP calls or SAS/key fallbacks:

```rust
#[async_trait::async_trait]
pub trait BlobStore: Send + Sync {
    async fn read(&self, blob_name: &str) -> Result<Option<(Vec<u8>, Option<String>)>, StoreError>;
    async fn write_if_match(
        &self,
        blob_name: &str,
        data: Vec<u8>,
        expected_etag: Option<&str>,
    ) -> Result<Option<String>, StoreError>;
}
```

## Best Practices

- Always use `azure_storage_blob` + `azure_identity` with Entra ID (`ManagedIdentityCredential` in production, `DeveloperToolsCredential` locally); never use `DefaultAzureCredential` (does not exist in Rust), raw `reqwest` REST + SAS, or shared keys.
- Reuse `BlobServiceClient` / `BlobContainerClient` / `BlobClient` across tasks (they are thread-safe and `Clone`).
- Assign least-privilege RBAC (`Storage Blob Data Contributor` for read/write).
- End SDK options struct literals with `..Default::default()` and include wildcard `_` match arms on SDK enums for `#[non_exhaustive]` compatibility.

