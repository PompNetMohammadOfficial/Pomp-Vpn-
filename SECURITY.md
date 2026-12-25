# Security policy

## Reporting a vulnerability

Please do not publish exploitable vulnerabilities, private keys, access tokens,
subscription URLs, user configurations or personal data in public issues.

Use GitHub's private vulnerability reporting feature for this repository
(if enabled). If it is unavailable, contact the maintainer through the
support channel listed on the official Pomp VPN portal:
https://pompnetmohammadofficial.github.io/Pomp-Vpn/

Include the affected version/commit, Android version, device model where
relevant, impact, and safe reproduction steps. Redact identifiers and
credentials from logs.

## Secrets and signing
- Never send a keystore or signing password in chat, issues or pull requests.
- Store release signing material only in GitHub Actions Secrets.
- The release workflow must verify the configured certificate fingerprint.
- A debug APK or unsigned APK is not an official production release.

## Scope
This policy covers this repository and the Pomp VPN Android application.
Third-party components retain their own security processes and licenses.
