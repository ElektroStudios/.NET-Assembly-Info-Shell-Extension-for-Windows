# Lessons and regression history

Source basis: checked-in changelog, local Git history (54 commits at snapshot), current source/tests and owner-supplied historical conversation. Historical assistant assertions about builds, test counts and suspected causes are not independently verified here. Use current code over older discussion; no private conversation URL in shared technical instructions.

| Baseline / evidence | Requirement to preserve |
|---|---|
| `5ea7595` / v1.2 | No `Assembly.Load(bytes)` in Explorer: permanent load/leak, x86-only and mixed-mode failures, incomplete Core/Standard data. PE/CLI-only inspection. |
| v1.2 | Real File Version vs AssemblyVersion; GAC query not `Assembly.Location`; build configuration from attributes, not IsDebug. |
| v1.2 | COM visibility default vs absent CLS attribute; deterministic timestamp unavailable and unsigned post-2038 seconds. |
| v1.2 | Fix framework inference typos/Standard confusion, dotted root namespace and invalid culture values. |
| v1.2 | No crash on Copy with no selection; UTF-8 exports; release COM cache object. |
| `a1f8887` / v1.2 | Attributes and Runtime tabs, manifest/config viewers, single-file support, filters, compare and export scopes/formats. |
| v1.2 | ReadyToRun is not mixed-mode; zero-version references retain raw version/label; native modules dedup as summary only. |
| v1.2 conversation | System ToolStrip renderer produced black background and unreadable text; keep FlatToolStripRenderer. |
| v1.2 conversation | Missing FlatToolStripRenderer project entry after user PackageReference migration; use latest .vbproj, explicit Compile entries. |
| v1.2 conversation | UserControl Test Container loader failures for SharpShell/SRM; Preview project replaces DEBUG fixed path and Environment.Exit. No GAC installation workaround. |
| `9e5d145` / v1.3 | Separate managed References, Attributes, Managed Resources, Native Modules, P/Invoke and Forwarded Types. Optional groups only when populated. |
| `9e5d145` / v1.3 | Preserve native import alias and aligned six-column report in viewer, clipboard and saved text; Windows-safe filename suggestions. |
| `9e5d145` / v1.3 | Native apphost must be recognized via actual binding, not arbitrary sibling. Handle missing/unreadable/invalid companions at shell boundary. |
| `9e5d145` / v1.3 | Published RID from deps; bundle inventory has paths, type, original and stored sizes. |
| v1.3 / current projects | SRM 11.0.0, MSTest 4.5.3, net481; historical 10.0.14/4.5.2 are stale. |

Owner requested English code, commit title/body and changelog/version update for user-visible changes or bug fixes (not for pure tests/skill creation by default). Preserve formatting; no artificial version increments for every iteration of an unreleased feature. User already had PackageReference migration fixed; do not restore packages.config or stale project file. Cumulative delivery in the conversation was requested for that iteration, not automatic permission to overwrite newer edits. Authenticode and cryptographic strong-name verification explicitly deferred pending reliability, not a todo to silently implement. Icon-cache incident was observed, cause not established; no automatic registration/cache manipulation.

## Current static risks to investigate only when relevant

These are code-inspection observations, not reproduced defects or authorization to change scope:

- `AssemblyInfo` reads whole selected file, companion and/or decompressed entry into arrays; large files and multiple copies can burden Explorer. `SingleFileBundle.ReadEntry` checks `entry.Offset + storedSize` and casts to Int32; verify overflow and compressed stored size range independently. Decompression checks length after CopyTo; malicious compressed input may grow before rejection. Add bounded malformed fixtures when changing this.
- Current JSON quotas set several maxima to Int32.MaxValue; XML DTD protection is present but overall input limits and large sidecars deserve review. Do not remove protections or load external entities.
- `IsAssemblyFile` for recognized apphost may return True before validating sibling; current boundary tests intentionally tolerate missing/invalid companion. Don't change eligibility semantics without tests/UX decision.
- `PropertyPage.IsReadError` is a broad recoverable boundary; fatal exceptions remain excluded. Assess any new exceptions and distinguish data failures from implementation errors.
- Registration batch scripts print failure but end with `Exit /B 0`; if tasked with installer work, test exit-code propagation, rollback and paths. Current CI artifact glob excludes tests but may include Preview; assess intended release contents before publishing. No installer changes made as part of this skill.
- Do not interpret historical 0.0.0.0 “any version” label as universal runtime binding guarantee; don't equate strong-name state with validation. Do not treat a Preview screenshot as real Explorer validation.
