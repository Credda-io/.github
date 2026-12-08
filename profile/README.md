<!--
  THE ACHILLES ORGANISATION PROFILE.

  GitHub renders this file at the top of https://github.com/achilleshq. The org
  handle keeps its old name for now; the rename has its own change.

  Keep it short and keep it true. Achilles is pre-release: nothing here may say
  the product is live, free or installable today. No metric, no count, no
  benchmark score. The status line below is the one sentence to edit when that
  changes.

  The wordmark files in ./assets/ are copied byte for byte from the brand kit.
  See assets/README.md. Do not redraw or resize them here.

  banner.svg is no longer shown on this page. It still carries the old name and
  is left in place until someone decides to rebuild or retire it.
-->

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/achilles-wordmark-white-transparent.png">
    <source media="(prefers-color-scheme: light)" srcset="./assets/achilles-wordmark-black-transparent.png">
    <img alt="Achilles" src="./assets/achilles-wordmark-black-transparent.png" width="360">
  </picture>
</p>

<p align="center"><b>Code Security and Quality for the Agentic Era.</b></p>

**Status: pre-release.** Achilles is not sold or installable today. We are
building it with a small group of early teams.

## What we are building

Achilles finds security risks and bugs in software and proposes the fix as a
pull request. Every finding cites the evidence behind it. Every fix comes with a
test that fails before the change and passes after it. A person reviews every
change: Achilles proposes and never merges.

The engine is private. The repositories below are public.

## Public repositories

| Repository | What it is |
| --- | --- |
| [`action`](https://github.com/achilleshq/action) | The launcher for the engine in CI. It fetches the engine and verifies its digest before it runs. |
| [`ci-verdict`](https://github.com/achilleshq/ci-verdict) | Tells a broken test from a broken runner in a failing GitHub Actions run. Zero dependencies. |
| [`repro-check`](https://github.com/achilleshq/repro-check) | Checks whether a bug report holds enough to reproduce it. A zero-dependency linter for issue bodies. |
| [`toolshed`](https://github.com/achilleshq/toolshed) | A practice app with deliberate bugs and vulnerabilities, and a filed report for each. Try a security and QA agent here, not on your own code. Do not deploy it. |
| [`.github`](https://github.com/achilleshq/.github) | This page, and the default contributing, security and support files for the organisation. |

## Security

Report a vulnerability privately to
[security@credda.io](mailto:security@credda.io?subject=Security%20disclosure),
or open a private security advisory on the repository it affects. Never in a
public issue. The full policy is in
[SECURITY.md](https://github.com/achilleshq/.github/blob/main/SECURITY.md).

## Support

For a bug in one of the public repositories, open an issue on that repository.
For anything else, email [support@credda.io](mailto:support@credda.io).
[SUPPORT.md](https://github.com/achilleshq/.github/blob/main/SUPPORT.md) says
which channel handles what.

## Elsewhere

- Website: [achilleshq.ai](https://achilleshq.ai)
- LinkedIn: [linkedin.com/company/achillessec](https://www.linkedin.com/company/achillessec)

Achilles is built by Credda, Inc.
