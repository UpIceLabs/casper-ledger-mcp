# Roadmap

## Neutrality standard (binding for this roadmap)

This tool must work for any organization, team or single builder, with any project management, repository layout, version control host and AI model.

Each outside system sits behind an adapter port. The core knows the port, never the vendor.

| Port | Covers |
|---|---|
| Identity and organization | Users, teams, roles, tenants |
| Project management | Items, states, links, milestones; any workflow and ID format |
| Repository layout | One repository, many, or a monorepo |
| Version control and host | History, branches, change requests, reviews; hosted, self-hosted or none |
| CI and machines | Pipelines, gates, runs, runners |
| AI model and agent runtime | Hosted, local and subscription runtimes; no vendor is the default |
| Secrets, storage and search | Secrets by name; records, files and indexes |
| Messages, deployment and documents | Notifications, approvals, releases and sources |

Rules:
- Only the ports this tool uses apply.
- Names, states, ID formats, branch names, environments, approval rules and paths come from configuration. Each workspace is isolated.
- Each port has a versioned contract and contract tests. A default that needs no outside service is preferred, and its limits are stated.
- A missing adapter feature is reported as unsupported, never faked or silently skipped.
- A port counts as neutral only after two unlike adapters pass the same tests with no core change. Until then it is unproven.
- Switching providers must not lose records.
- If a provider cannot enforce a safety rule, the action is not offered.
- A tool whose purpose is one vendor says so, and keeps its capability definitions portable.

**Existing items have not been rewritten.** Where one names a particular provider, organization or product, read it as a first adapter or a local choice, not a requirement of the core. This standard describes the target and does not claim the current code meets it.
