# ClassicGUIShop technical wiki

This wiki documents **1.4.1** for server operators and contributors. One universal Fabric JAR supports the exact Minecraft releases listed in [Installation](Installation).

The shop and economy execute on the server. Ordinary player commands and chest menus work without a modded client. Adminshop requires the matching client JAR and server authorization through `guishop.admin`, with OP level 2 as the unassigned fallback.

## Operations

- [Installation and runtime matrix](Installation)
- [Quick Start](Quick-Start)
- [Upgrade and rollback procedure](Upgrading)
- [Player interaction and exact matching](Player-Guide)
- [Command Reference](Command-Reference)
- [Adminshop workflows and commit semantics](Admin-Guide)
- [Configuration schema and persistence files](Configuration-Files)
- [Permission nodes and provider precedence](Permissions)
- [Pricing, valuation, and merchant protection](Economy-and-Pricing)
- [Preset generation and portable files](Presets)
- [Shop Modes and reward controls](Shop-Modes)
- [Transactions, Trending, and account recovery](Transactions)
- [Detected content and import limits](Imports-Mods-and-Data-Packs)
- [Automatic variant folders and retired folder data](Shop-Folders)
- [Troubleshooting](Troubleshooting)

## Development

- [Architecture, builds, adapters, and networking](Developer-Guide)
- [Release verification and publication checklist](Public-Release-Checklist)

The repository's `wiki/` directory is the version-controlled source for these pages. Historical notes remain in `docs/archive/`, and prior changelogs remain in `docs/changelog/legacy/`.
