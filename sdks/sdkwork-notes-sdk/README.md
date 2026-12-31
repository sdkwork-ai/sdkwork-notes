# sdkwork-notes-sdk

SDKWork Notes Open API SDK family metadata skeleton.

This directory declares the public/domain integration SDK family generated from `../../apis/open-api/notes/notes-open-api.openapi.json`.

Status:

- Authority: `sdkwork-notes-open-api`
- SDK family: `sdkwork-notes-sdk`
- API prefix: `/notes/v3/api`
- Standard profile: `sdkwork-v3`
- Generated output: not created in this phase

Dependency boundary:

- This Open API SDK uses API key context only.
- It does not depend on appbase login/session SDKs.
- It does not copy Drive API operations or expose Drive storage/provider internals.

<!-- sdkwork:sdk-docs:start -->
<!-- sdkwork-docs:hash=1f878d06b1cc53a6474e5479955051f191aa4c9131bcea2af7a3cd407a1c2ec3 template=1 -->
## SDK Capability Reference (Generated)

> Generated from `sdk-manifest.json`, `specs/component.spec.json`, and the family OpenAPI contract by `sdkwork-specs/tools/sync-sdk-docs.mjs`. Do not edit this block by hand; run the sync command after regenerating the SDK.

### Contract

| Fact | Value |
| --- | --- |
| Title | SDKWork Notes Open API SDK |
| SDK family | `sdkwork-notes-sdk` |
| SDK owner | `sdkwork-notes` |
| API authority | `sdkwork-notes-open-api` |
| Surface | `open-api` |
| API prefix | `/notes/v3/api` |
| Protocol | `http-openapi` |
| Auth | api-key |
| Primary client | `SdkworkNotesOpenClient` |
| License | `AGPL-3.0-or-later` |

### Resource Operations

| Resource | Action | HTTP | Auth | Call path | Summary |
| --- | --- | --- | --- | --- | --- |
| `notes.workspaces` | `list` | `GET /notes/v3/api/workspaces` | api-key | `notes.workspaces.list` | List workspaces available to the API key context. |
| `notes.pages` | `list` | `GET /notes/v3/api/pages` | api-key | `notes.pages.list` | List pages available to the API key context. |
| `notes.pages` | `create` | `POST /notes/v3/api/pages` | api-key | `notes.pages.create` | Create a Drive-backed page through Open API. |
| `notes.pages` | `retrieve` | `GET /notes/v3/api/pages/{pageId}` | api-key | `notes.pages.retrieve` | Retrieve page metadata through Open API. |
| `notes.pages` | `update` | `PATCH /notes/v3/api/pages/{pageId}` | api-key | `notes.pages.update` | Update page metadata through Open API. |
| `notes.pages.content` | `retrieve` | `GET /notes/v3/api/pages/{pageId}/content` | api-key | `notes.pages.content.retrieve` | Retrieve Drive-backed page content through the Notes Open API facade. |
| `notes.pages.content` | `update` | `PUT /notes/v3/api/pages/{pageId}/content` | api-key | `notes.pages.content.update` | Update Drive-backed page content through Open API. |
| `notes.pages.versions` | `list` | `GET /notes/v3/api/pages/{pageId}/versions` | api-key | `notes.pages.versions.list` | List Drive node versions for a Notes page. |
| `notes.search` | `list` | `GET /notes/v3/api/search` | api-key | `notes.search.list` | Search page projections through Open API. |
| `notes.exports` | `create` | `POST /notes/v3/api/exports` | api-key | `notes.exports.create` | Create an export job for pages, collections, or a workspace. |
| `notes.exports` | `retrieve` | `GET /notes/v3/api/exports/{exportId}` | api-key | `notes.exports.retrieve` | Retrieve export job status. |
| `notes.pages.versions` | `restore` | `POST /notes/v3/api/pages/{pageId}/versions/{driveVersionId}/restore` | api-key | `notes.pages.versions.restore` | Restore a Drive-owned page content version through Open API. |

### Language Packages

| Language | Package | Install | Workspace | Status |
| --- | --- | --- | --- | --- |
| TypeScript | `@sdkwork/notes-sdk` | `npm install @sdkwork/notes-sdk` | `sdkwork-notes-sdk-typescript` | materialized |
| Python | `sdkwork-notes-sdk` | `pip install sdkwork-notes-sdk` | `sdkwork-notes-sdk-python` | declared |
| Go | `github.com/sdkwork/sdkwork-notes-sdk` | `go get github.com/sdkwork/sdkwork-notes-sdk` | `sdkwork-notes-sdk-go` | declared |
| Java | `com.sdkwork:sdkwork-notes-sdk` | `mvn dependency:get -Dartifact=com.sdkwork:sdkwork-notes-sdk:LATEST` | `sdkwork-notes-sdk-java` | declared |
| Rust | `sdkwork-notes-sdk` | `cargo add sdkwork-notes-sdk` | `sdkwork-notes-sdk-rust` | materialized |

### Dependency SDKs

No dependency SDKs declared (`sdkDependencies: []`).

### Agent And Machine Entrypoints

- [AGENTS.md](AGENTS.md) — agent integration guide
- [sdk-capabilities.json](sdk-capabilities.json) — machine-readable capability index
- [notes-sdk-integration/SKILL.md](skills/notes-sdk-integration/SKILL.md) — integration skill (declared in [skills/README.md](skills/README.md))
- Generated language READMEs: `sdkwork-notes-sdk-typescript/generated/server-openapi/README.md`, `sdkwork-notes-sdk-rust/generated/server-openapi/README.md`

### Regenerate And Verify

Run from the repository root:

```bash
node ../sdkwork-specs/tools/sync-sdk-docs.mjs --repo .
node ../sdkwork-specs/tools/check-sdk-docs-standard.mjs --repo .
```

### License

`AGPL-3.0-or-later` — see repository [LICENSE](../../LICENSE).
<!-- sdkwork:sdk-docs:end -->
