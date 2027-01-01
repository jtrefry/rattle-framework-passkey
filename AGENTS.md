# Agent notes

- **Before you change anything, read the [framework goals](https://github.com/jtrefry/rattle-framework/blob/main/docs/goals.md) and [how the libraries fit together](https://github.com/jtrefry/rattle-framework/blob/main/docs/dependencies.md).** If a change works against them, stop and raise it.
- Follow the [rules for every library](https://github.com/jtrefry/rattle-framework/blob/main/AGENTS.md).
- Its one job: passkey sign-in, with no HTTP in it. Anything else belongs in another library.
- It may be built on `rattle-framework-json`, `rattle-framework-crypto`, `rattle-framework-base`, and nothing else.
- Every check that WebAuthn asks for needs a test with an answer that fails only that check.
- **Where a passkey can be used is proved,** with `specs.IsAllowed`. Write such a check with `match` and `strip_prefix`, which the proof can follow. It knows nothing about `==` on text or bytes: for bytes that are not secret there is `is_same` in `src/bytes.rt`.
- **The flags of a device are proved.** The contract of `device` says that the site's hash was right, and that the device saw a person and checked who it is. `specs/Lib.antt` has the numbers.
- `scripts/passkey_fixture.mjs` makes the signed answer in the tests, with OpenSSL through Node.
- `README.md` shows `examples/steps.rt`. CI fails if they differ.
- A change is done when `bazel test //...` passes on Linux.
