# Positioning

This guide helps contributors describe SoulFire accurately and consistently on every public surface.
[Decision 002](decisions/002-positioning.md) accepts this positioning.

## Name

Write **SoulFire**, with a capital S and F, in prose.
Preserve exact package names, repository names, commands, and identifiers in code.

## Category

SoulFire is a **Minecraft bot platform**.
Keep "Minecraft bot" in titles and first sentences. People search for those words.

## Descriptions

Use the shortest description that fits the space.

**Tagline** (titles, social cards, up to about 60 characters):

> Minecraft bots that run the real game client.

**One line** (repository descriptions, package metadata, meta descriptions):

> Minecraft bots that run the real game client. Automate gameplay, stress test servers, and build bots from an app, CLI, SDK, or API.

**Short paragraph** (README introductions, store listings, about pages):

> SoulFire is a Minecraft bot platform. Its bots run Minecraft's own client code, so they move and connect like real players.
> Use them to automate tasks on servers that allow bots, or to stress test your own servers with many clients at once.
> Control them from the desktop, web, or mobile app, the CLI, visual scripts, the TypeScript and Python SDKs, or the API.

Do not write a new description from scratch. Pick one of these and shorten it if needed.

## Uses

Present the uses in this order. Lead with the activity, then the surfaces.

| Use | Reader goal | Example activities |
| --- | --- | --- |
| **Automate** | Make bots do tasks in the game. | Farm, mine, build, trade, stay online, answer chat, follow a route. |
| **Test** | Check how their own server behaves under load. | Join many bots at once, run scenarios, measure tick rate and latency. |
| **Build** | Write their own bot logic or integrations. | Use an SDK, call the API, write a plugin, connect an AI agent through MCP. |

## Audience

| Audience | Reader goal |
| --- | --- |
| Players and automation authors | Automate gameplay through visual scripts, the CLI, or code. |
| Developers | Build bots and integrations with the SDKs, the API, or plugins. Includes people moving from mineflayer. |
| Server operators | Load test and investigate problems on servers they operate. |

## Why SoulFire

Use these points when a reader compares SoulFire with another bot library such as mineflayer.
Each point describes current behavior.

- **Real client code.** Bots run Minecraft's client through Fabric, so movement, physics, and networking match the game.
- **Many versions.** Bots join Java servers from Classic to the latest release, plus Bedrock Edition. Protocol translation is built in.
- **One server, many ways in.** The app, CLI, visual scripts, SDKs, API, and plugins all control the same bots.
- **Open source.** SoulFire is free under AGPL-3.0.

## Product surfaces

- **SoulFire app:** the graphical interface. Qualify desktop, web, or mobile where the distinction matters.
- **SoulFire server:** the backend that runs bots and exposes the API.
- **SoulFire CLI:** the command-line interface.
- **SoulFire SDKs:** the TypeScript and Python libraries for applications and scripts.
- **SoulFire API:** the gRPC and gRPC-Web interface that the app, CLI, and SDKs use.
- **MCP server:** the Model Context Protocol interface for AI agents.
- **Plugin API:** the server extension interface for Fabric mods.
- **Visual scripting:** the node-based automation editor and runtime.

Use **Minecraft client** for the game client represented by a bot.
Use **SDK client** for a program's connection to the SoulFire API.

## Permission and use

Automation and testing have different permission rules. Keep them separate.

- **Automation:** use bots only on servers whose rules allow bots.
- **Stress tests and load tests:** run them only on servers you own or have permission to test. Check that your hosting provider allows load tests.

Use this responsible-use notice in READMEs and download pages:

> Follow the rules of every server you join. Use bots only where the server allows them.
> Run stress tests only on servers you own or have permission to test. You are responsible for how you use SoulFire.

## Claims

Describe the supported behavior and its limits.
State the required version or capability for version-dependent features.
Use "local" and "remote" for location, and "managed" for lifecycle ownership.
Describe restart survival, reconnection, and cleanup separately.

Avoid claims of universal compatibility, guaranteed bypasses, undetectable bots, or unlimited scale.
Give bot counts only with the hardware and settings that produced them.

## Retired phrases

Replace these phrases when you edit a surface that still uses them.

| Retired | Use instead |
| --- | --- |
| Advanced Minecraft Bot Tool | Minecraft bot platform |
| Minecraft bots for server testing, automation, and development | The one-line description above |
| Real clients for the servers you run | The tagline above |
| for server owners, for the servers you run | Name the use: automate, test, or build |
| Frontend client for SoulFire | The SoulFire app for desktop, web, and mobile |
| 🧙 prefix in repository descriptions | No prefix |
