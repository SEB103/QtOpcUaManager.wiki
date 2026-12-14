**English** · [Deutsch](de-Command-Line-and-Agent-Access) · [Français](fr-Command-Line-and-Agent-Access) · [Italiano](it-Command-Line-and-Agent-Access) · [Русский](ru-Command-Line-and-Agent-Access) · [Українська](uk-Command-Line-and-Agent-Access)

# Command Line and Agent Access

`opcuamanager-cli.exe` is the console client of OPC UA Manager. It answers questions about an OPC UA server, or about a snapshot file, without the graphical interface: from a script, from a build pipeline, or from an AI assistant through the Model Context Protocol (MCP). It never writes values to a server and never calls methods on it.

## Where it is installed

The command-line client is installed next to the application:

- **Installed** — `C:\Program Files\OPC UA Manager\opcuamanager-cli.exe` (or the folder chosen during installation).
- **Portable** — `opcuamanager-cli.exe` in the extracted folder, next to `portable.ini`.

It uses the same data locations as the application (see [Configuration](Configuration)):

| File | Installed | Portable |
| --- | --- | --- |
| Server profiles (`servers.json`) | `%LOCALAPPDATA%\OpcUaManager\OpcUaManager\servers.json` | `<folder>\config\servers.json` |
| MCP log (`mcp-<date>.log`) | `%LOCALAPPDATA%\OpcUaManager\OpcUaManager\log` | `<folder>\logs` |
| Exported snapshots | `%LOCALAPPDATA%\OpcUaManager\OpcUaManager\exports` | `<folder>\data\exports` |

The paths of the installed version contain spaces: put them in quotes on the command line.

## Commands

Every command prints one JSON object on standard output and writes its log lines to standard error. `opcuamanager-cli <command> --help` lists the options of a command.

| Command | Purpose |
| --- | --- |
| `endpoints` | List the endpoints of a server. |
| `snapshot` | Write an address-space snapshot (`*.uasnapshot.json`) of a server. |
| `diff` | Compare two snapshot files by namespace URI and identifier, including their type dictionaries when both files hold them. |
| `twin` | Write a static twin project (`*.uaserver`) that serves a snapshot (see [OPC UA Server](OPC-UA-Server)). |
| `discover` | Find OPC UA servers in the local network or a given range. |
| `find` | Find nodes by name or path pattern (`*` and `?`). |
| `describe` | Describe one node: attributes, members and properties. |
| `describe-type` | Describe a DataType: fields with their array dimensions, layout and instances. |
| `read` | Read current values; structures are decoded. |
| `export` | Write a snapshot of a subtree of a live server. |
| `mcp` | Run the read-only MCP server over standard input and output. |
| `host` | Control the autostart server host: status, deploy, start, stop, restart, clear-warning and autostart. |

`find`, `describe`, `describe-type`, `read` and `export` take the server in one of three ways: `--endpoint <url>`, `--server <name>` (a profile from `servers.json`, see below), or `--snapshot <file>` (an offline answer from a snapshot file). Nodes are given as a NodeId (`ns=4;s=...`), in the namespace-URI form (`nsu=<uri>;s=...`), or as a `/path` below the profile's root.

For a user-name login, pass `--user <name>` together with `--password-stdin` and type the password, or pipe it, as the first line of standard input. The password is never accepted as an option, so it does not appear in the process list or the shell history.

The examples are for PowerShell: the program path is kept in the variable `$cli` and started with the call operator `&`.

```
$cli = "C:\Program Files\OPC UA Manager\opcuamanager-cli.exe"
& $cli find --endpoint opc.tcp://192.0.2.10:4840 --pattern "*Speed*"
& $cli read --server plant-plc --node /Line1/stMotor
& $cli snapshot --endpoint opc.tcp://192.0.2.10:4840 --output plant.uasnapshot.json --values
```

### Exit codes

| Code | Meaning |
| --- | --- |
| 0 | Completed; for `diff`: no differences. |
| 1 | A snapshot was written but is incomplete, or an answer is incomplete (for example, `find` stopped at its node budget); for `diff`: differences found. |
| 2 | The operation failed or the arguments were invalid. The reason is in the JSON result and on standard error. |
| 3 | Cancelled with Ctrl+C; nothing was written. |

## Autostart server host

`host` controls the autostart server host of the current Windows user (see [Working with a Server](Working-with-a-Server)). Unlike the other commands, it does not query an OPC UA server, and it works in installed and portable mode alike. Each command prints one JSON object.

| Command | Purpose |
| --- | --- |
| `host status` | The state of the host. With no host running, it reports `"hostState": "notRunning"` plus the project in the slot, the stored warning and the autostart registration, read from disk and the registry. |
| `host deploy <file.uaserver> [--start] [--timeout <s>]` | Validate a project and deploy it. A running host switches to it and the command waits until the project is ready, has failed or has fallen back; `--timeout` limits the wait in seconds. With no host running, the project is committed to the slot of this copy and starts with the next host start; `--start` starts the host as well. |
| `host start` | Start the host detached and wait up to 5 seconds until it answers. If it already runs, nothing happens and the command succeeds. |
| `host stop` | Stop the runtime and the host, and wait up to 8 seconds. A host that is not running counts as stopped. The stop is not stored: an enabled autostart starts the host again at the next logon. |
| `host restart` | Restart the runtime of the deployed project. It fails when no host runs. |
| `host clear-warning` | Remove the stored deploy warning. It also works without a running host. |
| `host autostart on\|off` | Register or remove the logon autostart for the `OpcUaServerHost.exe` next to this program. It does not start or stop the host. |

```
$cli = "C:\Program Files\OPC UA Manager\opcuamanager-cli.exe"
& $cli host deploy D:\Projects\Line3_Twin.uaserver --start
& $cli host status
& $cli host autostart on
```

If a host of another copy (for example the installed one, while you run the portable one) is already running, `deploy` stages the project into that host's slot and adds a `note` that names the host executable.

### Host results and exit codes

Every result carries `apiVersion`, `command` (`host`), `outcome` (`Ok` or `Error`). A successful result also carries `action`; a failed result carries `error` instead. A deploy that fell back carries `action`, `status`, `fellBack` and `error`. The host status is in the member `status`. A deploy with no running host adds `"deployed": "slot"` and `slotDir`.

The exit code is 0 on success and 2 when the command fails or its arguments are invalid. A deploy that fell back to the previous project also exits with 2: its result has `"fellBack": true`, the `error` and the status of the project that is running. A running host of another program version is refused with an error that asks you to stop it.

| Member of `status` | Meaning |
| --- | --- |
| `hostState` | `NoProject`, `Starting`, `Running`, `Backoff`, `Failed`, `Stopping`, `Stopped`, or `notRunning` when no host answers. |
| `hostPid`, `hostExe`, `hostVersion`, `startedBy` | Process id, executable and version of the host, and how it was started (`autostart` or `manual`). |
| `project` | `name`, `sourcePath`, `deployedAt`, `port` and `isTwin` of the deployed project, or `null`. |
| `endpoints` | The local URL of the runtime and the URL with the computer name for remote clients, while `Running`. |
| `sessions`, `channels`, `uptimeMs` | Live figures of the server; `uptimeMs` is in milliseconds. |
| `restartCount`, `nextRestartAt`, `lastError` | Restart counter, time of the next attempt in state `Backoff`, and the last error text. |
| `warning` | `failedProject`, `sourcePath`, `error` and `at` of a deploy that fell back, or `null`. |
| `slotDir`, `logDir` | The slot folder of the host and its log folder. |
| `autostart` | `enabled`, `path` and `matches`; `matches` is false when the registration points to a missing file or to another copy. |

## MCP server for AI assistants

`opcuamanager-cli mcp` runs an MCP server that an AI assistant starts as a local process and talks to over standard input and output (the MCP *stdio* transport). Standard output carries only protocol messages; the log goes to a file (`--log <file>`, by default `mcp-<date>.log` in the log folder). `--config <file>` selects another profiles file.

The assistant reaches the servers listed in the profiles file and the servers it found on your request, and only for reading. It has these tools:

| Tool | Purpose |
| --- | --- |
| `servers` | The configured servers and the open sources. |
| `discover` | Find OPC UA servers in the network. |
| `connect`, `disconnect` | Open or close a session to a configured or found server. |
| `snapshot_open` | Open a snapshot file as an offline source. |
| `server_info` | Namespaces, build info, operation limits and capabilities. |
| `browse` | Children of a node, in browse order. |
| `find`, `index` | Search nodes; index a subtree so later searches answer from memory. |
| `describe_node`, `describe_type` | Describe a node or a DataType. |
| `read` | Current values with status and timestamps; structures decoded. |
| `export` | Save a subtree of a live server as a snapshot file. |

Answers of `find` and `index` carry a `coverage` object. When it says `"complete": false`, the search stopped at a node limit, and its `hint` tells the assistant which `index` call completes it. A large PLC address space takes minutes to traverse, so give the assistant a generous tool timeout (see the examples below). Opening a large snapshot needs memory of about three and a half times the file size while it loads.

### Finding servers

A server does not have to be in a file before you can use it. Ask the assistant, for example:

1. **“Find the OPC UA servers.”** The assistant calls `discover`, which searches the networks of this PC on port 4840, and shows a numbered list. For other addresses, name them: “search 192.168.1.0/24” (at most 1024 addresses, 16 ports and 4096 combinations of both at a time).
2. **“Connect to number 2.”** The server is allowed for this session only: after the assistant is restarted, it has to be found again.
3. **“Connect to number 2 and remember it as line-3.”** Once the connection succeeds, the server is also added to `servers.json`. From then on “connect to line-3” is enough.

`discover` only looks for servers; it opens no session. Search only networks you are allowed to search: a monitored plant network may report the search as a port scan.

A server without anonymous login needs a user name and a password. Put the password into an environment variable whose name starts with `OPCUA_` and start the assistant from the same console:

```
$env:OPCUA_LINE3_PASSWORD = Read-Host "Password"
```

Then ask: “connect to number 2 as user operator, the password is in OPCUA_LINE3_PASSWORD, and remember it as line-3.” Never tell the assistant the password itself.

The same search on the command line:

```
& "C:\Program Files\OPC UA Manager\opcuamanager-cli.exe" discover --range 192.168.1.0/24
```

### Server profiles

`servers.json` lists the servers the assistant may always use. A missing file means that no server is configured: servers can still be found, and snapshot files opened.

```
{
  "servers": [
    {
      "name": "plant-plc",
      "endpoint": "opc.tcp://192.0.2.10:4840",
      "role": "plc",
      "root": "ns=4;s=|var|PLC.Application.GVL"
    },
    {
      "name": "test-plc",
      "endpoint": "opc.tcp://192.0.2.20:4840",
      "role": "test-plc",
      "auth": "username",
      "user": "operator",
      "passwordEnv": "OPCUA_TEST_PLC_PASSWORD",
      "limits": { "findBudget": 50000 }
    }
  ],
  "writeDirs": [ "D:/opcua-exports" ]
}
```

| Field | Meaning |
| --- | --- |
| `name` | Unique name the assistant uses (required). |
| `endpoint` | Discovery URL of the server (required). |
| `securityMode` | `None` (default), `Sign` or `SignAndEncrypt`. |
| `securityPolicy` | Policy suffix such as `Basic256Sha256`; empty accepts any. |
| `auth` | `anonymous` (default) or `username`. |
| `user`, `passwordEnv` | For `username`: the user name and the *name* of the environment variable that holds the password. The password itself is never stored in the file. |
| `role` | `plc` (default), `test-plc` or `twin`; tells the assistant what kind of server it is. |
| `root` | Node where `/paths` start and searches begin; default the Objects folder. |
| `limits` | Overrides: `findBudget` (nodes one search may browse, default 20000, at most 200000), `indexNodes` and `exportNodes` (default 200000, at most 1000000), `connectTimeoutMs`. |
| `writeDirs` | Folders where `export` may write besides the exports folder. |

Set the password variable in the environment of the assistant before you start it, for example in PowerShell:

```
$env:OPCUA_TEST_PLC_PASSWORD = Read-Host "Test PLC password"
```

### Registering the server with an MCP client

Any MCP client that starts local stdio servers can use the command-line client. It needs the program and its arguments:

```
command: C:\Program Files\OPC UA Manager\opcuamanager-cli.exe
args:    mcp
```

For a profiles file in another place, add `--config` and the file path as two more arguments. The examples below show three clients; option names can change between client versions, so check the client's own documentation when a command is rejected.

**Claude Code** — register the server for all your projects:

```
claude mcp add --scope user opcua-manager -- "C:\Program Files\OPC UA Manager\opcuamanager-cli.exe" mcp
```

Claude Code passes its environment to the server. Do not store the password with `-e`: it would be written in plain text into the client's settings.

**Codex** — add the server to `~/.codex/config.toml`:

```
[mcp_servers.opcua-manager]
command = 'C:\Program Files\OPC UA Manager\opcuamanager-cli.exe'
args = ["mcp"]
env_vars = ["OPCUA_TEST_PLC_PASSWORD"]
tool_timeout_sec = 900
```

Codex stops a tool call after 60 seconds by default, which is too short for a search on a large PLC; `tool_timeout_sec` raises it. `env_vars` forwards the password variable from the environment; do not put the password into an `env` table. The single quotes keep the backslashes of the Windows path literal.

**OpenCode** — add the server to `opencode.jsonc` (project) or to the global configuration:

```
{
  "mcp": {
    "opcua-manager": {
      "type": "local",
      "command": ["C:/Program Files/OPC UA Manager/opcuamanager-cli.exe", "mcp"]
    }
  }
}
```

OpenCode passes its environment to the server.

### Security

- The server never writes values and never calls methods, whatever the assistant asks.
- Only servers from the profiles file and servers found by `discover` in the same session are reachable; any other address is refused.
- The assistant is told to search, connect and remember only when you ask. If you want to confirm each step, keep the client's approval prompt for `discover` and `connect`.
- Remembering only adds entries to `servers.json`; existing ones are never changed.
- Passwords come only from environment variables; they never appear in tool results, on standard output or in the log.
- `export` writes only into the exports folder or a `writeDirs` folder.
- What the assistant reads (names, values, structure) is sent to the AI model it uses. Connect only servers whose data you may share with that service.

### Troubleshooting

- **The client reports that the server failed to start.** Run `& "C:\Program Files\OPC UA Manager\opcuamanager-cli.exe" mcp` in a console: a broken profiles file is reported on standard error, and the program exits with code 2.
- **A search ends without all matches.** Read the `coverage` `hint`; raise `findBudget` or let the assistant call `index`.
- **The update cannot replace the program.** A running assistant keeps `opcuamanager-cli.exe` open. Close the assistant before updating OPC UA Manager.
- **Details.** The MCP log lists every tool call with its duration, without passwords.
