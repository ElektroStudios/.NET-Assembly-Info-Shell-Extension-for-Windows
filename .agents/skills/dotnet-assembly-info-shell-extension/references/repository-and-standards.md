# Repository and engineering standards

## Verified baseline

Repository: https://github.com/ElektroStudios/.NET-Assembly-Info-Shell-Extension-for-Windows

Snapshot: `master`, `20c600034251e8a5db0de77e59d2d3f50e45b3ae` (v1.3.0.0). The preceding functional commit `9e5d145` introduces the v1.3 inspection tabs/apphost support. Reinspect actual HEAD and working changes on every task; never treat old package versions or counts as mandates.

| Path (relative to repository root) | Responsibility |
|---|---|
| `Source/NET Assembly Info ShellEx.sln` | Three-project solution |
| `Source/NET Assembly Info ShellEx/NET Assembly Info ShellEx.vbproj` | Classic VB.NET net481 library; output `AssemblyInfo.dll`; explicit file entries |
| `Source/NET Assembly Info ShellEx/AssemblyInfo.vb` | Inspection model and file classification |
| `Source/NET Assembly Info ShellEx/Metadata/` | PE helpers, attributes, security, configuration, bundle, resource and registry readers |
| `Source/NET Assembly Info ShellEx/ElektroKit/Interop/Win32/` | Fusion GAC COM/PInvoke and window messaging |
| `Source/NET Assembly Info ShellEx/Presentation/` | Rows/groups, names, presenter, comparison, reports |
| `Source/NET Assembly Info ShellEx/PropertySheet.vb` | SharpShell COM entry point |
| `Source/NET Assembly Info ShellEx/PropertyPage.vb` | Real property page, commands, filtering and optional tabs |
| `Source/NET Assembly Info ShellEx/PropertyPage.Designer.vb` and `.resx` | Designer layout and resources |
| `Source/NET Assembly Info ShellEx/Forms/` | CompareForm and TextViewerForm |
| `Source/NET Assembly Info ShellEx/User-Controls/` | FlatToolStripRenderer and TabControlFix |
| `Source/NET Assembly Info ShellEx.Tests/NET Assembly Info ShellEx.Tests.vbproj` | SDK-style net481 MSTest (`AssemblyInfo.Tests`) |
| `Source/NET Assembly Info ShellEx.Preview/NET Assembly Info ShellEx.Preview.vbproj` | SDK-style net481 WinForms host (`AssemblyInfo.Preview`) |
| `SharpShell/` | Existing registration/diagnostic tooling; not a new dependency source |
| `Source/NET Assembly Info ShellEx/# INSTALL.cmd` and `# UNINSTALL.cmd` | Administrative registration scripts; never run automatically |
| `# Inno-Setup Source-Code.zip` | Installer source archive; change only for authorized installer work |
| `README.md`, `Docs/Report.txt`, `Docs/CHANGELOG.md`, `Images/` | Public docs, sample report, release history and screenshots |
| `.github/workflows/build.yml`, `appveyor.yml` | Windows CI/Sonar and artifact builds |

Main project has empty RootNamespace; `PropertySheet` lives under `FileTimesPropertySheet`. Preserve exact casing and spaces in paths. Main references SharpShell 2.7.2, System.Reflection.Metadata 11.0.0 and .NET Framework reference assemblies 1.0.3 in this snapshot. Tests use MSTest 4.5.3 and Microsoft.NET.Test.Sdk 18.12.0; preview/tests use SRM 11.0.0. Do not downgrade to older transcript values or migrate frameworks/test libraries on sight. `System.Reflection.MetadataLoadContext` is referenced but is not a reason to introduce runtime assembly loading. Assess actual references/binding redirects before removing dependencies.

## VB.NET and maintainability

- `Option Strict On`, `Option Explicit On`, `Option Infer Off`; explicit types and meaningful English identifiers, messages, UI text and comments. Keep Microsoft-style XML documentation and region organization; no decorative dashed XML separators. Document parameter, return and exception contracts; test methods may follow established descriptive names and existing documentation style.
- Preserve source encodings and existing CRLF/BOM conventions; do not normalize unrelated files. Follow existing namespace and access conventions. Use `Friend` for internal seams; preserve `InternalsVisibleTo("AssemblyInfo.Tests")` and `InternalsVisibleTo("AssemblyInfo.Preview")`.
- Validate public input at boundaries, use precise Argument*/InvalidEnumArgumentException where appropriate, do not add redundant checks or silently ignore invalid arguments. Reader exceptions are useful; catch at defined shell/UI boundaries or genuinely recoverable optional metadata paths. Keep optional values nullable when absence matters.
- Prefer explicit loops for hot paths and iterative bounded traversals; avoid repeated scans, unnecessary allocations and recursion over hostile metadata. Do not introduce LINQ just for brevity; existing readable LINQ outside critical loops is acceptable. Use appropriate ordinal comparisons; case-sensitive CLR names differ from Windows paths and DLL names.
- Keep net481-compatible implementations. Modern BCL helpers (`ThrowIfNull`, `Convert.ToHexString`, `SHA256.HashData`, modern File/Process overloads) are not assumed available. Do not introduce Span/Memory based public APIs or new dependencies merely for convenience; existing package internals are not permission to change the contract. Verify exact package-supported API when necessary.
- In library async paths use `ConfigureAwait(False)` where no thread affinity is needed. WinForms/COM operations must retain or marshal back to the required UI/STA thread. Do not turn synchronous APIs into unbounded background tasks or use `.Wait()`/`.Result` on UI threads to bridge async work.
- Dispose PEReader, streams, cryptographic algorithms, registry keys, COM resources and GDI objects according to ownership. Do not suppress analyzers merely to pass CI; preserve existing intentional suppressions with rationale.
