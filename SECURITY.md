# 🛡️ Security Policy — Neon Overdrive: Roguelite

We take the security and integrity of **Neon Overdrive: Roguelite** seriously. Whether you are playing the game, reviewing the codebase, or compiling from source, we want your environment to remain safe.

---

## 📦 Supported Versions

Security patches and stability updates are applied only to active release lines. Please ensure you are running the latest version available in the [Releases tab](https://github.com/abhijitmld92-boop/Neon-overdrive-roguelite/releases).

| Version | Supported          | Status |
| :--- | :--- | :--- |
| **v1.0.x (Latest)** | :white_check_mark: Yes | Actively Maintained |
| **< v1.0.0 (Pre-releases)** | :x: No | Unsupported / Deprecated |

---

## 🚨 Reporting a Vulnerability

**Please DO NOT report security vulnerabilities via public GitHub Issues or Discussions.**

If you discover a potential vulnerability, please report it privately through one of the following methods:

### 1. GitHub Private Vulnerability Reporting (Recommended)
1. Go to the repository's **[Security tab](https://github.com/abhijitmld92-boop/Neon-overdrive-roguelite/security)**.
2. Under "Security advisory", click **"Report a vulnerability"**.
3. Fill out the report with full reproduction steps.

### 2. Direct Contact
If private vulnerability reporting is unavailable, please open a minimal issue requesting private communication or reach out directly via your linked GitHub developer email.

---

## 🔍 Scope: What Counts as a Security Issue?

To streamline response times, please check if your finding falls within our security scope:

### ✅ In Scope (Report Privately):
- **Arbitrary Code Execution (ACE / RCE):** Exploits that allow arbitrary code to execute on the player's machine through corrupted save files, custom mods, or asset loaders.
- **Deserialization / Save File Injections:** Malicious payloads packaged within save files that exploit parsing logic.
- **Dependency & Supply Chain Risks:** Known CVEs in bundled libraries or dependencies that can compromise the application.
- **Binary Tampering / Distribution Exploits:** Vulnerabilities in release builds or packaging scripts.

### ❌ Out of Scope (Use Public Issues):
- **Local Memory Editing / Single-Player Trainers:** Modifying your own local game state (e.g., using Cheat Engine for infinite health or scores).
- **Gameplay Glitches & Balance Issues:** Clipping through walls, invincible boss states, or abnormal weapon synergy stacking. (Report these in [Issues](https://github.com/abhijitmld92-boop/Neon-overdrive-roguelite/issues)).
- **Self-Inflicted Denial of Service (DoS):** Spawning millions of particles locally until your own GPU/browser drops frames.

---

## ⏱️ What to Include in Your Report

To help us triage and resolve the issue quickly, please provide:
1. **Type of Issue:** (e.g., Buffer Overflow, Malicious Save Deserialization, Dependency CVE).
2. **Impact:** What can an attacker achieve using this vulnerability?
3. **Step-by-Step Reproduction:** Minimal steps or a sample proof-of-concept (PoC) file.
4. **Environment:** OS, Browser/Node version, and game release tag.

---

## 🤝 Response Timeline

- **Initial Acknowledgment:** Within **48–72 hours** of receiving the report.
- **Triage & Status Update:** Within **7 business days** confirming vulnerability and severity.
- **Fix & Public Disclosure:** A patched 
