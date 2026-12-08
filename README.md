# MYOB API integration and MCP server: connect MYOB to ChatGPT, Claude and any AI agent

MYOB API integration and MCP server, unofficial, by Cotlet. Your AI works in your own signed-in MYOB account: invoices, bills, bank feeds and reconciliation, contacts, inventory, payroll and reports, on the same screens your login opens. No developer and no MYOB API key needed. Cotlet is independent and is not affiliated with MYOB.

**Does MYOB have an API or an MCP server?** MYOB has an official connector for Claude and ChatGPT, but it is read-only, in beta in Australia (announced 17 Aug 2026) and returns account-level numbers only. The MYOB Business API is paid: its Developer Program costs $110 to $630 a month (checked 23 Nov 2026), and MYOB says it does not support webhooks. MYOB has no Zapier app and no Make app.

## What small business owners and bookkeepers ask their AI to do in MYOB

| Job | Ask your AI | Make it repeat |
|---|---|---|
| Bank feed coding | "Code this week's uncoded bank feed transactions to the right accounts and show me the matches before you save." | Weekly |
| Duplicate bank transactions | "Find duplicate transactions from the bank feed this month and list them for me to remove." | Monthly |
| Bills from supplier invoices | "Create bills in MYOB from these supplier invoices and receipts. Show me before you save." | When invoices come in |
| Invoices from a spreadsheet | "Enter the 35 invoices in this Excel sheet into MYOB. Show me the first three before you save the rest." | Weekly |
| Overdue invoices | "List overdue invoices by customer and draft a reminder for each. Send nothing yet." | Weekly |
| Transactions behind an account | "Show the transactions behind this quarter's motor vehicle expenses and flag anything odd." | When you review the books |
| BAS figures | "Prepare this quarter's BAS figures from MYOB and list what needs checking before I lodge." | Quarterly |
| Bank statement into MYOB | "Turn this bank CSV into a file MYOB will import." | When a feed is missing |
| Invoices with line items to Excel | "Export all invoices from this financial year with their line items to Excel." | When you need it |
| Numbers in Google Sheets or Power BI | "Put daily sales, receivables and bank balance in my Google Sheet." | Your own endpoint, called from Google Sheets or Power BI |
| Moving to Xero | "Export customers, suppliers, items, invoices and bills before I move to Xero." | Once |

Your AI asks you before it saves, sends or changes anything in your books. Payments stay in your hands: Cotlet refuses payments, and you lodge your BAS yourself.

## Your own MYOB API, built with Cotlet

MYOB's API needs a paid Developer Program and a developer. With Cotlet you build your own: your AI does the job once in your Cloud Browser, you save it as an endpoint, and you call it from Google Sheets, Power BI, Shopify, Pipedrive, Zapier, Make, n8n, your own code.

Examples you can build in a few minutes (none of them exists until you build it):

| Endpoint you build | What it returns or does |
|---|---|
| `uncoded-transactions` | bank feed transactions not yet coded, with date, amount and description |
| `overdue-invoices` | overdue invoices by customer with amount and days overdue |
| `account-transactions` | transactions behind an account for a period |
| `invoices-export` | invoices with line items for a period |
| `bas-figures` | BAS totals for a quarter, from your MYOB reports |
| `create-bill` | creates a bill from the lines you send; nothing is paid (writes only after you allow it) |

Call it with your Cotlet API key, JSON in and JSON out:

```bash
curl -X POST https://cotlet.dev/api/v1/custom/uncoded-transactions \
  -H "Authorization: Bearer $COTLET_API_KEY" -H "Content-Type: application/json" -d '{}'
```

Limits: one call runs up to 90 seconds, writes wait for your consent, payments are blocked. Start here: https://cotlet.dev/app/custom-api/new?app=myob

## Connect in 2 minutes

Sign up at https://cotlet.dev, sign in to MYOB once in your Cloud Browser, then add Cotlet to your AI.

### Claude

Settings → Connectors → Add custom connector, paste `https://cotlet.dev/mcp/v1` and sign in with Cotlet.dev.

### ChatGPT

Open Plugins in ChatGPT, choose Create as a plugin, paste `https://cotlet.dev/mcp/v1` and sign in with Cotlet.dev. No API key needed.

### Claude Code

```bash
claude mcp add --transport http cotlet https://cotlet.dev/mcp/v1 --header "Authorization: Bearer $COTLET_API_KEY"
```

### Cursor

Copy `.cursor/mcp.json` from this repo into your project:

```json
{
  "mcpServers": {
    "cotlet": {
      "url": "https://cotlet.dev/mcp/v1",
      "headers": {
        "Authorization": "Bearer ${COTLET_API_KEY}"
      }
    }
  }
}
```

## Run it locally (stdio)

This repo is a real MCP server. It speaks MCP over stdio, lists its MYOB tools without any key, and forwards every tool call to the hosted Cotlet.dev server. The hosted URL above stays the recommended way. Use this when your client only starts local servers.

```json
{"mcpServers":{"myob":{"command":"uvx","args":["myob-mcp"],"env":{"COTLET_API_KEY":"your-key"}}}}
```

Or with Docker:

```bash
docker build -t myob-mcp .
docker run -i --rm -e COTLET_API_KEY myob-mcp
```

Tools: `myob_guide`, `myob_status`, `myob_open`, `myob_read`, `myob_click`, `myob_type`, `myob_close`. Without `COTLET_API_KEY` a tool call answers: "Set COTLET_API_KEY. Get a key at https://cotlet.dev/app".

## Command line

Python 3.10+, nothing else to install. From PyPI:

```bash
pip install myob-mcp        # or run it once: uvx myob-mcp connect
myob-mcp connect
```

Or straight from this repo:

```bash
export COTLET_API_KEY="your-key"
python3 myob_agent.py connect   # ready config for Claude Code, Cursor, ChatGPT
python3 myob_agent.py status    # is MYOB ready in your Cotlet.dev account
python3 myob_agent.py guide     # MYOB screens and sign-in link
python3 myob_agent.py read      # open MYOB, read the page, close the browser
python3 myob_agent.py tools     # list Cotlet.dev tools
python3 myob_agent.py serve     # start the stdio MCP server (same as no argument)
```

## What you can ask your AI to do in MYOB

These are real jobs MYOB users asked about. Cotlet lets ChatGPT, Claude or any MCP client do them in your own signed-in MYOB account.

### Bank feeds and reconciliation

#### Can ChatGPT or Claude code my MYOB bank feed transactions and reconcile them, or can it only read the data?

Yes. MYOB's own connector for Claude is read only. With Cotlet, your agent works in your signed-in MYOB Banking page: it codes bank transactions, matches them to invoices and bills and lists the ones that match nothing. Nothing is saved until you say yes.

Ask your agent: "Check this month's MYOB bank transactions, match them to open invoices and bills, suggest an account for the rest and list anything that matches nothing."

As an API endpoint: Yes. Save the unmatched-lines check as an endpoint in Cotlet and call it every Friday from n8n, Make or Zapier to get the list by email.

#### How do I stop MYOB bank feeds creating duplicate transactions and fix the doubles already there?

Partly. Doubles often start at the bank connection, which Cotlet cannot fix, so new ones can still appear. With Cotlet, your agent scans Banking for transactions with the same date and amount, shows each pair and removes the extra one. Nothing is deleted until you say yes.

Ask your agent: "Scan MYOB bank transactions for the last 60 days, list pairs with the same date and amount and show me which one looks like the duplicate."

#### Can MYOB alert me in Slack or email when a bank feed stops or an invoice goes overdue? Does it have webhooks?

Partly. MYOB has no webhooks, so nothing pushes an alert when a feed stops or an invoice goes overdue. With Cotlet, your agent checks Banking and the overdue invoices on a schedule and tells you what it sees, ready to post to Slack or email.

Ask your agent: "Check MYOB Banking for accounts with no new transactions in 3 days and list invoices overdue by more than 14 days, with customer and amount."

As an API endpoint: Yes. Save the check as an endpoint in Cotlet and call it every morning from n8n, Make or Zapier to post the result to Slack or email.

#### How do I connect Stripe or PayPal to MYOB so payouts and processing fees reconcile on their own?

Yes. MYOB reconciles online invoice payments in Banking with Match transaction. With Cotlet, an automation reads your Stripe or PayPal payouts and fees every day in the cloud, from the same Cloud Browser, and matches them to the bank lines in MYOB. Nothing is recorded until you say yes to the rule once. After that it runs on its own.

Ask your agent: "Read last week's Stripe payouts with their fees and match each payout to its bank line in MYOB. List the fees that still need an account."

As an API endpoint: Yes. Save the payout read as an endpoint in Cotlet and call it weekly from n8n, Make or Zapier.

#### Can AI turn a bank PDF or a messy CSV into a file that MYOB will accept?

Partly. MYOB's Import statement takes QIF or OFX files, and users report that CSV files are refused. With Cotlet, your agent reads the PDF or CSV and writes a clean QIF file for you to import. Cotlet does not change anything in MYOB here.

Ask your agent: "Read this bank statement PDF and turn every line into a QIF file with date, description and amount that I can import into MYOB."

### Syncing MYOB with other tools

#### How do I sync customers and deals between Pipedrive (or HubSpot) and MYOB without typing them twice?

Yes. MYOB has no built-in CRM sync and no Zapier app. With Cotlet, your agent reads won deals and customers in Pipedrive or HubSpot and adds the missing ones in MYOB, both signed in in your Cloud Browser. Nothing is added until you say yes.

Ask your agent: "List deals won this week in Pipedrive, check each customer exists in MYOB and add the missing ones with name, email and address."

As an API endpoint: Yes. Save the won-deals read as an endpoint in Cotlet and call it daily from n8n or Make to add new customers to MYOB.

#### How do I connect Shopify or WooCommerce to MYOB so every order becomes an invoice and stock updates?

Yes. MYOB has no built-in shop sync. With Cotlet, an automation reads new orders in Shopify or WooCommerce every hour in the cloud and enters each as an invoice in MYOB with your item codes, so stock follows your MYOB item settings. Nothing is entered until you say yes to the rule once. After that it runs on its own.

Ask your agent: "Take yesterday's paid Shopify orders and enter each as a draft invoice in MYOB with the customer, items and GST. Show me the list first."

As an API endpoint: Yes. Save the daily order read as an endpoint in Cotlet and call it every morning from n8n, Make or Zapier.

#### How do I get my MYOB data into Power BI or Google Sheets automatically every day?

Yes. MYOB has no Zapier app, and MYOB's community says it knows of no plans for Power Automate. With Cotlet, your agent opens Reports in your signed-in MYOB, reads the numbers and writes them into a Google Sheet that Power BI can read. Nothing is added until you say yes.

Ask your agent: "Read the aged receivables and the profit and loss for this month from MYOB Reports and add them as new rows in my Google Sheet."

As an API endpoint: Yes. Save the report read as an endpoint in Cotlet and call it every morning from n8n, Make or Zapier to refresh the sheet.

#### How do I send timesheets from my rostering app into MYOB payroll without re-keying hours?

Yes. With Cotlet, an automation reads each person's hours in your rostering app every week in the cloud and enters them as timesheets in MYOB Payroll. Pay runs, Single Touch Payroll and super stay your own steps. Nothing is entered until you say yes to the rule once. After that it runs on its own.

Ask your agent: "Read this fortnight's hours per employee from my rostering app and enter them as timesheets in MYOB Payroll. Stop before any pay run."

As an API endpoint: Yes. Save the hours read as an endpoint in Cotlet that returns hours per employee as JSON, and call it each pay period from n8n or Make.

#### How do I push invoices from my CRM or job software into MYOB Business automatically?

Yes. MYOB has no webhooks and no Zapier app. With Cotlet, your agent reads completed jobs in your CRM or job software and enters the matching invoices in MYOB, both signed in in your Cloud Browser. Nothing is entered until you say yes.

Ask your agent: "Take this week's completed jobs from my job software and create a draft invoice in MYOB for each, with customer, lines and due date."

As an API endpoint: Yes. Save the completed-jobs step as an endpoint in Cotlet and call it every evening from n8n, Make or Zapier.

### Invoices, bills and items

#### Can AI chase my overdue MYOB invoices and send the reminders for me?

Yes. MYOB's Smart Invoice Reminders (Sales settings, Reminders tab) send reminders once switched on. With Cotlet, an automation checks overdue invoices every day, oldest first, and emails a personal note to each customer. Calls stay with you. Nothing is sent until you say yes to the rule once. After that it runs on its own.

Ask your agent: "List my overdue MYOB invoices, oldest first, draft a short reminder for each customer and flag the ones over 60 days for a phone call."

As an API endpoint: Yes. Save the overdue list as an endpoint in Cotlet and call it every Monday from n8n, Make or Zapier.

#### How do I make MYOB email a recurring invoice to the customer automatically every month?

Yes. MYOB creates recurring invoices from Recurring transactions, and community users ask how to have them emailed on their own. With Cotlet, an automation finds each month's new recurring invoices in the cloud and emails them to the customers. Nothing is sent until you say yes to the rule once. After that it runs on its own.

Ask your agent: "Find this month's recurring invoices in MYOB that have not been emailed and send each one to its customer. Show me the list first."

As an API endpoint: Yes. Save the unsent-invoice list as an endpoint in Cotlet and call it on the first of each month from n8n, Make or Zapier.

#### How do I bulk import 30-40 invoices a week from Excel into MYOB without retyping each one?

Yes. MYOB's Import/Export Assistant imports sales from a file, but community threads show the field mapping trips people up. With Cotlet, your agent reads your Excel rows and enters each invoice in MYOB. You see the first ones before the rest. Nothing is saved until you say yes.

Ask your agent: "Read the invoices in this Excel file and enter each one in MYOB with customer, date, items and GST. Show me the first five before you continue."

As an API endpoint: Yes. Save the entry step as an endpoint in Cotlet and call it from n8n, Make or a script when a new file arrives.

#### Can AI read supplier invoices and receipts and create the bills in MYOB for me?

Yes. MYOB's Purchases uploads take supplier documents. With Cotlet, your agent reads supplier invoices and receipts and creates each bill as a draft with the supplier and due date. Paying the bills stays with you. Nothing is saved until you say yes.

Ask your agent: "Read the supplier invoices in this folder and enter each as a draft bill in MYOB with supplier, amount, GST and due date. Show me before you save."

As an API endpoint: Yes. Save the bill entry as an endpoint in Cotlet and call it from n8n, Make or Zapier when a supplier invoice arrives by email.

#### How do I import inventory items with price levels A to F into MYOB in bulk?

Yes. With Cotlet, your agent reads your item list and creates each inventory item in MYOB with its description and the selling prices for price levels A to F. You see the first items before the rest. Nothing is created until you say yes.

Ask your agent: "Read this item list and create each inventory item in MYOB with code, name and prices for levels A to F. Show me the first five first."

### BAS, GST and payroll

#### Can AI prepare my BAS from MYOB and lodge it with the ATO, or do I still have to lodge it myself?

Partly. MYOB's AI BAS (beta) prepares figures during the quarter. With Cotlet, your agent reads the GST return in your signed-in MYOB Reports, lists transactions with odd GST codes and sums the figures for you. You lodge the BAS yourself.

Ask your agent: "Read the GST return for this quarter in MYOB, list transactions with unusual GST codes and give me the BAS figures with the sources."

As an API endpoint: Yes. Save the GST read as an endpoint in Cotlet and call it at the end of each month from n8n, Make or a script.

#### How do I make Payday Super payments from MYOB faster than the 7 to 10 days I am seeing?

Not on its own. The 7 to 10 working days users report come from MYOB's Payday Super processing, which Cotlet cannot speed up. With Cotlet, your agent reads your Pay Super page and lists each payment with its dates, so you can start earlier.

Ask your agent: "Read the Pay Super page in MYOB and list each super payment with its pay date, status and expected arrival date."

### Exports and leaving MYOB

#### How do I export all invoices with their line items from MYOB to Excel or CSV?

Yes. With Cotlet, your agent opens your signed-in MYOB, reads each invoice with its line items and gives you one Excel or CSV file, one row per line, so you do not export invoices one at a time.

Ask your agent: "Read every MYOB invoice from this financial year and give me one CSV with invoice number, date, customer, item, quantity, price and GST per line."

As an API endpoint: Yes. Save the export as an endpoint in Cotlet and call it monthly from n8n, Make or a script to get a fresh file.

#### Why does my MYOB report not export to Excel any more, and how do I fix it?

Yes. In AccountRight, MYOB's Excel export needs desktop Excel 2010 or newer, and users report it failing. With Cotlet, your agent reads the report in your signed-in MYOB and gives you the rows as a file without that export.

Ask your agent: "Open the profit and loss report for last quarter in MYOB, read every row and give me the figures as a CSV file."

As an API endpoint: Yes. Save the report read as an endpoint in Cotlet and call it from n8n, Make or a script whenever you need the file.

#### How do I get all my data out of MYOB before I cancel and move to Xero?

Yes. MYOB's help says to back up your company file before closing. With Cotlet, your agent goes page by page through your signed-in MYOB and saves customers, suppliers, invoices, bills and reports as files you keep. Cancelling stays with you.

Ask your agent: "Save every MYOB customer, supplier, invoice and bill as separate CSV files, plus the profit and loss and balance sheet for the last three years."

### Questions about your numbers

#### Can Claude look at the individual transactions behind an account in MYOB, not just the account totals?

Yes. MYOB's own connector for Claude is read only, and a beta user reports it shows account-level information. With Cotlet, your agent opens the account in your signed-in MYOB and reads the individual transactions behind the total.

Ask your agent: "Open the Travel expenses account in MYOB, list every transaction this year with date, supplier and amount, and point out any that look unusual."

As an API endpoint: Yes. Save the transaction read as an endpoint in Cotlet that takes an account name, and call it from n8n, Make or a script.

## Questions from MYOB users
**Does MYOB have an official connector for Claude or ChatGPT?**

Yes, read-only and in beta in Australia (announced 17 Aug 2026). It returns account-level numbers and cannot change your books. Cotlet works in your own MYOB login, reads the transactions behind each account and makes changes after your OK.

**Does MYOB have an API or a Zapier app?**

MYOB's API needs a paid Developer Program ($110 to $630 a month, checked 23 Nov 2026) and has no webhooks, and MYOB has no Zapier or Make app. With Cotlet you build your own endpoints in your signed-in MYOB account.

**Can AI code and reconcile my MYOB bank feed?**

Yes. Your AI codes uncoded bank feed transactions to the right accounts, finds duplicates and shows you every match before it saves.

**Can AI create bills in MYOB from supplier invoices?**

Yes. It reads supplier invoices and receipts and creates the bills, which you check before they are saved. Paying them stays with you.

**Can AI prepare and lodge my BAS from MYOB?**

It prepares the quarter's BAS figures from your MYOB reports and lists what needs checking. You lodge the BAS yourself.

**How do I bulk import invoices from Excel into MYOB?**

Your AI enters the invoices from your spreadsheet into MYOB and shows you the first ones before it saves the rest.

**How do I get everything out of MYOB before I move to Xero?**

Your AI exports customers, suppliers, items, invoices with line items and bills from the screens your login opens.

## Find it on

- [MYOB MCP server on Cotlet.dev](https://cotlet.dev/integrations/myob-api-mcp-server?utm_source=github&utm_medium=readme&utm_campaign=myob&utm_content=find)
- [MYOB API with Cotlet](https://cotlet.dev/integrations/api/myob?utm_source=github&utm_medium=readme&utm_campaign=myob&utm_content=find)
- [Does MYOB have an API or MCP server?](https://cotlet.dev/api-mcp-status/myob?utm_source=github&utm_medium=readme&utm_campaign=myob&utm_content=find)
- [PyPI package myob-mcp](https://pypi.org/project/myob-mcp/)

## More accounting apps on Cotlet

- [Tradify MCP](https://github.com/cotlet-connect/tradify-mcp)
- [TaxDome MCP](https://github.com/cotlet-connect/taxdome-mcp)
- [Invoice Simple MCP](https://github.com/cotlet-connect/invoice-simple-mcp)
- [Joist MCP](https://github.com/cotlet-connect/joist-mcp)
