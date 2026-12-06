# Release checklist

Work on a feature branch from `main` and open a pull request. `main` requires
passing `validate` CI, an up-to-date branch and resolved conversations, including
for administrators. Squash-merge the PR after review. No build step is needed.

- Run `claude plugin validate . --strict`.
- Install from the marketplace and verify all nine skills load.
- Authenticate through Claude; verify setup with no accounts, one account, multiple accounts, expired consent, and exhausted limits.
- Verify status and reporting are read-only and unsupported metrics are unavailable rather than zero.
- Test requested private YouTube uploads only with selected test media and an explicitly authorized test account.
- Verify public/unlisted YouTube and all Instagram previews require approval before execution.
- Verify schedules show exact date, time, timezone, and asset expiry checks.
- Verify unknown upload outcomes are inspected before retrying.
- Test each intended Claude surface; record results before claiming support.
## Official directory submission (separate from the GitHub beta)

- Confirm privacy, retention, minors, and contact answers with the service owner before submitting.
- Submit the hosted MCP server separately as an MCP connector if it has not already been submitted.
- In https://claude.ai/directory/manage select Submit new > Plugin bundle; use keshavkatwe/pushwing-claude-plugin, root path, and main branch.
- Validate in the portal, address findings, and submit for review.
- Keep the repository public for publication. Increment plugin.json version for updates.

Authenticated behavior and portal validation have not been completed by the repository scaffold.

## Publishing guidance for MCP 0.13 and later

New publication reviews use `pushwing_prepare_publish_preview`, including private YouTube uploads, followed by the named original publishing tool after approval. Pass the resolved IANA `timezone` at the preparation root when its schema supports it. Account/usage checks remain plain reads; their display tools are for explicit requests. Future queued jobs are acknowledged without polling until their execution date; native YouTube publication schedules still require verifying the immediate upload. Older catalogs use the documented safe fallback and need a refresh after the server rollout. Plugin source updates do not deploy MCP or refresh an installed client catalog.

## Workspace workflows from plugin 0.2.0

Four additional skills cover brand-setup, new-post, continue-post and review-post.
The existing account setup remains read-only; publish/schedule can hand off a
selected saved post without requiring workspace records for standalone files.
Before release, deploy/verify the MCP workspace catalog separately, refresh it
in the intended client, and verify all nine skill entries. Preserve endpoint,
OAuth scope, app identity and installed-cache configuration. Merging source into
`main` makes it available through this Git marketplace.
Installation, server deployment, directory publication and fresh-client acceptance
remain separate actions; record their evidence separately.

## Discovery gate for 0.2.1 and later

Run package validation, `python3 -m unittest discover -s tests -v` and
`python3 scripts/smoke_discovery.py --host claude` before release. CI runs these
checks using a pinned client. The isolated native marketplace check must expose
all 99 baseline tools with both 35- and 100-entry pages. It uses mock local
endpoints and no real credentials, models or publishing operations.

Before claiming a marketplace fix, separately run the real-client catalog check
in [TESTING.md](TESTING.md). Preserve the incomplete-catalog failure as a failed
acceptance result even when the custom-MCP fallback works. Do not infer desktop
acceptance from the controlled CLI check or package validation.

## MCP 0.15.0 support — plugin 0.3.0

Brand setup now also handles deletion with an exact owned brand, the server's
no-write preview and separate explicit approval before `confirm=true`. Require
all 98 tools, including `pushwing_delete_workspace_brand`, in discovery checks.
Connected accounts, provider posts, publishing jobs and referenced files remain
independent. Preserve older catalog fallback and OAuth identity. The release
keeps nine workflows; installation and host acceptance remain separate from
source availability and MCP Registry publication.

## Plugin 0.3.1: single publishing preview and scoped approval

The publishing widget is the single media/caption/schedule preview. Its valid Approve schedule click confirms the exact schedule and submits through the original publishing tool without another confirmation question. Normal host approval checks remain; rejections are explained without alternate routes or keyword workarounds. Plain text fallback remains available when the widget cannot render or the user requests it. Source changes only; installation, server deployment and native-host acceptance remain separate.

## 0.4.0 skill renames

After updating the plugin, replace `/pushwing:setup` with `/pushwing:channels`, `/pushwing:brand-setup` with `/pushwing:brand-kit`, and `/pushwing:report` with `/pushwing:post-performance` in saved prompts. Earlier plugin versions use the original names.

## Claude Code 0.4.1 GitHub beta

1. Run strict validation on the marketplace and plugin manifests, the discovery unit tests, and the native Claude install check at both page sizes. Verify all nine skill names and the 99-tool MCP 0.16.0 baseline.
2. Test the candidate from a fresh Claude Code profile. Once the reviewed version is on GitHub, follow the [GitHub installation steps](../README.md#claude-code-beta-quick-start) and check that the installed version is 0.4.1.
3. Authenticate the bundled server via `/mcp`. Start with `/pushwing:channels`, record the actual client and server versions, and verify authenticated tool discovery. Exercise the Brand Kit and draft cases in the [test record](TESTING.md#claude-code-041-beta).
4. Mark the Claude Code beta ready after the live cases pass. Desktop acceptance and official directory submission are separate milestones.
