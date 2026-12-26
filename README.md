<p align="center">
  <img src="docs/brand/banner.jpg" width="100%" alt="rattle-passkey: Sign in with a passkey. No password to steal. The picture is of Eclipse, a black and gold rattlesnake under a solar eclipse.">
</p>

<h1 align="center">rattle-passkey</h1>

<p align="center">
  <b>Passkey sign-in for <a href="https://github.com/anthropics/rattle">Rattle</a>, in two steps, with no web server in it.</b>
</p>

<p align="center">
  <a href="https://github.com/jtrefry/rattle-passkey/actions/workflows/test.yml"><img src="https://github.com/jtrefry/rattle-passkey/actions/workflows/test.yml/badge.svg?branch=main" alt="Tests"></a>
  <img src="https://img.shields.io/badge/never_panics-proved-12a071" alt="Never panics: proved">
  <img src="https://img.shields.io/badge/status-research_preview-orange" alt="Status: research preview">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
</p>

<p align="center">
  <a href="#an-example">Example</a> · <a href="#what-is-in-it">What is in it</a> · <a href="#what-it-checks">What it checks</a> · <a href="#use-it-in-your-app">Use it</a> · <a href="https://github.com/jtrefry/rattle-framework">The whole family</a>
</p>

People sign in with a fingerprint, a face, or a security key. Your app keeps a public key, which is of no use to a thief.

**Building an app?** Start one level up, where more is done for you: [rattle-web](https://github.com/jtrefry/rattle-web) for websites and web apps, or [rattle-tiny-api](https://github.com/jtrefry/rattle-tiny-api) for JSON APIs. They are frameworks for building with AI, where the compiler checks the work, and this library is one of the parts that you can add.

## An example

```rust
#![dialect(Rust)]
#![never_panics]

use passkey::{Passkey, PasskeyError, Passkeys};

/// Step 1, for both: a challenge that the browser answers. It works once.
pub fn challenge(passkeys: &Passkeys, purpose: &str) -> Result<String, PasskeyError> {
    passkeys.issue(purpose)
}

/// Step 2 of a new account: check what the browser made, and keep the result.
pub fn sign_up(passkeys: &Passkeys, client: &str, device: &str) -> Result<Passkey, PasskeyError> {
    passkeys.register("sign-up", client, device)
}

/// Step 2 of signing in: check it against the key that was kept.
pub fn sign_in(
    passkeys: &Passkeys,
    kept: &Passkey,
    client: &str,
    device: &str,
    signature: &str,
) -> Result<bool, PasskeyError> {
    passkeys.verify("sign-in", &kept.public_key, client, device, signature)
}
```

The browser's side is `navigator.credentials.create` for a new passkey, and `navigator.credentials.get` to sign in. How the two talk is up to your app, so this works with any server. CI builds this on every change, and the compiler proves that it cannot panic.

## What is in it

| Part | What for |
|---|---|
| `Passkeys::new(origin, key)` | Checks for one site, with a secret key of 32 bytes or more |
| `issue(purpose)` | A challenge for the browser to answer |
| `register` | Check a new passkey, and get what to keep: its id and its public key |
| `verify` | Check a sign-in against the public key that you kept. It says whether the passkey is backed up now |
| `redeem(purpose, challenge)` | Take a challenge back without a passkey, as a pass that works once |
| `site()` | The host, which the browser asks for |
| `Passkey::backed_up` | Whether losing the device loses the passkey, so that you can ask for a second one |
| `PasskeyError` | Why an answer was refused, in words that a person can read |

## What to ask the browser for

- `alg: -7`, which is ES256, and `attestation: "none"`.
- `userVerification: "required"` and `residentKey: "required"`.
- Send the parts in base64url. For a new passkey, use `response.getAuthenticatorData()`.

**Choose your domain first.** Passkeys belong to the host for good, and never move to another.

**Ask for a passkey again before a change to somebody's passkeys**, since a stolen session cookie should not be enough for that. `issue` and `redeem` make the pass between the two steps.

## What it checks

- **The site.** An answer made for another site, or inside another site's page, is refused. That is what stops phishing.
- **The person.** The device must have checked a fingerprint, a face, or a PIN.
- **The challenge.** It works once, for its own purpose, for five minutes. It is signed, so the server keeps nothing until an answer passes.
- **The signature**, with an ES256 key, the kind that nearly every device makes.

Used challenges are remembered in memory. So with two servers, or after a restart, one could be used twice within its five minutes. Run one process for each site, or send both steps of one sign-in to the same one.

It ignores the make of the device (attestation), and signature counters too, since passkeys that are synced leave them at zero.

## Use it in your app

In an app that [rattle-framework](https://github.com/jtrefry/rattle-framework/blob/main/docs/start.md) started, this is all:

```sh
python3 libs/rattle-framework/scripts/app.py add passkey
```

In any other, add this to `MODULE.bazel`, and `@rattle_passkey//:passkey` to the `deps` in `BUILD.bazel`:

```
bazel_dep(name = "rattle_passkey")
local_path_override(
    module_name = "rattle_passkey",
    path = "../rattle-passkey",
)
```

Rattle has no package registry, so an app names the folder of each library it uses. It needs `rattle-base`, `rattle-json` and `rattle-crypto` the same way.

## See the family in a live game

[![A hiker on a forest path at a coiled golden rattlesnake, with a red ring that shows how far it can bite.](https://raw.githubusercontent.com/jtrefry/rattle-trail/main/docs/images/trail.jpg)](https://rattletrail.com)

**[Play Rattle Trail now](https://rattletrail.com)**, free in your browser. It is a multiplayer 3D game, and the showcase for the whole family. Its players keep their accounts with this passkey code. The [game's code](https://github.com/jtrefry/rattle-trail) is open too.

## Read this before you ship

- **Rattle is a research preview.** Anthropic says it is not security audited and should not be used in production. The same goes for this library.
- **What is proved:** memory safety, and that no function here can panic, whatever it is given. The rest is tested, not proved. Rattle's [threat model](https://github.com/anthropics/rattle/blob/main/rattle/docs/THREAT_MODEL.md) says what its proofs rest on.
- **Running out of memory** still ends the process.
- **No other keys than ES256**, and no recovery. Think of what a person does who loses the passkey.

## The family

This library is one of many small ones, each with one job, so that an app carries only what it uses. It is built on [rattle-base](https://github.com/jtrefry/rattle-base), [rattle-json](https://github.com/jtrefry/rattle-json) and [rattle-crypto](https://github.com/jtrefry/rattle-crypto), and has no HTTP in it. [rattle-framework](https://github.com/jtrefry/rattle-framework) has [the goals](https://github.com/jtrefry/rattle-framework/blob/main/docs/goals.md), and [how the libraries fit together](https://github.com/jtrefry/rattle-framework/blob/main/docs/dependencies.md).

To work on this library, start with [AGENTS.md](AGENTS.md), and test with `bazel test //...` on x86-64 Linux.

The snake at the top is Eclipse. It was drawn with the tools of [Rattle Trail](https://github.com/jtrefry/rattle-trail), and is not in the game yet.

MIT License. See [LICENSE](LICENSE). An independent project, not affiliated with Anthropic.
