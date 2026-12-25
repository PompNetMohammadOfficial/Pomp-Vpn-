# Source provenance and project identity

Pomp VPN is a downstream, independently branded Android application
maintained in this repository by POMP NET MOHAMMAD.

- Destination repository: https://github.com/PompNetMohammadOfficial/Pomp-Vpn-
- Working branch: `pompnet-branding`
- Upstream project: https://github.com/justVisiting992/WayOut
- Application ID: `com.pompnetmohammad.vpn`
- Product name: Pomp VPN
- Public portal: https://pompnetmohammadofficial.github.io/Pomp-Vpn-/
- Releases: https://github.com/PompNetMohammadOfficial/Pomp-Vpn-/releases

This is a fork/rebrand, not a claim that the upstream project or its
third-party components were originally written by POMP NET MOHAMMAD.
Upstream copyright notices, AGPL-3.0-only terms, third-party notices
and component licenses must remain available. See `NOTICE`,
`LICENSE`, `FORKING.md`, `TRADEMARKS.md` and `licenses/`.

## Verification boundary

CI has previously completed unit tests and debug APK build/ABI checks
for a specific commit. That does not prove installation, live VPN
connectivity, update compatibility, or production signing on a phone.
The signed-release workflow requires repository Actions secrets and
must verify the certificate fingerprint before publishing. Until a
signed release exists, the project must be described as pre-release.

Do not put private keystores, signing passwords, access tokens, user
configurations, subscription URLs, or private keys in this repository.
