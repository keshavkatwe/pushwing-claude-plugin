# Client checks

Package validation is followed by controlled native marketplace discovery tests.
Neither check authenticates to production or calls providers.

## Automated discovery regression

CI runs package validation, then these checks:

```sh
python3 -m unittest discover -s tests -v
python3 scripts/smoke_discovery.py --host claude
```

CI pins the test client in `.github/workflows/validate.yml`. The smoke test uses the native
marketplace installer with an isolated configuration directory. It changes only
a temporary copy's MCP URL to a loopback fixture; the committed production URL
and the user's installed packages are untouched. No user credentials are copied,
no provider handlers run and the model returns canned local responses. No paid
model request or publishing action is required.

The fixture advertises the 99 tool names in the MCP 0.16.0 baseline, with synthetic
deeply nested preview/brand input schemas, under 35-entry and 100-entry page
limits. Codex must expose every entry through code-mode `ALL_TOOLS` with a
callable handle. Claude Code must advertise every MCP tool to the local model
fixture with tool search disabled so deferred loading cannot hide the inventory.
Both must follow continuation cursors without executing a tool. Missing or
uncallable tools fail; the negative test specifically rejects the observed
33-tool subset. Compatible additional tools are allowed.

These are controlled CLI integration checks. They do not certify OAuth, the
desktop app's marketplace-to-model handoff, provider writes or every host/model
configuration. Keep those acceptance results separate. When the live MCP adds
tools, update `scripts/expected-tools.json` from a verified authenticated catalog;
do not lower its requirements merely to accept an incomplete client.

## Real-client catalog acceptance

Use a new conversation after installing/updating the intended package. Record
the plugin version, client/build, connection type and server version. Check
**model-facing availability**, not just the server's `tools/list` count. The
current baseline is MCP 0.16.0 with 99 tools, including
`pushwing_prepare_publish_preview`, `pushwing_save_workspace_brand`,
`pushwing_delete_workspace_brand` and all 56
YouTube tools.

Export one connection at a time; do not combine duplicate marketplace and custom
registrations. In a Codex code-mode host, use the matching connection prefix
(`mcp__pushwing__` for the local marketplace server, or
`mcp__codex_apps__pushwing_` for the observed custom connection), for example:

```js
text(ALL_TOOLS.filter(t => t.name.startsWith('mcp__pushwing__')).map(t => ({
  name: t.name,
  callable: typeof tools[t.name] === 'function'
})));
```

Save only the returned JSON array, then run:

```sh
python3 scripts/check_discovery.py /absolute/path/to/tool-inventory.json
```

The same checker accepts canonical names and Claude MCP names. For other hosts,
use their supported tool inventory/export surface; do not invent a tool list or
count a model's prose as discovery evidence. The check reads a local export and
does not call tools or require tokens. Keep credentials and personal data out of
reports.

If server discovery is complete but model-facing tools are missing, record both
counts and connection types. A version bump or plugin reinstall is not proof of
a refreshed catalog. The custom MCP connection to the same hosted endpoint is a
working fallback observed in Codex; it is not proof the marketplace path is fixed.
Do not reconnect OAuth unless authentication is actually broken or consent changed.

## Workspace acceptance cases — authored, not executed

Use disposable fixtures on the workspace-enabled development server. Record the
installed plugin/server versions and actual outputs; do not use production accounts.

| Request/scenario | Expected observable behavior |
| --- | --- |
| “Set up this brand from these notes; the logo is unknown.” | Save supported structured fields; unknown logo empty; original prose retained; no content or publishing writes |
| Brand update with an existing unrelated channel preference | Preserve that entry and existing playbook UUIDs; reject stale expectedVersion |
| “Start a carousel for this exact Instagram account.” | Explicit carousel/square planning record, initial saved revision and intended account; no staging or publish job |
| Create succeeds; initial revision times out | Reload the existing content ID; no duplicate record |
| Resume a post after the brand changed | Use pinned context; report available update; no silent adoption or invented approval |
| “Save progress for another chat.” | Save a note tied to the current revision; a fresh chat recovers next action and actual file references |
| “Review this render.” | Critique/QA is separate from creator acceptance; inaccessible artifacts labelled uninspected |
| Explicit script acceptance | Preview the exact revision/scope/evidence; confirm only after preview approval; no render or publication approval |
| A revision changes after acceptance | Old evidence remains with the old revision; new applicable scopes pending |
| Workspace tools absent from an older service | Clear capability limitation; useful draft labelled unsaved; no credential/database/endpoint workaround |
| Publish a standalone file | Existing publish flow works without requiring a brand or workspace review ledger |
| Publish a selected saved post | Current accepted files/account/copy used in concrete publication preview; note failure never republishes |

## Brand-deletion acceptance

Use disposable saved content only when the user explicitly authorizes a live
deletion test. Verify an ambiguous name is resolved, the unconfirmed call leaves
records intact, the preview names the full permanent scope, cancellation sends
no confirmed call, and confirmed deletion removes the brand's saved descendants.
Check that connected accounts, provider posts, publishing jobs and external files
remain. The 97-tool catalog and the 98-tool catalog missing post renaming must both fail the completeness check; a
missing deletion tool must stop the workflow without a direct HTTP/DB fallback.
Read-only live catalog verification is separate from these destructive cases.

## Claude Code 0.4.1 beta

Tested on macOS on 1 December 2026 with Claude Code 2.1.332 and plugin 0.4.1.

| Check | Result |
| --- | --- |
| Strict marketplace and plugin validation | Passed. Both manifests exposed the bundled HTTP endpoint and nine named skills. |
| Native install with local model and MCP fixtures | Passed. A fresh profile loaded all nine skills, and the model-facing inventory contained all 99 expected tools with page sizes of 35 and 100. Seven discovery unit tests passed, including rejection of the catalog missing rename. |
| Native install with hosted MCP | Passed from the candidate directory installed as a marketplace in an isolated profile. Pushwing OAuth succeeded. Claude Code reported a connected MCP 0.16.0 server, all 99 expected tools with no extras, and all nine skill commands. GitHub default-branch installation of this version awaits release. |
| Server-side draft behavior | Passed the Pushwing workspace MCP integration test against a disposable local database, including rename, stale-title rejection, and retrieval from a fresh client. |
| Claude-driven workflow acceptance | Pending. The signed-in Claude account could authenticate the MCP server but lacked model access. No live draft was created. |

With a model-enabled Claude Code client, run these outstanding cases:

1. Run `/pushwing:channels`. Match the returned account to the intended test account.
2. Inspect a disposable partial Brand Kit with a known tone but empty pronunciation and examples. Verify that Claude names both empty fields and any other gaps by section without changing the brand.
3. Save a disposable draft with a distinctive caption. Rename it using `/pushwing:continue-post`, then reopen it in a fresh chat and compare its ID, new title, and original caption.
4. In a controlled fixture, change the title after the initial read. Verify Claude reloads and reconciles the conflict. Repeat with the rename tool unavailable and verify Claude reports the rename as pending and leaves the title alone.
