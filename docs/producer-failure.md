# producer-failure

Blocked by: [runtime-provider](runtime-provider.md)

Throw a dedicated `ProducerException` when a compiler or assembler fails, distinct from assertion failures in the parser.
Today `RunProcess` uses `Assert.AreEqual(0, exitCode)`, so a `csc` failure and a parser failure look the same.

Pros:
- Failure triage: "producer failed" versus "`Lib` is wrong".
- Small change once providers own the process calls.

Cons:
- MSTest reports both as failures; the distinction is only in the exception type and message.
- Runtime execution failure stays out of scope (generated binaries are not run), so only two kinds exist.
