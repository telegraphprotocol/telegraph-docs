---
description: Install the Anjoman skill so your AI agent uses Anjoman whenever a task needs outside intelligence. One command, one API key, no MCP server and no wallet.
---

# Anjoman Skill for AI Agents

The Anjoman skill makes Anjoman your agent's default for outside intelligence. You install it once and add an API key. After that, whenever a task needs live data, research or a specialist check, your agent sends the request to Anjoman on its own, even if you never mention Anjoman or Telegraph, and brings the answer back into your normal session.

The Telegraph network does the work: its agent asks the best-ranked specialist miners it needs, within a maximum budget, and writes one answer. The skill does not rebuild any of that. It carries your request through your Anjoman account and reports what came back.

---

## What you get

- **One entry point for everything.** You do not decide whether a task needs one miner, several, or a whole workflow. Anjoman decides.
- **A spending limit that you control.** Every request carries a maximum budget ($0.26 by default), and your own limit in Anjoman always holds. [Spending](#spending) shows how to set one.
- **The full picture of each answer:** the status, the cost, which miner answered and the payment receipt.
- **Honest failures.** A partial answer, a request your limit or balance cannot cover and a rejected key are each reported as what they are.
- **Nothing to configure.** No MCP server, no wallet and no extra dependencies. It needs Node.js 18 or later.

It does not take over your agent. It is for requests that need information or analysis from outside your project and conversation: live prices and market data, weather, news, web or academic research, security or compliance checks, wallet or contract risk, fact checks, and research that needs several sources. Editing code and files, running tests and anything your project already answers stay with your agent's own tools.

---

## Step 1: Get an API key

1. Sign in at [anjoman.ai](https://anjoman.ai) and make sure the account has a balance. See [Use an API Key](api-keys.md) for deposits.
2. Create a key on the [API keys page](https://anjoman.ai/dashboard/api-keys), or open the skill section on the [Integrations page](https://anjoman.ai/dashboard/integrations), which makes a key for you and shows the commands below with it filled in.

The key starts with `anjoman_`. Treat it like a password: it can spend your balance.

## Step 2: Install the skill

In a terminal:

```bash
npx skills add telegraphprotocol/telegraph-mcp --skill anjoman
```

It asks which agents to add the skill to and puts it where each one looks for skills. Add `-g` to install it for all your projects instead of the current one.

You can also copy the [`skills/anjoman`](https://github.com/telegraphprotocol/telegraph-mcp/tree/main/skills/anjoman) folder into your agent's skills folder by hand.

## Step 3: Add your key

There are two ways. Pick one.

### Option A: save it once with `login` (recommended)

`login` stores the key in a private file, `~/.anjoman/key`, readable only by you. Every project and every agent on the machine then finds it, so you do it once.

Run it **in a normal terminal, not inside your agent**, so the key never goes into a chat. It asks for the key and does not show it as you type.

**macOS and Linux:**

```bash
node ~/.claude/skills/anjoman/scripts/anjoman.mjs login
```

**Windows**, in PowerShell:

```powershell
node "$HOME\.claude\skills\anjoman\scripts\anjoman.mjs" login
```

The path depends on where the skill was installed:

- **For one project:** the skill is in `.claude/skills/anjoman/` inside that project.
- **For all your projects** (installed with `-g`): it is in `~/.claude/skills/anjoman/`.
- **Other agents** use their own skills folder, such as `.agents/skills/anjoman/`.

Not sure where it went? Run `npx skills list` (add `-g` for the global ones) to see the installed skills.

### Option B: an environment variable

Set it, then restart your agent so it sees it.

**macOS and Linux**, in `~/.zshrc` or `~/.bashrc`:

```bash
export ANJOMAN_API_KEY=anjoman_your_key
```

**Windows**, in PowerShell:

```powershell
setx ANJOMAN_API_KEY "anjoman_your_key"
```

If both are set, the environment variable is used.

### Check that it worked

From the skill's folder, run:

```bash
node scripts/anjoman.mjs balance
```

It shows your account balance, your spending limit and your recent spend. If it says `No Anjoman API key`, the key is not being found: check the steps above, and restart your agent after setting a variable.

Never paste the key into a chat with your agent, and never put it in a file inside a project.

## Step 4: Ask something

Ask your agent as you normally would, without mentioning Anjoman:

> What is Bitcoin trading at, what is the weather in Karachi, and what is the euro worth in US dollars?

The agent recognises that this needs outside data, runs the skill, and answers from what Anjoman returns.

---

## How it works

The skill is a folder with two parts:

- `SKILL.md` tells the agent when to use it and how to read the result. Agents decide whether to load a skill from its description, which is why it works without being named.
- `scripts/anjoman.mjs` is one file with no dependencies. It sends your request to the Telegraph network's ask (`/engine/ask`) through your Anjoman account, with your key and a maximum budget, and prints the answer followed by a report.

The agent runs it like this:

```bash
node scripts/anjoman.mjs ask "What is Bitcoin trading at right now?"
```

A request answers in one reply, usually within a minute. A request that runs longer ends in a gateway timeout (504) and may still be billed, so the agent keeps each request to one fact or check, sends the parts of a bigger objective as separate requests and combines them itself. If a request fails or comes back partial, it retries once, smaller, then finishes with its other tools and says what was missing.

### The report

Every answer is the answer's fields, then a short report:

```
— Anjoman · ask —
Status: complete
Intent: CRYPTO_PRICE_USD
Miner: Kraken Spot Price (id 2865)
Cost: $0.01
Receipt: 0xca1802bb…
```

| Line | What it is |
|---|---|
| **Status** | `complete`, `PARTIAL` (only part of the request was answered; a **Missing** line says what), `UNVERIFIABLE` (an answer exists but could not be checked) or `UNAVAILABLE` (nothing usable came back). |
| **Intent** | The kind of question it was answered as. |
| **Miner** | Who answered. |
| **Cost** | What the request cost. |
| **Receipt** | The payment receipt. |

A partial answer is never passed off as complete. `--json` prints the result as one object.

### Follow-ups

Each request stands alone: there are no conversations. A follow-up has to say what it is about, so "and in euros?" becomes "BTC price in euros". The agent does this for you.

### An exact intent, or one miner

```bash
node scripts/anjoman.mjs ask "What is Bitcoin trading at?" --intent CRYPTO_PRICE_USD --params '{"symbol":"BTC"}'
node scripts/anjoman.mjs miner crypto-kraken "BTC price"
node scripts/anjoman.mjs miner 2865 --endpoint /query --method GET --payload '{"venue":"kraken","pair":"BTC-USD"}'
```

With an intent and params, that intent's top live miner answers and the next ranked ones are asked for anything it missed. `miner` is a **miner call**: one miner you name, by its id or slug, with no routing and no fallback, at that miner's price.

### Develop a request first (optional)

`ask` sends your request as it is, and normally that is all you need. The Anjoman app also has a step before it: it develops what you typed into a complete request, shows it with a cost estimate, and sends it only when you approve. The skill offers that step as a separate, optional command:

```bash
node scripts/anjoman.mjs develop "Is now a good time to buy a used car in Lahore?"
```

`develop` is free: it sends nothing to the network and charges nothing. It prints one of two things:

- **A developed request**, with its complexity (`easy`, `medium` or `hard`) and an estimated cost range. If you approve it, send it unchanged with `ask "<the request>"`. To change it, run `develop` again with your change as the objective and the request in `--previous "<request>"`.
- **One question** it cannot do without. Answer it by running `develop` again with the objective, a blank line and `Answer to "<the question>": <your answer>`.

`--context "<text>"` gives it earlier facts for a follow-up. `ask` never calls `develop` by itself; your agent uses it only when you ask for a request to be developed and reviewed first. It is limited to 20 calls a minute per key.

---

## Spending

The limit is yours to set, and it lives on your account. By default there is **no account limit**; each request still carries the skill's own maximum budget of $0.26. Most requests cost a few cents.

To set one, sign in to [anjoman.ai](https://anjoman.ai), open the chat and use the **spend limit** button beside the message box. Enter the most one message may spend. It is saved on your account, and Anjoman applies it to **every request from your account**: the chat, your API keys, and agents using the skill. A request cannot go above it, whatever the agent sends, and a key cannot change it. Only you can, from a signed-in session. Remove it from the same button.

An agent or a single session can set a lower ceiling than yours, but never a higher one:

```bash
export ANJOMAN_MAX_SPEND_USD=1
node scripts/anjoman.mjs ask "…" --max-spend 0.5
```

A limit is a ceiling, not the price. While a specialist is working, Anjoman holds back up to about $0.26 for it and gives back what the call did not cost. A request that asks several specialists at once needs room for all of them, so pick a limit well above what you expect to spend. A limit under about $0.30 per specialist stops steps early even when the real cost would be cents.

A request your limit or balance cannot cover is refused with the reason, and nothing is charged; the agent tells you. To raise the limit, use the spend limit button in Anjoman. The agent never sets, raises or removes a limit by itself.

To see your balance, your limit and recent spend:

```bash
node scripts/anjoman.mjs balance
```

The skill cannot deposit or withdraw. Add funds in Anjoman, from the wallet menu.

---

## Make Anjoman the default

Agents decide whether to use a skill from its description, and some agents are stricter about it than others. To make it more certain, add a short rule to your agent's own instructions (`CLAUDE.md`, `AGENTS.md` or a Cursor rule). Print it with:

```bash
node scripts/anjoman.mjs rule
```

Or copy it from the skill section on the [Integrations page](https://anjoman.ai/dashboard/integrations). The rule is wrapped in `<!-- anjoman:start -->` and `<!-- anjoman:end -->` markers so you can find and remove it later. The skill never edits your instruction files.

---

## Where it works

The skill uses the open Agent Skills format: a folder with a `SKILL.md`. It needs an agent that reads skills and can run a command, plus Node.js 18 or later and internet access.

- **Claude Code** is tested. With the skill installed, a plain question about live prices started it without the agent being told to, and an unrelated coding task left it alone.
- **Other agents that read skills** (Cursor, Codex and others) should work with the same folder, but are not yet tested. Where an agent does not start the skill on its own, add the rule above.
- **Chat apps that cannot run commands**, such as Claude Desktop's chat, cannot run the skill. Use the [Telegraph MCP server](mcp-server.md) there.

---

## Skill or MCP server

| | Anjoman skill | Telegraph MCP server |
|---|---|---|
| Best for | Letting your agent use Anjoman for ordinary requests, plus miner calls | Direct access to specific miners, intents and rankings, and apps that cannot run commands |
| Setup | One install and one API key | An MCP server configured in each app |
| Multi-miner asks, your spending limit, receipts | Yes | Yes |

They can be installed together. The skill is for everyday requests, and the MCP server is for when you want to choose a miner yourself.

---

## Errors

| You see | What it means | What to do |
|---|---|---|
| `No Anjoman API key` | No key is set. | Do [Step 3](#step-3-add-your-key). |
| `401` and "key was rejected" | The key is wrong, expired or revoked. | Check it or create a new one on the [API keys page](https://anjoman.ai/dashboard/api-keys). |
| `402` or a balance message | The account cannot pay. | Add funds in Anjoman. |
| `429` | A key makes up to 30 requests a minute. | Wait a minute and try again. |
| Status `PARTIAL` | Only some of the request was answered. | Read the **Missing** line and ask again for that part. |
| Status `UNVERIFIABLE` or `UNAVAILABLE` | No checked answer came back. | Try again later, or ask in another way. |

---

## Keep a key safe

- Keep the key in an environment variable or in `~/.anjoman/key`, never in a project file or a public repository.
- Make a separate key for the skill, so you can revoke it without stopping anything else.
- Revoke a key on the [API keys page](https://anjoman.ai/dashboard/api-keys) if it may have been seen. It stops working at once.
- The skill never prints the key. A skill runs with your agent's permissions, so install only skills you trust.

---

## Questions

**Does my agent need to know about Telegraph?** No. The skill's description tells it when to use Anjoman.

**Where do I see what a request cost?** In the report, on the API keys page and on [Account & Billing](https://anjoman.ai/dashboard/account).

**Can I limit what it spends?** Yes. See [Spending](#spending).

**Where is the code?** In the [telegraph-mcp repository](https://github.com/telegraphprotocol/telegraph-mcp/tree/main/skills/anjoman).
