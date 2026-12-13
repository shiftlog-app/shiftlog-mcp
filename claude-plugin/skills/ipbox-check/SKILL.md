---
name: ipbox-check
description: Check a Polish taxpayer's IP Box (the 5% tax on qualifying IP income) for one tax year from their own documents. Use when the user wants their IP Box records checked or calculated, for example "sprawdź moją ewidencję IP Box", "czy dobrze policzyłem IP Box", "policz nexus i dochód do 5%", or attaches an IP Box spreadsheet (ewidencja), sales invoices, a KPiR or an accountant's IP Box calculation. Not for general questions about what IP Box is.
---

# Checking a Polish IP Box year with ShiftLog.it

The `ipbox_check` tool of the ShiftLog.it connector does the IP Box arithmetic for one tax
year: the IP work share per month (udział pracy IP), IP and non-IP revenue, costs by bucket,
the nexus ratio, the qualifying income taxed at 5% and the rest for the ordinary rate, with
findings in Polish. It stores nothing and reads nothing from the user's ShiftLog.it account.
Your job is to read the user's documents accurately and pass the figures; the tool does the
calculation.

## Before calling the tool

1. Read every document the user gave: the IP Box work record (ewidencja: hours and non-IP
   hours per month), sales invoices, costs or the KPiR, and any summary that states results
   (their own yearly summary, an accountant's calculation, a filed PIT/IP).
2. Show the user, in a table, what you read from each file and where it came from, before
   calling the tool. Let them correct it.
3. Never guess a missing fact. If the tool needs something the documents don't say (the tax
   form, whether a client contract transfers the IP rights, how the records split revenue,
   how hours and an invoice's IP percentage combine), ask the user.
4. Offer to anonymise first: client names as "Klient A", "Klient B" (consistently), generic
   cost descriptions. Amounts, dates and hours stay as they are.

## Calling the tool

- Amounts are net PLN. For a foreign-currency invoice, pass the amount, currency, dates and
  NBP rates instead of a PLN amount. A refund or credit note is a negative cost.
- When the documents state results, pass them as the year's declared figures (and a month's
  stated IP revenue as that month's declared split) so the tool checks them. Don't compare
  them yourself.
- Confirm completeness only if the user explicitly says the data is complete; otherwise the
  result is provisional, and that's fine.

## Presenting the result

- Answer in plain Polish. Explain each finding by its title and message: "Blokuje wynik" for
  what must be resolved before the figures are final, "Do sprawdzenia" for what was worked out
  but deserves a look.
- Call the IP work share "udział pracy IP". Don't quote field names, status values or formula
  letters.
- Show per month: udział pracy IP, IP revenue; then for the year: nexus, qualifying income,
  the 5% tax and what goes to the ordinary rate.
- Say it is a helper calculation, not tax advice, and that the final figures are worth
  checking with their accountant.
