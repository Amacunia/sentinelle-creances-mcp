# Sentinelle créances: French insolvency claim deadlines MCP server

**MCP server and pay-per-call API for AI agents.** For any French company (SIREN), it returns the insolvency proceedings published in the BODACC, the official gazette (safeguard, receivership, liquidation), and for each opening judgment the exact last day for a creditor to file a claim, the number of days left and the court-appointed representative to write to.

## Why it exists

When a French company enters *sauvegarde*, *redressement judiciaire* or *liquidation judiciaire*, the opening judgment is published in the BODACC. From that day, every creditor has **two months** to file its claim with the court-appointed representative, **four months** if it does not live in the territory of the court (art. R622-24 Code de commerce). Miss it and the claim is time-barred: the money is lost.

Nobody tells the creditors, except those the representative already knows. Credit managers, accountants, debt collectors and lawyers have to watch the gazette themselves, for every customer. This server does the watching and the date arithmetic: one call, up to 50 companies, every opening judgment, every open deadline.

<!-- genere:debut -->
## At a glance

- **MCP endpoint (streamable HTTP):** `https://creances.amacunia.fr/mcp`
- Service version: 0.7.1
- **Official MCP Registry:** `fr.amacunia/bodacc-insolvency-claim-deadline`
- **Free sample:** https://creances.amacunia.fr/v1/exemple
- **Docs for agents:** https://creances.amacunia.fr/llms.txt and https://creances.amacunia.fr/openapi.json
- Paid with the [x402](https://x402.org) protocol, USDC on Base. No account, no API key, no subscription.

## Tools

2 paid tools, 1 free tool.

| Tool | Price | What it does |
|---|---|---|
| `creances_example` | free | Free sample: real output for SIREN 910759158 as of 2026-11-09, while a claim window was open. |
| `creances_lookup` | 0.01 USDC (x402) | Use this when checking if a French company is in insolvency proceedings and until when a creditor can file its claim. |
| `revendication_lookup` | 0.01 USDC (x402) | Use this when a supplier, lessor or owner must know until when movable property can still be claimed back from a French company in insolvency proceedings. |

## Inputs

### `creances_lookup`

| Argument | Required | Description |
|---|---|---|
| `sirens` | yes | 1 to 50 SIREN (9 digits) or SIRET (14 digits), comma-separated |
| `residence` | no | Where the creditor lives: metropole (default), etranger (abroad), or an overseas code (971 to 978, 986 to 988). Two more months when it differs from the court's territory |
| `free_trial` | no | Set to true to ask for the free trial (3 calls per day per caller, shared with the web route, within a daily cap for the service). Without it, the tool asks for an x402 payment. |

### `revendication_lookup`

| Argument | Required | Description |
|---|---|---|
| `sirens` | yes | 1 to 50 SIREN (9 digits) or SIRET (14 digits), comma-separated |

## HTTP routes

Every route is paid with x402 (HTTP 402, then retry with the payment).

| Route | Price | What it returns |
|---|---|---|
| `GET /v1/creances` | 0.01 USDC | French insolvency notices (BODACC) and creditor claim filing deadline, by SIREN |
| `GET /v1/revendication` | 0.01 USDC | French insolvency (BODACC): deadline to claim back movable property, by SIREN |

Free trial: 3 calls per day per caller with `free_trial=1` on `GET /v1/creances`.

## Connect

**Claude Code**

```bash
claude mcp add --transport http sentinelle-creances https://creances.amacunia.fr/mcp
```

**Claude Desktop / claude.ai:** Settings, Connectors, *Add custom connector*, URL `https://creances.amacunia.fr/mcp`.

**Cursor** (`~/.cursor/mcp.json`)

```json
{ "mcpServers": { "sentinelle-creances": { "url": "https://creances.amacunia.fr/mcp" } } }
```

**VS Code** (`.vscode/mcp.json`)

```json
{ "servers": { "sentinelle-creances": { "type": "http", "url": "https://creances.amacunia.fr/mcp" } } }
```

## Paying with x402

The paid tools follow the x402 MCP convention: the first call returns the payment requirements (scheme `exact`, network Base `eip155:8453`, asset USDC); the client signs a payment, puts it in the request `_meta` under `x402/payment`, and calls again. The payment is settled only if the tool succeeds.

A minimal Python client is in [`examples/pay_mcp.py`](examples/pay_mcp.py):

```bash
PRIVATE_KEY=0x... uv run examples/pay_mcp.py 910759158,552081317
```
<!-- genere:fin -->

## Data and limits

- Source: BODACC (Bulletin officiel des annonces civiles et commerciales), published by the Direction de l'information légale et administrative (DILA), read live through its open API, under the Licence Ouverte (Etalab).
- Deadline rule: two months from the BODACC publication, four outside the territory of the court (art. R622-24 Code de commerce); same day of the month, or the last day of the month when that day does not exist (art. 641 Code de procédure civile).
- The deadline returned is the strict one. The extension to the next working day when it falls on a weekend or a public holiday (art. 642) is returned separately, in `report_possible_jour_chome`, and is not guaranteed.
- Opening judgments, and the termination of a plan that opens new proceedings, start a window. Conversions and closures do not.
- A creditor holding a published security interest or contract must be notified personally, and its deadline runs from that notice. Lifting the time bar can be asked within six months of publication (art. L622-26).
- Information only, not legal advice. The notice published in the BODACC prevails.

## Also listed on

- [data.gouv.fr reuse](https://www.data.gouv.fr/reuses/sentinelle-creances-date-limite-de-declaration-de-creance-apres-une-procedure-collective-pour-agents-ia)
- Coinbase x402 Bazaar
- Official MCP Registry: `fr.amacunia/bodacc-insolvency-claim-deadline`

## Same author

- [Sentinelle catnat](https://github.com/Amacunia/sentinelle-catnat-mcp): French natural-disaster decrees per commune and the open insurance-claim deadline.

## About this repository

This repository holds the public documentation, the MCP Registry manifest ([`server.json`](server.json)) and client examples. The service itself runs at `creances.amacunia.fr`. Issues and questions are welcome.

---

### En français

Serveur MCP et API payable à l'appel pour les agents IA : pour une entreprise française (SIREN), les procédures collectives publiées au BODACC et la date limite de déclaration de créance, avec les jours restants et le mandataire à qui écrire. Un centime de dollar par appel (protocole x402, USDC sur Base), jusqu'à 50 entreprises. Présentation : https://creances.amacunia.fr
