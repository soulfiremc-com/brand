# Decision 002: Accept the platform positioning

Date: 2026-11-29
Outcome: **Accepted**
Proposal: [005: Positioning](../proposals/005-positioning.md)

## Decision and reason

The maintainer directed a full rework of how SoulFire describes itself on every public surface.
The previous descriptions presented SoulFire as a testing tool for server owners. SoulFire now has an app, CLI, SDKs, an API, and an MCP server, and most people use it to automate gameplay.

SoulFire is described as a **Minecraft bot platform** whose bots run the real game client.
Its uses are automate, test, and build, in that order.
Automation is limited to servers whose rules allow bots. Stress tests and load tests are limited to servers the user owns or has permission to test.

The [positioning guide](../positioning.md) is the source for all descriptions.

## Scope and limits

This decision changes descriptions, headlines, metadata, and the responsible-use notice.
It does not change product names, package names, identifiers, APIs, or features.
Locales other than English need translation review.

## Implementation

The owning repositories update their surfaces from the positioning guide:

1. This repository: positioning guide, README, and proposal index.
2. GitHub organization profile and repository descriptions.
3. Website: home page, page titles, meta descriptions, and docs start pages in English, German, Polish, and Russian.
4. SoulFire: README, responsible-use notice, and SDK package descriptions.
5. SoulFireClient: README, package metadata, and desktop metadata.
6. Flatpak metainfo, plugin example, bypass plugin, Chromecast receiver, and video repository.

External profiles such as Discord and Ko-fi need a manual update.
The rollout is complete when no public surface uses a retired phrase from the positioning guide.
