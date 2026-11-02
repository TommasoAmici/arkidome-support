# Security

## Reporting a problem

Email **security@example.invalid** *(placeholder until it is published)*. Please do not open a public issue or
discussion for anything that could put other musicians at risk.

Say which version you used (*Help > Copy Diagnostics* gives it), what you found and how to make it happen. You
will get a reply within 3 working days saying whether it was reproduced and what happens next. Please give us
90 days, or until a fix has shipped if that is sooner, before you publish details. Credit is given in the release
notes unless you would rather stay anonymous.

In scope: the Clap Studio app and its updater, the helpers it ships (the VST3 plug-in host), the crash report
endpoint and the licence service. Out of scope: third-party VST3 plug-ins, GitHub itself, and problems that need
someone already in control of the Mac.

## Supported versions

Only the latest release receives fixes; a fix always ships as a new version. Every version is supported until the
next one is released, and Clap Studio receives security fixes for at least **5 years after its first sale**
(as the Cyber Resilience Act expects for software of this kind). The end of that period will be announced on the
website and in the app at least a year ahead. *(Start date to fill in at the first sale.)*

## What happens after a report

The seller, a sole proprietor in the Netherlands, handles every report personally.

1. **Day 0, on receipt:** acknowledge, reproduce, and judge severity. Ask: is it being **actively exploited**
   (someone has used it against a real user), and does it affect the app, the updater, or a server?
2. **Fix:** a fix for an actively exploited or critical problem aims to ship within **7 days**, others in the next
   regular release. Releases are published by pushing a version bump to `main` (`.github/workflows/release.yml`).
   The app checks for updates when it opens and once a day, verifies the checksum and code signature and installs
   the update after one click, so most users have it within a day or two.
3. **Tell users:** the release notes say what was fixed and whether to update now. For a severe problem, also the
   website and a pinned post in the public repository.
4. **Close:** credit the reporter, keep a short private record (dates, versions affected, fix version, what was
   reported to whom) for at least 10 years.

## Cyber Resilience Act reporting (from 11 September 2026)

An **actively exploited vulnerability** in Clap Studio, or a **severe incident** affecting its security (for
example a compromised update server or signing key), must be reported through ENISA's
[Single Reporting Platform](https://www.enisa.europa.eu/topics/product-security/vulnerability-services/eu-incident-response-and-cyber-crisis-management/single-reporting-platform-srp).
It goes to the CSIRT designated as coordinator in the Netherlands (where the seller is established) and to ENISA.
The clock starts when the seller **becomes aware** of it:

| Deadline | Report |
| --- | --- |
| **24 hours** | Early warning: what is affected, whether it is being exploited, and the member states where users are, if known. |
| **72 hours** | Notification: the vulnerability or incident, what has been done, what users should do, and how sensitive the information is. |
| **14 days** after a fix or mitigation is available (vulnerability) / **1 month** after the notification (severe incident) | Final report: description and severity, root cause, the fix, and for an incident the threat and its impact. |

Inform affected users without undue delay as well, with what they should do (usually: update).

Keep the platform account and this page's process ready before the first sale; a weekend or a holiday does not
pause the 24 hours. Sources:
[CRA reporting obligations](https://digital-strategy.ec.europa.eu/en/policies/cra-reporting),
[Cyber Resilience Act](https://digital-strategy.ec.europa.eu/en/policies/cyber-resilience-act).

## Planned for 11 December 2027

The Cyber Resilience Act's main obligations apply from 11 December 2027. They are not needed for the first sale,
but plan for them:

- a cybersecurity risk assessment of the app, the updater and the servers, kept up to date;
- technical documentation: design, the update process, a software bill of materials (Swift package and the
  vendored VST3 headers, Rust crates on the servers), and how vulnerabilities are handled (this page);
- conformity self-assessment (the default category, module A), the EU declaration of conformity and the CE
  marking for software (on the website and in *About*);
- the support period stated where the product is sold;
- secure defaults and security updates kept separate from feature updates where possible.
