# LogAnalyzer MCP Server

[![npm version](https://img.shields.io/npm/v/loganalyzer-mcp)](https://www.npmjs.com/package/loganalyzer-mcp)
[![npm downloads](https://img.shields.io/npm/dt/loganalyzer-mcp)](https://www.npmjs.com/package/loganalyzer-mcp)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Node.js](https://img.shields.io/badge/Node.js-18%2B-green)](https://nodejs.org/)

An MCP server that lets AI coding assistants (Cursor, Claude Desktop and other MCP clients) read your server logs, find the root cause of errors, and suggest fixes with commands you can run.

Point it at a log file and ask "why is this failing?" A full analysis averages 7.5 seconds. A quick scan for critical errors takes under a second.

## Why

Debugging from logs usually means scrolling through long files and pasting stack traces into a chat window. LogAnalyzer gives the assistant direct access to the log file, so it can find the errors and explain them in the same conversation where you're fixing the code.

## What it does

- **Root cause analysis.** Sends the relevant parts of a log to Gemini or Claude and returns the likely cause and suggested fixes in priority order.
- **Quick scan.** Finds and classifies critical errors locally in under a second, with no API call.
- **File watching.** Monitors log files and records new errors as they appear.
- **Error history.** Stores past analyses in SQLite so you can query them later with pagination and filters.
- **Works without an API key.** With no key set, it skips the AI step and still scans, watches and records errors locally (see [Running without an API key](#running-without-an-api-key)).

## Install

Requires Node.js 18 or later.

```bash
npm install -g loganalyzer-mcp
```

## Connect it to your MCP client

### Cursor

Add this to your Cursor MCP settings:

```json
{
  "mcpServers": {
    "loganalyzer": {
      "command": "loganalyzer-mcp",
      "env": {
        "GEMINI_API_KEY": "your_gemini_api_key"
      }
    }
  }
}
```

### Claude Desktop, or using Claude as the model

```json
{
  "mcpServers": {
    "loganalyzer": {
      "command": "loganalyzer-mcp",
      "env": {
        "LLM_PROVIDER": "anthropic",
        "ANTHROPIC_API_KEY": "your_anthropic_api_key"
      }
    }
  }
}
```

The client starts the server when it needs it. Running `loganalyzer-mcp` on its own and seeing it exit right away is normal.

More detail: [Cursor setup](docs/cursor-integration.md) · [Claude Desktop setup](docs/claude-desktop.md) · [Example sessions](examples/sample-usage.md)

## Example prompts

Once it's connected, ask your assistant things like:

```text
Debug /var/log/app.log and tell me what's causing the 500 errors.
Quick scan this log file for critical errors.
Start watching /var/log/app.log and tell me when new errors show up.
What's causing these database connection timeouts?
Show me the recent errors you've recorded.
```

## Tools

| Tool | What it does | Typical time |
|------|--------------|--------------|
| `rapid_debug` | Finds the root cause and returns suggested fixes with commands | 7.5 s average |
| `quick_scan` | Local error detection and classification, no API call | under 1 s |
| `analyze_log` | Deeper analysis with a fuller root-cause explanation | 10–15 s |
| `watch_log_file` | Starts monitoring a log file for new errors | continuous |
| `stop_watching` | Stops monitoring a file | instant |
| `list_watched_files` | Lists the files being monitored | instant |
| `get_recent_errors` | Returns recent errors and their analyses | instant |
| `get_error_history` | Queries stored history in SQLite, with pagination and filters | instant |

## Configuration

| Variable | Description | Default |
|----------|-------------|---------|
| `LLM_PROVIDER` | `gemini` or `anthropic` | `gemini` |
| `GEMINI_API_KEY` | Needed when `LLM_PROVIDER=gemini` | none |
| `ANTHROPIC_API_KEY` | Needed when `LLM_PROVIDER=anthropic` | none |
| `LLM_MODEL` | Overrides the model for the chosen provider | `gemini-2.5-flash` / `claude-sonnet-5-5` |
| `DB_PATH` | Where the SQLite database is stored | `~/.loganalyzer/loganalyzer.db` |
| `LOG_LEVEL` | `debug`, `info`, `warn` or `error` | `info` |
| `MAX_FILE_SIZE` | Largest log file it will read | `10MB` |

### Running without an API key

If there's no key for the selected provider, the server doesn't crash. It writes a warning to stderr, turns off the AI analysis, and keeps doing everything it can locally: pattern scanning, file watching, recording errors, and producing a basic diagnosis from known patterns.

## Performance

Measured with the project's own test script (`npm run test-rapid`):

- Full analysis (`rapid_debug`): 7.5 s on average, against a design target of 30 s
- Quick scan: under 1 s

Times depend on the size of the log and on the model provider's response time.

## How it works

1. The MCP client calls a tool with a log file path.
2. The server reads the file (up to `MAX_FILE_SIZE`) and runs a local scan to find and classify error lines.
3. For an analysis tool, it sends the relevant log sections to the configured model and asks for a root cause and fixes.
4. Results go back to the client and are saved to SQLite for `get_recent_errors` and `get_error_history`.
5. `watch_log_file` uses [chokidar](https://github.com/paulmillr/chokidar) to watch files across platforms and runs the same scan on new lines.

**Built with:** TypeScript, Node.js, the MCP TypeScript SDK, the Gemini and Anthropic SDKs, better-sqlite3 and chokidar.

## Development

```bash
git clone https://github.com/ChiragPatankar/loganalyzer-mcp.git
cd loganalyzer-mcp
npm install
npm run dev          # run the server from source
npm test             # run the test suite
npm run build        # compile to dist/
```

Helper scripts (from a clone, not the global install):

```bash
npm run analyze /path/to/logfile.log   # analyze a file from the command line
npm run test-rapid                     # time the rapid_debug tool
npm run validate                       # check the API connection
```

Hardening notes are in [docs/hardening.md](docs/hardening.md).

## Troubleshooting

- **The server exits as soon as I start it.** That's expected. MCP clients start it on demand.
- **API key errors.** Check that the key matches the provider: `GEMINI_API_KEY` for `gemini`, `ANTHROPIC_API_KEY` for `anthropic`.
- **File watching doesn't pick up changes.** Check the path and that the process can read the file.

## Contributing

Issues and pull requests are welcome. For anything bigger than a small fix, open an [issue](https://github.com/ChiragPatankar/loganalyzer-mcp/issues) first so we can agree on the approach.

1. Fork the repo and create a branch: `git checkout -b my-change`
2. Make your change and run `npm test`
3. Open a pull request describing what changed and why

## License

MIT. See [LICENSE](LICENSE).
