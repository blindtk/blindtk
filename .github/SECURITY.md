# Security Policy

This repository is Daniel Malaco's GitHub profile: a `README.md`, five
SVGs generated into `assets/`, and three workflows
(`.github/workflows/update-profile-widgets.yml`,
`.github/workflows/security.yml`,
`.github/workflows/security-scorecard.yml`) that keep it updated and audited. There
is no application or user data here — the relevant surface is the CI/CD
chain itself: `update-profile-widgets.yml` runs with `permissions:
contents: write` in the job that commits, and its `generate` job runs
third-party code (the stats action, the trophy generator) before that.

## Threat model

**Reviewed:** 2026-12-26. Updated in the same PR that changes a workflow's
permissions or what it runs.

What is protected is the profile itself: what it says in the owner's name, and
the token that can change it.

| Path | What stops it |
| --- | --- |
| The stats action or the trophy generator is compromised | Pinned by SHA; the `generate` job that runs them has a read-only token |
| What they generate is bad | It reaches `main` only through a PR a person approves after looking at the images |
| A workflow gains permissions | `permissions: {}` by default; `zizmor` is a required check |
| A secret is committed | `gitleaks` on every push and PR |

Accepted: a compromised generator can still draw something wrong in an SVG,
and the approval is what catches it.

## How to report a vulnerability

Report **privately**, never in a public Issue (an Issue exposes the flaw
to everyone before it's fixed):

- Through the contact page: <https://danielmala.co/contactos/>

Also see the site's `security.txt`
([`/.well-known/security.txt`](https://danielmala.co/.well-known/security.txt)),
in [RFC 9116](https://www.rfc-editor.org/rfc/rfc9116) format.

Include, if possible: what you found, steps to reproduce, and the impact
you'd assign it.

## What to expect

- Response typically within **24–48h, on business days**.
- We ask for coordinated disclosure: give time to fix before going public.

## Out of scope

Automated scanner reports with no demonstrable impact (e.g., a missing
action pin that's already been fixed, a third-party badge that's
offline). See [`blindtk/personal-site`](https://github.com/blindtk/personal-site)
for the full security policy covering the site and the Worker.
