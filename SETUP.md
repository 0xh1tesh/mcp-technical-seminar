# Connect MCP servers to your agent

Presenting the slides requires no setup. Start with Playwright for browser work. REA is for inspecting authorized local artifacts. The public TSV labs need only a file reader. Mobile MCP is optional for Android exercises.

## 1. Prepare your machine

Install [Node.js 24 LTS](https://nodejs.org/en/download) with npm, a current Chrome browser for the Playwright demo, and an agent that supports **local MCP over stdio**. Open a new terminal and check:

```sh
node --version
npm --version
npx --version
```

The examples pin versions. On first launch, npx downloads and runs the package with your user's access. Review the publishers and dependencies before proceeding. Use a dedicated workspace with no personal files. The isolated browser keeps its session separate. It does not restrict filesystem or network access.

## 2. Pick one configuration method

### Codex CLI or desktop

Install the [Codex CLI](https://developers.openai.com/codex/cli/) if needed with `npm install -g @openai/codex`. Run `codex` to sign in, then use a terminal in the project folder.

```sh
codex mcp add playwright -- npx -y @playwright/mcp@0.0.87 --isolated
codex mcp add rea -- npx -y rea-agents@6.7.0 --mcp
codex mcp list
```

Alternatively merge [codex.toml](config/codex.toml) into your user `~/.codex/config.toml` (Windows `%USERPROFILE%\.codex\config.toml`). Keep unrelated settings and avoid duplicate sections. See [Codex MCP configuration](https://developers.openai.com/codex/mcp/).

### Cursor, Claude Code, VS Code or another local client

| Client | Instructions |
| --- | --- |
| [Cursor](https://docs.cursor.com/context/model-context-protocol) | Merge [mcp.json](config/mcp.json) into the project's `.cursor/mcp.json`. |
| [Claude Code](https://code.claude.com/docs/en/mcp) | Merge [mcp.json](config/mcp.json) into `.mcp.json` at project root. Review the project server approval prompt. |
| [VS Code](https://code.visualstudio.com/docs/copilot/customization/mcp-servers) | Merge [vscode.json](config/vscode.json) into `.vscode/mcp.json`. Start the servers from MCP: List Servers. |
| Any agent with a local stdio form | Choose Add MCP server, choose stdio, then enter the name, command and argument list below. Keep each argument separate. |

| Name | Command | Arguments in order |
| --- | --- | --- |
| [playwright](https://github.com/microsoft/playwright-mcp) | `npx` | `-y` · `@playwright/mcp@0.0.87` · `--isolated` |
| [rea](https://github.com/morluto/rea) | `npx` | `-y` · `rea-agents@6.7.0` · `--mcp` |
| [mobile-mcp](https://github.com/mobile-next/mobile-mcp) | `npx` | `-y` · `@mobilenext/mobile-mcp@1.0.22` |

A remote-only agent accepting an HTTPS URL cannot launch these commands. Use a client with local stdio support for these demos. Keep local servers private.

## 3. Optional Android demo

Install [Android SDK Platform-Tools](https://developer.android.com/tools/releases/platform-tools) through Android Studio's SDK Manager. Check the SDK location. Use a dedicated test device, enable USB debugging, connect a data cable and approve only your own computer. See [Android device setup](https://developer.android.com/studio/run/device).

Windows PowerShell with the default SDK path:

```powershell
$sdk = "$env:LOCALAPPDATA\Android\Sdk"
& "$sdk\platform-tools\adb.exe" devices
codex mcp add mobile-mcp --env "ANDROID_HOME=$sdk" -- npx -y @mobilenext/mobile-mcp@1.0.22
codex mcp list
```

macOS or Linux with ANDROID_HOME set to your actual SDK root:

```sh
"$ANDROID_HOME/platform-tools/adb" devices
codex mcp add mobile-mcp --env "ANDROID_HOME=$ANDROID_HOME" -- npx -y @mobilenext/mobile-mcp@1.0.22
```

For JSON clients, merge the entry in [android.json](config/android.json) inside the existing `mcpServers` or `servers` object, replacing the placeholder with the absolute SDK root. Forward slashes work in Windows JSON paths. Check that adb lists one device with state `device`. Keep serial numbers off the projector. Disable debugging after the demo.

## 4. Verify in a new chat

Restart your agent and review the enabled tools. In Codex, `codex mcp list` checks registration. Verify each connection separately.

**Playwright**

> Use Playwright MCP to open https://example.com/ and report the page title, visible heading and URL. Stop there.

Expect **Example Domain**.

**REA**

> List the tools available through REA MCP and explain each purpose in plain English. Use the connected tool list only. Do not inspect any files or start an analysis.

Look for actual tool names from the connected server. Some analysis features require additional local software.

**Mobile MCP**

> Use Mobile MCP to identify the single connected local Android demo device and report its screen resolution and orientation without changing anything. Omit serial numbers. If multiple devices appear, ask me which one. Do not use cloud devices.

Check against the demo phone. Missing information should be reported as unknown.

## Troubleshooting

- **Windows cannot launch npx** — use `npx.cmd` in PowerShell. In a Windows client requiring a shell, set command to `cmd.exe` and prepend `/c`, `npx` to the original arguments.
- **Missing package.json under npm-cache/_npx** — try a fresh cache for this PowerShell session with `$env:npm_config_cache = "$env:TEMP\seminar-npm-cache"`, then launch the CLI from that terminal. For a desktop client set the same variable to an absolute temporary directory in the server environment.
- **No tools** — check the configuration wrapper, approval prompt and server logs. Allow time for the first download and restart the client. A server waiting silently in a terminal may simply be waiting for stdio input.
- **No phone** — verify the SDK path, USB data cable and authorization. Skip the phone exercises if a test device is unavailable.

To disconnect a Codex server run `codex mcp remove playwright`, substituting `rea` or `mobile-mcp` as needed. For JSON clients remove just the corresponding entry and restart.
