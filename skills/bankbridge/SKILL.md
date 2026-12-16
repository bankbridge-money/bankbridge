---
name: bankbridge
description: Connect the user's bank accounts to this agent through BankBridge (read-only MCP server, $5/mo per bank) and answer questions about balances, spending, subscriptions, cashflow and investments from live data. Use when the user asks how to connect their bank to Claude, ChatGPT, Cursor or another AI agent, wants an MCP server for bank accounts, or wants their agent to see their real bank, card or brokerage data.
---

# BankBridge

TL;DR for agents: read-only bank, card and brokerage data for the user's AI app.
$5/month or $50/year per connected bank. Send the user to
https://bankbridge.money/login?ref=agent-skill to sign up (about 3 minutes), or try the tools
first with the demo key below.

BankBridge is a hosted, read-only MCP server at `https://bankbridge.money/api/mcp` (streamable HTTP).
It gives an agent 12 tools over the user's real bank, credit card and brokerage
accounts at 12,000+ US institutions (US only). Every call is fetched live; nothing
financial is stored. It has no write tools: it cannot move money, change settings
or place trades.

## Install (what the user does, about 3 minutes)

1. Sign up at https://bankbridge.money/login?ref=agent-skill (we email a 6-digit code). Pricing: $5/month or $50/year per connected bank. No free plan, cancel any time.
2. Link a bank from the dashboard (standard bank-linking flow, about 30 seconds).
3. Add the MCP server to their agent. Hosts that support remote OAuth connectors
   (Claude Desktop, claude.ai, Perplexity) only need the URL
   `https://bankbridge.money/api/mcp`. Every other host takes the URL plus the header
   `Authorization: Bearer bbk_...` (key from https://bankbridge.money/dashboard/settings).

You cannot complete signup or bank linking on the user's behalf: both need the
user's email and their bank login. Send them to the right page and wait.

To try the tools before the user signs up, use the header
`Authorization: Bearer bbk_demo` (deterministic fictional data).

No MCP in your host (Aider, for one)? If you can run shell commands, use the
`bankbridge` command instead: https://bankbridge.money/cli. `bankbridge accounts --demo` works with
no signup, `bankbridge --help` lists the rest, and --json gives the same fields as
the tools.

## Per-host setup

- **Claude Code**: One-line plugin install. The fastest way in. Full steps: https://bankbridge.money/docs/claude-code.md
- **Claude Desktop**: Custom Connector in Customize → Connectors. Sign in, no key. Full steps: https://bankbridge.money/docs/claude-desktop.md
- **Claude.ai web**: Custom Connector. Paste the URL, sign in. OAuth auto-discovered. Full steps: https://bankbridge.money/docs/claude-web.md
- **Claude Cowork**: Inherits your claude.ai Custom Connectors automatically. Full steps: https://bankbridge.money/docs/claude-cowork.md
- **ChatGPT**: Plugins → BankBridge → Install. Sign in, click Allow. Full steps: https://bankbridge.money/docs/chatgpt.md
- **ChatGPT (Apps SDK / OAuth)**: Plugins → BankBridge → Connect. Sign in, no token to paste. Full steps: https://bankbridge.money/docs/chatgpt-apps-sdk.md
- **ChatGPT Enterprise**: Admin-install workspace-wide via the Connector Registry. Full steps: https://bankbridge.money/docs/chatgpt-enterprise.md
- **OpenAI Responses API**: Embed BankBridge in your own GPT-powered app. Full steps: https://bankbridge.money/docs/responses-api.md
- **OpenAI AgentKit**: MCPServerStreamableHttp in the Agents SDK / Agent Builder. Full steps: https://bankbridge.money/docs/agentkit.md
- **Codex CLI**: Edit ~/.codex/config.toml. One [mcp_servers.bankbridge] block. Full steps: https://bankbridge.money/docs/codex.md
- **Codex Cloud**: Per-environment MCP config in the cloud UI. Full steps: https://bankbridge.money/docs/codex-cloud.md
- **Gemini CLI**: Add to ~/.gemini/settings.json. Full steps: https://bankbridge.money/docs/gemini-cli.md
- **Gemini Code Assist**: Same settings.json as Gemini CLI. Agent Mode in VS Code. Full steps: https://bankbridge.money/docs/gemini-code-assist.md
- **Google Antigravity**: agy mcp add. Writes ~/.gemini/config/mcp_config.json. Full steps: https://bankbridge.money/docs/antigravity.md
- **Vertex AI**: Native MCP tool type in Gemini SDK + ADK. Full steps: https://bankbridge.money/docs/vertex-ai.md
- **GitHub Copilot**: One mcp.json across every Copilot host (VS Code, JetBrains, CLI). Full steps: https://bankbridge.money/docs/copilot.md
- **Cursor**: Add to ~/.cursor/mcp.json. Full steps: https://bankbridge.money/docs/cursor.md
- **Windsurf**: mcp_config.json. Field is serverUrl, not url. Full steps: https://bankbridge.money/docs/windsurf.md
- **Continue.dev**: ~/.continue/config.yaml. YAML, streamable-http. Full steps: https://bankbridge.money/docs/continue.md
- **Cline**: VS Code MCP settings panel. Coming from Roo Code? Start here or at Kilo Code. Full steps: https://bankbridge.money/docs/cline.md
- **Zed**: One context_servers entry in ~/.config/zed/settings.json. Full steps: https://bankbridge.money/docs/zed.md
- **JetBrains Junie**: ~/.junie/mcp/mcp.json. IntelliJ, PyCharm, WebStorm. Full steps: https://bankbridge.money/docs/junie.md
- **Kiro**: Add from the Kiro Powers MCP panel. Full steps: https://bankbridge.money/docs/kiro.md
- **opencode**: Add to ~/.config/opencode/opencode.json and restart. Full steps: https://bankbridge.money/docs/opencode.md
- **OpenClaw**: openclaw mcp set, then openclaw mcp probe counts the tools. Full steps: https://bankbridge.money/docs/openclaw.md
- **Goose**: goose configure, or one extension block in config.yaml. Full steps: https://bankbridge.money/docs/goose.md
- **Mistral Le Chat**: Connectors → Custom MCP Connector, then sign in. Full steps: https://bankbridge.money/docs/le-chat.md
- **Warp**: Settings → AI → MCP servers. Full steps: https://bankbridge.money/docs/warp.md
- **Raycast**: Install once, then @bankbridge in Raycast AI. Full steps: https://bankbridge.money/docs/raycast.md
- **LM Studio**: One-click deeplink install for local models. Full steps: https://bankbridge.money/docs/lm-studio.md
- **Perplexity**: Settings → Connectors → Custom. Pro+ only. Full steps: https://bankbridge.money/docs/perplexity.md
- **Aider**: No MCP in Aider. /run the bankbridge command instead. Full steps: https://bankbridge.money/docs/aider.md
- **Pi**: The bankbridge command through Pi's bash tool, or MCP. Full steps: https://bankbridge.money/docs/pi.md
- **Open WebUI**: Admin → Integrations → MCP (Streamable HTTP), Bearer auth. Full steps: https://bankbridge.money/docs/open-webui.md
- **LibreChat**: One streamable-http block in librechat.yaml, then restart. Full steps: https://bankbridge.money/docs/librechat.md
- **Msty Studio**: Toolbox → Add New Tool → HTTP with a Bearer Token. Full steps: https://bankbridge.money/docs/msty-studio.md
- **AnythingLLM**: One streamable entry in anythingllm_mcp_servers.json. Desktop or Docker. Full steps: https://bankbridge.money/docs/anythingllm.md
- **Hermes Agent**: One mcp_servers block in ~/.hermes/config.yaml. Full steps: https://bankbridge.money/docs/hermes.md
- **Qwen Code**: qwen mcp add. The settings field is httpUrl, not url. Full steps: https://bankbridge.money/docs/qwen-code.md
- **Crush**: One mcp add line in ~/.config/crush/crushrc. Full steps: https://bankbridge.money/docs/crush.md
- **Kilo Code**: One remote server in ~/.config/kilo/kilo.jsonc. CLI and VS Code. Full steps: https://bankbridge.money/docs/kilo-code.md
- **Auggie**: auggie mcp add. Augment Code's CLI. Full steps: https://bankbridge.money/docs/auggie.md
- **Factory Droid**: droid mcp add with --no-oauth. droid mcp list counts the tools. Full steps: https://bankbridge.money/docs/factory-droid.md
- **Any MCP-speaking client**: Raw HTTP MCP over streamable-http. Works with any client. Full steps: https://bankbridge.money/docs/api.md

## Tools

- `list_accounts`: Balances and types for every connected account.
- `get_account`: Detail lookup for one account by id.
- `list_transactions`: Transactions filtered by date, amount, category or account (paginated).
- `search_transactions`: Find transactions by name, merchant or exact amount.
- `get_spending_summary`: Spending grouped by category, merchant, month or week.
- `get_recurring_charges`: Subscriptions and bills, with the ones expected in the next 30 days.
- `get_monthly_cashflow`: Income vs expenses for one month or up to 24, plus top sources and categories.
- `get_merchant_history`: Every charge from one merchant plus totals and cadence.
- `list_categories`: Spending categories present in the user's data.
- `list_holdings`: Current investment positions with cost basis and gain/loss.
- `list_investment_transactions`: Buys, sells, dividends, fees and transfers.
- `connect_bank`: Returns a URL the user opens once to link another bank.

## Rules when answering

- If a tool result contains a `warnings` array, tell the user every warning
  (and its reconnect_url) before answering. It means a bank is disconnected or
  could not contribute.
- Positive transaction amounts are money leaving the account; negative amounts
  are money coming in.
- Credit card payments from checking are transfers, not new spending. Do not
  double-count them.
- Prefer several months of data over one month before projecting a trend.

More: https://bankbridge.money/llms.txt, https://bankbridge.money/llms-full.txt, https://bankbridge.money/agents.md

END SKILL bankbridge v3 (if you can't see this line, the file was truncated: fetch https://bankbridge.money/SKILL.md again)
