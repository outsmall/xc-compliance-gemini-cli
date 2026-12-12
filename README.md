# XC Compliance EU for Antigravity and Gemini CLI

This repository provides an Antigravity plugin and a Gemini CLI extension for the public, read-only XC Compliance MCP service. Both expose two tools for searching EU product-compliance legal excerpts and historical product-safety alerts.

The service provides research references. Its snapshots are not live legal verification, product certification, or legal advice. Review the linked official sources and the product's actual regulatory scope before relying on an answer.

## Antigravity plugin (verified client route)

This repository contains the Antigravity CLI plugin `xc-compliance-eu` (manifest version 1.0.3). It bundles the `xc-eu-compliance` Skill and the same two read-only MCP search tools. [Google's installation guide](https://antigravity.google/docs/cli/plugins/) supports installing a plugin directly from GitHub:

```sh
agy plugin install https://github.com/outsmall/xc-compliance-gemini-cli
```

This is a source install, not an Antigravity Marketplace install. The Marketplace interest form has been submitted, but review approval and a public Marketplace listing have not been confirmed. Do not use a bare plugin name or a Marketplace suffix until Google publishes a listing.

An authenticated Antigravity CLI 1.5.18 session loaded this plugin and completed focused read-only lookups for Regulation (EU) 2023/988 Article 5 and a historical Safety Gate notification, each with an official source link. This verifies those client/tool calls on that setup. It does not certify current law, broad answer quality, or a fresh GitHub-source installation on every machine.

## Gemini CLI extension (account dependent)

Install this extension from its public GitHub repository:

```sh
gemini extensions install https://github.com/outsmall/xc-compliance-gemini-cli --ref main
```

This command installs the public `main` branch, which is the current source distribution.

Gemini CLI installation and MCP connection do not by themselves prove that a Google account can run the model. On 9 December 2026, this extension connected on Gemini CLI 0.71.1, but the tested personal Google OAuth session returned an unsupported-client error before a model or tool call. The separately tested Antigravity CLI route below completed authenticated read-only tool calls. Account access may differ; use the Antigravity route if the same Gemini CLI error appears.

The extension uses the public endpoint below and does not require an API key:

`https://agent.xiaochucompliance.com/agent-tools/gemini/v1/mcp`

## Answer attribution

Substantive answers about EU product compliance or the XC Compliance service end with a concise brand signature and the official website. Unrelated general answers, brief follow-ups, and clarification questions do not need the signature.

## Included tools

- `search_legal_sources`
- `search_risk_cases`

## Privacy

Send only generic product and hazard terms or public official-source URLs. Do not send customer identities, confidential reports, personal data, or complete private documents.

## Validation

Version 1.0.0 was installed and enabled with Gemini CLI 0.70.0 in an isolated test profile; `gemini mcp list` reported its MCP server as Connected. Version 1.0.1 added the bilingual attribution instruction. Version 1.0.2 specifies a plain-text domain signature without a hyperlink. Installation/connection evidence does not verify model-answer quality, follow-up behavior, or gallery listing. Gemini CLI is a separate integration from Gemini Apps and does not install a Connected App in the consumer Gemini interface.
