# Hardened-AI
Modern security standards for the AI era. A framework for isolating AI execution and hardening
development environments against threats.

---

## Pillar 1: Secure AI Usage

**Problem:** AI tools are often used inefficiently and insecurely in software development. In
practice, usage often falls into two extremes: some users only trust the AI with small,
hand-selected snippets copied into chat windows, while others install AI agents directly on their
primary machines and grant them far more access than they should have.

**Solution:** Give the AI controlled access inside a predefined, secure environment. This improves
efficiency without relying on trust or constant manual oversight.

**Motto:** *Give it a safe place to run.*

→ [**View Secure AI Usage Guide**](pillar1/README.md)

---

## Pillar 2: Environment Hardening

**Problem:** AI-driven exploits make software-only perimeters unreliable. A compromised machine
results in stolen credentials and persistent access.

**Solution:** Assume the device will be targeted. Protect identity and data through hardware-bound
security and strict "at-rest" encryption.

**Motto:** *Give the attacker nothing to find.*

→ [**View Environment Hardening Guide**](pillar2/README.md)