# Release gate — 2026-12-14

**Decision: NOT APPROVED FOR PRODUCTION.**

Verified from the supplied reviewed source bundle:
- Project Maven version, `plugin.yml` version and build output target are 3.2.1.
- `config.yml` parses; five structure families are configured.
- All five schematic paths are blank and marker maps are empty; supplied schematics are therefore not wired into live gameplay.
- Resource-pack JSON files were previously statically checked in the source QA report; this package carries the updated pack separately.
- Paper API target is `26.2.build.135-stable`; Java compiler release is 25.
- CI workflow requests Temurin 25 and Maven.

Not verified in this execution:
- Maven compile/package (available environment has Java 21 and no Maven).
- Exact Paper 26.2 API/runtime compatibility.
- WorldEdit 7.4.5 API/runtime compatibility or any schematic paste.
- Boss/trial balance, multiplayer, persistence/restart recovery, chunk ticket release under failure, performance, memory, resource-pack client rendering.

Next release blockers: compile on JDK 25+, run on exact Paper 26.2, execute the test plan in `SERVER-INSTALL-GUIDE.md`, review logs and fix any failures. A compiled JAR alone does not clear the runtime gate.
