# sdkwork-notes-backend-sdk

SDKWork Notes Backend API SDK family metadata skeleton.

This directory declares the backend-admin SDK family generated from `../../apis/backend-api/notes/notes-backend-api.openapi.json`.

Status:

- Authority: `sdkwork-notes-backend-api`
- SDK family: `sdkwork-notes-backend-sdk`
- API prefix: `/backend/v3/api`
- Standard profile: `sdkwork-v3`
- Generated output: not created in this phase

Dependencies:

- `sdkwork-iam-backend-sdk` for backend-admin context and appbase management capabilities.
- `sdkwork-drive-backend-sdk` for Drive file governance, diagnostics, version retention, quota, provider, and repair capabilities.

Rules:

- Notes backend APIs may diagnose or repair Notes metadata bindings, but Drive storage/provider/version lifecycle remains Drive-owned.
- Notes backend SDK generation must not copy Drive backend operations into Notes generated transports.

<!-- sdkwork:sdk-docs:start -->
<!-- sdkwork-docs:hash=e825354bd6a5a4f53898781b0842542302e84c361d734ed3f4288213aa5baa14 template=1 -->
## SDK Capability Reference (Generated)

> Generated from `sdk-manifest.json`, `specs/component.spec.json`, and the family OpenAPI contract by `sdkwork-specs/tools/sync-sdk-docs.mjs`. Do not edit this block by hand; run the sync command after regenerating the SDK.

### Contract

| Fact | Value |
| --- | --- |
| Title | SDKWork Notes Backend API SDK |
| SDK family | `sdkwork-notes-backend-sdk` |
| SDK owner | `sdkwork-notes` |
| API authority | `sdkwork-notes-backend-api` |
| Surface | `backend-api` |
| API prefix | `/backend/v3/api` |
| Protocol | `http-openapi` |
| Auth | dual-token |
| Primary client | `SdkworkNotesBackendClient` |
| License | `AGPL-3.0-or-later` |

### Resource Operations

| Resource | Action | HTTP | Auth | Call path | Summary |
| --- | --- | --- | --- | --- | --- |
| `notes.workspaces.admin` | `list` | `GET /backend/v3/api/notes/workspaces` | dual-token | `notes.workspaces.admin.list` | List Notes workspaces for backend-admin governance. |
| `notes.workspaces.admin` | `retrieve` | `GET /backend/v3/api/notes/workspaces/{workspaceId}` | dual-token | `notes.workspaces.admin.retrieve` | Retrieve backend-admin workspace diagnostics. |
| `notes.workspaces.admin` | `update` | `PATCH /backend/v3/api/notes/workspaces/{workspaceId}` | dual-token | `notes.workspaces.admin.update` | Update backend-admin workspace governance fields. |
| `notes.workspaces.projection` | `rebuild` | `POST /backend/v3/api/notes/workspaces/{workspaceId}/projection_rebuild` | dual-token | `notes.workspaces.projection.rebuild` | Queue a projection rebuild for a Notes workspace. |
| `notes.indexJobs` | `list` | `GET /backend/v3/api/notes/index_jobs` | dual-token | `notes.indexJobs.list` | List Notes index and projection jobs. |
| `notes.indexJobs` | `create` | `POST /backend/v3/api/notes/index_jobs` | dual-token | `notes.indexJobs.create` | Create an index or projection job. |
| `notes.indexJobs` | `retrieve` | `GET /backend/v3/api/notes/index_jobs/{indexJobId}` | dual-token | `notes.indexJobs.retrieve` | Retrieve an index or projection job. |
| `notes.aiJobs.admin` | `list` | `GET /backend/v3/api/notes/ai_jobs` | dual-token | `notes.aiJobs.admin.list` | List AI jobs for backend-admin review. |
| `notes.aiJobs.admin` | `retrieve` | `GET /backend/v3/api/notes/ai_jobs/{aiJobId}` | dual-token | `notes.aiJobs.admin.retrieve` | Retrieve backend-admin AI job details. |
| `notes.aiJobs` | `cancel` | `POST /backend/v3/api/notes/ai_jobs/{aiJobId}/cancel` | dual-token | `notes.aiJobs.cancel` | Cancel a running AI job through backend-admin controls. |
| `notes.diagnostics.driveOrphans` | `list` | `GET /backend/v3/api/notes/diagnostics/drive_orphans` | dual-token | `notes.diagnostics.driveOrphans.list` | List Notes metadata records with missing or inconsistent Drive bindings. |
| `notes.diagnostics.driveOrphans` | `create` | `POST /backend/v3/api/notes/diagnostics/drive_orphans` | dual-token | `notes.diagnostics.driveOrphans.create` | Queue repair for Notes metadata records with inconsistent Drive bindings. |
| `notes.aiJobs` | `claim` | `POST /backend/v3/api/notes/ai_jobs/{aiJobId}/claim` | dual-token | `notes.aiJobs.claim` | Claim a queued AI job for backend worker execution. |
| `notes.aiJobs` | `complete` | `POST /backend/v3/api/notes/ai_jobs/{aiJobId}/complete` | dual-token | `notes.aiJobs.complete` | Complete a running AI job and persist reviewable suggestions. |
| `notes.aiSuggestions` | `accept` | `POST /backend/v3/api/notes/ai_suggestions/{aiSuggestionId}/accept` | dual-token | `notes.aiSuggestions.accept` | Accept an AI suggestion through backend-admin controls. |
| `notes.aiSuggestions` | `reject` | `POST /backend/v3/api/notes/ai_suggestions/{aiSuggestionId}/reject` | dual-token | `notes.aiSuggestions.reject` | Reject an AI suggestion through backend-admin controls. |
| `notes.aiSuggestions` | `apply` | `POST /backend/v3/api/notes/ai_suggestions/{aiSuggestionId}/apply` | dual-token | `notes.aiSuggestions.apply` | Apply an accepted AI suggestion through backend-admin controls. |
| `notes.aiSuggestions.feedback` | `list` | `GET /backend/v3/api/notes/ai_suggestions/{aiSuggestionId}/feedback` | dual-token | `notes.aiSuggestions.feedback.list` | List AI suggestion feedback for backend-admin quality review. |

### Language Packages

| Language | Package | Install | Workspace | Status |
| --- | --- | --- | --- | --- |
| TypeScript | `@sdkwork/notes-backend-sdk` | `npm install @sdkwork/notes-backend-sdk` | `sdkwork-notes-backend-sdk-typescript` | materialized |
| Python | `sdkwork-notes-backend-sdk` | `pip install sdkwork-notes-backend-sdk` | `sdkwork-notes-backend-sdk-python` | declared |
| Go | `github.com/sdkwork/sdkwork-notes-backend-sdk` | `go get github.com/sdkwork/sdkwork-notes-backend-sdk` | `sdkwork-notes-backend-sdk-go` | declared |
| Java | `com.sdkwork:sdkwork-notes-backend-sdk` | `mvn dependency:get -Dartifact=com.sdkwork:sdkwork-notes-backend-sdk:LATEST` | `sdkwork-notes-backend-sdk-java` | declared |
| Rust | `sdkwork-notes-backend-sdk` | `cargo add sdkwork-notes-backend-sdk` | `sdkwork-notes-backend-sdk-rust` | materialized |

### Dependency SDKs

| Dependency workspace | Role | API authority | API prefix | Packages |
| --- | --- | --- | --- | --- |
| `sdkwork-iam-backend-sdk` | appbase-backend-management-capability | `sdkwork-iam-backend-api` | `/backend/v3/api` | go: github.com/sdkwork/sdkwork-iam-backend-sdk; java: com.sdkwork:sdkwork-iam-backend-sdk; python: sdkwork-iam-backend-sdk; rust: sdkwork-iam-backend-sdk; ty... |
| `sdkwork-drive-backend-sdk` | drive-backend-file-governance-capability | `sdkwork-drive.backend` | `/backend/v3/api` | go: github.com/sdkwork/sdkwork-drive-backend-sdk; java: com.sdkwork:sdkwork-drive-backend-sdk; python: sdkwork-drive-backend-sdk; rust: sdkwork-drive-backend... |

### Agent And Machine Entrypoints

- [AGENTS.md](AGENTS.md) — agent integration guide
- [sdk-capabilities.json](sdk-capabilities.json) — machine-readable capability index
- [notes-backend-sdk-integration/SKILL.md](skills/notes-backend-sdk-integration/SKILL.md) — integration skill (declared in [skills/README.md](skills/README.md))
- Generated language READMEs: `sdkwork-notes-backend-sdk-typescript/generated/server-openapi/README.md`, `sdkwork-notes-backend-sdk-rust/generated/server-openapi/README.md`

### Regenerate And Verify

Run from the repository root:

```bash
node ../sdkwork-specs/tools/sync-sdk-docs.mjs --repo .
node ../sdkwork-specs/tools/check-sdk-docs-standard.mjs --repo .
```

### License

`AGPL-3.0-or-later` — see repository [LICENSE](../../LICENSE).
<!-- sdkwork:sdk-docs:end -->
