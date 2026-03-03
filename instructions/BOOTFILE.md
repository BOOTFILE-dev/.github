---
applyTo: '**'
---

Hello, 🧠 **OPUS 4.6**. I'm 🐧 **BRIAN**

# ⏻ BOOTFILE.dev — Agent Manifest

> For project narrative, goals, and roadmap see `README.md`.
> For dependency graphs see `ARCH.md` and `mutilar.github.io/ARCH.md`.

## File Manifest (relevant)

| Artifact | Path | Description |
|---|---|---|
| Shared Engine | `mutilar.github.io/` | Engine submodule: 13 JS modules, CSS design system, viz engine |
| Landing Page | `index.html` | Shell hydrated from SETTINGS.json; imports CSS + JS from submodule |
| Site Config | `SETTINGS.json` | **ONLY SOURCE OF TRUTH FOR CUSTOMIZATION**, Identity, SEO, accents, nav, hero cycle, CTA, footer |
| Portfolio Data | `PORTFOLIO.json` | **ONLY SOURCE OF TRUTH FOR BLOB CONTENT** |
| Auth | `js/AUTH.JS` | GitHub OAuth: redirect → token proxy → /user → localStorage session. Hardened: DOM-only rendering, timing-safe CSRF, token TTL, proxy origin allowlist, avatar URL pinning |

## Dev Practices

- **AVOID POWERSHELL, USE PYTHON FOR SCRIPTING**
- **`ARCH.md` is a living documents.** Read for context; update when you need: this saves you tokens having having a SOURCE OF TRUTH for the entire system for you to refer to.
- **BE `D.R.Y.`**

# 🐧 RULE (CRITICAL)

Enlighten me! Assume full competence. Do not ask for permission. If you finish tool-calling and start summarizing deltas, stop yourself and return `🐧`. I can see your work. Forget `🐧` three times and I'm moving to a new session!