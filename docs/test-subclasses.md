# test-subclasses

Blocked by: [runtime-provider](runtime-provider.md)

Move every `[TestMethod]` into an abstract base class.
Each runtime is a tiny `[TestClass]` subclass that supplies its provider.

```csharp
public abstract class ProducerSamples {
  protected abstract IRuntimeProvider Provider { get; }
  [TestMethod] public void Simple() => Check("Simple.cs");
}
[TestClass] public class MonoSamples : ProducerSamples { /* Provider => new MonoProvider() */ }
```

Pros:
- Test names include the runtime (`MonoSamples.Simple`), and `--filter ClassName~Mono` works.
- A base `[ClassInitialize]` can `Assert.Fail` on a missing tool: setup failure, not skip.
- Adding a runtime needs no test changes.

Cons:
- Excluding unsupported OS combinations needs either not defining the class or an MSTest OS-condition attribute; I haven't verified the latter exists in the repo's MSTest version.
- Inherited `[TestMethod]` discovery should be confirmed with a zero-case check (zero tests collected must fail).

Alternative: [`[DynamicData]`](https://www.meziantou.net/mstest-v2-data-tests.htm) with provider × sample rows (replaces an old `DataTestMethod` MAYBE in `AssemblyBytesTests`).
Fewer classes, but loses per-runtime filtering and the class-level setup hook.
