<p align="center">
  <img src="docs/brand/banner.jpg" width="100%" alt="rattle-passkey: Sign in with a passkey. No password to steal. The picture is of Eclipse, a black and gold rattlesnake under a solar eclipse.">
</p>

<h1 align="center">rattle-passkey</h1>

<p align="center">
  <b>Passkey sign-in for <a href="https://github.com/anthropics/rattle">Rattle</a>, in two steps, with no web server in it.</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/status-planned-lightgrey" alt="Status: planned">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
</p>

<p align="center">
  <a href="#an-example">Example</a> · <a href="#what-it-will-do">What it will do</a> · <a href="#until-it-is-here">Until it is here</a> · <a href="https://github.com/jtrefry/rattle-framework">The whole family</a>
</p>

People sign in with a fingerprint, a face, or a security key. Your app keeps a public key, which is of no use to a thief.

**This library is planned. There is no code here to use yet.** [Until it is here](#until-it-is-here) says what to use today.

**Building an app?** Start one level up, where more is done for you: [rattle-web](https://github.com/jtrefry/rattle-web) for websites and web apps, or [rattle-tiny-api](https://github.com/jtrefry/rattle-tiny-api) for JSON APIs. They are frameworks for building with AI, where the compiler checks the work, and this library will be one of the parts that you can add.

## An example

```rust
use passkey::{Passkey, PasskeyError, Passkeys};

/// Step 1, for both: a ticket that the browser signs. It works once.
pub fn ticket(passkeys: &Passkeys, purpose: &str) -> Result<String, PasskeyError> {
    passkeys.issue(purpose)
}

/// Step 2 of a new account: check what the browser made, and keep the result.
pub fn sign_up(passkeys: &Passkeys, client: &str, device: &str) -> Result<Passkey, PasskeyError> {
    passkeys.register("sign-up", client, device)
}

/// Step 2 of signing in: check it against the key that was kept.
pub fn sign_in(passkeys: &Passkeys, kept: &Passkey, client: &str, device: &str, signature: &str) -> Result<(), PasskeyError> {
    passkeys.verify("sign-in", &kept.public_key, client, device, signature)?;
    Ok(())
}
```

The browser's side is one call to `navigator.credentials`. How the two talk is up to your app, so this works with any server.

This comes from a trial of the design, where it was built and proved never to panic. Names may still change before the first release.

## What it will do

| Part | What for |
|---|---|
| `Passkeys::new(origin, key)` | Checks for one site. A passkey made for another site is refused |
| `issue(purpose)` | A ticket for the browser to sign. It works once, for that purpose |
| `register` | Check a new passkey, and get what to keep: its id and its public key |
| `verify` | Check a signature at sign-in |
| `backed_up` | Whether losing the device loses the passkey, so that you can ask for a second one |

## Until it is here

`Passkeys` is in [rattle-web](https://github.com/jtrefry/rattle-web) today, and works.

[What you can use today](https://github.com/jtrefry/rattle-framework/blob/main/docs/features.md) lists every feature of the family and where it is.

## See the family in a live game

[![A hiker on a forest path at a coiled golden rattlesnake, with a red ring that shows how far it can bite.](https://raw.githubusercontent.com/jtrefry/rattle-trail/main/docs/images/trail.jpg)](https://rattletrail.com)

**[Play Rattle Trail now](https://rattletrail.com)**, free in your browser. It is a multiplayer 3D game, and the showcase for the whole family. Its players keep their accounts with the passkey code that moves here. The [game's code](https://github.com/jtrefry/rattle-trail) is open too.

## Read this first

- **Rattle is a research preview.** Anthropic says it is not security audited and should not be used in production. The same will go for this library.
- **Rattle builds on x86-64 Linux.**
- **There is no release date.** [The plan](https://github.com/jtrefry/rattle-framework/blob/main/docs/plan.md) has the order of work.

## The family

This library is one of many small ones, each with one job, so that an app carries only what it uses. It will be built on `rattle-json`, `rattle-crypto`, `rattle-base`. [rattle-framework](https://github.com/jtrefry/rattle-framework) has [the goals](https://github.com/jtrefry/rattle-framework/blob/main/docs/goals.md), and [how the libraries fit together](https://github.com/jtrefry/rattle-framework/blob/main/docs/dependencies.md).

To work on this library, start with [AGENTS.md](AGENTS.md).

The snake at the top is Eclipse. It was drawn with the tools of [Rattle Trail](https://github.com/jtrefry/rattle-trail), and is not in the game yet.

MIT License. See [LICENSE](LICENSE). An independent project, not affiliated with Anthropic.
