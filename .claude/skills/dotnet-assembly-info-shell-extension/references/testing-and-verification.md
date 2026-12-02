# MSTest, verification and Windows acceptance

The checked-in test project is `Source/NET Assembly Info ShellEx.Tests/NET Assembly Info ShellEx.Tests.vbproj`, SDK-style net481, MSTest 4.5.3 at baseline, not xUnit. Keep existing framework. The main project is classic net481; preview also net481. Tests use `InternalsVisibleTo` and real project reference. Do not replace project settings with older package versions or temporary net8 test ports. Existing tests use descriptive names (Method_Scenario_Result and a few older names), typed VB and synthetic PE fixtures.

## Existing infrastructure and coverage

- `Fixtures/FixtureAssemblyBuilder.vb` uses MetadataBuilder/PE generation, with FixtureOptions, FixtureAttribute, FixtureArgument and FixtureFile. Build minimal real PE images in isolated temp directories, no checked-in binary fixtures or loading arbitrary targets. `FixtureBundleBuilder` and `ManifestResourceSectionBuilder` generate bundle and Win32 resource data. Extend existing fixtures instead of copying external binaries or making a second test project. Clean up handles, sidecars and temporary directories on failure as well as success.
- `AssemblyInfoConstructionTests`, `AssemblyInfoIdentityTests`, `AssemblyInfoAttributeTests`, `AssemblyInfoMetadataTests`, `AssemblyInfoPlatformTests`, `AssemblyInfoTargetFrameworkTests`, `AssemblyInfoRealAssemblyTests`: cover argument contracts, metadata fields and platform/framework distinctions. Use reflection only on known already-loaded trusted assemblies as oracle, not the inspected arbitrary file. Preserve no-load/no-lock tests, and GAC tests requiring Windows/full framework. Avoid relying on modern runtime obsolete ProcessorArchitecture results as net481 truth.
- `AssemblyInfoBundleTests`, `AssemblyInfoRuntimeTests`, `ConfigurationParsingTests`, `ExtendedInspectionTests`: real/synthetic bundle structure, config/manifest parsing, native import aliases, published RID, resource/forwarding records, host companions, optional groups, import alignment and safe filenames.
- `AssemblyInfoPresenterTests`, `AssemblyInfoReportTests`, `PropertyModelTests`, `ReportAndComparisonTests`: exact field labels, formatting, independent groups, null contracts, reports/escaping, comparison duplicates, registry locator with injected predicate. Assert presence and absence; test current UI data path rather than only helper output.

For changed behavior, write a regression that fails on old code where feasible. Include positive, negative, malformed and boundary cases, exact values/flags and no side effects; never weaken assertions, change expected values to match a bug, or mark failures as ignored. Check resource release by deleting or reopening fixture files; verify loaded assembly set does not include fixture. For hostile binary tests use tiny bounded malformed fixtures; don't construct huge allocations to prove OOM. UI testing should use Preview and pure presenter seams, not invoke the COM extension in the test runner or edit actual registry/GAC. Existing GAC tests may report inconclusive off Windows; do not count them as passed. Use platform gates only for genuinely platform-specific behavior; report each skip/inconclusive and its cause.

## Build and test workflow (Windows PowerShell)

From repository root, verify installed Visual Studio/MSBuild, .NET Framework 4.8.1 targeting pack, .NET SDK and NuGet tooling; inspect current CI/project. Do not assume a fixed executable path. Prefer PATH/developer prompt; if MSBuild not found, locate via installed VS tools such as vswhere. Respect policy and explicit static-only requests; no package installs, cache purges or registration without authorization. Normal builds may restore existing pinned dependencies if permitted. Example commands after dependencies/tools are available:

```powershell
$solution = 'Source/NET Assembly Info ShellEx.sln'
$tests = 'Source/NET Assembly Info ShellEx.Tests/NET Assembly Info ShellEx.Tests.vbproj'
& msbuild $solution /restore /p:Configuration=Release /m
if ($LASTEXITCODE -ne 0) { throw 'Release build failed.' }
& msbuild $solution /restore /p:Configuration=Debug /m
if ($LASTEXITCODE -ne 0) { throw 'Debug build failed.' }
$results = Join-Path ([IO.Path]::GetTempPath()) ('assembly-info-tests-' + [Guid]::NewGuid().ToString('N'))
[IO.Directory]::CreateDirectory($results) | Out-Null
& dotnet test $tests -c Release --no-build --no-restore --logger 'trx;LogFileName=release.trx' --results-directory $results
$testExit = $LASTEXITCODE
if ($testExit -ne 0) { throw "Test runner failed (exit code $testExit). Inspect $results." }
```

This is an example, not a claim of execution. Inspect fresh TRX and runner output; an exit code of zero is not sufficient. Require a nonzero number of executed tests and no failed/error/timeout/aborted results; report total, executed, passed, failed, inconclusive/skipped/not executed separately using actual result categories. If any expected Windows tests cannot execute, verification is partial. If TRX missing, stale or unparsable, don't claim success. Preserve results for diagnostics; never remove arbitrary paths. If installed runner uses another result format, use equivalent fresh structured evidence. Run focused tests first, then full suite. Record command, platform, configuration and source revision; no fabricated counts. On Linux, reference assembly compilation or a separately authorized temporary runtime port may provide supplementary checks, not net481 runtime or GUI verification. Avoid changing committed target just to run tests. Do not claim an unexecuted build/test succeeded.

## Manual acceptance on disposable Windows environment

- Preview Release and Debug with known good managed PE, x86-only, mixed-mode if available, Core/Standard, apphost, compressed bundle, unrelated native file, missing/invalid companion and malformed file. Open/drop/reload; confirm no fixed path or unexpected process exit.
- Inspect actual property sheet only when authorized; use both applicable host architectures where practical. Verify single vs multi-selection eligibility, close/reopen without file lock or resource leak, correct base/optional tabs on reload, no stale commands, toolbar contrast, DPI scaling, filtering/ESC, long values, context menu without selection, compare, document viewers and all export scopes/formats. Registry/GAC actions must be tested only with known authorized fixtures and proper environment. Real Explorer integration differs from Preview. Do not install/uninstall extension on user's machine or restart Explorer as an automated test.
