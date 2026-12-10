# Changelog

Notable changes to uSync.AI. Each release covers all seven packages (`uSync.AI`,
`uSync.AI.Sync`, `uSync.AI.Prompt`, `uSync.AI.Agent`, `uSync.AI.Tools`, `uSync.AI.Complete` and
`uSync.Complete.AI`), which ship together with the same version number.

## Unreleased

## 19.0.0 - 2026-12-10

First release of the 19 line, for Umbraco 19. Includes everything in 17.0.1.

### Changed

- Targets `net11.0` (.NET 11 SDK) and Umbraco 19.
- Requires Umbraco 19.0.0+, Umbraco.AI 19.0.0+ and uSync 19.0.0+ (uSync.Complete 19.0.0+ for
  the Complete packages).
- Backoffice clients built against `@umbraco-cms/backoffice` 19.0.0.
- Pins `Microsoft.Bcl.Cryptography` to 11.0.1. Umbraco 19.0.0 brings 10.0.2, which has a
  high-severity advisory ([GHSA-jhxf-6qff-p2jg](https://github.com/advisories/GHSA-jhxf-6qff-p2jg)).
  ([#38](https://github.com/Jumoo/uSync.AI/pull/38))

## 17.0.1 - 2026-10-26

### Fixed

- The uSync dashboard showed the AI handlers as `aIConnections`, `aIGuardrails` and so on. They
  now show as "AI Connections", "AI Guardrails", etc.
  ([#24](https://github.com/Jumoo/uSync.AI/pull/24))
- AI connections had a blank icon on the uSync dashboard and in the uSync.Complete publisher.
  They now use the same plug icon as Umbraco.AI's Connections menu.
  ([#25](https://github.com/Jumoo/uSync.AI/pull/25))

### Changed

- Dependency updates (vite, and the nuget-dependencies group).

## 17.0.0 - 2026-10-08

First release: uSync support for [Umbraco.AI](https://docs.umbraco.com/ai-in-umbraco) on
Umbraco 17.

Requires Umbraco 17.5+, Umbraco.AI 17.5.2+ and uSync 17.4.3+ (uSync.Complete 17.5.0+ for the
Complete packages).

### Added

- `uSync.AI.Sync`: syncs Umbraco.AI connections, guardrails, contexts, profiles and settings.
  Connection API keys are not written to disk by default; see the package readme.
- `uSync.AI.Prompt`: syncs Umbraco.AI prompts.
- `uSync.AI.Agent`: syncs Umbraco.AI agents, including their tools, contexts and per-user-group
  tool permissions.
- `uSync.AI.Tools`: Umbraco.AI agent tools for uSync report, export and import, checked against
  the acting user's uSync access.
- `uSync.AI.Complete`: push and pull AI items between servers with uSync.Complete (with their
  dependencies by default), and agent tools to publish content, pull content and take restore
  points.
- `uSync.AI` and `uSync.Complete.AI` meta packages.
