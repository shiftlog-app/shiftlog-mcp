# ShiftLog.it MCP server

[ShiftLog.it](https://shiftlog.it) is a work log and timesheet app for
contractors and freelancers: log your hours, then generate the monthly
timesheet or work report your client needs, as a PDF, CSV or Excel file.

This is its hosted MCP server. Connect it to Claude, Claude Code, ChatGPT
or any other MCP client, and log the work you just did, or look up what you
logged, without leaving the conversation:

- "Log today's work: 3 hours, the checkout bug fix we just did. Reference JIRA-482."
- "What did I log for Acme last week, and how many hours in total?"
- "Log yesterday from 9:00 to 12:30: workshop with the client on the new onboarding flow."

For Polish taxpayers it also checks a year of **IP Box** figures (the 5%
relief on qualifying IP income) from your own documents: see
[IP Box check](#ip-box-check-polish-taxpayers).

There is nothing to install or run. You need a ShiftLog.it account (the
connection works on every plan, including Free).

| | |
|---|---|
| Endpoint | `https://shiftlog.it/mcp` |
| Transport | Streamable HTTP |
| Authentication | OAuth 2.1 with dynamic client registration: sign in to ShiftLog.it and approve the app |
| Registry name | `it.shiftlog/mcp` ([MCP Registry](https://registry.modelcontextprotocol.io/?q=shiftlog)) |

## Connect it

### Claude (claude.ai and the desktop app)

ShiftLog.it is in [Claude's connector directory](https://claude.ai/directory/connectors/shiftlog):

1. Open **Plugins** in the sidebar (**Customize** on Team and Enterprise
   plans), search for **ShiftLog** and click **+ Add**, or open
   [claude.ai/plugins?q=shiftlog](https://claude.ai/plugins?q=shiftlog).
2. Claude sends you to ShiftLog.it. Sign in if you aren't already.
3. The consent page shows which app is asking and what it will be able
   to do. Click **Allow**, and you're back in Claude.

It can also be added as a custom connector with the URL
`https://shiftlog.it/mcp`.

### Claude Code

Added on claude.ai, it shows up in Claude Code signed in with the same
account: run `/mcp`, choose **claude.ai ShiftLog.it** and authenticate.
Or add it directly:

```
claude mcp add --transport http shiftlog https://shiftlog.it/mcp
```

Then run `/mcp`, choose **shiftlog** and authenticate. Your browser opens
the same sign-in and consent page.

### ChatGPT

1. Open **Plugins**, click **+** and choose **Add custom MCP server**.
2. Enter the URL `https://shiftlog.it/mcp` and choose **OAuth**. No client
   ID is needed: ChatGPT registers itself.
3. Connect, sign in to ShiftLog.it and click **Allow**. ChatGPT asks you to
   confirm before it logs a task.

Guide: [Connect ShiftLog.it to ChatGPT](https://shiftlog.it/blog/connect-shiftlog-to-chatgpt)

### Other MCP clients

Add a remote (HTTP) server with the URL `https://shiftlog.it/mcp`. The
client finds the sign-in page by itself: an unauthenticated request gets
a `401` whose `WWW-Authenticate` header points to the protected resource
metadata (RFC 9728), and from there to the authorization server's
metadata at `https://shiftlog.it/.well-known/oauth-authorization-server`.
A typical JSON configuration:

```json
{
  "mcpServers": {
    "shiftlog": {
      "type": "http",
      "url": "https://shiftlog.it/mcp"
    }
  }
}
```

Redirect URIs must be `https`, or `http` to `localhost` or `127.0.0.1`.

## Tools

| Tool | What it does | Permission |
|---|---|---|
| `list_agents` | Lists your agents (the businesses or clients you log work for) and which one is current. | `tasks:read` |
| `list_tasks` | Lists an agent's tasks for a range of days (up to 92 days and 500 tasks), with dates, hours, titles, descriptions, your references and whether a task is already in a report. | `tasks:read` |
| `log_task` | Adds one task to an agent's work log: a date, the hours (or a start and end time), a description, and optionally a title and a reference such as a ticket id. | `tasks:write` |
| `ipbox_check` | Checks a Polish taxpayer's IP Box for one tax year from figures your AI reads out of your documents: the IP work share per month, IP and non-IP revenue, costs, the nexus ratio, the qualifying income taxed at 5%, with findings in Polish. Reads and stores nothing in your account. | any connection |

What the connection can't do:

- **It only adds.** No tool changes or deletes a task; edit tasks in the app.
- **It doesn't guess hours.** A task needs the duration you state.
- **It can't reach anything else** in your account: no settings, billing,
  reports or AI features. `ipbox_check` doesn't touch your account at all.

A task logged through MCP is like any other: it gets the agent's hourly
rate and appears in the work log, reports and exports.

## IP Box check (Polish taxpayers)

`ipbox_check` checks a year of the Polish IP Box from your own documents:
sales invoices, your IP Box work record (ewidencja: hours, non-IP hours),
costs and the KPiR, as spreadsheets or PDFs. Your AI reads them and sends
the figures to the tool; the tool does the arithmetic and returns:

- the IP work share (udział pracy IP) per month, IP and non-IP revenue,
  costs split between IP and the rest, and the nexus ratio, each with its
  working;
- the qualifying income taxed at 5%, and the rest for your ordinary rate;
- findings in plain Polish: what blocks a final result, and what to check;
- if your documents state results (a yearly summary, an accountant's
  calculation, a filed return), whether they match.

It never guesses a missing fact: your AI asks you instead. It's free on
every plan, including Free. It's a helper calculation, not tax advice:
check the final figures with your accountant.

A prompt to start with, in Polish:

```
Mam w tym folderze moją ewidencję IP Box za 2025 rok: miesięczne pliki i roczne podsumowanie. Sprawdź proszę moje IP Box za 2025 rok narzędziem ipbox_check.

Kilka informacji z góry:
- Rozliczam się podatkiem liniowym.
- Tworzę oprogramowanie, do którego mam autorskie prawa majątkowe: to jedno kwalifikowane prawo IP.
- Umowy z moimi klientami przenoszą na nich autorskie prawa majątkowe do kodu.
- Przychód IP dzielę według godzin pracy, tak jak w ewidencji.
- Nie potwierdzam jeszcze kompletności danych.

Najpierw pokaż mi w tabeli, co odczytałeś z każdego pliku i skąd. Jeśli czegoś brakuje, zapytaj mnie, zamiast zgadywać. Potem pokaż wynik po polsku: udział pracy IP w każdym miesiącu, nexus, dochód kwalifikowany, podatek 5% i wszystkie uwagi, wyjaśnione prostymi słowami.
```

In claude.ai, attach the files to the chat. PDFs always work; Excel files
need Claude's code execution and file analysis, which is on for most
accounts.

**What reaches our server** is only what your AI puts into the tool call:
amounts, dates, hours, cost descriptions and client names, never the files
themselves. We use it only to work out the answer: nothing is stored,
logged or added to your account (section 2.9 of the
[Privacy Policy](https://shiftlog.it/privacy)). You can see each call's
input in your client. The check doesn't need real names, so you can ask
your AI to leave them out:

```
Zanim wyślesz dane do ipbox_check, zanonimizuj je: zamiast nazw kontrahentów użyj „Klient A”, „Klient B” (konsekwentnie), opisy kosztów zastąp ogólnymi (np. „Licencja”, „Biuro”), a opisy projektów skróć do „opis jest”. Kwoty, daty i godziny zostaw bez zmian.
```

This hides the details from us, not from your AI: the documents are still
read in your chat, as with anything you share there.

To keep the IP Box records themselves all year (tasks with hours, IP
rights, costs, the month and year calculation, PDF and Excel files for
your accountant), there's ShiftLog.it's Gold plan.

## Your own rules: a skill

Text logged through MCP is stored as the AI wrote it. To make it follow
your own rules every time (the wording, which client gets which work,
ticket references, rounding), give your AI a skill: a `SKILL.md` file
with your instructions, which it reads whenever it logs work.

Start from the example in
[`examples/skills/shiftlog-my-style`](examples/skills/shiftlog-my-style/SKILL.md),
edit the rules, then:

- **Claude Code:** copy the folder to `~/.claude/skills/` (for all your
  projects) or to a project's `.claude/skills/` (for that project only).
- **Claude (claude.ai and the desktop app):** put the folder in a ZIP and
  upload it as a custom skill in Claude's settings.

In Claude Code, the example also works out how long you worked, with
`session_time.py` from the same folder (it needs Python 3, and Claude
offers to install it if it's missing). It reads the session's own
transcript: the time from the prompt where you said "start timer", or
from your first request for actual work, with breaks over 30 minutes
left out, rounded to 15 minutes (`--round` changes that). The script
reads the transcript on your computer and sends nothing anywhere; only
the hours go into the task. Elsewhere, Claude asks you for the hours.

## Permissions

The consent page asks for two scopes:

- `tasks:read`: see your agents and the tasks in your work log
- `tasks:write`: add tasks to your work log

`ipbox_check` needs neither: any connected account can use it, since it
reads nothing from the account.

## Privacy and disconnecting

The app you connect sees only what it reads through these tools at your
request. Figures sent to `ipbox_check` are used only to work out its
answer and are not stored or logged. What ShiftLog.it keeps about each connection, and for how long,
is in section 2.9 of the [Privacy Policy](https://shiftlog.it/privacy).

To end a connection, open **Settings**, then **Connected apps** in
ShiftLog.it and click **Disconnect**. Access ends at once. A connection
you don't use for 30 days ends on its own.

## Links

- Website: https://shiftlog.it
- Pricing: https://shiftlog.it/pricing
- Guides: [Connect ShiftLog.it to Claude](https://shiftlog.it/blog/connect-shiftlog-to-claude),
  [Connect ShiftLog.it to ChatGPT](https://shiftlog.it/blog/connect-shiftlog-to-chatgpt)
- Support: support@shiftlog.it

This repository holds the server's documentation and its MCP Registry
entry (`server.json`). The server itself is part of the ShiftLog.it app
and is not open source.

## ChatGPT plugin package

`chatgpt-plugin/` is the package submitted to the ChatGPT plugin
directory: the listing and review test cases (`plugin.json`), the MCP
connection (`mcp.json`), a skill and the icon. To build the ZIP for
platform.openai.com/plugins (bump `version` in `plugin.json` first):

```
cd chatgpt-plugin && rm -f ../shiftlog-chatgpt-plugin.zip && zip -r -X ../shiftlog-chatgpt-plugin.zip . -x '*.DS_Store'
```
