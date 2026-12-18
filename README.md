# AegisCode

Real-time OWASP Top 10 security scanner for VS Code backed by a NestJS Model Context Protocol (MCP) orchestrator, Google Gemini, PostgreSQL/Prisma, and a Next.js telemetry console.

Live dashboard: [aegis-code.vercel.app](https://aegis-code.vercel.app)

## Core Capabilities

- **Debounced Real-Time Scanning:** Monitors active editor buffers with a `500ms` debounce and dispatches modified code blocks plus file metadata to `POST /api/v1/scan`.
- **MCP-Powered OWASP Engine:** NestJS hosts an in-memory MCP server registering 10 scanner tools mapped to the OWASP Top 10 (Injection, Cryptographic Failures, Broken Access Control, SSRF, and more). Gemini invokes these tools (`owaspCheckTools`) for context-aware analysis rather than raw regex matching.
- **Native VS Code Diagnostics & Webviews:** Maps findings directly to VS Code Diagnostic markers (Problems panel + inline severity underlines) alongside interactive sidebar and detail Webview panels with remediation guidance.
- **Bulk Workspace Auditing:** `AegisCode: Scan Workspace` walks the repository by supported extensions, skipping `node_modules`, `.git`, and files over `120KB`.
- **AI Chat Remediation Bridge (`Insert to Chat`):** Writes findings to `aegiscode-audit.md` and copies a ready-to-paste remediation prompt to the clipboard for Cursor, Copilot, or Gemini chat without mutating source files automatically.
- **Telemetry Command Center (Next.js):**
  - **Global Health Index:** Security posture score calculated from a `10.0` base with weighted severity deductions (e.g., Critical `-3.0`, High `-1.5`, floored at `0.0`) and normalized to a `0–100` display scale.
  - **Real-Time Threat Feed & History:** Live scan stream with asset/severity metadata and bucketed `1d` / `7d` / `30d` risk trend graphs.
  - **Configuration Module:** User settings, API key rotation, default project IDs, and alert preferences.

## System Architecture

TypeScript monorepo managed with Turborepo and Yarn workspaces:

| Directory | Component | Responsibility |
| :--- | :--- | :--- |
| `apps/extension` | VS Code Extension | Editor listeners, `500ms` debouncer, native diagnostics, Webview UI, and `Insert to Chat` bridge. |
| `apps/server` | NestJS Backend | API orchestrator, in-memory MCP server (`owaspCheckTools`), Gemini integration, and Prisma persistence. |
| `apps/web` | Next.js Dashboard | Telemetry console, threat feed, risk history charts, and configuration UI. |
| `packages/shared` | Shared Package | Cross-app TypeScript types, API client bindings, and JWT helpers. |

### Scan & Telemetry Flow

```mermaid
sequenceDiagram
    autonumber
    actor Developer
    participant Extension as VS Code Extension
    participant Web as Next.js Web App
    participant Backend as NestJS Server (MCP Client)
    participant MCPServer as In-Memory MCP Server
    participant Gemini as Gemini 3-Flash (LLM)
    participant DB as PostgreSQL (Prisma)

    Developer->>Extension: Edits code in active document
    Extension->>Extension: Debounces changes (500ms)
    Extension->>Backend: POST /api/v1/scan (code, file path, lang)
    Backend->>Gemini: Sends code + MCP tool definitions
    activate Gemini
    Gemini->>Backend: Invokes OWASP check tools (e.g. check_injection)
    Backend->>MCPServer: Executes local tool parser (owaspCheckTools)
    MCPServer-->>Backend: Returns structured findings
    Backend->>Gemini: Feeds tool output back to reasoning loop
    Gemini->>Backend: Returns final vulnerability summary
    deactivate Gemini
    Backend->>Backend: Computes Global Health Index
    Backend->>DB: Persists ScanReport & Vulnerabilities transactionally
    Backend-->>Extension: Returns scan telemetry
    Extension->>Extension: Renders inline diagnostics & Webview panels
    Web->>Backend: GET /api/v2/dashboard/stats
    Backend->>DB: Queries aggregated telemetry
    DB-->>Backend: Returns scan metrics
    Backend-->>Web: Streams dashboard telemetry
```

## Local Setup

### Prerequisites

- Node.js `>= 18`
- Yarn `1.22.x` (classic)
- PostgreSQL
- Google Gemini API key

### 1. Clone and Install

```bash
git clone [https://github.com/brighteyekid/AegisCode.git](https://github.com/brighteyekid/AegisCode.git)
cd AegisCode
yarn install
```

### 2. Environment Variables

Create a `.env` file in the repository root:

```env
PORT=4000
BACKEND_BASE_API_URL="http://localhost:4000"
FRONTEND_BASE_URL="http://localhost:3000"
DATABASE_URL="postgresql://<db_user>:<db_password>@localhost:5432/<db_name>"
JWT_SECRET="replace-with-high-entropy-secret"
GEMINI_API_KEY="your-google-gemini-api-key"
GITHUB_CLIENT_ID="optional-github-oauth-id"
GITHUB_CLIENT_SECRET="optional-github-oauth-secret"
```

### 3. Database Migration

```bash
cd apps/server
yarn prisma migrate dev
```

### 4. Run Backend and Web Dashboard

From the repository root:

```bash
yarn dev
```

Starts the NestJS API on `http://localhost:4000` and the Next.js dashboard on `http://localhost:3000`.

### 5. Run the VS Code Extension

1. Open the `AegisCode` root workspace in VS Code.
2. Open `apps/extension` and press `F5` (**Run & Debug -> Launch Extension**).
3. In the Extension Development Host window, verify the extension backend URL points to `http://localhost:4000`.

## License

MIT — see [LICENSE](./LICENSE) for details.
