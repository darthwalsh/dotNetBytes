# artifact-cache

Blocked by: [runtime-provider](runtime-provider.md) (needs `ToolIdentity`)

Replace the mtime-only `ShouldCompile` check and the `*.exe` files sitting in `Tests/` with a gitignored `.artifacts/<provider>/` cache.

Key: hash of source bytes, provider name, `ToolIdentity` (compiler file version or binary hash), reference pack directory, and normalized options.
Filename keeps a readable prefix: `Simple.optimize.noconfig.<hash8>.exe`.

Pros:
- Changing compiler, framework, or options can never reuse a stale binary.
- Windows and macOS builds of the same sample stop colliding by name.

Cons:
- Hashing the compiler binary on every run costs a little; version string is cheaper but weaker.
- Old `Tests/*.exe` files must be deleted once (already gitignored).
- Cache never evicts; `.artifacts/` grows until cleaned by hand.
