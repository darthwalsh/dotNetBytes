# option-variants

Blocked by: [test-subclasses](test-subclasses.md)

Keep compiler options (`/platform:x86`, `/t:library`, `/res:`) separate from providers.
Run a small list of option variants of `Simple.cs` on every provider, not every sample × option × provider.

Pros:
- Matrix stays additive instead of multiplicative.
- Today `Platformx86` and `Library` are mixed in with the sample tests.

Cons:
- Some options differ per compiler (`mcs` flags differ from Roslyn); the provider has to translate or reject them.
- Choosing the variant list is a judgment call.
