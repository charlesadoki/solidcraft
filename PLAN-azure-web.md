# SolidCraft Web on Azure: project plan

**Goal:** run the SolidCraft web app as a signed-in, multi-user service on Azure. Each user gets:
- the in-app Assistant, connected to our own LLM endpoint;
- their own design storage;
- their own settings and session data.

OneDrive is planned as a later storage option.

**Out of scope:** the desktop app, users' home or on-prem networks, and live co-editing of one design by several people.

---

## 1. Where we start (from the code)

| Area | Today in the web build | What it means for us |
|---|---|---|
| Hosting | `packaging/docker/Dockerfile` builds the wasm site and serves it from unprivileged nginx on :8080 (`packaging/docker/nginx.conf`). | Good base image. We extend the nginx config; we don't replace it. |
| Assistant (LLM) | The panel is compiled out on wasm32 (`crates/ui-egui/src/agent_chat/mod.rs`). The desktop API agent (`agent_chat/api_client.rs`, ~5,600 lines) uses blocking HTTP on threads (`backend.rs:239`), starts `solidcraft-cli mcp --connect` as a child process for tools (`api_client.rs:931`), and keeps keys in the OS keychain. The web app never sets `agent_http` (`apps/solidcraft-web/src/main.rs:1693`). | Needs a browser port, not a flag flip (Workstream C). |
| Building blocks for the port | The web build already does async `fetch` with replies polled each frame (`apps/solidcraft-web/src/tickets.rs`). The MCP tools sit behind a `Backend` trait (`crates/mcp/src/backend.rs:44`), and the crate has wasm32 cfgs. The app has an in-process control handler (`SolveApp::run_control`). | The port can reuse these instead of inventing new mechanisms. |
| Designs | Kept in the browser's private file storage (OPFS, engine path `/opfs/`), on the local disk via the File System Access API (`/disk/`), or as downloads (`/downloads/`). Writes are routed by path prefix (`apps/solidcraft-web/src/files.rs`, `disk.rs`). | Per browser, not per user. A new `/cloud/` prefix fits the existing routing. |
| Settings | One JSON value in `localStorage` (`prefs_key()`, `main.rs:274`), synced across tabs with storage events. | Per browser. Needs a server copy per user. |
| Session data | Autosave and crash recovery in OPFS. "Keep unsaved work" keeps one copy per design (`keep.rs`). Assistant conversations live only in memory (Markdown export exists, `agent_chat/export.rs`). | Recovery is per browser. Conversation persistence is new work. |
| Auth / users | None. | New: Entra ID sign-in and a user ID for every request. |

---

## 2. Target architecture

```
Browser (SolidCraft wasm)
   │  same-origin HTTPS, session cookie
   ▼
Azure Container App "solidcraft-web"   ── built-in auth (Easy Auth) with Entra ID → sign-in page
   ├─ container: nginx (static site, existing image)
   │     /          → wasm app
   │     /api/*, /llm/*  → localhost sidecar
   └─ container: user API (sidecar, Python/FastAPI)
         reads X-MS-CLIENT-PRINCIPAL-ID (Entra object ID) on every request
         /api/me                 who is signed in
         /api/files/...          per-user designs (list, get, put with ETag, delete, rename)
         /api/settings           per-user preferences JSON
         /api/sessions/...       autosave, recovery, Assistant conversations
         /llm/v1/...             LLM proxy: adds the API key, per-user quotas and logs
   │ managed identity                    │ API key (Key Vault secret), outbound HTTPS
   ▼                                     ▼
Storage account (Blob, private endpoint)   Anthropic API (api.anthropic.com) / OpenAI API (api.openai.com)
  users/<oid>/designs/…
  users/<oid>/settings.json
  users/<oid>/sessions/…
Supporting: ACR, Key Vault, Log Analytics + App Insights, Bicep/azd, GitHub Actions
```

**Key decisions**
- **One Container App, two containers.** Easy Auth protects everything. The browser talks only to its own origin, so there's no CORS and no tokens in the wasm app. The API trusts the Easy Auth headers because only the sidecar on localhost receives them.
- **The storage interface is the seam for OneDrive.** The browser always calls `/api/files`, and the API picks the provider: Blob now, OneDrive through Microsoft Graph later. No browser change is needed to switch.
- **Saves use optimistic concurrency with ETags.** The engine already refuses a save over a design that changed elsewhere (`save` tool, `docs/mcp.md`). We map that to HTTP `If-Match` and 412 responses.
- **Browser storage becomes a cache, not the source of truth.** Settings and recovery are written locally first, as today, and synced to the server, so the app still works offline.

---

## 3. Workstreams

### A. Hosting, sign-in and identity (≈ 3 days)
1. Bicep/azd for: resource group, Log Analytics, Container Apps environment, ACR, Key Vault, Storage (Blob, versioning plus soft delete), user-assigned managed identity.
2. Build the existing web image in CI and push it to ACR.
3. Container App with built-in auth: Entra ID provider, unauthenticated requests redirected to sign-in, token store on. Restrict to our tenant, or to an assigned-users group.
4. Add `/api` and `/llm` locations to `nginx.conf`, proxying to the sidecar. Keep the existing cache headers.
5. Add a user menu in the app that reads `/api/me` (or `/.auth/me`) and shows name and sign-out.

**Done when:** an unauthenticated visit goes to the Microsoft sign-in page; after sign-in the app loads and shows the user's name.

### B. User API skeleton and LLM proxy (≈ 3 days)
1. FastAPI sidecar: an identity middleware that decodes `X-MS-CLIENT-PRINCIPAL` and rejects requests without it, structured logs with the user ID, and health probes.
2. `/llm/v1/*` proxy to the Anthropic API or the OpenAI API directly (the Assistant already speaks both protocols):
   - the server adds the key; the browser never holds it;
   - streaming passthrough;
   - per-user request and token quotas;
   - request size limits.
3. Store the Anthropic and OpenAI API keys in Key Vault, exposed to the sidecar as Container App secrets. Allow outbound HTTPS to `api.anthropic.com` and `api.openai.com`.

**Done when:** `curl` through the app with a signed-in cookie gets a model reply; without the cookie it gets 401.

### C. Assistant in the web build (≈ 1.5–2.5 weeks, the main engineering risk)
1. **Spike (day 1–2):** build `solidcraft-mcp` and the agent-chat panel for wasm32 and list what fails.
2. **Web HTTP service:** an async `fetch` for the agent with a per-frame reply, following `tickets.rs`. Start without streaming; the existing `backend.rs:258` wrapper turns plain calls into streaming ones.
3. **In-process tools:** a `Backend` implementation that sends MCP tool calls to the app's own control handler on the UI thread, instead of starting `solidcraft-cli mcp --connect`. Every call still goes through the same tools, permission checks and limits.
4. **Loop as a per-frame state machine:** send, wait for the reply, run tool calls, send again. No threads.
5. **Web settings:** one preconfigured agent, `base_url = /llm/v1`, no key field. Hide the desktop-only ACP agent options on the web.
6. **Tests:** engine and UI scenario tests in the existing area files, following `.agents/skills/solidcraft-tests/SKILL.md`. Run `cargo xtask wasm` and `cargo xtask web-offline-test`.

**Done when:** a signed-in user asks the Assistant to model a part in the browser, the tool calls change the open design, and undo works.

### D. Per-user design storage (≈ 1.5–2 weeks)
1. **API:** `GET /api/files` (list with size, modified time, ETag), `GET/PUT/DELETE /api/files/{path}`, rename and move, and a per-user storage quota. Blob path `users/<oid>/designs/<path>`.
2. **Web app:** a new `/cloud/` engine prefix next to `/opfs/` and `/disk/`.
   - On open, fetch the file into the engine's in-memory files. On save, forward the write to `PUT` with `If-Match`, using the same routing `files.rs` already does for `/disk/`.
   - A conflict (412) shows the engine's existing "changed elsewhere" choice.
3. **File management UI:** extend the existing "designs the browser keeps" panel (`browser_files` service) to list cloud designs, with open, rename, delete and download. Make cloud the default save location.
4. **Migration:** on first sign-in, offer to upload designs already in this browser's OPFS.
5. Exports (STEP, STL…) stay as downloads; saving exports to cloud is optional.

**Done when:** a user saves on one machine, opens the same design on another, and a save that would overwrite a newer version is caught.

### E. Settings and session data (≈ 1–1.5 weeks)
1. **Settings:** `GET/PUT /api/settings` (JSON, versioned). The app loads server settings at start, then keeps the current `localStorage` and cross-tab sync as a cache. Writes are debounced. On conflict the newest wins, per the existing settings format.
2. **Recovery and autosave:** mirror the OPFS autosave and "keep unsaved work" copies to `/api/sessions/recovery/…` on the existing autosave timer, so recovery follows the user to another browser. Keep the local copy for offline use and crashes.
3. **Assistant conversations:** persist each conversation (messages and metadata, with pictures under size limits) to `/api/sessions/chats/<id>`. Add a list and restore in the panel. The Markdown export code is the starting point for serialising.
4. **Open-workspace state (optional):** which designs were open, for "continue where you left off".

**Done when:** settings, unsaved work and chats appear after signing in from a fresh browser.

### F. Hardening and operations (≈ 1 week)
- **Security:** request and file size limits; content-type checks; per-user rate limits on `/api` and `/llm`; WAF in front only if needed (Front Door or App Gateway).
- **Data:** Blob versioning and soft delete, backup policy, and a per-user export and delete endpoint for user data requests.
- **Observability:** App Insights dashboards for LLM tokens per user, storage per user and error rates, with alerts.
- **Load test:** many users saving designs and calling the LLM at once; size the sidecar and the Container Apps scale rules.

### G. Later: OneDrive (≈ 1–2 weeks)
- Add a `OneDriveProvider` behind the same `/api/files` interface. It calls Microsoft Graph on behalf of the user (on-behalf-of flow, or the Easy Auth token store), using the `Files.ReadWrite.AppFolder` scope so SolidCraft sees only its own app folder.
- Users choose Azure storage or OneDrive. Map Graph `eTag`s to the same 412 conflict handling.
- Optional: open designs from anywhere in OneDrive with a wider scope, after a security review.

---

## 4. Timeline (one Rust and one Python/infra engineer working in parallel)

| Week | Rust (web app) | Python / infra |
|---|---|---|
| 1 | C spike; C web HTTP service | A hosting, sign-in; B API skeleton, LLM proxy |
| 2 | C in-process tools, loop | D storage API, Blob |
| 3 | C settings, tests; D `/cloud/` prefix | E settings, sessions API; F limits |
| 4 | D file UI, migration; E settings sync | F observability, backup, load test |
| 5 | E recovery, chat persistence; fixes | Hardening, docs, runbook |

**MVP (sign-in, Assistant, cloud designs):** end of week 3. **Full scope:** about 5 weeks. **OneDrive:** a later phase.

---

## 5. Risks and open questions

| Risk / question | Plan |
|---|---|
| The MCP and agent-chat code may not build for wasm32 without more work. | The C spike comes first. If it's large, ship the MVP without the Assistant and treat C as its own milestone. |
| The tool loop on the UI thread could freeze the window during long model calls. | Only the tool calls run on the UI thread; HTTP is async. Kernel-heavy tools may need the existing compute worker (`compute_worker.rs`). |
| Upstream fit. AGENTS.md requires maintainer approval for platform integrations, and asks contributors to check open PRs and claim work first. | Upstream the generic parts (Assistant on the web, a pluggable `/cloud/` storage provider). Keep the Azure API, Bicep and nginx config in our fork or a deployment repo. Check open PRs before starting C or D. |
| Which LLM: Claude (Anthropic API) or OpenAI (OpenAI API)? | The proxy supports both and the Assistant speaks both protocols. Pick per cost and quality; it can change without code changes. Check each provider's data-retention terms for the organisation. |
| Tenant model: one organisation, or several, or external users? | Assume single tenant with Entra ID. External users would need Entra External ID. |
| Data residency and retention | Choose the region and retention for Blob and LLM logs before go-live. |
| Shared designs or teams | Not in scope. The storage layout leaves room for `teams/<id>/` later. |

---

## 6. Next steps
1. Confirm the open questions in section 5: tenant model, LLM provider (Anthropic or OpenAI), region.
2. Check upstream for open PRs touching the web Assistant or cloud storage.
3. Start the C spike and Workstream A at the same time.
