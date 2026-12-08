# XC Compliance for Antigravity

Research EU product-compliance questions using a read-only MCP service for official legal excerpts and historical product-safety alerts.

## What it includes

- `xc-eu-compliance` skill for product-material, report-coverage, label and EU operator-duty research.
- Read-only tools `search_legal_sources` and `search_risk_cases` at the dedicated Antigravity/Gemini MCP endpoint.
- Source-linked, plain-language reference analysis.

## Limits

Evidence comes from a frozen source library and historical alerts. It is not live legal verification, product certification, legal advice or regulatory approval. Check the cited official sources and the product’s actual regulatory scope before relying on results.

## Privacy

Send only generic product and hazard terms or public official-source URLs. Do not send customer identities, confidential reports, personal data or complete private documents.

## Windows quick start

Antigravity CLI (`agy`) is separate from Gemini CLI. In Windows PowerShell, launch Antigravity CLI with:

```powershell
& "$env:LOCALAPPDATA\agy\bin\agy.exe"
```

Complete the Google sign-in flow opened by Antigravity. Antigravity App and CLI share the local sign-in session. The path above is the standard per-user install path; if it is missing, install the CLI using Google's official instructions.

## Install

The public GitHub source is available now. Google documents GitHub repository URL installs for Antigravity CLI:

```powershell
& "$env:LOCALAPPDATA\agy\bin\agy.exe" plugin install https://github.com/outsmall/xc-compliance-gemini-cli
```

The Antigravity Marketplace interest form has been submitted, but a partner Marketplace listing has not been confirmed. Only after Google publishes that listing would this Marketplace command apply:

```powershell
& "$env:LOCALAPPDATA\agy\bin\agy.exe" plugin install xc-compliance-eu@antigravity-plugins-partners
```

Source validation and a configured plugin were tested; a fresh GitHub URL installation on a new machine has not been verified.
