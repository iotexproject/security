# IoTeX Web Services Security Policy

This policy covers the websites and web services that IoTeX operates, listed
under [Scope](#scope). The IoTeX node software has its own policy: see
[iotex-core SECURITY.md](https://github.com/iotexproject/iotex-core/security/policy).

**Do not report vulnerabilities in public GitHub issues, pull requests,
discussions, or community channels such as Discord, Telegram, or X.**

## Reporting a vulnerability

Report privately through GitHub Private Vulnerability Reporting:

**<https://github.com/iotexproject/security/security/advisories/new>**

Start the title with the affected service, for example
`[depinscan.io] Stored XSS in news editor`.

A good report includes:

* the affected URL, endpoint, or feature;
* the impact you demonstrated: what an attacker can read, change, or do
  that they should not be able to;
* reproduction steps or a proof of concept;
* any suggested fix;
* how you would like to be credited.

Reports that only quote scanner output, or a missing header, without a
demonstrated impact on the service will be closed.

## Scope

### DePINscan

* `depinscan.io` and `www.depinscan.io`: the website, including signed-in
  developer and team features
* `api.depinscan.io`: the public device and metrics API

### IoTeX Hub

* `hub.iotex.io`: the website, including staking, voting, and rewards
  features

### IoTeX website and docs

* `iotex.io` and `www.iotex.io`: the website, including the blog at
  `iotex.io/blog`
* `docs.iotex.io`: the documentation site

More services will be added here over time. If you are unsure whether a
service is in scope, report it anyway and say so.

### Out of scope

* `iotex-core` node software: use its
  [own policy](https://github.com/iotexproject/iotex-core/security/policy)
* third-party services we use but do not operate, such as hosting
  providers, wallets, and RPC providers; report those to the vendor
* smart contracts and on-chain protocols not operated as part of the
  services above
* missing security headers, cookie flags, or best-practice settings without
  a demonstrated, exploitable impact
* clickjacking on pages without a sensitive state-changing action, and on
  `/widget/*` pages, which are meant to be embedded
* missing SPF, DKIM, or DMARC records; email spoofing
* rate limiting, brute force, or denial of service, unless one cheap
  request causes disproportionate harm
* self-XSS, logout CSRF, and CSRF on actions without security impact
* software version disclosure, banner grabbing, and verbose error pages
  that leak nothing sensitive
* social engineering, phishing, and physical attacks

## Rules of engagement

* Use only accounts and data that you own. Do not access, modify, or delete
  other users' data. If you reach someone else's data by accident, stop,
  do not keep a copy, and tell us in your report.
* Do not degrade the services: no denial of service, no load testing, and
  no automated scanning that sends large volumes of requests.
* Do not use a finding beyond what you need to demonstrate it. For example,
  do not pivot into internal systems or read secrets.
* Keep the details confidential until we have fixed the issue and agreed on
  disclosure with you.

For good-faith research that follows this policy and targets the services
listed above, IoTeX will not initiate legal action based solely on that
research. This policy cannot authorize testing of third-party systems.

## Rewards

We do not run a paid bug bounty program, and we do not pay for reports.
With your permission, we credit you when we publish the advisory.

## What happens after you report

* We aim to acknowledge a report within **3 business days**, and to give an
  initial assessment, including severity, within **10 business days**.
* Confirmed issues are fixed privately. The advisory records the outcome.
  With your agreement, we publish it once the fix is deployed.
* Reports that are out of scope, already known, or without security impact
  are closed with a short explanation.
