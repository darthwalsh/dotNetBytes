# Tests

[`Lib/`](../Lib/README.md) changes are tested by [AppVeyor](https://ci.appveyor.com/project/darthwalsh/dotnetbytes).
Configured in the AppVeyor project settings UI, not in the repo. (Just Windows for now.)

See CI builds in https://ci.appveyor.com/project/darthwalsh/dotnetbytes/history
See: [`AGENTS.md`](../AGENTS.md) for bash snippet to get build logs.

## Test strategy

Tests compile or assemble sample binaries, parse them with `Lib`, and assert parser invariants.
Generated binaries are never executed.
The dimension that varies is the producer (which toolchain made the binary).
The runtime hosting `Lib` and `Web` doesn't matter; it only needs to work in the latest .NET.

Each `docs/` key below is a planned improvement, with pros, cons, and what blocks it.

### Runtime policy

Runtime is the compatibility dimension, not the OS, and the OS never implicitly selects a runtime.
Modern .NET means the latest supported major version only (currently .NET 10).

| Host OS | Modern .NET (P1) | .NET Framework (P2) | Mono (P2) |
|---|---|---|---|
| Windows | Required | Required | Required |
| macOS | Required | Unsupported | Required |
| Linux | Required | Unsupported | Required |

- A runtime that is required on the current OS but missing is a test setup failure, not a skip.
- Windows CI is the source of truth; check it passes before merging.
  macOS and Linux runs cover the reduced matrix.
- Failure kinds: producer failure (compiler or assembler failed), parser failure (`Lib` threw or an assertion failed).
  Runtime execution failure is out of scope.

### Today

- [x] Parse generated binaries; assert no errors, no overlap, every non-zero byte labeled, ECMA section present.
- [x] Windows producer: VS `csc.exe` and .NET Framework `ilasm.exe`.
- [x] macOS producer: SDK Roslyn with the net10 reference pack, and the `runtime.osx-x64.Microsoft.NETCore.ILAsm` NuGet package.
- [x] Windows CI runs the Windows producer only.
- [ ] Mono producer on any OS. [`runtime-provider`](../docs/runtime-provider.md)
- [ ] Linux producer; currently `NotImplementedException`. [`linux-local-dev`](../docs/linux-local-dev.md)

### North star

- [ ] A provider per runtime owns tool and reference assembly discovery. [`runtime-provider`](../docs/runtime-provider.md)
- [ ] One test class per runtime over the same samples. [`test-subclasses`](../docs/test-subclasses.md)
- [ ] Artifact cache keyed by producer identity; stale binaries impossible. [`artifact-cache`](../docs/artifact-cache.md)
- [ ] Samples declare requirements such as minimum C# version. [`sample-requirements`](../docs/sample-requirements.md)
- [ ] Producer failures distinct from parser failures. [`producer-failure`](../docs/producer-failure.md)
- [ ] Compiler option variants separate from providers. [`option-variants`](../docs/option-variants.md)
- [ ] Windows CI exercises all three runtimes. [`windows-ci-full-matrix`](../docs/windows-ci-full-matrix.md)
- [ ] Local `dotnet test` on Linux. [`linux-local-dev`](../docs/linux-local-dev.md)

## Coverage

Start vscode "Coverage Gutters: Watch", then run:

```bash
dotnet test --collect:"XPlat Code Coverage" -- DataCollectionRunSettings.DataCollectors.DataCollector.Configuration.Format=lcov
```

## Testing in Docker

Not yet supported on Linux, see [Future Work](../README.md#future-work)
