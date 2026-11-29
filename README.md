# SoulFire brand

Shared guidance for SoulFire's identity, product language, and naming across repositories.

![SoulFire cyan flame on a dark background](assets/icons/icon-rounded.svg)

SoulFire is a Minecraft bot platform. Its bots run the real game client.
People use them to automate gameplay, stress test their own servers, and build bots from the app, CLI, SDKs, API, or visual scripts.

## Find guidance

| Guide | Use it to |
| --- | --- |
| [Positioning](positioning.md) | Describe SoulFire, its uses, and its audience. Copy descriptions from here. |
| [Terminology](terminology.md) | Understand objects, ownership, and lifetimes. |
| [Naming](naming.md) | Name features, controls, plugins, and APIs. |
| [Writing](writing.md) | Write clear product text and documentation. |
| [Visual identity](visual-identity.md) | Use the existing logo and its colors. |
| [Assets](assets/README.md) | Find the original logo files and their sources. |
| [Interface system proposal](proposals/003-interface-system.md) | Review proposed color roles, interface states, and guided setup patterns. This is not accepted guidance. |

## Current guidance and proposals

The guides establish the vocabulary baseline for new work. Existing interfaces can use older labels.
This repository does not change an API, file format, or released feature by itself.

[Proposals](proposals/README.md) contain changes that need a maintainer decision.
[Decision 001](decisions/001-display-name-migration.md) accepts **Project** and the selected display-name migration.
[Decision 002](decisions/002-positioning.md) accepts the platform positioning.
Implementation and release remain separate from acceptance. Other proposal items remain unapproved.

[Decision records](decisions/README.md) document accepted or rejected proposals and their implementation plans.

## Contribute

Read [Contributing](CONTRIBUTING.md) before changing a shared term or importing an asset.
Keep implementation details and API references in their owning repositories.
Link to these guides from repository instructions instead of copying them.

## Related repositories

- [SoulFire](https://github.com/soulfiremc-com/SoulFire): server, CLI, protocol, and SDKs.
- [SoulFireClient](https://github.com/soulfiremc-com/SoulFireClient): the SoulFire app for desktop, web, and mobile.
- [SoulFire documentation](https://soulfiremc.com/docs): installation and usage guides.

## License

This repository uses the [GNU Affero General Public License v3.0](LICENSE), matching the source repository for the imported assets.
Asset origins and checksums appear in [sources.json](assets/sources.json).
