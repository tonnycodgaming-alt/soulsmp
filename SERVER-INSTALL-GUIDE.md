# SoulHunter 3.2.1 — server installation and release gate

## Important status

This is a **server-preparation package**, not a certified production release. The source targets Java 25, Paper API `26.2.build.135-stable`, and WorldEdit 7.4.5 (optional at runtime). The supplied environment for this preparation has Java 21 and no Maven, so no JAR was compiled here. No Paper 26.2 server, multiplayer, restart, or WorldEdit runtime test has been performed. Do not upload this source ZIP or the resource-pack ZIP into `plugins/` as if either were a plugin JAR.

## What is included

- `source/`: SoulHunter 3.2.1 source project, Maven build, CI workflow, config, static QA notes and supplied schematic files.
- `SoulHunter-ResourcePack-3.2.1-Updated.zip`: the updated resource pack, kept separate from the server plugin.
- `scripts/`: Windows preflight and database backup helpers.

## Build the plugin on Windows 11

1. Install a **JDK 25 or newer** (a JDK, not just a JRE). Open a new PowerShell window and run `java -version` and `javac -version`.
2. Install Apache Maven 3.9 or newer and ensure `mvn -v` works in a new PowerShell window.
3. Run `scripts\preflight.ps1` from this folder.
4. Build from `source\Paper-Plugin` with `mvn -B clean package`.
5. Confirm `source\Paper-Plugin\target\SoulHunter-3.2.1.jar` exists. The JAR—not the source archive—is what belongs in the server's `plugins` folder.

A GitHub Actions workflow is also included at `source/.github/workflows/build.yml`; push the source folder contents to a repository and use Actions to build with Temurin 25. A green build proves compilation only, not gameplay compatibility.

## First installation (disposable server first)

1. Stop the server and make a full backup.
2. Confirm the server is actually Paper 26.2 and uses Java 25+.
3. Copy the compiled `SoulHunter-3.2.1.jar` into `plugins/`.
4. Start once, let SoulHunter create `plugins/SoulHunter/config.yml` and `soulhunter.db`, then stop the server.
5. Review the generated config. Keep custom schematic paths blank: the uploaded schematics have not been marker-mapped or verified, and the very large End schematic is intentionally not enabled.
6. Restart and inspect the complete startup log for errors/warnings. Run the disposable-world test plan below before production.

## Current safe structure setup

The plugin's procedural structures are enabled by default. Natural placement is a **post-terrain new-chunk event**, not native worldgen registration; it affects newly generated chunks only. The default chance is intentionally rare. Existing chunks are not backfilled. All custom schematic paths and marker maps are blank. Do not enable the supplied schematics until every marker, bounding box, rotation and reward container has been validated in a disposable world. In particular, do not enable the large End base on a production world: its footprint can require hundreds of chunk tickets and substantial memory.

WorldEdit is a soft dependency for custom `.schem` pastes; it is not required for procedural structures. Install a WorldEdit build explicitly compatible with your exact Paper build before testing any schematic.

## Required test plan before production

- Startup with no WorldEdit; verify procedural structures and all commands register.
- Startup with compatible WorldEdit; verify no linkage/API errors.
- `/soul status`, `/soul info`, `/soulstructure list`, `/soultrial status`.
- Give and use each Soul type, all six special weapons, all four relics, and every craft/upgrade path.
- Spawn each of the five procedural structure types; verify marker positions, protection, altar activation, trial completion, Vault Keeper encounter, vault unlock, loot exactly once, and secret room.
- Complete all three Soulkeeper tiers solo and with multiple players; test disconnect, death, leaving arena, server restart and timeout behavior.
- Test ritual contesting, cancellation, reward distribution and restart persistence.
- Restart repeatedly; verify profiles, cooldowns, special-item ownership/serials, structure state and loot flags persist.
- Check console for exceptions and measure MSPT, memory and chunk-ticket counts during structure generation and boss fights.
- Join with the resource pack on the exact target Minecraft client; verify every custom item model, texture, font and sound.

Do not call the plugin production-ready until the above has passed on the actual target server and the test results/logs have been reviewed.
