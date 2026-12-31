# sdkwork-notes-app-sdk

SDKWork Notes App API SDK family metadata skeleton.

This directory declares the owner-authored SDK family contract for the app/client surface generated from `../../apis/app-api/notes/notes-app-api.openapi.json`.

Status:

- Authority: `sdkwork-notes-app-api`
- SDK family: `sdkwork-notes-app-sdk`
- API prefix: `/app/v3/api`
- Standard profile: `sdkwork-v3`
- Generated output: not created in this phase

Dependencies:

- `sdkwork-iam-app-sdk` for appbase IAM/session capabilities.
- `sdkwork-drive-app-sdk` for Drive-backed content, folders, assets, uploader, and version facades.

Rules:

- Notes does not copy Drive OpenAPI operations into this SDK family.
- Generated Drive transports are dependency-owned and must not be imported or forked by Notes generated output.
- Frontend services should receive Notes and Drive SDK clients through injected ports rather than raw HTTP.

<!-- sdkwork:sdk-docs:start -->
<!-- sdkwork-docs:hash=45af23a2ab4be06091dc3beea6379c6f2cb347bd275e8b8d5ea9854010a30696 template=1 -->
## SDK Capability Reference (Generated)

> Generated from `sdk-manifest.json`, `specs/component.spec.json`, and the family OpenAPI contract by `sdkwork-specs/tools/sync-sdk-docs.mjs`. Do not edit this block by hand; run the sync command after regenerating the SDK.

### Contract

| Fact | Value |
| --- | --- |
| Title | SDKWork Notes App API SDK |
| SDK family | `sdkwork-notes-app-sdk` |
| SDK owner | `sdkwork-notes` |
| API authority | `sdkwork-notes-app-api` |
| Surface | `app-api` |
| API prefix | `/app/v3/api` |
| Protocol | `http-openapi` |
| Auth | dual-token |
| Primary client | `SdkworkNotesAppClient` |
| License | `AGPL-3.0-or-later` |

### Resource Operations

| Resource | Action | HTTP | Auth | Call path | Summary |
| --- | --- | --- | --- | --- | --- |
| `notes.workspaces` | `list` | `GET /app/v3/api/notes/workspaces` | dual-token | `notes.workspaces.list` | List Notes workspaces visible to the current app principal. |
| `notes.workspaces` | `create` | `POST /app/v3/api/notes/workspaces` | dual-token | `notes.workspaces.create` | Create a Notes workspace and bind it to a Drive Notes space or compatible app-upload space. |
| `notes.workspaces.bootstrap` | `retrieve` | `GET /app/v3/api/notes/workspaces/{workspaceId}/bootstrap` | dual-token | `notes.workspaces.bootstrap.retrieve` | Retrieve workspace bootstrap metadata for editor startup. |
| `notes.pages` | `list` | `GET /app/v3/api/notes/workspaces/{workspaceId}/pages` | dual-token | `notes.pages.list` | List pages in a workspace. |
| `notes.pages` | `create` | `POST /app/v3/api/notes/workspaces/{workspaceId}/pages` | dual-token | `notes.pages.create` | Create a Drive-backed Notes page. |
| `notes.pages` | `retrieve` | `GET /app/v3/api/notes/pages/{pageId}` | dual-token | `notes.pages.retrieve` | Retrieve Notes page metadata and Drive binding references. |
| `notes.pages` | `update` | `PATCH /app/v3/api/notes/pages/{pageId}` | dual-token | `notes.pages.update` | Update mutable Notes page metadata. |
| `notes.pages` | `remoteApply` | `POST /app/v3/api/notes/pages/{pageId}/remote_apply` | dual-token | `notes.pages.remoteApply` | Apply a queued sync mutation to a Notes page. |
| `notes.pages.content` | `retrieve` | `GET /app/v3/api/notes/pages/{pageId}/content` | dual-token | `notes.pages.content.retrieve` | Retrieve Drive-backed page content through the Notes facade. |
| `notes.pages.content` | `update` | `PUT /app/v3/api/notes/pages/{pageId}/content` | dual-token | `notes.pages.content.update` | Update Drive-backed page content and refresh Notes current version pointers. |
| `notes.pages.versions` | `list` | `GET /app/v3/api/notes/pages/{pageId}/versions` | dual-token | `notes.pages.versions.list` | List Drive node versions for a Notes page through the Notes business facade. |
| `notes.search` | `list` | `GET /app/v3/api/notes/search` | dual-token | `notes.search.list` | Search Notes page projections while preserving Drive version provenance. |
| `notes.aiJobs` | `create` | `POST /app/v3/api/notes/ai_jobs` | dual-token | `notes.aiJobs.create` | Create an auditable AI job for selected pages, collections, or workspace context. |
| `notes.pages.aiSuggestions` | `list` | `GET /app/v3/api/notes/pages/{pageId}/ai_suggestions` | dual-token | `notes.pages.aiSuggestions.list` | List reviewable AI suggestions for a Notes page. |
| `notes.aiSuggestions` | `accept` | `POST /app/v3/api/notes/ai_suggestions/{aiSuggestionId}/accept` | dual-token | `notes.aiSuggestions.accept` | Accept a reviewable AI suggestion for a Notes page. |
| `notes.aiSuggestions` | `reject` | `POST /app/v3/api/notes/ai_suggestions/{aiSuggestionId}/reject` | dual-token | `notes.aiSuggestions.reject` | Reject a reviewable AI suggestion for a Notes page. |
| `notes.aiSuggestions` | `apply` | `POST /app/v3/api/notes/ai_suggestions/{aiSuggestionId}/apply` | dual-token | `notes.aiSuggestions.apply` | Apply an accepted AI suggestion to Drive-backed page content. |
| `notes.aiSuggestions.feedback` | `create` | `POST /app/v3/api/notes/ai_suggestions/{aiSuggestionId}/feedback` | dual-token | `notes.aiSuggestions.feedback.create` | Record user feedback for an AI suggestion quality loop. |
| `notes.pages.versions` | `restore` | `POST /app/v3/api/notes/pages/{pageId}/versions/{driveVersionId}/restore` | dual-token | `notes.pages.versions.restore` | Restore a Drive-owned page content version through the Notes business facade. |

### Language Packages

| Language | Package | Install | Workspace | Status |
| --- | --- | --- | --- | --- |
| TypeScript | `@sdkwork/notes-app-sdk` | `npm install @sdkwork/notes-app-sdk` | `sdkwork-notes-app-sdk-typescript` | materialized |
| Python | `sdkwork-notes-app-sdk` | `pip install sdkwork-notes-app-sdk` | `sdkwork-notes-app-sdk-python` | declared |
| Go | `github.com/sdkwork/sdkwork-notes-app-sdk` | `go get github.com/sdkwork/sdkwork-notes-app-sdk` | `sdkwork-notes-app-sdk-go` | declared |
| Java | `com.sdkwork:sdkwork-notes-app-sdk` | `mvn dependency:get -Dartifact=com.sdkwork:sdkwork-notes-app-sdk:LATEST` | `sdkwork-notes-app-sdk-java` | declared |
| Rust | `sdkwork-notes-app-sdk` | `cargo add sdkwork-notes-app-sdk` | `sdkwork-notes-app-sdk-rust` | materialized |

### Dependency SDKs

| Dependency workspace | Role | API authority | API prefix | Packages |
| --- | --- | --- | --- | --- |
| `sdkwork-iam-app-sdk` | appbase-app-capability | `sdkwork-iam-app-api` | `/app/v3/api` | go: github.com/sdkwork/sdkwork-iam-app-sdk; java: com.sdkwork:sdkwork-iam-app-sdk; python: sdkwork-iam-app-sdk; rust: sdkwork-iam-app-sdk; typescript: @sdkwo... |
| `sdkwork-drive-app-sdk` | drive-app-file-capability | `sdkwork-drive.app` | `/app/v3/api` | go: github.com/sdkwork/sdkwork-drive-app-sdk; java: com.sdkwork:sdkwork-drive-app-sdk; python: sdkwork-drive-app-sdk; rust: sdkwork-drive-app-sdk; typescript... |

### Agent And Machine Entrypoints

- [AGENTS.md](AGENTS.md) — agent integration guide
- [sdk-capabilities.json](sdk-capabilities.json) — machine-readable capability index
- [notes-app-sdk-integration/SKILL.md](skills/notes-app-sdk-integration/SKILL.md) — integration skill (declared in [skills/README.md](skills/README.md))
- Generated language READMEs: `sdkwork-notes-app-sdk-typescript/generated/server-openapi/README.md`, `sdkwork-notes-app-sdk-rust/generated/server-openapi/README.md`

### Regenerate And Verify

Run from the repository root:

```bash
node ../sdkwork-specs/tools/sync-sdk-docs.mjs --repo .
node ../sdkwork-specs/tools/check-sdk-docs-standard.mjs --repo .
```

### License

`AGPL-3.0-or-later` — see repository [LICENSE](../../LICENSE).
<!-- sdkwork:sdk-docs:end -->
