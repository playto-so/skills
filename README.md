# Playto skills

One skill for AI agents, for now: **get-paid-from-abroad-india**. It helps a business in India that invoices clients in other countries.

Ask your agent things like:

- "My client in Texas paid for a website. Which purpose code do I give my bank?"
- "My CA wants a FIRC for a payment that came into ICICI. What do I ask the bank for?"
- "I'm invoicing $3,000 to a client in the US. What will reach my account by card, PayPal and bank transfer?"

You don't need a Playto account for any of it.

## Install

```bash
npx skills add playto-so/skills
```

In Hermes Agent:

```bash
hermes skills install playto-so/skills/skills/get-paid-from-abroad-india
```

Or copy the [get-paid-from-abroad-india](skills/get-paid-from-abroad-india) folder into your agent's skills folder. It holds one text file and no scripts.

## What it does

1. **Purpose code.** Looks up the codes whose official words fit the work and writes the line to send your bank. The bank has the final say.
2. **Proof of payment.** Explains FIRC, BIRC, FIRA and eBRC, says which one to ask for, and writes the letter.
3. **What lands.** Adds up the payment fee, the payout fee, the exchange rate and your bank's charge, so you compare the rupees that arrive.
4. **Deadlines.** Gives the RBI's periods for bringing the money in and filing the export declaration, with the regulation and the date it was checked.

## Where the answers come from

The skill holds no prices and no code list, because both would go out of date in your copy. The agent looks them up when you ask and gives you the source. It uses Playto's public pages and public MCP server, and each provider's own pricing page. The server is read-only and has no sign-in. To connect it directly in Claude Code:

```bash
claude mcp add --transport http playto https://playto.so/api/mcp
```

A lookup sends a short description of the work, an amount or a country. The skill tells the agent never to send names, account numbers, invoices or tax numbers.

The RBI and GST points link to the official text, checked on 24 December 2026. This is general information. Check with your bank and your chartered accountant before you act on it.

## Who makes it

[Playto](https://playto.so/?utm_source=agent-skill&utm_medium=skill&utm_campaign=get-paid-from-abroad-india&utm_content=agent-skill-20261224-b1uk&utm_term=readme) is a way for businesses to get paid by clients abroad. The skill mentions Playto where you compare options and tells the agent to work out every option the same way, ours included.

Found something wrong or out of date? Open an issue and link the source.

## Licence

[MIT](LICENSE)
