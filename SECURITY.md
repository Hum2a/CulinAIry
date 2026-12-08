# Security policy

## Supported versions

CulinAIry is a personal project. Security fixes are applied on `master`. There are no versioned releases.

| Branch  | Supported |
| ------- | --------- |
| master  | Yes       |

## Reporting a vulnerability

Please do not open a public issue for a security problem.

Report it privately to the maintainer, Humza Butt ([Hum2a](https://github.com/Hum2a)), using [GitHub private vulnerability reporting](https://github.com/Hum2a/CulinAIry/security/advisories/new) on this repository. If that form is unavailable, contact Humza through his GitHub profile and describe the issue without including exploit detail in a public place.

Include:

- The affected area (client, API, Firebase rules, or dependency)
- What an attacker can do
- Steps to reproduce, with secrets removed

You should receive an acknowledgement within a few days. Please give the maintainer time to confirm and fix the issue before disclosing it publicly.

## Handling credentials

The API expects an OpenAI key and a Firebase Admin service account outside the repository. Do not commit `.env` files, service-account JSON, or live keys. If a credential was committed, rotate it in the provider console and then open a private report.
