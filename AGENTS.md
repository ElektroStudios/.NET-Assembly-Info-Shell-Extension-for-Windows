# .NET Assembly Info Shell-Extension for Windows

## Mandatory Project Skill

Use `dotnet-assembly-info-shell-extension` for all work on this repository: implementation, review, bug fixes, refactoring, tests, documentation, build and release preparation.

Select exactly one local copy, using the native skill mechanism where available:

- OpenAI Codex and compatible agents: `.agents/skills/dotnet-assembly-info-shell-extension/SKILL.md`.
- Claude Code: `.claude/skills/dotnet-assembly-info-shell-extension/SKILL.md`.
- Other agents: prefer their supported discovery mechanism; otherwise use the `.agents/skills/` copy.

If the preferred copy is unavailable, the identical alternative may be used. Do not combine copies. Resolve references relative to the selected skill directory. If no copy is accessible, report that limitation rather than inventing instructions.

## Non-negotiable requirements

- This is an in-process Windows Explorer extension. Inspect assemblies read-only through PE/CLI metadata; never execute or load inspected binaries. Protect Explorer from malformed inputs, leaks, blocking operations and unsafe registry/file mutations.
- Preserve net481, COM identity, project registrations, PackageReference and existing MSTest/Preview architecture. Keep managed references, attributes, P/Invoke, resources, native modules and forwarded types separate. Do not claim signature validity from metadata.
- Read relevant references and follow the skill's Definition of Done. Current checked-out source and explicit user instructions prevail over historical material and defaults.
- Preserve local changes; respect static-only requests. Never commit, push, register/unregister the extension, publish, or release without explicit authorization. Use isolated fixtures and the Preview project for ordinary verification.
- Report only actual static checks, builds and tests, including skips/inconclusive and blocked checks. Preview and actual Explorer verification are distinct.
- Keep shared technical skill files byte-identical whenever either copy is updated. `NOTES.md` is an intentional local-only exception: never load it as required instructions, copy it into the other skill, stage, publish, or include it in public deliverables.
