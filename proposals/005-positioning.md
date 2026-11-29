# Proposal 005: Positioning

Status: **Accepted** on 2026-11-29. See [Decision 002](../decisions/002-positioning.md).

## Problem

SoulFire describes itself as "Minecraft bots for server testing, automation, and development" or as an "Advanced Minecraft Bot Tool".
The website headline says "Real clients for the servers you run."

These descriptions present SoulFire as a load-testing tool for server owners.
They hide the largest use, automating gameplay like mineflayer does, and they do not tell developers that SoulFire has an app, CLI, SDKs, an API, and an MCP server.
"Advanced" and "tool" say nothing about what the product does.

## Proposal

Describe SoulFire as a **Minecraft bot platform** with three uses, in this order:

1. **Automate:** bots do tasks in the game on servers that allow bots.
2. **Test:** stress test and load test your own servers.
3. **Build:** write bots and integrations with the SDKs, API, plugins, or MCP.

Lead with what makes SoulFire different: its bots run Minecraft's real client code.

| Length | Text |
| --- | --- |
| Tagline | Minecraft bots that run the real game client. |
| One line | Minecraft bots that run the real game client. Automate gameplay, stress test servers, and build bots from an app, CLI, SDK, or API. |

The [positioning guide](../positioning.md) contains the full copy set, the audience table, and the retired phrases.

## Permission wording

The previous guidance limited all use to servers that the user owns or has permission to test.
That rule fits load tests. It does not fit gameplay automation, which players do on public servers whose rules allow bots.

This proposal splits the rule:

- Automation: use bots only on servers whose rules allow bots.
- Stress tests and load tests: only on servers you own or have permission to test.

## Affected surfaces

| Surface | Owner |
| --- | --- |
| Brand guides and README | This repository |
| GitHub organization profile and description | soulfiremc-com/.github |
| Repository descriptions and topics | Each repository |
| Website home page, page titles, meta descriptions, and docs start pages in all locales | soulfiremc-com/soulfiremc.com |
| Server README, responsible-use notice, and SDK package descriptions | soulfiremc-com/SoulFire |
| App README, package metadata, and desktop metadata | soulfiremc-com/SoulFireClient |
| Flatpak metainfo | flathub/com.soulfiremc.soulfire |
| Plugin example, bypass plugin, Chromecast receiver, and video READMEs | Each repository |

External profiles such as Discord, Ko-fi, and social accounts need a manual update.

## Compatibility

This proposal changes descriptions only.
It does not change package names, identifiers, APIs, or features.
Page titles and meta descriptions keep "Minecraft bot" to limit the search ranking change.

## Alternatives

- **Keep "testing, automation, and development".** Rejected. It leads with the smallest audience and names no surfaces.
- **"Minecraft bot framework".** Rejected as the main category. It suggests a library only and hides the app and CLI. It remains accurate for the plugin and SDK context.
- **"The mineflayer alternative".** Rejected. It defines SoulFire by another project. Comparisons belong in the migration guide.
