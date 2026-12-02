---
name: dotnet-assembly-info-shell-extension
description: Develop, review, fix, refactor, test, document or release the .NET Assembly Info Shell-Extension for Windows (VB.NET, SharpShell, net481). Covers safe PE/CLI metadata inspection, apphosts, bundles, COM/GAC, WinForms property pages, preview, report/export and MSTest. Use for revisa, corrige, optimiza, añade funcionalidades, crea tests, compila and actualiza documentación in this repository.
---
# .NET Assembly Info Shell-Extension for Windows

## Scope and mandatory workflow

This is an in-process Windows Explorer property-sheet extension, not an ordinary standalone WinForms application. Its first duty is to keep Explorer stable while inspecting untrusted files without executing them. Use the actual working tree and the user's latest files. The references describe the v1.3 baseline, not an immutable version or permission to revert later changes.

1. Inspect repository status, relevant sources, project entries, test infrastructure and recent commit bodies/changelog. Do not fetch, reset, overwrite or switch a working tree merely to match a historical baseline. Respect explicit task scope and static-only instructions.
2. Read [repository and standards](references/repository-and-standards.md) and [lessons and regressions](references/lessons-and-regressions.md) for all implementation/review tasks. Read the relevant technical references before changing their areas:
   - [PE and metadata](references/pe-and-metadata.md): assembly identity, attributes, framework, platform, references, imports and resources.
   - [Hosts, bundles and configuration](references/hosts-bundles-and-configuration.md): native hosts, bundle parsing, manifests, sidecars and security boundaries.
   - [Shell and COM](references/shell-and-com.md): registration, GAC, interop, lifecycle and failure containment.
   - [Presentation, UI and exports](references/presentation-ui-and-exports.md): groups, optional tabs, filtering, comparison, document viewer and report formats.
   - [Testing and verification](references/testing-and-verification.md): fixtures, MSTest, Windows builds, preview and acceptance checks.
   - [Delivery and release](references/delivery-and-release.md): projects, versions, changelog, documentation, archives and Git.
3. Trace changes through reader -> model -> presenter -> property page -> export/comparison -> fixtures/tests. Fix the shared cause, preserve existing behavior and avoid unrelated changes. Never load, execute or register inspected binaries; never perform live registration or modify Explorer/registry as part of ordinary verification.
4. Add or update meaningful regression tests for changed behavior; keep the existing test framework. Verify with available tools only as permitted. Do not describe a source inspection or a foreign runtime build as Windows/net481 execution.
5. Deliver only the requested changes, with real repository-relative paths. If delivery is cumulative, explicitly establish the baseline and avoid replacing newer user edits. Report actual checks and limitations; provide English commit title/body for source changes unless user requests otherwise.

## Non-negotiable requirements

- .NET Framework 4.8.1 is the extension/preview/test target; target frameworks of inspected assemblies are independent. Maintain compatibility without loading their code into the host process.
- Preserve the existing COM identity and association, PackageReference migration, designer behavior and current project-file registrations. No arbitrary changes to file associations or host registration.
- Treat every PE, metadata blob, compressed entry, XML/JSON document, path and string as untrusted. Bound reads, allocations and loops; dispose streams, native/COM objects and graphics. Do not hide fatal failures or promise verification not performed.
- Keep managed references, attributes, managed resources, native modules, forwarded types and P/Invoke separate. Optional tabs appear only for populated data, not for placeholder rows. Preserve six-column import data and readable reports.
- Keep raw facts, inferred classifications, absent values and cryptographic verification distinct. No Authenticode or strong-name validity claims based only on certificate/metadata presence.
- No new global state or Explorer-blocking work without assessing responsiveness, lifetime and correctness. No network trust checks in Explorer by default.

## Definition of Done

- [ ] Scope and real source revision checked; relevant references read.
- [ ] Existing behaviors, COM identity, package versions and explicit Compile/EmbeddedResource entries preserved unless intentionally changed.
- [ ] Malformed/unreadable files, missing values, error boundaries, disposal and data provenance considered.
- [ ] UI, export, clipboard, compare and optional-tab parity checked when relevant; preview and real Explorer checks distinguished.
- [ ] Meaningful tests added or updated; actual build/test counts, skips and blocked checks reported.
- [ ] Documentation/version/changelog changed only as appropriate; changes are reviewable; no credentials, private notes, artifacts or unrelated edits included.
