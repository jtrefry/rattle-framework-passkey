<p align="center">
  <img src="docs/brand/banner.jpg" width="100%" alt="rattle-framework-passkey: Sign in with a passkey. No password to steal. The picture is of Eclipse, a black and gold rattlesnake under a solar eclipse.">
</p>

<h1 align="center">rattle-framework-passkey</h1>

<p align="center">
  <b>Passkey sign-in for <a href="https://github.com/anthropics/rattle">Rattle</a>: a fingerprint, a face scan or a security key instead of a password.</b>
</p>

<p align="center">
  <a href="https://github.com/jtrefry/rattle-framework-passkey/actions/workflows/test.yml"><img src="https://github.com/jtrefry/rattle-framework-passkey/actions/workflows/test.yml/badge.svg?branch=main" alt="Tests"></a>
  <img src="https://img.shields.io/badge/never_panics-proved-12a071" alt="Never panics: proved">
  <img src="https://img.shields.io/badge/status-research_preview-orange" alt="Status: research preview">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
</p>

<p align="center">
  <a href="#the-design">The design</a> · <a href="#an-example">Example</a> · <a href="#what-is-included">What is included</a> · <a href="#how-do-i-add-this-library-to-my-app">How do I add this library to my app?</a> · <a href="https://github.com/jtrefry/rattle-framework">All libraries</a>
</p>

## The design

With a passkey, people sign in with a fingerprint, a face scan or a security key instead of a password. Signing in has two steps:

1. The server sends the browser a random challenge.
2. The person's device signs the challenge, and the server checks the signature with a public key that it saved when the passkey was created.

This library creates the challenges and checks the answers. Your app stores the public keys and decides how the browser and server exchange messages.

**Building an app?** Start with a framework: [rattle-framework-web](https://github.com/jtrefry/rattle-framework-web) for websites, or [rattle-framework-api](https://github.com/jtrefry/rattle-framework-api) for JSON APIs. You can add this library to either one.

## Why it is built this way

Passwords can be guessed, reused and stolen. A passkey cannot be typed into a fake website, because the device will only use it on the site it was made for. Your server stores only public keys, which are useless to someone who steals them.

The checks behind passkeys have many steps, and skipping one can make sign-in unsafe. This library does all of them. It does not depend on a web server, so you can use it with any app.

## An example

These three functions are the server's part of signing up and signing in. The first creates a challenge. The other two check what the browser sends back.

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

In the browser, use `navigator.credentials.create` to make a new passkey and `navigator.credentials.get` to sign in. CI builds this program on every change, and the compiler proves that it cannot panic.

## What is included

| Name | What it does |
|---|---|
| `Passkeys::new(origin, key)` | Sets up the checks for one website, with a secret key of at least 32 bytes |
| `issue(purpose)` | Creates a challenge to send to the browser |
| `register` | Checks a new passkey and returns what your app should save: its ID and its public key |
| `verify` | Checks a sign-in against the public key that you saved. It also says whether the passkey is backed up |
| `redeem(purpose, challenge)` | Uses up a challenge without a passkey. This lets you create a one-time token, such as proof that someone has just signed in |
| `site()` | The host name that the browser asks for |
| `Passkey::backed_up` | Whether the passkey is backed up. If not, losing the device means losing the passkey, so you could ask the person to add a second one |
| `PasskeyError` | The reason an answer was refused, in words you can show to people |

## Set up the browser side

- Ask for `alg: -7` (ES256) and `attestation: "none"`.
- Set `userVerification: "required"` and `residentKey: "required"`.
- Send binary values as base64url. For a new passkey, use `response.getAuthenticatorData()`.

**Choose your domain name before you launch.** A passkey works only on the domain where it was created, and it cannot be moved to another one.

**Ask for a passkey again before someone changes their passkeys.** Otherwise a thief with a stolen session cookie could add their own. You can use `issue` and `redeem` to connect the two steps.

## What it checks

- **The website.** An answer that was made for another site, or inside a frame on another site, is refused. This is what stops phishing.
- **The person.** The device must have checked a fingerprint, a face or a PIN.
- **The challenge.** Each one works once, for one purpose, for five minutes.
- **The signature.** It supports ES256, which nearly every device uses.

The library does not check which company made the device. It also ignores signature counters, because passkeys that sync between devices always report zero.

## If you run more than one server

The list of used challenges is kept in memory. If you have two servers, or you restart one, a challenge could be used a second time within its five minutes. To prevent that, run one process for each website, or make sure both steps of a sign-in go to the same server.

## How do I add this library to my app?

You can add this library with the rattle-framework script, or by hand. If you created your app with [rattle-framework](https://github.com/jtrefry/rattle-framework/blob/main/docs/start.md), the script adds this library and any other libraries that it needs. Run this command in the app's folder:

```sh
python3 libs/rattle-framework/scripts/app.py add passkey
```

If you set up your app by hand, clone this library next to the other libraries. The Bazel module name is `rattle_framework_passkey`. Add this to `MODULE.bazel`, and add `@rattle_framework_passkey//:passkey` to the `deps` in `BUILD.bazel`:

```
bazel_dep(name = "rattle_framework_passkey")
local_path_override(
    module_name = "rattle_framework_passkey",
    path = "../rattle-framework-passkey",
)
```

This library also needs `rattle-framework-base`, `rattle-framework-json`, and `rattle-framework-crypto`. [Start an app](https://github.com/jtrefry/rattle-framework/blob/main/docs/start.md) explains how to clone those libraries, and how to get a listed library from the unofficial community registry.

## See it in a real game

[![A hiker on a forest path at a coiled golden rattlesnake, with a red ring that shows how far it can bite.](https://raw.githubusercontent.com/jtrefry/rattle-trail/main/docs/images/trail.jpg)](https://rattletrail.com)

**[Play Rattle Trail now](https://rattletrail.com)**, free in your browser. It is a multiplayer 3D game, and the showcase for the whole family. Its players keep their accounts with this passkey code. The [game's code](https://github.com/jtrefry/rattle-trail) is open too.

## Before you use it in production

- **Rattle is a research preview.** Anthropic says that it has not been security audited and should not be used in production. The same is true of this library.
- **Know what the proof covers.** The compiler proves that this library is memory safe and can never panic. It also proves that passkeys are only made for an address that starts with `https://`, or for `http://localhost` with or without a port, and that a key with fewer than 32 bytes is always refused. And it proves that the data of a device only passes if it was made for your site, and if the device saw a person and checked who it is. For everything else, we use tests to check that the library does the right thing. [Rattle's threat model](https://github.com/anthropics/rattle/blob/main/rattle/docs/THREAT_MODEL.md) explains what the proofs assume.
- **Running out of memory** still stops the program.

## More

This is one of the small libraries that make up [rattle-framework](https://github.com/jtrefry/rattle-framework). Its documentation explains [the goals](https://github.com/jtrefry/rattle-framework/blob/main/docs/goals.md), [how the libraries fit together](https://github.com/jtrefry/rattle-framework/blob/main/docs/dependencies.md), and [every feature you can use today](https://github.com/jtrefry/rattle-framework/blob/main/docs/features.md).

To work on this library, start with [AGENTS.md](AGENTS.md). Run the tests with `bazel test //...` on x86-64 Linux.

The snake at the top is Eclipse. It was drawn with the tools of [Rattle Trail](https://github.com/jtrefry/rattle-trail), and is not in the game yet.

MIT License. See [LICENSE](LICENSE). An independent project, not affiliated with Anthropic.
