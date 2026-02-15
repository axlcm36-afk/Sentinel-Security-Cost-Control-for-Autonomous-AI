# Security Policy

Sentinel is designed as a security and cost-control layer for autonomous AI systems.
Security is a core concern of this project, and responsible disclosure is encouraged.

---

## Reporting a Vulnerability

If you believe you have found a security vulnerability in Sentinel, please **do not**
open a public GitHub issue.

Instead, use one of the following options:

- Open a **GitHub Security Advisory** for this repository
- Contact the maintainer privately via GitHub

We aim to acknowledge valid reports within **72 hours** and provide a remediation
timeline when appropriate.

---

## Scope

This security policy applies to the following components:

- Sentinel Core
- Sentinel Ledger
- Sentinel Guard
- Sentinel Policy engine
- Configuration and policy parsing logic

User-specific configurations, third-party integrations, and external runtimes
are outside the scope of this policy.

---

## Supported Versions

At this stage, Sentinel is in **early development**.

Security fixes will be applied to:
- The `main` branch
- The most recent tagged release (once releases are published)

---

## Security Philosophy

Sentinel follows these security principles:

1. **Local-first execution** — no telemetry or external data collection
2. **Explicit permissions** — all actions are observable and controllable
3. **Fail-safe defaults** — restrictive behavior is preferred over permissive
4. **Transparency** — security logic is auditable and documented

---

## Disclaimer

This project is provided "AS IS" without warranty of any kind.
Sentinel does not replace proper infrastructure security practices,
sandboxing, or OS-level protections.
