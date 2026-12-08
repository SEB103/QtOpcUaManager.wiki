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
| `diff` | Compare two snapshot files by namespace URI and identifier. |
| `twin` | Write a static twin project (`*.uaserver`) that serves a snapshot. |
| `find` | Find nodes by name or path pattern (`*` and `?`). |
| `describe` | Describe one node: attributes, members and properties. |
| `describe-type` | Describe a DataType: fields, layout and instances. |
| `read` | Read current values; structures are decoded. |
| `export` | Write a snapshot of a subtree of a live server. |
| `mcp` | Run the read-only MCP server over standard input and output. |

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

## MCP server for AI assistants

`opcuamanager-cli mcp` runs an MCP server that an AI assistant starts as a local process and talks to over standard input and output (the MCP *stdio* transport). Standard output carries only protocol messages; the log goes to a file (`--log <file>`, by default `mcp-<date>.log` in the log folder). `--config <file>` selects another profiles file.

The assistant reaches only the servers listed in the profiles file, and only for reading. It has these tools:

| Tool | Purpose |
| --- | --- |
| `servers` | The configured servers and the open sources. |
| `connect`, `disconnect` | Open or close a session to a configured server. |
| `snapshot_open` | Open a snapshot file as an offline source. |
| `server_info` | Namespaces, build info, operation limits and capabilities. |
| `browse` | Children of a node, in browse order. |
| `find`, `index` | Search nodes; index a subtree so later searches answer from memory. |
| `describe_node`, `describe_type` | Describe a node or a DataType. |
| `read` | Current values with status and timestamps; structures decoded. |
| `export` | Save a subtree of a live server as a snapshot file. |

Answers of `find` and `index` carry a `coverage` object. When it says `"complete": false`, the search stopped at a node limit, and its `hint` tells the assistant which `index` call completes it. A large PLC address space takes minutes to traverse, so give the assistant a generous tool timeout (see the examples below). Opening a large snapshot needs memory of about three and a half times the file size while it loads.

### Server profiles

`servers.json` lists the servers the assistant may use. A missing file means no servers; snapshot files can still be opened.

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
- Only servers from the profiles file are reachable; the assistant cannot add endpoints.
- Passwords come only from environment variables; they never appear in tool results, on standard output or in the log.
- `export` writes only into the exports folder or a `writeDirs` folder.
- What the assistant reads (names, values, structure) is sent to the AI model it uses. Connect only servers whose data you may share with that service.

### Troubleshooting

- **The client reports that the server failed to start.** Run `& "C:\Program Files\OPC UA Manager\opcuamanager-cli.exe" mcp` in a console: a broken profiles file is reported on standard error, and the program exits with code 2.
- **A search ends without all matches.** Read the `coverage` `hint`; raise `findBudget` or let the assistant call `index`.
- **The update cannot replace the program.** A running assistant keeps `opcuamanager-cli.exe` open. Close the assistant before updating OPC UA Manager.
- **Details.** The MCP log lists every tool call with its duration, without passwords.
