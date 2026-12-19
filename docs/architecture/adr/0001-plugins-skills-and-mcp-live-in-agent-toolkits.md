# ADR 0001: Plugins, skills and MCP servers live only in Agent Toolkits

**Date:** 2026-12-18
**Status:** Accepted (owner direction, 2026-12-18)
**Decided by:** the owner
**Applies to:** this repository

## Context

The owner decided on 2026-12-18 that agent plugins, skills and MCP servers have one home, in his words:

> "Technically all Plugins should be inside Agent Toolkits repository so they can be maintained."
> "We don't want to have copies everywhere as it will make it prone to errors and harder to maintain."
> "All MCP too technically (except repo specific files required) should go inside Agent Toolkits as well for easier management and updates."
> "The same applies for Skills."
> "All other repositories should have an ADR that clearly says that any Plugins belongs inside Agent Toolkits."

This repository is the public mirror of the Agent Toolkits plugin logos, published from Agent Toolkits so marketplace entries can load them over `https://` (see the [README](../../../README.md)). It is a sibling of Agent Toolkits, not a second home for what the logos represent.

## Decision

1. **One home.** Plugins, skills and MCP servers are maintained in [TRND/Agent-Toolkits](https://github.com/TRND/Agent-Toolkits) and nowhere else.
2. **Plugins** are anything a coding or chat agent client loads: `.claude-plugin/`, `.codex-plugin/`, `plugin.json`, `marketplace.json`, slash commands, agent definitions, client hooks and rules.
3. **Skills** are every `SKILL.md` with its references, scripts and assets.
4. **MCP** covers MCP servers, client configuration (`.mcp.json` and equivalents), registrations and catalog entries.
5. **No copies.** No copy, fork or restatement of them is kept here; link to Agent Toolkits. A cross-repository rule, such as [no organization prefix in identifiers](https://github.com/TRND/Agent-Toolkits/blob/main/docs/architecture/adr/0001-no-org-prefix-in-identifiers.md), has one canonical page there.
6. **Changes go there.** A new or changed plugin, skill or MCP server is a pull request to Agent Toolkits.
7. **What stays.** Plugin icons stay here, as the published mirror, or in Agent Toolkits, which holds their canonical source. No plugin, skill or MCP server lives in this repository, and its icons are never edited here by hand. Pinned third-party and vendored source stays as provenance. When in doubt, it moves.
8. **Moving existing copies.** Existing copies move in one pass. Each removal needs the owner's explicit approval for that removal; this record moves and deletes nothing.

## Consequences

A search of the tracked files on 2026-12-18 found only `README.md` and the `toolkits/<pack>/assets/logo.png` and `logo.svg` pairs. No `.claude-plugin/`, `.codex-plugin/`, `plugin.json`, `marketplace.json`, `SKILL.md`, `.mcp.json`, `.cursor/`, `.agents/`, agent `commands/` or MCP server directory: **none found** to move. `toolkits/mcp-development/assets/` is the logo of the MCP development pack, not an MCP server.

Agent Toolkits publishes only the `toolkits/<pack>/assets/logo.png` and `logo.svg` files here (`scripts/sync-plugin-icons.mjs`). `README.md`, `AGENTS.md` and `docs/` (this record, the ADR guide and template) are maintained in this repository; icon syncs must not overwrite or remove them.

## Related

- TRND/Cloud [ADR 0107](https://github.com/TRND/Cloud/blob/main/docs/architecture/adr/0107-plugins-skills-and-mcp-live-in-agent-toolkits.md), the same decision for Cloud.
