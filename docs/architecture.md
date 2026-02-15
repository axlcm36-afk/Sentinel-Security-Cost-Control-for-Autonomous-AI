# Sentinel Architecture

This document describes the high-level architecture of Sentinel and how its
components interact to provide security and cost control for autonomous AI agents.

---

## Design Goals

Sentinel is built around the following principles:

- **Local-first** — no external dependencies or telemetry
- **Runtime-agnostic** — works with different autonomous AI frameworks
- **Explicit control** — all agent actions are observable and enforceable
- **Modular** — components can evolve independently
- **Fail-safe by default** — restrictive behavior is preferred over permissive

---

## High-Level Overview

Sentinel acts as an **interception and control layer** between an autonomous AI
agent and the system resources it can access.

