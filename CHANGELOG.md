# Changelog

This project follows Semantic Versioning. The version in the plugin's manifest is the release.
People stay on a version until it changes, so every release raises it.

## [Unreleased]

## [1.0.6] - 2026-12-13

- The main page says in plain words what the server's tools can send, share, delete and record, and what people in a call Lou records are told: Lou's messages in the call's chat, and the notes and email that invited colleagues get afterwards. It no longer says Claude can't share anything or delete anything for good: it can share your own recorded meeting with a colleague, and erase what Louvain remembers about you. It no longer says no tool can pay: reading a space as knowledge and Lou's recordings use the workspace's plan.
- The manifest, the marketplace entry and the guidance skill also say what Claude can change and that Lou records calls.

## [1.0.5] - 2026-12-11

- The main page describes each Claude Code step in words, to meet the directory's text policy.

## [1.0.4] - 2026-12-11

- Meets the directory's text policy: maintainer notes and release steps leave the plugin, the privacy notes join the main page, and the manifests carry no email address or schema address.

## [1.0.3] - 2026-12-05

- The manifest names no image: the listing icon is set on the directory's Listing page instead, because the directory refuses a manifest-named image from an organisation it has not verified.

## [1.0.2] - 2026-12-05

- The listing icon moves beside the manifest, where the directory reads it; the old artwork folder is gone.

## [1.0.1] - 2026-12-05

- The repository holds only file types the Claude directory accepts: the vector artwork and the CI workflow are removed.

## [1.0.0] - 2026-11-05

First public release.

- Licensed by Louvain AI Ltd.
- Claude asks before each save or other change it makes in Louvain, because Louvain's tools now declare every change.
- The approval screen's switch is **Make changes for you**, and the main page lists what it allows.
- A square listing icon, and the privacy policy address stated in the manifest.
- The `louvain` skill says what `fast` does and which files `louvain_update` reaches, as the server has them.

## [0.1.0] - 2026-09-26

First release, before directory submission.

- Louvain's MCP server. Sign-in is OAuth in the browser; the plugin holds no passwords or keys.
- `louvain` skill: when to ask Louvain, how to read its answers (refusals, inferred text, dated state, agent-saved files), and when saving is allowed.
- `/louvain:ask`, `/louvain:save` and `/louvain:whoami`.
- Marketplace file, so Claude Code can add the plugin from this repository.
