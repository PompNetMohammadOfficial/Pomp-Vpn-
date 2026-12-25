# Contributing to Pomp VPN

Thank you for helping improve Pomp VPN.

## Before opening a change
- Read [README.md](README.md), [README.fa.md](README.fa.md), [LICENSE](LICENSE), [NOTICE](NOTICE), [FORKING.md) and [TRADEMARKS.md](TRADEMARKS.md).
- Keep upstream copyright notices and every third-party license intact.
- Do not remove attribution or present upstream code as newly authored by POMP NET MOHAMMAD.
- Never commit keystores, signing passwords, API tokens, private subscription links, personal configuration files or generated credentials.

## Changes
1. Make a focused branch from `pompnet-branding`.
2. Explain the user-visible change and any compatibility impact.
3. Run the relevant Android unit tests and APK verification.
4. Update Persian and English documentation when behavior changes.
5. Include evidence for claims about installation, networking or VPN connectivity.

## Pull requests
- Target `pompnet-branding` unless the maintainers explicitly request another base.
- Keep a PR in Draft while tests or device validation are incomplete.
- Do not publish a release or change the signing identity without maintainer approval.
- Never merge a release-critical change with failing checks.

## Device testing
CI build success is not a substitute for installing the APK on a real device and testing connect, disconnect, network handover, subscriptions and update behavior.
