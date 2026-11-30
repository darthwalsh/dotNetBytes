# runtime-provider

Blocked by: none

Extract an `IRuntimeProvider` per runtime (Modern, Framework, Mono) that owns compiler, assembler, and reference assembly discovery.
Tests ask a provider for an artifact and never locate `csc`, `ilasm`, or `mscorlib.dll` themselves.

```csharp
interface IRuntimeProvider {
  string Name { get; }
  bool IsSupportedOnCurrentPlatform { get; }
  string ToolIdentity { get; }
  string Compile(Sample sample, CompilerOptions options);
  string Assemble(Sample sample, AssemblerOptions options);
}
```

Pros:
- Removes the `RuntimeInformation.IsOSPlatform` branching in `AssemblyBytesTests`.
- Adding a runtime (for example WebAssembly-based) is one new class.
- `wip-mono`'s `BuildTools.cs` is a head start.

Cons:
- `wip-mono` hardcodes netcoreapp3.1 paths and stubs `ilasm.bat`, so it needs real rework.
- Roslyn-with-Framework-refs on Windows needs the VS probing from `FindCsc`, which is fragile.
- Runtime targeted when producing is a separate axis from runtime executing; the interface must not conflate them.

Replaces the old per-OS plan in `AssemblyBytesTests` ("OSX use dotnet core; MAYBE Linux use mono; Windows use .NET Framework"), which tied the OS to the runtime.
Also replaces the commented-out `runtime.TODO.Microsoft.NETCore.ILAsm` placeholder for Windows in `Tests.csproj`.
Also replaces the README "Get mono testing working" item.

Open: exact compiler/assembler combination per provider (Roslyn + net10 refs, Roslyn + Framework refs, `mcs` + Mono `ilasm`, NuGet `ilasm`).
