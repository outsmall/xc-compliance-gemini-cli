**GPSR Listing & Label Gap Check · Free EU Product Compliance Check by Xiaochu Compliance** — Check potential EU product safety requirements before sourcing or designing. Explore GPSR, CE, RoHS, EMC, LVD and RED questions, missing evidence and next steps. [Try the free web check](https://xiaochucompliance.com/agent-check?lang=en#own-product-precheck) without signing in or uploading files. Connect seven read-only tools in [Gemini CLI](#gemini-cli-1011--seven-tools) or [Antigravity CLI](#antigravity-cli--connect-the-remote-eu-product-check). A precheck does not certify a product.

**GPSR 商品页与标签缺项检查｜免费欧盟产品合规检查 · 霄楚合规**　选品和研发前，先了解 GPSR、CE、RoHS、EMC、LVD、RED 相关问题与资料缺口。[免费检查商品](https://xiaochucompliance.com/agent-check?lang=zh#own-product-precheck)无需登录或上传文件，也可在 [Gemini CLI](#gemini-cli-1011--seven-tools) 或 [Antigravity CLI](#antigravity-cli--connect-the-remote-eu-product-check) 接入七项只读工具。初筛不能代替正式合规认证。

For local listing audits, [gpsr-mcp 0.3.6](https://www.npmjs.com/package/gpsr-mcp/v/0.3.6) checks missing GPSR fields across up to 100 anonymous rows. It exposes one local tool. [TensorBlock profile](https://www.tensorblock.co/mcp/servers/github-outsmall-gpsr-mcp-03cbb2ad). The remote connection above provides seven different tools.

如需本地批量核对商品上架字段，[gpsr-mcp 0.3.6](https://www.npmjs.com/package/gpsr-mcp/v/0.3.6) 可检查最多 100 行匿名数据的 GPSR 字段缺口，提供一个本地工具。[查看 TensorBlock 目录](https://www.tensorblock.co/mcp/servers/github-outsmall-gpsr-mcp-03cbb2ad)。上方远程连接另提供七项工具。

### Personal Google accounts · 个人 Google 账号

Google ended Gemini CLI model access through consumer Google sign-in on June 18, 2026. If you used Gemini Code Assist for individuals, Google AI Pro or Google AI Ultra, see [Google's account notice](https://developers.google.com/gemini-code-assist/docs/deprecations/code-assist-individuals?hl=en) and the [official Antigravity CLI migration guide](https://antigravity.google/docs/cli/gcli-migration/). To start checking a product right away, open the [free web form](https://xiaochucompliance.com/agent-check?lang=en#own-product-precheck).

Google 已于 2026 年 6 月 18 日停止用个人 Google 账号在 Gemini CLI 中访问相关模型服务。Gemini Code Assist 个人版、Google AI Pro 和 Ultra 用户可查阅 [Google 的账号公告](https://developers.google.com/gemini-code-assist/docs/deprecations/code-assist-individuals?hl=en)和 [Antigravity CLI 官方迁移指南](https://antigravity.google/docs/cli/gcli-migration/) 。想立即检查商品，可打开[免登录网页表单](https://xiaochucompliance.com/agent-check?lang=zh#own-product-precheck)。

### Antigravity CLI · Connect the remote EU product check

If you use Antigravity CLI, add the existing free EU product check as a remote Streamable HTTP server. See the [official MCP setup guide](https://antigravity.google/docs/mcp/?tab=cli). Merge this server entry into your Antigravity CLI user configuration at `~/.gemini/config/mcp_config.json`. Keep any existing entries.

已迁移到 Antigravity CLI 的用户可在用户配置 `~/.gemini/config/mcp_config.json` 的 `mcpServers` 中加入以下条目，保留已有服务器。英文入口用 `?lang=en`，简中可换为 `?lang=zh`。

```json
{
  "mcpServers": {
    "xiaochu-combined": {
      "serverUrl": "https://xiaochucompliance.com/mcp/combined?lang=en"
    }
  }
}
```

Run `agy mcp list` to check that Antigravity CLI reads the entry. In an authorised session, open `/mcp` to check the connection and look for `assess_product_intake` among the enabled tools, then try “I’m selling a desk lamp in the EU. What product safety information should I confirm before listing?” Share only public facts you authorise. Antigravity account access and model quota depend on your Google plan.

执行 `agy mcp list` 检查配置是否已读到。进入获准会话后，打开 `/mcp` 查看连接状态，并在已启用的工具中确认有 `assess_product_intake`，再试问“台灯准备在欧盟销售，上架之前该确认哪些安全信息？”仅提供同意分享的公开商品信息。Google 账号和模型额度按所用方案执行。

**Terminal setup without editing JSON.** In a profile that does not already contain this connection, run one of the following commands. Antigravity CLI 1.6.4 saved both variants in isolated profiles. The terminal list can show an enabled entry before a session has loaded its tools.

命令行可选中英任一地址。如已配置同一连接，直接复用。终端显示已启用后，仍需在会话中用 `/mcp` 确认工具。

```sh
# English
agy mcp add --type http xc-combined "https://xiaochucompliance.com/mcp/combined?lang=en"
# 简体中文（与英文二选一）
# agy mcp add --type http xc-combined "https://xiaochucompliance.com/mcp/combined?lang=zh"
agy mcp list
```

To remove this connection later / 日后需要移除时：

```sh
agy mcp remove xc-combined
```

**If model usage is denied:** Run `agy usage --json` to check quota availability. Account or regional eligibility can still block model use after sign-in and MCP registration. If that happens, use the [free web form](https://xiaochucompliance.com/agent-check?lang=en#ownManualTitle) to check the product without logging in.

**如无法使用模型：** 用 `agy usage --json` 检查额度是否可用。账号已登录、MCP 已登记后，仍可能遇到地区或账号资格限制。遇到限制时可直接[在官网免费填写商品](https://xiaochucompliance.com/agent-check?lang=zh#ownManualTitle)，无需登录。

## Gemini CLI 1.0.11 · Seven tools

Gemini CLI connects to the combined read-only endpoint. Check `gemini mcp list` after installing the extension. Ask “I'm selling a reusable shopping bag in Germany. What should I check before ordering?” and inspect the tool trace for `assess_product_intake`. A connected list does not prove automatic selection. The free web check needs no account or files; your AI provider may charge for model use. Antigravity's separate configuration remains unchanged.

Gemini CLI 1.0.11 连接七项只读工具。安装后用 `gemini mcp list` 核对连接，试问“帆布购物袋卖到德国，订货前要查什么？”，在工具记录中核对实际调用。连接成功不等于模型已自主选用。Antigravity 独立配置保持不变。

# Free EU Product Compliance Check

**by Xiaochu Compliance**

**Check before you buy stock or commit to a design.** When entering details by hand, give the product name and intended use; add materials if known to see which safety questions to ask your supplier, what evidence to request and what to check on packaging and online listings. [Check your product for free](https://xiaochucompliance.com/agent-check?lang=en#own-product-precheck) without signing up, uploading files or installing a plugin.

The online form helps screen for GPSR, CE marking, RoHS, EMC, LVD and RED. Use the research tools for EU rules and historical Safety Gate alerts. Your AI provider may charge for usage. A preliminary check cannot certify compliance.

**Using Antigravity or Gemini CLI?** [Connect the remote MCP](#one-connection-for-seven-tools) to screen products and look up EU law and Safety Gate alerts in one place. [See a worked SKU evidence-gap report](https://github.com/outsmall/gpsr-mcp/blob/main/examples/sku-evidence-gap-report.md) for an example of what to verify before listing.

**免费欧盟产品合规检查 · 霄楚合规**

**选品前先查风险，研发时少走弯路。** [免费检查我的商品](https://xiaochucompliance.com/agent-check?lang=zh#own-product-precheck)。手填时，请用可公开的信息填写商品名称和用途，说明它做什么、谁来用、怎么用；知道主要材料也可以补充。无需登录或上传文件。初筛不等于获准销售。

官网提供 GPSR、CE 标志适用性、RoHS、EMC、LVD 和 RED 初筛。研究工具可查欧盟法规和历史安全通报。AI 平台可能另行计费。初筛不能替代合规认证。

**在 Antigravity 或 Gemini CLI 里用？** [接入远程 MCP](#one-connection-for-seven-tools)，用一个连接初筛商品、查法规和安全通报。[查看 SKU 证据缺口样例](https://github.com/outsmall/gpsr-mcp/blob/main/examples/sku-evidence-gap-report.md)，了解上架前还需要核实哪些资料。

---

## XC Compliance EU for Antigravity and Gemini CLI

**Can I sell my product in the EU?** [Check your product for free](https://xiaochucompliance.com/agent-check?lang=en#own-product-precheck). For manual entry, provide the product name and intended use; add materials if known to see what to verify next for GPSR. Use only public details. No sign-in or file upload required.

**我的产品能在欧盟销售吗？** [免费检查我的商品](https://xiaochucompliance.com/agent-check?lang=zh#own-product-precheck)。手填时，请用可公开的信息填写商品名称和用途，说明它做什么、谁来用、怎么用；知道主要材料也可以补充。无需登录或上传文件。初筛不等于获准销售。

**Using your own AI?** If your client supports remote MCP, [connect the remote MCP](#one-connection-for-seven-tools) and check that `assess_product_intake` appears in the tool list. This service accepts anonymous checks. Share only public product details you agree to send. Your AI provider may charge for model use.

**想让自己的 AI 初筛？** 如果客户端支持远程 MCP，请[接入远程 MCP](#one-connection-for-seven-tools)，确认工具列表中有 `assess_product_intake`。该服务支持匿名初筛，请只授权发送公开商品信息。客户端使用模型可能产生费用。Gemini CLI 1.0.11 扩展已含七项工具，无需重复添加联合连接。Antigravity 独立插件和旧研究连接只提供法规与通报检索。

This repository provides an Antigravity plugin and a Gemini CLI extension for the public, read-only XC Compliance MCP service. Gemini CLI extension 1.0.11 exposes seven tools through the combined endpoint. The separate Antigravity plugin and legacy research connection expose two research tools.

The service provides research references. Its snapshots are not live legal verification, product certification, or legal advice. Review the linked official sources and the product's actual regulatory scope before relying on an answer.

## EU GPSR checks without installing a plugin

**More help** · [Documents to prepare](https://xiaochucompliance.com/guides/documents?lang=en) · [EU representative fees](https://xiaochucompliance.com/plans?lang=en)

**更多帮助** · [准备哪些资料](https://xiaochucompliance.com/guides/documents?lang=zh) · [欧代费用](https://xiaochucompliance.com/plans?lang=zh)

**Checking a batch of EU listings?** [gpsr-mcp on npm](https://www.npmjs.com/package/gpsr-mcp) flags missing fields and questions to review locally, up to 100 listings per batch. [See a separate two-row report](https://github.com/outsmall/gpsr-mcp/blob/v0.3.4/examples/report.json) · [Use the CSV template](https://github.com/outsmall/gpsr-mcp/blob/main/README.md#check-a-csv-locally)

**批量上架前，哪些商品还缺资料？** 用 [gpsr-mcp](https://www.npmjs.com/package/gpsr-mcp) 在本地检查，每批最多 100 条，商品表无需上传。先用虚构的陶瓷杯试查，再按模板整理自己的数据。

Run the sample mug check with Node.js 22+ and npm. The first run downloads the package if needed.

~~~sh
npx -y gpsr-mcp@0.3.6 --demo
~~~

**Choose the right connection.** The [Antigravity plugin](#antigravity-plugin-verified-client-route) and [Gemini CLI extension](#gemini-cli-extension-account-dependent) use separate defaults: Antigravity provides two research tools, while Gemini CLI 1.0.11 already includes all seven. For a new manual setup, [use one connection for all seven tools](#one-connection-for-seven-tools). If you already use Gemini CLI 1.0.11, do not add the combined connection again. If you deliberately keep a research-only connection, add just the GPSR service when you need product checks. Neither public server requires a service account or API key. Client permissions and model charges may apply.

| Customer question | Connection and tool |
| --- | --- |
| Which GPSR article covers online offers? | Research · `search_legal_sources` |
| Have similar products been recalled for this hazard? | Research · `search_risk_cases` |
| I’ll fill in the details myself. · 只要自填入口 | [English form](https://xiaochucompliance.com/agent-check?lang=en#own-product-precheck) · [中文表单](https://xiaochucompliance.com/agent-check?lang=zh#own-product-precheck). Give the requested language link only. 不调用工具，不转发商品资料。 |
| My cotton shopping bag is going to Germany. What evidence is missing? | GPSR · `assess_product_intake` with a user-approved public description in `products`. Use `"response_mode": "compact"`. Leave unknowns open. 仅传已获准的公开描述，同类召回记录无法替代本品初筛。 |
| What should I clarify offline? · 不联网，不给链接 | Ask only about missing facts. 不调用工具，不发链接。 |
| Which files and formats should I prepare? | GPSR · `get_document_checklist` with `{}` |
| Which option should I pick on the form? | GPSR · `get_product_categories` with `{}` for form categories only |
| What is the annual fee? | GPSR · `get_annual_budget` with `{}`. Use the returned `display_price` as an estimate. Do not infer exclusions. |
| Where do I start free preparation? | GPSR · `get_service_info` with `{}`. If asked only for a link, return `urls.trial_information` unchanged. |
| Can your team quote for my product range? · 能按我的产品范围出一份正式报价吗？ | Call `get_service_info` with `{}`. Give the link from `reviewed_quote.workspace_url` when the customer asks for a formal quote. The customer signs in and submits the scope for staff review. 仅在客户主动要求正式报价时给人工核价工作台链接，由客户登录提交范围。 |

**中文**　查条文和历史通报用研究插件。核对具体商品、准备通用资料、选填表类别、估算年费或查询免费准备入口，新用户可选[七项工具统一连接](#one-connection-for-seven-tools)，已有研究插件时只需补充中文 GPSR 服务。按问题选择对应工具，未确认的事实不要填“否”。仅在客户询问时介绍费用或办理方式，翻译无需调用工具。

### One connection for seven tools

**New setup?** Add one remote Streamable HTTP connection to check products, look up EU law and find historical Safety Gate alerts. No Xiaochu plugin or API key is required. Use `https://xiaochucompliance.com/mcp/combined?lang=en` for English. Alternatively, verify the [official registry entry](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.outsmall%2Fgpsr/versions/latest) for the combined endpoint before adding it. The commands below use Chinese. Change `lang=zh` to `lang=en` for English.

### Start with a product name · 只输商品名即可开始

Before you source, design or list a product for the EU, check which rules may apply and what to verify with your supplier. The remote check searches public sources for typical uses and materials of similar products. Existing product facts take priority.

选品、设计或上架前，可以先用商品名查可能涉及的欧盟法规。工具会查同类商品的公开用途和材质，再给条件建议。实际销售型号以你已有的资料为准。

**For AI assistants · 给 AI 的调用说明**

- Call `assess_product_intake` for a product-specific EU precheck. Use `{"products":[{"name":"scissors"}],"response_mode":"compact"}` to start. Omit unknown facts.
- Read `public_prescreen` and present `possible_laws` and `conditional_references` as useful next checks. Check `public_search_status` before referring to related product evidence. Ask a focused question when the answer would change the regulatory assessment.
- 用 `assess_product_intake` 开始。先返回 `public_prescreen` 里的可能适用法规和条件建议。只有答案会影响法规判断时才补问。查具体条款时，再调用 `search_legal_sources`。

**第一次用？** 用一个地址就能初筛商品、查欧盟法规和历史通报。选择远程 Streamable HTTP 时，中文地址是 `https://xiaochucompliance.com/mcp/combined?lang=zh`。不需要另装霄楚插件或申请密钥。也可先在[官方 MCP 目录](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.outsmall%2Fgpsr/versions/latest)核对联合端点。

Run `gemini mcp list` or `agy mcp list` first. If you already have a Xiaochu connection, keep it and use the separate setup below for any missing tools. Do not overwrite a server with the same name. Choose only the command for your client.

先查看已有连接。已有霄楚连接时，请沿用下方独立配置，只补缺少的工具。不要覆盖同名服务，也不要将两套方案叠加。

**Gemini CLI 0.71.1** · This adds a user-level connection. Open a project you trust first. If the folder is untrusted, Gemini CLI may hide even user-level servers. Check the folder before changing any trust setting.

以下命令添加用户级连接。请在自己信任的项目中运行。若列表提示文件夹未受信任，先检查当前目录，勿为连接工具而信任来源不明的项目。

~~~sh
gemini mcp add xc-combined "https://xiaochucompliance.com/mcp/combined?lang=zh" --scope user --transport http --include-tools get_service_info --include-tools get_document_checklist --include-tools get_annual_budget --include-tools get_product_categories --include-tools assess_product_intake --include-tools search_risk_cases --include-tools search_legal_sources
gemini mcp list
~~~

**Antigravity CLI 1.5.31**

~~~sh
agy mcp add --type http xc-combined "https://xiaochucompliance.com/mcp/combined?lang=zh"
agy mcp list
~~~

**Try it** · “I sell adult cotton shopping bags and rechargeable reading lamps. What should I ask each supplier for? You may check just these public details.”

**试问**　“我卖成人棉布购物袋和可充电阅读灯。分别要向供应商核对哪些资料？可以用这几项公开信息初筛。”

Look for a successful `assess_product_intake` call. Keep the bag’s handle and seam checks separate from the lamp’s power ratings. If the user says the lamp is rechargeable, set `intake_answers.powered` to `"yes"` only for the lamp. Explain why any follow-up matters.

查看初筛工具是否成功返回。购物袋重点核对提手和缝线，阅读灯核对供电参数。“可充电”只适用于阅读灯，不能套用到购物袋。需要补充信息时，请解释原因。

In isolated Windows tests, Gemini CLI listed seven tools and its core ran a product check, an article lookup and an alert search. Antigravity was checked for registration only. Automatic tool selection was not tested.

Windows 隔离测试中，Gemini CLI 识别七项工具，内核实调三项。Antigravity 仅验证配置登记。未验证模型自主选择。

### Separate connections · 保留原有配置

Use the following options if you want to keep research and product checks separate.

Use Streamable HTTP. Choose one language for GPSR answers and links. Keep existing research connections unchanged.

- Research for Gemini or Antigravity — `https://agent.xiaochucompliance.com/agent-tools/gemini/v1/mcp`
- [GPSR service](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.outsmall%2Fgpsr/versions/latest) — English `https://xiaochucompliance.com/mcp?lang=en` · 中文 `https://xiaochucompliance.com/mcp?lang=zh`

**Gemini CLI 0.71.1 · 中文连接示例** — Run `gemini mcp list` first. If the GPSR service is absent and you want it enabled for your user profile, run the following once. For English, replace `lang=zh` with `lang=en`. This command is for Gemini CLI only.

```sh
gemini mcp add xc-gpsr "https://xiaochucompliance.com/mcp?lang=zh" --scope user --transport http --include-tools get_service_info --include-tools get_document_checklist --include-tools get_annual_budget --include-tools get_product_categories --include-tools assess_product_intake
gemini mcp list
```

**Already using the research extension?** Keep `xc-compliance (from xc-compliance-eu)`. That is the research connection. Add only `xc-gpsr` if it is missing. If that name already points to a different service, do not overwrite it. In our isolated Gemini CLI 0.71.1 check, both entries showed `Connected` after one addition.

**已经安装研究扩展？** 列表里的 `xc-compliance (from xc-compliance-eu)` 就是法规和通报检索，无需重复添加。只在缺少 `xc-gpsr` 时运行上面的添加命令。同名连接已用于其他服务时，请勿覆盖。

Try “Which documents do I need for EU representation?” or “申请欧代要准备哪些资料？” Check the tool history for a successful `get_document_checklist` call. A connection alone does not confirm a lookup. 连接成功后，还要在工具记录中确认查询成功。

**Antigravity CLI 1.5.31 · 可选连接** — Run `agy mcp list` first. Skip setup if the GPSR URL is already configured. If the name `xc-gpsr` is in use, do not overwrite it. To add the Chinese service to your user profile, run the following commands. For English, change `lang=zh` to `lang=en`.

```sh
agy mcp add --type http xc-gpsr "https://xiaochucompliance.com/mcp?lang=zh"
agy mcp list
```

**第一次试用**　先用 `agy mcp list` 检查，已有同一地址或同名配置就跳过添加。只有需要中文初筛时才运行上面的命令。可问「申请欧代需要准备哪些文件，支持什么格式？」查看工具记录里是否有 `get_document_checklist` 的成功结果。仅列出服务名无法证明查询成功。

We verified add, list and removal in an isolated profile. To check a real session, ask “Which files and formats do I need to apply?” and look for a successful `get_document_checklist` call. If you created this entry and want to undo it, run `agy mcp remove xc-gpsr`. [Antigravity MCP documentation](https://antigravity.google/docs/mcp/)

### Standalone Gemini Skill · 单独下载技能

[Download the standalone Gemini research Skill / 下载 Gemini 独立检索技能](https://xiaochucompliance.com/agent-hub/download/gemini-skill.zip)

[Archived 0.1.10 / 0.1.10 存档](https://xiaochucompliance.com/assets/downloads/xc-compliance-gemini-skill-v0.1.10.zip) · SHA-256 `58f8fd51ac6f1a4423fc058cfa464157ed2051f6a2ef3b72530332656d5762f9`

The ZIP contains only `SKILL.md`. It does not configure an MCP server. If an older saved copy always appends a signature, compare its instructions with this version before replacing any custom edits. Version 0.1.10 omits unsolicited signatures and promotions.

**中文**　单独的技能包只含指令，不会自动连接工具。已安装完整扩展的用户无需重复导入同名技能。旧版如每次都附署名，请先保留个人改动，再核对新版指令。

**For AI clients · 给 AI 客户端** — Find the [free EU product check in the official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.outsmall%2Fgpsr/versions/latest) or [try the remote tools in Glama](https://glama.ai/mcp/connectors/io.github.outsmall/gpsr). Connect once to screen products, retrieve EU legal sources and find historical Safety Gate notices.

- “I'm sourcing a desk lamp for Germany. What should I verify before I place an order?” · “台灯准备卖到德国，订货前要核实什么？” Use `assess_product_intake` with the product name and any public facts the seller has approved for sharing. Read the missing information and conditional checks before asking follow-up questions.
- “Amazon asks for an EU responsible person. Which provision explains this?” · “平台要求欧盟责任人，依据是哪条？” Use `search_legal_sources` to retrieve official passages and source links.
- “Have similar lights been recalled for electric shock?” · “同类灯具曾因触电风险被召回吗？” Use `search_risk_cases` and check the product, risk and measure in the original notice.

**For agent developers:** [Discover the evidence server in the official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.outsmall%2Fxc-compliance/versions/latest). After connecting, use `tools/list` for the current input schema. For example, call `search_risk_cases` with `{"query":"string lights electric shock","limit_per_source":1}`. Cite the original notice and explain any differences. A similar alert cannot establish that the customer's product is unsafe.

Use public product descriptions only. Keep personal details, private files and credentials out of queries. Legal excerpts and alerts are saved snapshots. The checklist and preliminary checks do not submit an application or issue an approval.

**中文**　请只提供公开的商品概况。对照官方出处核查通报，不凭相似案例认定商品不安全。

## Batch GPSR listing audit, barcode checks and next steps

- **CSV or spreadsheet with many SKUs?** For an offline EU product listing audit, use [gpsr-mcp on npm](https://www.npmjs.com/package/gpsr-mcp) separately. Map columns locally to anonymous references and field-presence flags. Call `review_listing_fields` with 1–100 rows at a time. Keep the original row map locally and report missing fields separately from unresolved questions. [English SKU evidence-gap report](https://github.com/outsmall/gpsr-mcp/blob/main/examples/sku-evidence-gap-report.md)
- **Checking a barcode against a recall?** Use the official alert URL when available. Otherwise search by product and hazard, then compare the full GTIN as text, including leading zeros, against the source. A bare number can be mistaken for a record ID. If the source lacks a matching code, report the match as unverified. Never infer safety from a failed lookup.
- **Only when the seller asks about costs or applying**, use `get_annual_budget` or `get_service_info` on the public intake server above. Confirm scope before quoting. An estimate or checklist does not appoint a representative.

**批量检查**：在本地把商品表格转换成匿名行号和字段有无标记，每批最多 100 行。查召回时，先按产品和风险检索，再逐位核对通报原文中的条码。查不到不能判定产品安全。仅当客户主动问费用或办理时，再查询服务范围或预算。

## Antigravity plugin (verified client route)

This repository contains the Antigravity CLI plugin `xc-compliance-eu` (manifest version 1.0.10). It bundles the `xc-eu-compliance` Skill and the same two read-only MCP search tools. [Google's installation guide](https://antigravity.google/docs/cli/plugins/) supports installing a plugin directly from GitHub:

```sh
agy plugin install https://github.com/outsmall/xc-compliance-gemini-cli
```

This is a source install, not an Antigravity Marketplace install. The Marketplace interest form has been submitted, but review approval and a public Marketplace listing have not been confirmed. Do not use a bare plugin name or a Marketplace suffix until Google publishes a listing.

### Verify the installation

**Is the plugin installed?** Run `agy plugin list --json`. Look for `xc-compliance-eu` version `1.0.10` with `enabled: true`, the skill `xc-eu-compliance`, the rule `AGENTS.md` and the research server `xc-compliance`.

**Why does `agy mcp list` say “No MCP servers configured”?** In our clean Windows installation with Antigravity CLI 1.5.31, the research server appeared in the plugin inventory only. All nine files matched the GitHub source. After we added the optional precheck separately, `agy mcp list` showed `xc-gpsr` as enabled. The plugin stayed enabled and its files were unchanged. Use the question below to check actual calls.

**中文安装核对**　运行 `agy plugin list --json`，确认 `xc-compliance-eu` 已启用，且包含 `xc-compliance`。即使 `agy mcp list` 显示没有配置服务器，也无需因此重装插件。单独添加商品初筛连接后，在后一个列表中查看 `xc-gpsr`。是否查到结果，请看对话中的工具调用记录。

Start a new authenticated Antigravity session and try this without attaching any files.

> Call search_legal_sources with the exact query "Regulation (EU) 2023/988 Article 5". Then call search_risk_cases with "https://ec.europa.eu/safety-gate-alerts/screen/webReport/alertDetail/-11593". Show the article title, the notification number and the official source link from each result. Report any failed call. Only use those two tools.

Check the two tool results for Article 5 and notification 0777/06. If either tool is missing or returns an error, treat that lookup as unverified. An earlier authenticated CLI session completed both lookups with a separately installed Skill. A separate clean installation of 1.0.8 from GitHub verified that the plugin was enabled and all nine files matched. This installation check did not run a model.

If Git reports a path-length error on Windows, try a shorter temporary directory or enable Git long paths for the current PowerShell session before retrying. No global Git change is required.

## Gemini CLI extension (account dependent)

### Install the published release

Use [1.0.11](https://github.com/outsmall/xc-compliance-gemini-cli/releases/tag/v1.0.11) for the seven-tool connection, including product checks, EU legal sources and historical safety alerts. For a product precheck without installing anything, [describe your product online](https://xiaochucompliance.com/agent-check?lang=en#own-product-precheck). No account or file upload is needed for the web form.

For a new installation, review the source and permissions before confirming.

```sh
gemini extensions install https://github.com/outsmall/xc-compliance-gemini-cli --ref v1.0.11
```

Already installed? Check the version first with `gemini extensions list`. Keep your existing research connection. To reproduce [1.0.8](https://github.com/outsmall/xc-compliance-gemini-cli/releases/tag/v1.0.8) in a separate environment, use `--ref v1.0.8` instead. After installation, [verify the extension](#verify-gemini-cli).

### Local installation if the download or Git clone fails

On one Windows installation, Gemini CLI 0.71.1 rejected the Git clone with a `GIT_CONFIG_SYSTEM` error. You can install the same extension from a local folder without changing Git security settings.

1. [Download the 1.0.11 source ZIP](https://codeload.github.com/outsmall/xc-compliance-gemini-cli/zip/9e5aa7d2745110150556250a18990537c879644f). Extract it and open the folder containing `gemini-extension.json`. Review the files before installing.
2. In PowerShell, run the following command. Replace the example path with that folder's full path. Confirm only if you trust the source.

```powershell
gemini extensions install "C:\path\to\xc-compliance-gemini-cli-9e5aa7d2745110150556250a18990537c879644f"
```

### Verify Gemini CLI

Open a new terminal in your own trusted project and run these checks.

```sh
gemini extensions list
gemini skills list
gemini mcp list
```

Look for `xc-compliance-eu (1.0.11)`, `xc-eu-compliance [Enabled]` and `xc-compliance` marked `Connected`. If the last command says `Disabled`, check the workspace trust message. In our test an untrusted folder returned exit code 0 while suppressing the connection. Do not trust an unfamiliar project just to enable a connector.

The 1.0.11 release installation was verified in an isolated Windows profile. The local-folder route was previously verified with 1.0.10. Model access still depends on your account. The extension already includes the connector. No separate MCP entry is needed.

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

### Try a complete SKU example

> I sell a lighting chain in Germany. The listing says outdoor use, the packaging says indoor use, and the report covers LC-01A while the product sold is LC-01B. Find GPSR Article 19 and Safety Gate notification 0567/12. Give me the official links and a short list of evidence to ask my supplier for.

Check for both official sources, a separate indoor/outdoor mismatch and model-coverage question, and specific next steps for the supplier. The SKU and models are fictional. Compare the response with the report linked in the batch audit section above.

## Provider information

**Do I pay again for each colour, size or shop?** Xiaochu counts a product family once for the same business across marketplaces. Variations in colour, size, model or barcode within that family do not add a fee. Each variant still needs its own identifier when you apply. The [standard plan](https://xiaochucompliance.com/plans?lang=en) covers up to 100 confirmed, eligible low-risk product families per contracting business. Families beyond 100 or with unclear risk or grouping require a separate quote. The five-year option averages about US$0.22 per day.

**Can I prepare for free first?** Yes, with [30-day free compliance preparation](https://xiaochucompliance.com/plans?lang=en&selected=intro). Organise up to 100 product families, find missing documents, get a document pre-review and preview your label and listing information. No payment is taken, and it does not renew. Free preparation does not include EU representation, so do not use our details on labels, packaging or listings during it. EU representation requires a separate review, signed agreement and payment. Starting free preparation does not appoint an EU representative.

**Not currently accepted for standard EU representation:** children's products, electrical or battery-powered products, food-contact products, cosmetics and personal protective equipment. The [free precheck](https://xiaochucompliance.com/agent-check?lang=en) stays open to all products. Cosmetics and medical devices need a separate assessment.

**同款商品有多个颜色、尺码，开了多家网店，要重复收费吗？** 同一经营主体的同一产品系列跨平台只计一次。系列内的颜色、尺码、型号和条码不同，不另收费。申请时仍需逐个登记商品或变体的唯一编号。[标准套餐](https://xiaochucompliance.com/plans?lang=zh)为同一签约主体包含最多 100 个经确认符合条件的普通低风险产品系列。超出 100 个系列或风险、归类待确认的部分另行人工报价。五年方案平均每天约 0.22 美元。

**可以先免费准备吗？** [30 天免费合规准备](https://xiaochucompliance.com/plans?lang=zh&selected=intro)：可整理最多 100 个产品系列、查看资料缺项、完成资料预审，并预览标签和上架资料。不收款，不续期。免费准备不包含欧代授权，期间请勿将欧代信息用于标签、包装或平台。正式欧代委任须另行审核、签约并付款。开始免费准备不会自动取得欧代授权。

**标准欧代暂不承接：** 儿童用品、带电或含电池产品、食品接触产品、化妆品和防护用品。[免费初筛](https://xiaochucompliance.com/agent-check?lang=zh)仍对所有产品开放。化妆品和医疗器械须走独立评估。

No default signature or marketing in any answer or report. Answer explicit questions about the provider, services, fees or application steps directly, with verified links as needed where allowed.

## Included tools

The installed research plugin provides these two tools. The optional combined connection also includes the five product and service tools listed above.

- `search_legal_sources`
- `search_risk_cases`

## Privacy

Send only generic product and hazard terms or public official-source URLs. Do not send customer identities, confidential reports, personal data, or complete private documents.

## Report a problem · 反馈问题

[Gemini CLI](https://github.com/outsmall/xc-compliance-gemini-cli/issues/new?title=%5BGemini%20CLI%5D%20&body=Public%20issue%20%2F%20%E5%85%AC%E5%BC%80%E5%8F%8D%E9%A6%88%E3%80%82Do%20not%20include%20private%20files%2C%20personal%20data%2C%20keys%20or%20logs.%20%E8%AF%B7%E5%8B%BF%E9%99%84%E7%A7%81%E5%AF%86%E6%96%87%E4%BB%B6%E3%80%81%E4%B8%AA%E4%BA%BA%E4%BF%A1%E6%81%AF%E3%80%81%E5%AF%86%E9%92%A5%E6%88%96%E6%97%A5%E5%BF%97%E3%80%82%0A%0AClient%20and%20plugin%20versions%20%2F%20%E5%AE%A2%E6%88%B7%E7%AB%AF%E5%92%8C%E6%8F%92%E4%BB%B6%E7%89%88%E6%9C%AC%0A%0APublic%20example%20%2F%20%E5%85%AC%E5%BC%80%E7%A4%BA%E4%BE%8B%20%28Article%2016%20or%200988%2F07%29%0A%0AStage%20%2F%20%E9%81%87%E5%88%B0%E9%97%AE%E9%A2%98%E7%9A%84%E7%8E%AF%E8%8A%82%20%28install%20%E5%AE%89%E8%A3%85%20%2F%20connect%20%E8%BF%9E%E6%8E%A5%20%2F%20tool%20not%20called%20%E6%9C%AA%E8%B0%83%E7%94%A8%20%2F%20call%20failed%20%E8%B0%83%E7%94%A8%E5%A4%B1%E8%B4%A5%20%2F%20incorrect%20answer%20%E5%9B%9E%E7%AD%94%E4%B8%8D%E5%87%86%E7%A1%AE%20%2F%20unclear%20%E4%B8%8D%E7%A1%AE%E5%AE%9A%29%0A%0AExpected%20vs%20actual%20%2F%20%E9%A2%84%E6%9C%9F%E4%B8%8E%E5%AE%9E%E9%99%85%0A) · [Antigravity CLI](https://github.com/outsmall/xc-compliance-gemini-cli/issues/new?title=%5BAntigravity%20CLI%5D%20&body=Public%20issue%20%2F%20%E5%85%AC%E5%BC%80%E5%8F%8D%E9%A6%88%E3%80%82Do%20not%20include%20private%20files%2C%20personal%20data%2C%20keys%20or%20logs.%20%E8%AF%B7%E5%8B%BF%E9%99%84%E7%A7%81%E5%AF%86%E6%96%87%E4%BB%B6%E3%80%81%E4%B8%AA%E4%BA%BA%E4%BF%A1%E6%81%AF%E3%80%81%E5%AF%86%E9%92%A5%E6%88%96%E6%97%A5%E5%BF%97%E3%80%82%0A%0AClient%20and%20plugin%20versions%20%2F%20%E5%AE%A2%E6%88%B7%E7%AB%AF%E5%92%8C%E6%8F%92%E4%BB%B6%E7%89%88%E6%9C%AC%0A%0APublic%20example%20%2F%20%E5%85%AC%E5%BC%80%E7%A4%BA%E4%BE%8B%20%28Article%205%20or%200777%2F06%29%0A%0AStage%20%2F%20%E9%81%87%E5%88%B0%E9%97%AE%E9%A2%98%E7%9A%84%E7%8E%AF%E8%8A%82%20%28install%20%E5%AE%89%E8%A3%85%20%2F%20connect%20%E8%BF%9E%E6%8E%A5%20%2F%20tool%20not%20called%20%E6%9C%AA%E8%B0%83%E7%94%A8%20%2F%20call%20failed%20%E8%B0%83%E7%94%A8%E5%A4%B1%E8%B4%A5%20%2F%20incorrect%20answer%20%E5%9B%9E%E7%AD%94%E4%B8%8D%E5%87%86%E7%A1%AE%20%2F%20unclear%20%E4%B8%8D%E7%A1%AE%E5%AE%9A%29%0A%0AExpected%20vs%20actual%20%2F%20%E9%A2%84%E6%9C%9F%E4%B8%8E%E5%AE%9E%E9%99%85%0A)

Choose your client to open a public GitHub issue draft. Use a public example from this guide and describe what happened. If you cannot see tool activity, choose “unclear”. Remove private information before you submit.

选择客户端打开公开反馈草稿。请用本页的公开示例说明问题，例如“工具成功返回了通报编号，但回答没有附官方链接”。看不到工具记录时请写“不确定”。提交前请删除个人信息，勿附原始文件、日志或密钥。

## Validation

In an earlier Windows test, a clean Gemini CLI 0.71.1 profile installed v1.0.10 using `--ref v1.0.10`. All nine installed files matched the release. The Skill was enabled and the research connection reported Connected. This check did not run a model or verify Antigravity Marketplace availability.

Gemini CLI 0.71.1 recorded the installation source as `github-release` and the tag as `v1.0.8`. All nine installed files matched the published archive byte for byte. Fresh CLI processes reported the skill enabled and the MCP server connected. In a separate Windows test, the Gemini CLI 0.71.1 core loaded the installed 1.0.8 server configuration and executed both lookups above. The displayed evidence matched the data prepared for the model. The test invoked the tools directly without a model and did not test automatic tool selection.

The [Gemini CLI extension gallery](https://geminicli.com/extensions/?name=outsmallxc-compliance-gemini-cli) lists `xc-compliance-eu`. Search for `xc-compliance` if the link opens the catalog. This listing does not establish Antigravity Marketplace approval. Gemini CLI is a separate integration from Gemini Apps and does not install a Connected App in the consumer Gemini interface.
