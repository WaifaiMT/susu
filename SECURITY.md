# Security policy

Susu is a **demo and learning project**. It runs on test and sandbox payment keys only and isn't a live money service. Security reports are still very welcome: they make the project better and they're how I learn.

## Reporting a vulnerability

Please **don't open a public issue**. Report it privately through GitHub: **Security → Report a vulnerability** on this repository.

Include what you found, how to reproduce it, and what you think the impact is. I'll reply within a week.

## Scope

In scope: the code in this repository, run locally or from your own deployment.

Out of scope: anyone else's deployment of Susu, the payment providers themselves (Paystack, MTN MoMo), and denial-of-service testing. Only test systems you own.

## What's already in place

See the [threat model](https://github.com/WaifaiMT/susu/wiki/Threat-Model) for how Susu defends against the people in and around a susu group, and [docs/security-tooling.md](docs/security-tooling.md) for the automated checks.
