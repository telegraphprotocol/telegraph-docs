---
description: Connect an MCP-compatible AI agent to Telegraph with an Anjoman API key. No wallet needed.
---

# AI Agents (MCP)

The Telegraph MCP server runs on your own computer and gives your agent Telegraph as [Model Context Protocol](https://modelcontextprotocol.io) tools. Claude Desktop, Cursor, Claude Code, Continue, Goose, OpenClaw, LangChain, ElizaOS and any other MCP client that can start a local server can use it.

Your agent asks a question, the best-ranked miners answer, and your Anjoman account pays for it. You only need an [API key](api-keys.md) and a balance on your account: no wallet, no gas and no terminal setup. If you would rather pay from your own wallet, see [Advanced: your own wallet](#advanced-your-own-wallet).

**Repository:** `https://github.com/telegraphprotocol/telegraph-mcp`

To try the server in Postman, open our collection. It has requests for both our hosted server (`https://mcp.telegraphprotocol.com/mcp`) and the local one; put your own API key in the `TELEGRAPH_API_KEY` variable.

[![Run in Postman](https://run.pstmn.io/button.svg)](https://app.getpostman.com/run-collection/6b3761aaf679bb807262e3cf?action=collection%2Ffork&source=rip_markdown&collection-url=entityId%3D6b3761aaf679bb807262e3cf%26entityType%3Dcollection%26workspaceId%3Dd87a5ddd-5e1c-4a98-bfee-ad2ba5e9e70a)

---

## Architecture

```
Your agent (Claude / Cursor / LangChain / etc.)
    │
    │  MCP over stdio, on your computer
    │
┌───▼────────────────────────────────────────────┐
│  Telegraph MCP server  (runs on your computer) │
│  Key: TELEGRAPH_API_KEY, set in your agent     │
│  Asks are paid from your Anjoman balance       │
└───┬────────────────────────────────────────────┘
    │
    │  HTTPS
    │
Anjoman backend (backend.telegraphprotocol.com)
```

There's nothing to host and no port to open. Your agent starts the server when it needs it.

---

## Setup

You do this once. It takes a few minutes and needs no wallet.

**What you need**

- Node.js 20 or later. Check with `node -v` in a terminal (Terminal on a Mac, PowerShell on Windows). If the command isn't found or the number is lower, install the LTS version from [nodejs.org](https://nodejs.org).
- An [Anjoman](https://anjoman.ai) account.

### 1. Make an API key

Open the [API keys page](https://anjoman.ai/dashboard/api-keys) and create a key. It starts with `anjoman_`. Copy it when it's shown: it can't be shown again. See [API keys](api-keys.md) for limits and expiry.

### 2. Add balance

Asks are paid from your account's balance, and an ask costs about $0.01 for each miner whose answer it uses. Deposit into your account on the website. On the testnet, claim test USDC from [anjoman.ai/dashboard/faucet](https://anjoman.ai/dashboard/faucet) (one claim per account every 24 hours).

### 3. Add Telegraph to your agent

The quickest way is the [Integrations page](https://anjoman.ai/dashboard/integrations): **Add Telegraph** makes a key and sets up Claude Desktop, Cursor, VS Code, Goose and Hermes in one click (Claude Desktop and Goose ask you to paste the key). For any other app, or to do it by hand, follow your agent's guide in [Integration guides](#integration-guides): each one has the key line in it.

If you already have a key, one command can do it for Claude Desktop, Cursor or Claude Code. Set the key in your terminal, then run `setup` and name the app:

```bash
export TELEGRAPH_API_KEY=anjoman_your_key_here
npx -y @telegraphprotocol/telegraph-protocol-mcp@latest setup --client claude-desktop
```

Use `cursor` or `claude-code` in place of `claude-desktop` for those apps. On Windows PowerShell, set the key with `$env:TELEGRAPH_API_KEY = "anjoman_your_key_here"` instead of `export`. With a key set, `setup` makes no wallet: it only adds Telegraph to the app and writes your key into that app's config file (readable only by you). For `claude-code` it prints the `claude mcp add` command to run instead.

### 4. Ask something

Restart your agent, then type: "What is the BTC price? Use Telegraph." You should get a price and the name of the miner that answered.

To confirm it was paid, ask your agent to run `telegraph_account`: it shows your balance and what the last asks cost.

---

## Advanced: your own wallet

Skip this unless you want to pay from a wallet you control instead of an Anjoman balance. Leave `TELEGRAPH_API_KEY` unset: with a key set the wallet is never used. It takes about ten minutes, most of it waiting for test funds.

### 1. Make your Telegraph wallet

```bash
npx -y @telegraphprotocol/telegraph-protocol-mcp@latest setup
```

Press Enter to create a new wallet, then Enter again to save it. Setup prints the wallet's **address** (it starts with `0x`). Copy it: you need it in the next step.

The wallet is saved to `~/.telegraph/wallet.json`, readable only by you. Back that file up: it's the only copy of the key, and the escrow balance goes with it.

A new wallet is empty, so setup stops here and tells you to add funds. That's expected. Press Enter at any other question.

### 2. Get test funds

The testnet runs on Ethereum Sepolia, so there's no real money. The wallet needs two things:

1. **Test USDC**, which pays for your questions. Sign in at [anjoman.ai/dashboard/faucet](https://anjoman.ai/dashboard/faucet) and send it to the address from step 1. One claim per account every 24 hours.
2. **A little Sepolia ETH**, which pays the network fee for the deposit. Any public Sepolia faucet works, for example [Google's](https://cloud.google.com/application/web3/faucet/ethereum/sepolia). Paste the same address.

Check that both arrived:

```bash
npx -y @telegraphprotocol/telegraph-protocol-mcp@latest status
```

`wallet_usdc` and `wallet_eth` should both be above zero.

### 3. Move the USDC into escrow

```bash
npx -y @telegraphprotocol/telegraph-protocol-mcp@latest fund 1
```

It shows the balances and asks before it sends anything. Type `y`. An ask costs about $0.01, so 1 USDC covers about 100 of them.

### 4. Add Telegraph to your agent

Follow your agent's guide [below](#integration-guides), and leave out the `TELEGRAPH_API_KEY` line.

### 5. Ask something

In your agent, type: "What is the BTC price? Use Telegraph." You should get a price and the name of the miner that answered.

To confirm it was paid, run `status` again: `spent_today_usd` goes up by the cost of the ask.

### Commands

These are for wallet mode. Run them in a terminal, each after `npx -y @telegraphprotocol/telegraph-protocol-mcp@latest`:

| Command | What it does |
|---|---|
| `setup` | Make a wallet, and fund it and add Telegraph to your agent if the wallet already has funds |
| `fund [usd]` | Move USDC into escrow, after you confirm |
| `withdraw [usd]` | Request USDC back out of escrow. Run it again to collect once the network has settled it |
| `status` | Balances, limits and what today's asks have cost |
| `install [app]` | Add Telegraph to `claude-desktop` or `cursor`, or print the command for `claude-code` |

---

## Tools

| Tool | Cost | What it does |
|---|---|---|
| `telegraph_ask` | ~$0.01 per miner used | Ask a question: the node's agent asks the top live miners within a maximum budget (`TELEGRAPH_MAX_BUDGET_USDC`, default $0.26) and writes one answer. With an exact intent and params, that intent's top live miner answers and the next ones fill in what it missed |
| `telegraph_ask_miner` | The miner's price | Miner call: ask one miner you choose, or call one of its endpoints directly |
| `telegraph_find_intents` | Free | Search the intents (kinds of question) |
| `telegraph_intent` | Free | One intent's kind, params, answer fields and top miners |
| `telegraph_find_miners` | Free | An intent's miners with rank, score, price and endpoints, or a word search over all miners |
| `telegraph_ranking` | Free | The latest epoch's ranking, per intent |
| `telegraph_account` | Free | With an API key: your account's balance and what the last asks cost. With a wallet: address, network, wallet and escrow balances, limits, spending today and how to top up |
| `telegraph_docs` | Free | Built-in guides, also served as MCP resources (`telegraph://docs/...`) |

The free tools work with no key and no wallet. With an API key, agents never get a tool that moves funds. In wallet mode they only get one, `telegraph_deposit`, if you set `TELEGRAPH_ALLOW_AGENT_DEPOSIT`.

---

## How payments work

- **Your Anjoman balance, by default.** With `TELEGRAPH_API_KEY` set, every ask is paid from your account's escrow balance, and only the miners whose answers are used are billed. When the balance runs low the ask is refused and nothing is charged: top up on the website. The rest of this list is for [wallet mode](#advanced-your-own-wallet).
- **Escrow, in wallet mode.** You deposit USDC once. The server signs an escrow authorization for each ask, which proves you asked but can't move funds. Asks are deducted when the epoch closes, and a failed ask is never billed.
- **When escrow runs low,** the ask is refused with a message saying how much is left and how to top up. Nothing is charged, and your wallet is never paid from silently.
- **No double charges.** Repeating the same ask within a minute, or while it's still running, returns that answer without a second charge.
- **Limits.** The server won't pay more than $0.50 for one ask or $5 in a UTC day. Change them with the settings below.
- **x402** pays each ask straight from the wallet's USDC instead. It's off unless you set `TELEGRAPH_PAYMENT`.

---

## API key mode

This is the default way to use the server. Create an [API key](api-keys.md), deposit into your account on the website, and set the key in your agent's settings, as in [Setup](#setup). It needs version 2.1.0 or later of the server, and `@latest` makes sure you get it.

```json
{
  "mcpServers": {
    "telegraph": {
      "command": "npx",
      "args": ["-y", "@telegraphprotocol/telegraph-protocol-mcp@latest"],
      "env": { "TELEGRAPH_API_KEY": "anjoman_your_key_here" }
    }
  }
}
```

No `setup` is needed. With a key set, the wallet is not used, and:

- **`telegraph_ask`** asks the node exactly as wallet mode does: a question alone goes to the node's agent, which asks the best-ranked live miners it needs; an intent with params goes to that intent's top live miner, and the next ones are asked for what it missed. Each ask carries its own maximum budget (`TELEGRAPH_MAX_BUDGET_USDC`, $0.26 by default), and only the miners whose answers are used are billed. An ask that runs longer than a minute ends in a gateway timeout (504) and may still be billed, so the tool tells the agent to ask one fact or check at a time, send the parts of a bigger objective as separate asks and combine them itself. If an ask fails or comes back partial, the agent retries once, smaller, then finishes with its other tools and says what was missing.
- **`telegraph_ask_miner`** is a miner call: one miner you choose, with a question or one of its endpoints, at that miner's price.
- **Both are paid from your account's escrow balance.**
- **`telegraph_account`** shows the account's escrow balance and what its last jobs cost. Top up on the website: the server cannot deposit.
- **`telegraph_deposit` is not offered.** A key cannot move funds.
- **The free tools** work as before.
- **The daily limit above also applies** (version 2.4.1 or later), counted by this server in `TELEGRAPH_HOME`. So do your account's balance and the key's own limits: 30 requests a minute and an optional expiry date. Revoke the key on the [API keys page](https://anjoman.ai/dashboard/api-keys) to cut an agent off at once.

Treat the key like a password: it can spend your balance. Keep it in an agent's settings, not in a repository.

---

## Settings

All optional. Set them as environment variables for the server, in your agent's config.

| Variable | Default | What it is |
|---|---|---|
| `TELEGRAPH_PAYMENT` | `escrow` | `escrow`, `auto` (escrow, then x402) or `x402` |
| `TELEGRAPH_MAX_ASK_USD` | `0.5` | The most one ask may cost. `0` means no limit |
| `TELEGRAPH_DAILY_LIMIT_USD` | `5` | The most all asks may cost in a UTC day. `0` means no limit |
| `TELEGRAPH_MAX_BUDGET_USDC` | `260000` | The maximum budget each `telegraph_ask` sends the node, in micro-USDC ($0.26), never above `TELEGRAPH_MAX_ASK_USD`. `0` sends none: one miner answers |
| `TELEGRAPH_HOME` | `~/.telegraph` | Where the wallet and the day's spending are kept |
| `TELEGRAPH_API_KEY` | None | An Anjoman [API key](api-keys.md) (`anjoman_…`). Switches to [key mode](#api-key-mode): no wallet is used |
| `TELEGRAPH_KEY_PAYMENT` | `escrow` | In key mode, how an ask is paid: `escrow` (your account's balance), or `solana` or `evm` (x402 from the account's own address) |
| `TELEGRAPH_API_URL` | `https://backend.telegraphprotocol.com` | Where the API key is used |
| `TELEGRAPH_PRIVATE_KEY` | None | Use this key instead of the wallet file. For CI, not for agent configs |
| `TELEGRAPH_ALLOW_AGENT_DEPOSIT` | Off | Also give the agent a `telegraph_deposit` tool |
| `TELEGRAPH_URL` | `https://devnode.telegraphprotocol.com` | The node |
| `TELEGRAPH_RPC_URL`, `TELEGRAPH_DIAMOND`, `TELEGRAPH_CHAIN_ID` | The testnet's | The chain and the contract that holds escrow |

---

## Integration guides

On the [Integrations page](https://anjoman.ai/dashboard/integrations), **Add Telegraph** makes an Anjoman API key and sets up Claude Desktop, Cursor, VS Code, Goose and Hermes in one click (Claude Desktop and Goose ask you to paste the key). No wallet is needed: asks are paid from your Anjoman balance. The guides below are the same setup by hand.

The first time you ask something, your app may ask you to approve the `telegraph_ask` tool. That's normal: approve it once and it won't ask again.

Every config below carries your Anjoman API key in the server's environment (`env` in JSON, `env:` in Continue's YAML, `envs:` in Goose's). Replace `anjoman_your_key_here` with your own [key](https://anjoman.ai/dashboard/api-keys) and keep the config private, like a password. No `setup` is needed. To pay from a wallet instead, leave the key line out and follow [Advanced: your own wallet](#advanced-your-own-wallet).

Every config says `@latest`, so your agent always starts the newest release, even if an older copy is on your computer. That asks npm for the version each time it starts. To stay on one release instead (and start without asking npm), write the version in its place, for example `@telegraphprotocol/telegraph-protocol-mcp@2.4.1`, and change it yourself when you update.

Ready-made files are in the repository's [examples](https://github.com/telegraphprotocol/telegraph-mcp/tree/main/examples) folder.

### Claude Desktop

**Quit Claude Desktop first** (Cmd+Q on a Mac, not just closing the window). The app can write its old settings back when it closes and undo your change. Then use **Add Telegraph** on the Integrations page, or run `setup --client claude-desktop` with your key set as in [Setup](#3-add-telegraph-to-your-agent). To do it by hand, edit `~/Library/Application Support/Claude/claude_desktop_config.json` (macOS) or `%APPDATA%\Claude\claude_desktop_config.json` (Windows):

```json
{
  "mcpServers": {
    "telegraph": {
      "command": "npx",
      "args": ["-y", "@telegraphprotocol/telegraph-protocol-mcp@latest"],
      "env": { "TELEGRAPH_API_KEY": "anjoman_your_key_here" }
    }
  }
}
```

Open Claude Desktop and start a new chat. If Telegraph isn't there, open the config file again and check that the `telegraph` entry above is still in it.

### Cursor

Use **Add Telegraph** on the Integrations page, or run `setup --client cursor` with your key set. To do it by hand, add the same `mcpServers` block as Claude Desktop, key included, to `~/.cursor/mcp.json`. Cursor picks it up in a few seconds, with no restart. Check that `telegraph` is listed in Cursor's MCP settings, then ask in Agent mode.

### VS Code

For VS Code's built-in chat, run:

```bash
code --add-mcp '{"name":"telegraph","command":"npx","args":["-y","@telegraphprotocol/telegraph-protocol-mcp@latest"],"env":{"TELEGRAPH_API_KEY":"anjoman_your_key_here"}}'
```

This adds `telegraph` to VS Code's MCP servers. Ask in the Chat view in Agent mode.

### Claude Code

Read your key in first so it is not shown and not saved in your shell history (paste the key, then press Enter), then add the server with it:

```bash
read -rs TELEGRAPH_API_KEY
claude mcp add --scope user telegraph -e TELEGRAPH_API_KEY="$TELEGRAPH_API_KEY" -- npx -y @telegraphprotocol/telegraph-protocol-mcp@latest
```

Claude Code saves the key in its own settings file, like any other app here. For a wallet instead, run the same `claude mcp add` without the `-e` part.

Check it with `claude mcp list`.

### VS Code / Continue

Install the Continue extension in VS Code. Then, in the top folder of the project you have open, create the folder `.continue/mcpServers/` and save this in it as `telegraph.yaml`:

```yaml
name: Telegraph
version: 0.0.1
schema: v1
mcpServers:
  - name: telegraph
    type: stdio
    command: npx
    args:
      - "-y"
      - "@telegraphprotocol/telegraph-protocol-mcp@latest"
    env:
      TELEGRAPH_API_KEY: anjoman_your_key_here
```

Continue only uses MCP tools in **Agent** mode.

### Goose

If you've never used Goose, run `goose configure` once to choose your AI model. Then add this under `extensions:` in `~/.config/goose/config.yaml`, keeping what's already there:

```yaml
extensions:
  telegraph:
    name: telegraph
    type: stdio
    enabled: true
    cmd: npx
    args:
      - -y
      - "@telegraphprotocol/telegraph-protocol-mcp@latest"
    envs:
      TELEGRAPH_API_KEY: anjoman_your_key_here
    timeout: 300
```

Start a new Goose session. `goose info` shows where your config file is.

### Hermes

```bash
hermes mcp add telegraph --command npx --args -y @telegraphprotocol/telegraph-protocol-mcp@latest
```

It connects, lists 8 tools and asks to enable them: press Enter. The entry is saved under `mcp_servers` in `~/.hermes/config.yaml`. Add your key to that entry as `env: { TELEGRAPH_API_KEY: anjoman_your_key_here }`, then restart Hermes Desktop, or run `/reload-mcp` in a session, to use it. The **Add Telegraph** button on the Integrations page does all of this, key included, in one click.

### OpenClaw

```bash
openclaw mcp add telegraph --command npx --arg=-y --arg @telegraphprotocol/telegraph-protocol-mcp@latest
openclaw mcp doctor telegraph --probe
```

The entry is saved under `mcp.servers` in `~/.openclaw/openclaw.json`. Add your key to it as `"env": { "TELEGRAPH_API_KEY": "anjoman_your_key_here" }` next to `command` and `args`, then run `openclaw mcp doctor telegraph --probe`. It should print `telegraph: ok`.

### LangChain / LangGraph (Python)

```bash
pip install langchain-mcp-adapters
```

Set your key in the terminal (`export TELEGRAPH_API_KEY=anjoman_your_key_here`), save this as `agent.py` and run `python agent.py`:

```python
import asyncio
import os
from langchain_mcp_adapters.client import MultiServerMCPClient

async def main():
    client = MultiServerMCPClient({
        "telegraph": {
            "transport": "stdio",
            "command": "npx",
            "args": ["-y", "@telegraphprotocol/telegraph-protocol-mcp@latest"],
            "env": {"TELEGRAPH_API_KEY": os.environ["TELEGRAPH_API_KEY"]},
        }
    })
    tools = await client.get_tools()

    # Pass `tools` to your agent, or call one directly:
    ask = next(t for t in tools if t.name == "telegraph_ask")
    print(await ask.ainvoke({"question": "What is the BTC price in USD?"}))

asyncio.run(main())
```

Full Python example in [examples/langchain](https://github.com/telegraphprotocol/telegraph-mcp/tree/main/examples/langchain).

### LangChain / LangGraph (TypeScript)

```bash
npm install @langchain/mcp-adapters @langchain/core
```

Set your key in the terminal (`export TELEGRAPH_API_KEY=anjoman_your_key_here`), save this as `agent.mjs` and run `node agent.mjs`:

```typescript
import { MultiServerMCPClient } from "@langchain/mcp-adapters";

const client = new MultiServerMCPClient({
  telegraph: {
    transport: "stdio",
    command: "npx",
    args: ["-y", "@telegraphprotocol/telegraph-protocol-mcp@latest"],
    env: { TELEGRAPH_API_KEY: process.env.TELEGRAPH_API_KEY },
  },
});

const tools = await client.getTools();

// Pass `tools` to your agent, or call one directly.
// This adapter puts the server name in front: telegraph_telegraph_ask.
const ask = tools.find((t) => t.name.endsWith("telegraph_ask"));
console.log(await ask.invoke({ question: "What is the BTC price in USD?" }));

await client.close();
```

### ElizaOS

In your ElizaOS project, add the MCP plugin. Use the version that matches your ElizaOS: on ElizaOS 1.7 that's 1.7.1, and the newest plugin doesn't load there.

```bash
bun add @elizaos/plugin-mcp@1.7.1
```

Add the plugin and the server to your character (`src/character.ts` in a new project, or your character JSON file):

```json
{
  "plugins": ["@elizaos/plugin-mcp"],
  "settings": {
    "mcp": {
      "servers": {
        "telegraph": {
          "type": "stdio",
          "command": "npx",
          "args": ["-y", "@telegraphprotocol/telegraph-protocol-mcp@latest"],
          "env": { "TELEGRAPH_API_KEY": "anjoman_your_key_here" }
        }
      }
    }
  }
}
```

Start the agent with `elizaos start`. Its log shows a line starting `[MCP] Connected 1/1` when Telegraph is loaded. A working example is in [examples/elizaos-telegraph](https://github.com/telegraphprotocol/telegraph-mcp/tree/main/examples/elizaos-telegraph).

### Any MCP client

Any client that can start a local stdio MCP server works. Most take this block:

```json
{
  "mcpServers": {
    "telegraph": {
      "command": "npx",
      "args": ["-y", "@telegraphprotocol/telegraph-protocol-mcp@latest"],
      "env": { "TELEGRAPH_API_KEY": "anjoman_your_key_here" }
    }
  }
}
```

---

## Problems

| What you see | What to do |
|---|---|
| Asking fails, or the agent says there is no wallet or key | Set `TELEGRAPH_API_KEY` in the server's config, as in [Setup](#setup), then restart the agent. Only the free tools work without a key or a wallet |
| The key is refused | It must start with `anjoman_` (keys made before that change start with `tgk_` and still work). Check it is still active on the [API keys page](https://anjoman.ai/dashboard/api-keys), or make a new one |
| The agent says your balance is too low | Top up your account on the website. Nothing was charged |
| Wallet mode: "No wallet yet" | Run `setup` first, with no `TELEGRAPH_API_KEY` set |
| Wallet mode: "The wallet needs a little ETH" | Send Sepolia ETH to your wallet address ([step 2](#2-get-test-funds)), then run `fund` |
| Wallet mode: "The wallet holds 0 USDC" | Claim test USDC from the faucet to your wallet address, then run `fund` |
| Wallet mode: the agent says escrow is too low | Run `fund` again. Nothing was charged |
| `npx` or `node` isn't found by your agent | Install Node.js 20 or later, then restart the agent |
| The agent writes out a tool call as text and no answer comes back | The AI model is too small to use tools reliably. Pick a larger one in your agent |
| The agent doesn't use Telegraph | Say "Use Telegraph" in your question, and check the server is listed in the agent's MCP or tools settings |
| Your app asks to approve a Telegraph tool | Normal the first time you use it. Approve it |
| The server stops with "At least one private key is required" | Your computer has an old copy of the server saved. Run `rm -rf ~/.npm/_npx`, then restart the agent |
| You used **Add Telegraph** on the Integrations page but asking fails | Check your Anjoman balance, and that the key is still active on the [API keys page](https://anjoman.ai/dashboard/api-keys) |
| With an API key set, only the free tools work, or the log shows a version below 2.4.1 | An older copy of the server runs. Remove a global install with `npm uninstall -g @telegraphprotocol/telegraph-protocol-mcp`, make sure the config says `@latest`, then restart the agent |

---

## Skill registration

The repository ships one skill, `anjoman` (`skills/anjoman/`). It asks Telegraph through your Anjoman account with an API key and needs no MCP server. See the [Anjoman skill](anjoman-skill.md) guide to install it.

---

## Security notes

- **Your API key is a password.** It can spend your Anjoman balance, so keep the balance to what you plan to spend. It sits in your agent's config (`setup` writes it with mode 0600), never in a repository. Revoke it on the [API keys page](https://anjoman.ai/dashboard/api-keys) to cut an agent off at once. It is never in a tool result or a log, so the model does not see it through MCP.
- **An agent that can run shell commands** (Claude Code, Cursor, Goose) can read its own config file. The real protection there is a small balance, the key's limits (30 requests a minute, an optional expiry date) and the daily limit.
- **The agent has no tool that moves funds in key mode.** Top-ups happen on the website.
- **In wallet mode,** use a wallet made for this, holding only what you plan to spend. The key stays in `~/.telegraph/wallet.json` (mode 0600) and is never in an agent's config. Deposits and withdrawals happen in your terminal, after you confirm, unless you set `TELEGRAPH_ALLOW_AGENT_DEPOSIT`.
- **No network port is opened.** The agent and the server talk over stdin and stdout only.
