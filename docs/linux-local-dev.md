# linux-local-dev

Blocked by: [runtime-provider](runtime-provider.md)

`dotnet test` works on Linux with Modern and Mono providers.
Today the producer code throws `NotImplementedException` on Linux.

Also covers a unit test layer in the `Dockerfile` once Linux is supported (see the [`linux` branch diff](https://github.com/darthwalsh/dotNetBytes/compare/main...linux)).
Linux local development was also a README "Future work" item ("Could add linux, for docker development").

Pros:
- Enables the Docker test layer.
- Picks up `devcontainer.json` and `build.sh` from the `linux` branch.

Cons:
- `Tests.csproj` had a commented-out `runtime.TODO.Microsoft.NETCore.ILAsm` reference for Linux (package name and version were never chosen).
- Mono install on Linux is a distro step (`build.sh` on `linux` uses an old xenial apt source).
- Local only; CI is Windows, so this protects no merges.
