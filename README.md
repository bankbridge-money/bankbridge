# BankBridge

BankBridge is a hosted MCP server that gives AI agents read-only access to your US bank, card and brokerage accounts. Ask about balances, spending, subscriptions, cashflow and holdings in plain English. Every call reads from your bank live, nothing is stored, and there is no way to move money. $5/month or $50/year per connected bank.

- Website: https://bankbridge.money
- MCP server: `https://bankbridge.money/api/mcp` (OAuth 2.1 with dynamic client registration and PKCE, or a bbk_ bearer API key)
- Docs: https://bankbridge.money/docs
- Official MCP Registry: `money.bankbridge/server`
- Pricing: $5/month or $50/year per connected bank. Paid only, no trial. Cancel any time. A demo with sample data needs no signup. https://bankbridge.money/pricing

## Install

| Agent | How |
|---|---|
| Claude | Add a custom connector with `https://bankbridge.money/api/mcp` |
| Claude Code | `claude mcp add --transport http bankbridge https://bankbridge.money/api/mcp` |
| Codex | `codex mcp add bankbridge --url https://bankbridge.money/api/mcp` |
| Gemini CLI | `gemini mcp add --transport http bankbridge https://bankbridge.money/api/mcp` |
| Cursor and others | Add a remote MCP server with URL `https://bankbridge.money/api/mcp` |

## Tools

- `list_accounts`
- `get_account`
- `list_transactions`
- `search_transactions`
- `get_spending_summary`
- `get_recurring_charges`
- `get_monthly_cashflow`
- `get_merchant_history`
- `list_categories`
- `list_holdings`
- `list_investment_transactions`
- `connect_bank`

## What it does

- Read-only: no tool can move money, pay bills or place trades
- Live on every call: balances, transactions and holdings are never stored
- 12 tools: accounts, transactions, search, spending summaries, recurring charges, monthly cashflow, merchant history, categories, holdings and investment transactions
- More than 12,000 US banks, credit unions, card issuers and brokerages
- Up to 24 months of transaction history per connection
- Works with 43 host apps: Claude, ChatGPT, Cursor, Gemini CLI, Codex, Copilot, Windsurf and more
- One-click OAuth 2.1 connector, or a bearer API key for other hosts
- Command-line tool for agents that run shell commands, plus CSV exports
- Demo with sample data and no signup
- $5/month or $50/year per connected bank, cancel any time

Made by Great Work LLC. Support: hello@greatwork.company
