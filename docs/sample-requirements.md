# sample-requirements

Blocked by: [runtime-provider](runtime-provider.md) (providers must expose capabilities)

Samples declare what a producer needs, as comments in the first lines of the sample:

```csharp
// requires: csharp>=12
// requires: os=windows
```

A provider that doesn't meet a declared requirement doesn't run that sample.
This is distinct from a missing runtime, which fails.

Pros:
- Requirement lives next to the code that needs it, so it can't drift.
- Keeps one shared sample set across providers.
- A Mono compile failure on a new C# feature isn't misread as a parser regression.

Cons:
- Needs a small header parser, plus each provider declaring its maximum C# version.
- Need to look up what C# version `mcs` actually supports before encoding numbers.
- "Not run" shows up as skipped or inconclusive; the report must make the reason visible.

Alternative: a sidecar manifest (`samples.json`). Keeps `.cs` files clean, but separates the requirement from the sample.
