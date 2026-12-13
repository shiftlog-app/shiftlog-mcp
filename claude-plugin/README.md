# ShiftLog.it: Timesheets & IP Box

Log your billable hours in ShiftLog.it, the work log and timesheet app for
contractors and freelancers, and look up what you logged, without leaving
Claude. For Polish taxpayers, Claude can also check a year of IP Box records
(ewidencja IP Box).

## Work log

Ask Claude to log the work you just did, with the hours and a description, or
to total and summarise what you logged for a client or a period.

## IP Box check (Polish taxpayers)

Attach your IP Box work record, sales invoices, costs or KPiR, and any yearly
summary or accountant's calculation, then ask Claude to check your IP Box for
the year. Claude reads the figures, shows you what it read, asks about anything
missing, and runs the ShiftLog.it `ipbox_check` tool. You get the IP work share
(udział pracy IP) per month, IP and non-IP revenue, costs, the nexus ratio, the
qualifying income taxed at 5%, and findings in plain Polish. If your documents
state results, the check tells you whether they match.

Example: "Sprawdź moją ewidencję IP Box za 2025 rok. Rozliczam się liniowo."

## Data

You need a ShiftLog.it account (the Free plan is enough, for the IP Box check
too). The plugin connects to ShiftLog.it at https://shiftlog.it/mcp after you
sign in and approve it. For the IP Box check, only the figures Claude puts in the tool
call reach the server (amounts, dates, hours, cost descriptions, client names
unless you ask Claude to anonymise them), never the files; nothing is stored.
Work you log is saved to your ShiftLog.it account. The connection can't edit or
delete anything. Privacy policy: https://shiftlog.it/privacy

The IP Box check is a helper calculation, not tax advice.
