# XC Compliance EU for Antigravity and Gemini CLI

This repository provides an Antigravity plugin and a Gemini CLI extension for the public, read-only XC Compliance MCP service. Both expose two tools for searching EU product-compliance legal excerpts and historical product-safety alerts.

The service provides research references. Its snapshots are not live legal verification, product certification, or legal advice. Review the linked official sources and the product's actual regulatory scope before relying on an answer.

## Antigravity plugin (verified client route)

This repository contains the Antigravity CLI plugin `xc-compliance-eu` (manifest version 1.0.8). It bundles the `xc-eu-compliance` Skill and the same two read-only MCP search tools. [Google's installation guide](https://antigravity.google/docs/cli/plugins/) supports installing a plugin directly from GitHub:

```sh
agy plugin install https://github.com/outsmall/xc-compliance-gemini-cli
```

This is a source install, not an Antigravity Marketplace install. The Marketplace interest form has been submitted, but review approval and a public Marketplace listing have not been confirmed. Do not use a bare plugin name or a Marketplace suffix until Google publishes a listing.

### Verify the installation

Run `agy plugin list --json`. Look for an enabled `xc-compliance-eu` entry with the skill `xc-eu-compliance`, the rule `AGENTS.md` and the MCP server `xc-compliance`. In a clean Windows profile on 15 December 2026, Antigravity CLI 1.5.18 installed all three from GitHub for version 1.0.3. In that same profile, `agy mcp list` reported no configured servers. Use the plugin inventory to check installation and the following test to check actual calls.

Start a new authenticated Antigravity session and try this without attaching any files.

> Call search_legal_sources with the exact query "Regulation (EU) 2023/988 Article 5". Then call search_risk_cases with "https://ec.europa.eu/safety-gate-alerts/screen/webReport/alertDetail/-11593". Show the article title, the notification number and the official source link from each result. Report any failed call. Only use those two tools.

Check the two tool results for Article 5 and notification 0777/06. If either tool is missing or returns an error, treat that lookup as unverified. An earlier authenticated CLI session completed both lookups with a separately installed Skill. A separate clean installation of 1.0.8 from GitHub verified that the plugin was enabled and all nine files matched. This installation check did not run a model.

If Git reports a path-length error on Windows, try a shorter temporary directory or enable Git long paths for the current PowerShell session before retrying. No global Git change is required.

## Gemini CLI extension (account dependent)

### Install the published release

Run this command in your terminal. Review the source and requested permissions before confirming.

```sh
gemini extensions install https://github.com/outsmall/xc-compliance-gemini-cli
```

On Windows with Gemini CLI 0.71.1, this command selected the [1.0.8 release](https://github.com/outsmall/xc-compliance-gemini-cli/releases/tag/v1.0.8) without cloning the main branch. To reproduce that version, append `--ref v1.0.8`. If the install succeeds, skip to [Verify Gemini CLI](#verify-gemini-cli).

### Local installation if the download or Git clone fails

On one Windows installation, Gemini CLI 0.71.1 rejected the Git clone with a `GIT_CONFIG_SYSTEM` error. You can install the same extension from a local folder without changing Git security settings.

1. [Download the verified 1.0.8 source ZIP](https://codeload.github.com/outsmall/xc-compliance-gemini-cli/zip/9e661a925fa14556236afc3ff244d02b220941e2). Extract it and open the folder containing `gemini-extension.json`. Review the files before installing.
2. In PowerShell, run the following command. Replace the example path with that folder's full path. Confirm only if you trust the source.

```powershell
gemini extensions install "C:\path\to\xc-compliance-gemini-cli-9e661a925fa14556236afc3ff244d02b220941e2"
```

### Verify Gemini CLI

Open a new terminal in your own trusted project and run these checks.

```sh
gemini extensions list
gemini skills list
gemini mcp list
```

Look for `xc-compliance-eu (1.0.8)`, `xc-eu-compliance [Enabled]` and `xc-compliance` marked `Connected`. If the last command says `Disabled`, check the workspace trust message. In our test an untrusted folder returned exit code 0 while suppressing the connection. Do not trust an unfamiliar project just to enable a connector.

We verified both the release and local installation routes in separate Windows test profiles. Model access still depends on your account. The extension already includes the connector. No separate MCP entry is needed.

Gemini CLI installation and MCP connection do not by themselves prove that a Google account can run the model. On 9 December 2026, this extension connected on Gemini CLI 0.71.1, but the tested personal Google OAuth session returned an unsupported-client error before a model or tool call. The separately tested Antigravity CLI route above completed authenticated read-only tool calls. Account access may differ; use the Antigravity route if the same Gemini CLI error appears.

The extension uses the public endpoint below and does not require an API key:

`https://agent.xiaochucompliance.com/agent-tools/gemini/v1/mcp`

### Check a real lookup

If your account can run a model, try these separately. Use public information only.

- “Use `search_legal_sources` for Regulation (EU) 2023/988 Article 16. Show the article heading and official link.” Check that the tool returned Article 16 and the [EUR-Lex text](https://eur-lex.europa.eu/eli/reg/2023/988/oj/eng).
- “Use `search_risk_cases` for Safety Gate 0988/07. Give the notification number and original link.” Check for `0988/07` and the [record ending in -12689](https://ec.europa.eu/safety-gate-alerts/screen/webReport/alertDetail/-12689). Keep the minus sign.

Look for a successful tool call in the session. A link in an answer alone cannot verify that the search ran. If approval is requested, check the tool name and the public query. A cancelled request gives no evidence about whether a record exists.

**中文试查**　请分两次提问。先问“请查欧盟 2023/988 第 16 条，给出条款标题和官方链接。”再问“请查 Safety Gate 通报 0988/07，给出编号和官方原文链接。”核对两次实际调用记录。通报链接末尾应为 `-12689`，注意保留负号。若调用取消或失败，只能说明本次未核实。

## Try a product question

Ask: "My test report lists 00-A, the package says 00-B, and the sales model is undecided. What should I check with my supplier?" Then add: "The sales model is 00-B-R. SKU RED-55 is separate. Just list the three models." The answer should retain the original report and package values.

## Provider information

No default signature or marketing in any answer or report. Answer explicit questions about the provider, services, fees or application steps directly, with verified links as needed where allowed.

## Included tools

- `search_legal_sources`
- `search_risk_cases`

## Privacy

Send only generic product and hazard terms or public official-source URLs. Do not send customer identities, confidential reports, personal data, or complete private documents.

## Validation

Gemini CLI 0.71.1 recorded the installation source as `github-release` and the tag as `v1.0.8`. All nine installed files matched the published archive byte for byte. Fresh CLI processes reported the skill enabled and the MCP server connected. In a separate Windows test, the Gemini CLI 0.71.1 core loaded the installed 1.0.8 server configuration and executed both lookups above. The displayed evidence matched the data prepared for the model. The test invoked the tools directly without a model and did not test automatic tool selection.

The [Gemini CLI extension gallery](https://geminicli.com/extensions/?name=outsmallxc-compliance-gemini-cli) lists `xc-compliance-eu`. Search for `xc-compliance` if the link opens the catalog. This listing does not establish Antigravity Marketplace approval. Gemini CLI is a separate integration from Gemini Apps and does not install a Connected App in the consumer Gemini interface.
