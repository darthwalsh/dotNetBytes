# windows-ci-full-matrix

Blocked by: [runtime-provider](runtime-provider.md), [test-subclasses](test-subclasses.md)

Windows AppVeyor job runs Modern, Framework, and Mono classes.
Config is in the AppVeyor project UI, not in the repo (see [`AGENTS.md`](../AGENTS.md)).

Pros:
- One job covers the whole matrix; no macOS or Linux CI needed.
- CI stays the source of truth.

Cons:
- Mono and its `ilasm` must exist on the AppVeyor Windows image or be installed in UI build steps; I haven't verified the image has them.
- UI-only config isn't reviewable in a PR. A repo `appveyor.yml` was tried and never applied.
- macOS CI was once a README "Future work" idea ([AppVeyor macOS image software](https://www.appveyor.com/docs/macos-images-software/)); policy says Windows covers the matrix, so it's optional.
- Free-tier hosting options were noted at [free-for-dev CI/CD](https://github.com/jixserver/free-for-dev?tab=readme-ov-file#ci--cd).
