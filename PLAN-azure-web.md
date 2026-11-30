# SolidCraft Web on Azure: how the product works

SolidCraft's web app runs on Azure as a signed-in, multi-user service. Each user gets:
- the in-app Assistant, connected to our Claude or OpenAI account;
- their own design storage;
- their own settings and session data, wherever they sign in.

OneDrive is planned as a later storage option.

**Out of scope:** the desktop app, users' home or on-prem networks, and live co-editing of one design by several people.

---

## 1. What the web app does today (from the code)

| Area | Today | What changes |
|---|---|---|
| Hosting | `packaging/docker/Dockerfile` builds the wasm site and serves it from nginx on :8080 (`packaging/docker/nginx.conf`). | Same image, with two extra routes (`/api`, `/llm`). |
| Assistant | Compiled out of the web build (`crates/ui-egui/src/agent_chat/mod.rs`). The desktop version runs its loop on threads with blocking HTTP, starts `solidcraft-cli mcp --connect` for tools, and keeps keys in the OS keychain (`agent_chat/api_client.rs`). | Ported to the browser: async `fetch` (as `apps/solidcraft-web/src/tickets.rs` already does), tools called in-process through the MCP `Backend` trait (`crates/mcp/src/backend.rs`), no key in the browser. |
| Designs | Browser private storage (`/opfs/`), local disk via the File System Access API (`/disk/`), downloads (`/downloads/`), routed by path prefix (`apps/solidcraft-web/src/files.rs`, `disk.rs`). | A new `/cloud/` location: the user's own storage, reached through our API. |
| Settings | One JSON value in `localStorage` (`main.rs`, `prefs_key()`), synced across tabs. | The user's server copy is the source of truth; `localStorage` becomes a cache. |
| Session data | Autosave and crash recovery in browser storage; "keep unsaved work" per design (`keep.rs`). Assistant chats only in memory, exportable as Markdown. | Recovery and chats are also kept per user on the server. |
| Users | None. | Entra ID sign-in. Every request carries the user's ID. |

---

## 2. Architecture

```
Browser (SolidCraft wasm)
   │  same-origin HTTPS, session cookie
   ▼
Azure Container App "solidcraft-web"   ── built-in auth (Easy Auth) with Entra ID
   ├─ nginx: static site; /api/* and /llm/* → sidecar on localhost
   └─ user API sidecar (Python/FastAPI)
        user identity from X-MS-CLIENT-PRINCIPAL (Entra object ID)
        /api/me          who is signed in
        /api/files/...   designs
        /api/settings    preferences
        /api/sessions/...recovery, Assistant conversations
        /llm/v1/...      LLM proxy
   │ managed identity                      │ API key from Key Vault, outbound HTTPS
   ▼                                       ▼
Blob Storage (private endpoint)            api.anthropic.com / api.openai.com
  users/<oid>/designs/…
  users/<oid>/settings.json
  users/<oid>/sessions/…
```

**Principles**
- **Same origin only.** The browser talks to its own site. There's no CORS, and neither tokens nor API keys are held in the wasm app.
- **Identity comes from the platform.** Easy Auth signs users in and adds the user's ID to every request. Only the sidecar on localhost receives those headers, so it can trust them.
- **The server owns the data; the browser caches it.** Local storage keeps the app quick and lets it survive a dropped connection. The server copy is what follows the user.
- **Storage sits behind one interface.** The browser always calls `/api/files`; the server chooses the provider (Blob now, OneDrive later).

---

## 3. How it behaves for a user

### Signing in
- Visiting the site without a session goes to the Microsoft sign-in page. The app doesn't load before sign-in.
- After sign-in the app shows the user's name in a user menu, which also has **Sign out**.
- Signing out ends the session and clears that user's cached data from the browser: settings, recovery copies and cloud design copies. On a shared computer, the next user never sees them.
- Access can be restricted to one tenant, or to an assigned group within it.

### The Assistant
- The Assistant panel works in the browser as it does on desktop: the same panel, the same tools, the same approval prompts, and the same undo grouping.
- There's one preconfigured agent pointing at `/llm/v1` on the same site. Users can't see or change the endpoint or the key. The desktop-only options (ACP agents, command-line agents, the keychain) are hidden on the web.
- The model reads and changes the open design through the same tools the desktop uses. They run inside the page, against the user's own open design.
- The server's LLM proxy:
  - adds the Anthropic or OpenAI API key;
  - chooses the provider and the allowed models;
  - streams replies through;
  - enforces per-user quotas on requests, tokens and request size;
  - logs usage per user.
- When a quota is reached, the Assistant shows a clear message instead of failing silently.

### Designs
- **Location:** "My designs" (cloud) is the default place to open and save. The existing browser panel for designs lists the user's cloud designs, with open, rename, move, delete and download.
- **Opening:** the design is fetched into the engine's in-memory files, under a `/cloud/` path.
- **Saving:** the bytes are written back with the version (ETag) the design was opened at.
  - If someone or something changed it since, from another tab or computer, the save is refused. The user sees the engine's existing "changed elsewhere" choice: overwrite or save as a copy.
- **Exports:** STEP, STL and other exports still download to the computer. Saving an export into My designs is optional.
- **Local files:** opening from and saving to the computer's disk stays available where the browser supports it.
- **First sign-in:** if this browser already holds designs in its private storage, the app offers to upload them to My designs.
- **Limits:** each user has a storage quota and a maximum file size. Deleted designs can be restored for a retention period (Blob soft delete and versioning).

### Settings
- At start the app loads the user's settings from the server. Later changes are saved locally at once, as today, and sent to the server shortly after.
- Two tabs or two computers changing settings: the newest change wins, using the existing settings format.
- If the server can't be reached, the cached local settings are used and synced when it's back.

### Session data
- **Unsaved work:** the existing autosave and "keep unsaved work" copies are also kept on the server, on the same timer. After a crash, or on another browser, the user is offered their unsaved work as they are today. The local copy still covers crashes and lost connections.
- **Assistant conversations:**
  - Each conversation is saved to the user's storage, with pictures and attachments subject to size limits. The panel lists past conversations to reopen.
  - A conversation belongs to the design it was about. Reopening it alongside that design gives the model the same context again.
- **Workspace (optional):** which designs were open and where the user left off, so the app can offer "continue where you left off".

### Offline and failures
- Losing the connection never loses work. Edits continue in the browser, autosave keeps a local copy, and syncing resumes when the connection returns.
- Saves to My designs that fail are reported. The design stays marked unsaved until a save succeeds.
- The Assistant needs a connection. When the LLM proxy or the provider is unavailable, it says so in the panel.

---

## 4. Server API

| Endpoint | Purpose |
|---|---|
| `GET /api/me` | Signed-in user: ID, name, email, quota use. |
| `GET /api/files?prefix=` | List designs: path, size, modified time, ETag. |
| `GET /api/files/{path}` | Read a design. Returns its ETag. |
| `PUT /api/files/{path}` | Write a design. `If-Match` required for an existing file; `412` when it changed elsewhere. |
| `POST /api/files/{path}:move` | Rename or move. |
| `DELETE /api/files/{path}` | Delete (soft delete). |
| `GET/PUT /api/settings` | The user's preferences JSON, with a version. |
| `GET/PUT/DELETE /api/sessions/recovery/{id}` | Unsaved-work copies. |
| `GET/PUT/DELETE /api/sessions/chats/{id}`, `GET /api/sessions/chats` | Assistant conversations. |
| `POST /llm/v1/...` | LLM proxy (Anthropic Messages or OpenAI Chat Completions/Responses). |
| `GET /api/export`, `DELETE /api/me` | All of a user's data as an archive, and deleting it all (user data requests). |

Every endpoint is scoped to the signed-in user's own `users/<oid>/` prefix. A path can never reach another user's data: paths are normalised, and `..`, absolute paths and other prefixes are refused.

---

## 5. Security and data handling
- **Network:** only the Container App is public. Blob Storage and Key Vault use private endpoints. The sidecar reaches the internet only for the two LLM API hosts.
- **Secrets:** the Anthropic and OpenAI API keys live in Key Vault, as Container App secrets, and never reach the browser.
- **Input:** design files and API input are treated as hostile (size limits, content-type checks), matching SolidCraft's own rule that input is hostile.
- **Rate limits** per user on `/api` and `/llm`.
- **Audit:** logs per user (who saved, deleted, or used the Assistant, and how many tokens) go to Log Analytics and App Insights.
- **Data:** Blob versioning and soft delete, backups, a chosen region, and per-user export and delete.
- **LLM data:** what's sent to Anthropic or OpenAI is the conversation plus tool results (design structure, pictures of the view). Their data-retention terms for our organisation apply.

---

## 6. Later: OneDrive
- Users can choose OneDrive instead of Azure storage for My designs. The browser doesn't change; the server's `/api/files` calls Microsoft Graph on the user's behalf.
- The default scope, `Files.ReadWrite.AppFolder`, gives SolidCraft its own folder only. Opening designs from anywhere in OneDrive would need a wider scope and a security review.
- Graph's eTags map to the same `412` conflict handling, so saves behave the same.
- Settings and session data stay in Azure storage; only designs move to OneDrive.

---

## 7. Open questions
- **Users:** a single Entra tenant, several tenants, or external users? External users would need Entra External ID.
- **LLM:** Claude, OpenAI, or both? If both, can users choose, and which models?
- **Quotas:** per-user storage and token quotas, and what happens when they're reached.
- **Data:** region, retention for deleted designs, and retention for chats and LLM logs.
- **Sharing:** should users ever share designs with each other? The storage layout leaves room for `teams/<id>/`, but it isn't designed here.
- **Upstream:** the repo's AGENTS.md requires maintainer approval for platform integrations. The generic parts (Assistant in the web build, a pluggable `/cloud/` storage location) could be offered upstream. The Azure API, nginx config and infrastructure would stay in our fork.
