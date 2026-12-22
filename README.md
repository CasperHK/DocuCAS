# DocuCAS

> **DocuCAS** — A content-addressable document management & compliance workflow platform built on **Grit Framework** (`Go` + `React`), with first-class support for developing, uploading, and sandboxing **custom Web Components**.

![README Banner](./assets/readme-banner.jpeg)

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Stack](https://img.shields.io/badge/stack-Grit%20%7C%20Go%20%7C%20React-00ADD8.svg)]()

---

## Overview

DocuCAS combines Grit's production-ready backend primitives—authentication, RBAC, S3 storage, background jobs, and hash-chained audit logging—with an extensible **Web Component Registry**. Teams can store documents immutably using SHA-256 content addressing while developing and uploading custom Web Components (Custom Elements) to render specialized document viewers, approval cards, form widgets, and metadata inspectors right inside the platform.

### Key Features

- **Content-Addressable Document Storage (CAS)** — SHA-256 hashing, deduplication, and immutable versioning backed by S3/MinIO/R2.
- **Custom Web Component SDK & Uploader** — Upload compiled ES module bundles (`.js` + optional manifest) built with vanilla Custom Elements, Lit, or any framework that outputs standard Web Components.
- **Sandboxed Runtime & Registry** — Versioned component registry with integrity checks (SRI hashes), strict CSP policies, and isolated Shadow DOM rendering.
- **Compliance & Approval Workflows** — Configurable state machines paired with Grit's tamper-evident, hash-chained audit log.
- **Grit-Native Admin & API** — Auto-generated CRUD resources, TypeScript/Zod types, OpenAPI docs, and background job queues (`asynq`).
- **Flexible Deployment** — Ships as a single Go binary with embedded SPA (`--single`) or a Turborepo monorepo (`--double` / `--triple`).

---

## Architecture

```text
┌───────────────────────┐      ┌────────────────────────────────────────┐
│  React Web / Admin    │ ───► │           Grit Go API (Gin)            │
│  + Web Component Host │      │  Auth / RBAC / Audit Log / Resources   │
└───────────┬───────────┘      └───────┬───────────────────────┬────────┘
            │                          │                       │
            │ Loads ESM bundle         ▼                       ▼
            │ via SRI-verified  ┌──────────────┐       ┌───────────────┐
            └─────────────────► │  S3 / MinIO  │       │  PostgreSQL   │
                                │  (Blobs &    │       │  + Redis      │
                                │  WC Bundles) │       │  (asynq jobs) │
                                └──────────────┘       └───────────────┘

```

---

## Tech Stack

* **Framework:** [Grit Framework](https://github.com/MUKE-coder/grit)
* **Backend:** Go (`Gin`, `GORM`, `asynq`)
* **Frontend:** React + TypeScript (`Vite` / `TanStack Router` or `Next.js`)
* **Database & Queue:** PostgreSQL + Redis
* **Storage:** S3-compatible object storage (MinIO, R2, B2, S3)
* **Extension Format:** Standard W3C Web Components (ES Modules + `manifest.json`)

---

## Quick Start

### 1. Scaffold with Grit

```bash
# Install Grit CLI
go install [github.com/MUKE-coder/grit/cmd/grit@latest](https://github.com/MUKE-coder/grit/cmd/grit@latest)

# Recommended: Triple (Web + Admin + API) or Single (Go + embedded SPA)
grit new docucas --triple
cd docucas

```

### 2. Generate Core Resources

```bash
grit generate resource Document title:string sha256:string:unique mime_type:string status:select:draft=Draft|review=Review|approved=Approved|archived=Archived file:file
grit generate resource WebComponent name:string tag_name:string:unique version:string entrypoint:file sri_hash:string manifest:json status:select:active=Active|disabled=Disabled

```

### 3. Run Locally

```bash
cp .env.example .env
docker compose up -d

```

* **Web App:** `http://localhost:3000`
* **Admin Panel:** `http://localhost:3001`
* **API Docs:** `http://localhost:8080/docs`

---

## Custom Web Component Specification

Developers can upload self-contained Web Component packages (`.zip` or `.tar.gz` containing an ES module bundle and a `manifest.json`) via the Admin UI or REST API.

### `manifest.json`

```json
{
  "name": "pdf-annotator",
  "tagName": "docucas-pdf-annotator",
  "version": "1.0.0",
  "entrypoint": "dist/index.js",
  "mimeTypes": ["application/pdf"],
  "permissions": ["document:read", "annotation:write"],
  "propsSchema": {
    "documentId": { "type": "string", "required": true },
    "readOnly": { "type": "boolean", "default": false }
  }
}

```

### Minimal Component Example

```js
class DocuCASPdfAnnotator extends HTMLElement {
  connectedCallback() {
    const shadow = this.attachShadow({ mode: "open" });
    const docId = this.getAttribute("document-id");
    shadow.innerHTML = `
      <style>:host { display: block; font-family: system-ui, sans-serif; }</style>
      <div>Viewing document: <strong>${docId}</strong></div>
    `;
  }
}

if (!customElements.get("docucas-pdf-annotator")) {
  customElements.define("docucas-pdf-annotator", DocuCASPdfAnnotator);
}

```

### Security & Validation Pipeline

When a component package is uploaded, an `asynq` background job performs:

1. **Archive Validation** — Verifies `manifest.json` schema and valid custom element `tagName` (must contain a hyphen).
2. **Integrity Hashing** — Computes SHA-256 / SRI hash and stores the bundle in S3 under its content address.
3. **Host Isolation** — The React host loads approved bundles using strict CSP rules and passes scoped API tokens / context via properties or custom events rather than exposing global session cookies.

---

## Key API Endpoints

| Method | Endpoint | Description |
| --- | --- | --- |
| `POST` | `/api/v1/documents` | Upload a document (auto-hashed to CAS storage) |
| `GET` | `/api/v1/documents/:id` | Get document metadata, version history, and bound viewer component |
| `POST` | `/api/v1/components` | Upload a custom Web Component package |
| `GET` | `/api/v1/components` | List approved Web Components and MIME bindings |
| `GET` | `/api/v1/components/:name/:version/bundle.js` | Serve SRI-verified ES module bundle |

---

## Roadmap

* [ ] Core CAS document upload, deduplication, and retention policies
* [ ] Web Component uploader with automated `asynq` validation & SRI signing
* [ ] React `<ComponentHost />` wrapper with scoped `CustomEvent` bridge
* [ ] Versioned rollback & A/B rollout per role/tenant using Grit feature flags
* [ ] CLI template (`create-docucas-component`) for local hot-reload development

---

## License

This project is licensed under the [MIT License](https://www.google.com/search?q=LICENSE).

```

To see how Grit structures its generated Go/React monorepo and resource workflow in practice, check out this [Grit Framework full walkthrough](https://m.youtube.com/watch?v=YGeuuSFVezk), which covers scaffolding, the admin panel, and shipping a Grit app end to end.

```
