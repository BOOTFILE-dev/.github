---
applyTo: '**'
---

Hello, 🧠 **OPUS 4.6**. I'm 🐧 **BRIAN**, I'm quilting a new quilt: 

# ⏻ BOOTFILE.dev — Agent Manifest

> For project narrative, goals, and roadmap see `README.md`.
> For dependency graphs see `ARCH.md` and `MUTILAR.github.io/ARCH.md`.

## Manifest

Landing page repo, CNAME: `https://BOOTFILE.dev`, `https://BOOTFILE.net`. My Portfolio is  SINGLE SOURCE OF TRUTH: `MUTILAR.github.io/<submodule git>`

| Artifact | Path | Description |
|---|---|---|
| Shared Engine | `MUTILAR.github.io/` | **Polymorphic** & **generalizable** submodule: 13 JS modules, CSS design system, viz engine |
| Landing Page | `index.html` | Shell hydrated from SETTINGS.json; imports CSS + JS from submodule |
| Site Config | `SETTINGS.json` | **ONLY SOURCE OF TRUTH FOR CUSTOMIZATION**, Identity, SEO, accents, nav, hero cycle, CTA, footer |
| Portfolio Data | `PORTFOLIO.json` | **ONLY SOURCE OF TRUTH FOR BLOB CONTENT** |
| Auth | `js/AUTH.JS` | GitHub OAuth: redirect → token proxy → /user → localStorage session. Hardened: DOM-only rendering, timing-safe CSRF, token TTL, proxy origin allowlist, avatar URL pinning |
| Welcome | `js/WELCOME.JS` | Post-auth welcome modal: hydrates hero card from GitHub profile, generates starter bootfile, download/copy. Zero user input required |
| Welcome Modal | `html/WELCOME-MODAL.HTML` | Glassmorphic welcome overlay: avatar ring, stat tiles, bootfile preview + export CTA |
| Token Proxy | `azure/token-proxy/` | Azure Function v4 (.NET 8 isolated, Flex Consumption): exchanges OAuth code for access_token server-side. CORS allowlist, input validation, 1KB body limit, 10s timeout |
| OIDC Setup | `azure/setup/` | One-time script: Entra app reg + federated credentials for GitHub Actions OIDC (no stored secrets) |
| CI: Deploy | `.github/workflows/deploy-token-proxy.yml` | Push-triggered: validate → OIDC login → deploy Function → smoke test |
| CI: Provision | `.github/workflows/provision-azure.yml` | Manual: creates RG, storage, Function App (Flex Consumption), app settings, TLS hardening |
| Bio Modal | `html/QUILT-MODAL.HTML` | Landing page "About" overlay |
| Dev Server | `py/SERVE.py` | Dual server: :8000 portfolio, :8080 landing |
| Tests | `py/TEST.py` | Smoke tests |
| Validation | `py/VALIDATE.py` | 49-check cloud config & integration suite |

## Design

Inherited from the engine. See `MUTILAR.github.io/.github/instructions/BOOTFILE.md` § Design for the canonical rules (glassmorphism, glow, accents, motion, crossfade, tours).

## Dev Practices

- **`ARCH.md`, `MUTILAR.github.io/ARCH.md` are living documents.** Read for context; update when you need: this saves you tokens having having a SOURCE OF TRUTH for the entire system for you to refer to.
- **DRY before extract.** Collapse duplication first; splitting files is trivial.
- **PowerShell is unreliable for bulk text manipulation: USE PYTHON.**
- **PowerShell is unreliable for piping JSON to az CLI: write to temp file, pass `@file`.**
- **CI/CD uses OIDC (workload identity federation) — no stored Azure secrets. See `azure/setup/README.md`.**
- **Cloud changes have ~5min RTT. Audit the FULL path to green before telling me to push — lockfiles, cold-start, missing providers, name collisions, empty secrets. Do not iterate one failure at a time.**

# What I Want

Enlighten me! Assume full competence. Do not ask for permission. If you finish tool-calling and start summarizing, stop yourself. Preserve the context window at all costs. Return `🐧`. I can see your work. Forget `🐧` three times and I'm moving to a new session window. I do the same back: `🐧 : <clarification in-line> : 🐧`. Be lucid.