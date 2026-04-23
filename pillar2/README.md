# Environment Hardening

Hardware-anchored security and data persistence standards that reduce impact when developer machines or infrastructure are compromised.

## The Problem

AI is accelerating vulnerability discovery at an unprecedented pace. This creates a fundamental mismatch: current systems focus on securing initial authentication but fail to protect post-login access. Most services issue long-lived tokens (days, weeks, or years), creating massive exposure windows.

**Key vulnerabilities:**
- Secrets stored in plaintext files, environment variables, or codebases
- Long-lived access tokens (e.g., 6-hour AWS session—enough to exfiltrate secrets/data)
- Open-source dependencies with insufficient security funding facing AI-powered attacks
- Once compromised, attackers gain broad access because systems prioritize convenience over security

## The Solution

**Assume breach.** Design systems where compromise doesn't mean total loss.

**Best practices:**
- **Hardware-backed security:** Use PIV cards or hardware tokens for authentication
- **Ephemeral credentials:** Data and tokens exist only when actively needed
- **Encryption at rest:** Strong encryption for all sensitive data when not in use

This approach positions you ahead of 99% of developers by minimizing attack surface and blast radius.

---

**Note:** This is ongoing research and not a complete solution. This document captures current understanding and findings, but much more work is needed. This page will be updated as new implementations and protective measures for developer machines, servers, and devices are developed.

## Code Implementations

**Reference implementation:** [envconsul-piv](https://github.com/Warfront1/envconsul-piv) — A powerful solution for securing secrets such as API keys, SSH keys, and passwords using PIV-backed authentication.