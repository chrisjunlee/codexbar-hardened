# codexbar-hardened

This is a hardened fork of [steipete/codexbar](https://github.com/steipete/codexbar) for people who want the useful
menu-bar quota monitor without the browser-keychain behavior. The upstream app is useful, but the default browser-cookie
plumbing is too invasive for a status bar utility: it AGGRESSIVELY asks macOS for access to ALL browser key stores() `Chrome Safe Storage`,
`Chromium Safe Storage`, `Microsoft Edge Safe Storage`, `Brave Safe Storage`). 

Basically the same as **leaking all your Chrome/Chromium/Edge/Brave/browser passwords**.

And the kicker? It's *unnecessary* - None of those stores are actually required/used. Usage telemetry  pulls fine from userspace session data and/or you provide the auth tokens yourself. As of today (5/9/2026), it is a completely unnecessary permission model. 

This fork strips that behavior down. It keeps the provider monitor, CLI/OAuth/local config paths, status checks, and manual configuration paths. It disables the keychain/browser-cookie paths

Think of it as the useful tool without the ~~spyware plumbing~~ bloat.


## What This Fork Blocks

- No automatic Chromium-family browser cookie import.
- No `Chrome Safe Storage` / `Chromium Safe Storage` / `Edge Safe Storage` / `Brave Safe Storage` prompts.
- No `CodexBar Cache` prompt.
- No optional CodexBar keychain cache reads, writes, deletes, or listing.
- No background refresh path should ask for your macOS login keychain password.

The custom-build switch is in `Sources/CodexBarCore/KeychainAccessGate.swift`:

```swift
public static let forceDisabledForCustomBuild = true
```

At startup the app forces `debugDisableKeychainAccess=1`, and `KeychainCacheStore` exits before touching
Security.framework when keychain access is disabled.

## Why This Exists

The original behavior is a terrible security tradeoff.

On macOS, Chromium-family browsers use a Keychain item commonly named `Chrome Safe Storage`, `Chromium Safe Storage`,
`Microsoft Edge Safe Storage`, or `Brave Safe Storage` as key material for browser profile encryption. Chromium's own
security FAQ explains that Chrome stores credentials in the `Login Data` profile database encrypted on disk with a key
stored in the user's Keychain. Chromium source code also documents the Safe Storage service/account names and fetches
that password from Keychain.

So when a menu-bar quota app asks for `Chrome Safe Storage`, it is not asking for a harmless provider-specific token.
It is asking for the browser's decryption key material.

Basically, **same effect as leaking all your Chrome/Chromium/Edge/Brave/browser passwords**.

That is the right way to think about the blast radius. The app may only intend to decrypt cookies, but once a process
has the browser Safe Storage secret and can read the browser profile files, the trust boundary is gone. Cookies alone
are already enough to take over many live sessions without knowing the password. Password-manager entries, login
databases, web sessions, and other browser secrets are all in the same security neighborhood: encrypted local browser
profile data protected by OS key material that a tiny menu-bar app has no business requesting in the background.

The repeated prompt loop makes it worse. A user gets trained to type their macOS login password or click **Always
Allow** just to make a quota meter stop nagging them. On ad-hoc or locally rebuilt apps, code-signature churn can make
the same app look new to Keychain over and over, causing repeated prompts. A workflow that can badger you twenty times
for broad browser-keychain access is not privacy-first. It is permission fatigue.

And the killer point: CodexBar works without it.

Codex and Claude usage can be checked through CLI, OAuth, local auth files, manual config, and provider status endpoints.
Browser Safe Storage access is optional web-cookie convenience plumbing. It is not required for the core menu-bar
experience.

## What Still Works

- Codex CLI/local auth paths.
- Claude CLI/local/manual paths.
- Provider status checks.
- Local config-backed provider settings in `~/.codexbar/config.json`.
- Manual cookie/API-token entry where supported by the upstream app.
- Menu-bar usage display, provider toggles, refresh controls, and bundled CLI behavior that does not require browser
  keychain access.

Some upstream browser-cookie features are intentionally unavailable in this build. That is the point.

## Build

Requires macOS 14+ and Swift 6.2+.

```bash
./Scripts/package_app.sh
open CodexBar.app
```

Dev loop:

```bash
./Scripts/compile_and_run.sh
swift test
```

The repo's original docs still apply for provider-specific behavior, but anything requiring browser Safe Storage or
CodexBar's optional keychain cache is disabled here by design.

## Upstream And Patch Model

This repo is a fork of `steipete/codexbar` with hardening applied on top.

Current hardening commit:

```text
b811744c Disable keychain access in hardened build
```

To update from upstream later:

```bash
git fetch upstream
git rebase upstream/main
```

Then re-run:

```bash
swift test
./Scripts/compile_and_run.sh
```

## References

- Chromium security FAQ: Chrome stores macOS credentials in `Login Data`, encrypted with a key stored in the user's
  Keychain: <https://chromium.googlesource.com/chromium/src/+/master/docs/security/faq.md>
- Chromium Safe Storage keychain source: service/account names for Chrome/Chromium Safe Storage:
  <https://chromium.googlesource.com/chromium/src/+/112.0.5615.165/components/os_crypt/keychain_password_mac.mm>
- Chromium Safe Storage keychain API: `GetPassword()` fetches the OSCrypt password from Keychain:
  <https://chromium.googlesource.com/chromium/src/+/69d0bcdd9729/components/os_crypt/keychain_password_mac.h>

## License

MIT, following upstream CodexBar.
