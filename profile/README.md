## Bold Minds

Bold Minds is a small, independent software company in Phoenix, Arizona, bootstrapped and built to last rather than to sell. We make technology that gets out of your way: simple tools for hard technical decisions, built to lower the load on the people who use them.

Our product is **[Stenzil](https://stenzil.io)**. It makes website changes for small and medium size businesses: the owner asks in their own words, sees a preview, and nothing goes live until they say yes.

Most of what's below started as something we needed while building our own products. We publish it as open source (MIT) because the same problems slow other engineers down too, and so anyone can see how we build: every repo carries its tests and the same CI.

### Claude Code plugins

Claude Code is Anthropic's coding agent; plugins add skills and checks to it. Add the catalog once, then install any plugin from it:

```
claude plugin marketplace add bold-minds/botz
claude plugin install appz@botz
```

Swap `appz` for `skillz`, `rulez` or `advize`.

- **[appz](https://github.com/bold-minds/appz_botz)**: Claude Code skills that turn what users ask for into tested code, one step at a time: design, requirements, milestones, stories, then code with tests written first. A script checks the output of each design, planning and code step.
- **[skillz](https://github.com/bold-minds/skillz_botz)**: write Claude skills and test them like code, with Python scripts checking the output instead of another model.
- **[rulez](https://github.com/bold-minds/rulez_botz)**: turns the rules you give Claude into checks Claude Code enforces, such as blocked commands, refused edits and a test run before it stops, and grades how reliably each one holds.
- **[advize](https://github.com/bold-minds/advize_botz)**: advisor sessions for life, money, business, career and personal stories. They advise and prepare; they never act for you.

### MCP servers

MCP servers let an AI assistant read and act in another app.

- **[mcp-ynab](https://github.com/bold-minds/mcp-ynab)**: lets Claude or any MCP client read your YNAB budgeting data. Read-only unless you turn writes on; your API token stays in the OS keyring.
- **[mcp-synology](https://github.com/bold-minds/mcp-synology)**: lets Claude or any MCP client check and manage a Synology NAS (DSM 7): system status, files, downloads, backups and containers. Read-only unless you turn writes on. It is early: tested against recorded responses, not yet against a live NAS.

### Go

Every repo in this section runs the same CI: tests on Linux, macOS and Windows, lint, govulncheck and CodeQL.

- **[obs](https://github.com/bold-minds/obs)**: OpenTelemetry tracing, sampling and business events for Go services, exported to Honeycomb (pre-1.0).
- **[bench](https://github.com/bold-minds/bench)**: a CLI that keeps benchmark history in git and renders it as markdown.
- **[oss](https://github.com/bold-minds/oss)**: the template every Go library here starts from, with that shared CI, lint and security setup.
- Small packages, one job each: [cond](https://github.com/bold-minds/cond), [dig](https://github.com/bold-minds/dig), [dt](https://github.com/bold-minds/dt), [each](https://github.com/bold-minds/each), [ex](https://github.com/bold-minds/ex), [id](https://github.com/bold-minds/id), [kv](https://github.com/bold-minds/kv), [list](https://github.com/bold-minds/list), [num](https://github.com/bold-minds/num), [to](https://github.com/bold-minds/to), [txt](https://github.com/bold-minds/txt).

Maintained by Claire Knutson ([@clairevnext](https://github.com/clairevnext)). Contact: hello@boldminds.tech.
