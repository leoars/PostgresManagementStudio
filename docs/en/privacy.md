# Privacy

English | [Português (Brasil)](../pt-BR/privacy.md)

Postgres Management Studio (PGMS) has no telemetry, no accounts and no analytics. It does not send your queries, results or connection details to the project. Everything it stores stays on your computer, under `%LOCALAPPDATA%\PGMS`, and passwords, query history and recovered drafts are encrypted with Windows DPAPI for your Windows user.

## What leaves your computer

| What | Where it goes | When | What is sent | How to turn it off |
| --- | --- | --- | --- | --- |
| Database work | The PostgreSQL servers you configure | When you connect and run commands | Your credentials and the SQL you run, as with any PostgreSQL client | Do not connect |
| Update notice | GitHub API (`api.github.com`) | A few seconds after start, release packages only; **Help ▸ Check for Updates** on demand | A request for the list of PGMS releases. GitHub sees your IP address, as with any web request; nothing about your databases is sent | **Tools ▸ Options ▸ Environment ▸ Product Updates** |
| AI assistant | The provider you set in **Tools ▸ AI Assistant Settings…**: Anthropic, OpenAI or a local Ollama | Only when you press **Generate** (also for Explain, Fix and Optimize) | Your request, the database structure (names, types, keys, comments) and, for **Fix**, the SQLSTATE and main message of the last error. Table data is never read or sent | Do not configure a provider; it is off until you do |
| Links | GitHub, PostgreSQL documentation and similar sites, in your browser | Only when you click them (for example **Report Issue** or a release link) | What your browser sends to that site | Do not click |

The AI provider's own privacy policy applies to what you send it. **View Sent Context…** shows exactly what was sent. The update check and the AI assistant are described in the [user guide](user-guide.md).

## Local files

Logs of unexpected errors are written to `%LOCALAPPDATA%\PGMS\logs` and kept for 30 days, with password values masked; an error message can quote what the server sent. Nothing is sent over the network: a log is only shared if you attach it to an issue yourself, so read it first. Uninstalling PGMS keeps `%LOCALAPPDATA%\PGMS`; delete that folder to remove profiles, history, drafts and settings.

## Third-party components

PGMS includes .NET, Npgsql, AvalonEdit, AvalonDock and the Anthropic SDK, listed in [THIRD-PARTY-NOTICES](../../THIRD-PARTY-NOTICES.md). They run inside PGMS and send nothing on their own beyond the connections described above.
