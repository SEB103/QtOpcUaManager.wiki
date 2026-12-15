**English** · [Deutsch](de-Working-with-a-Server) · [Français](fr-Working-with-a-Server) · [Italiano](it-Working-with-a-Server) · [Русский](ru-Working-with-a-Server) · [Українська](uk-Working-with-a-Server)

# Working with a Server

This chapter describes the common end-to-end scenarios that combine the client and the server halves of the application.

## Design, run, and test a server locally

1. In Server Studio, design an address space and set an endpoint and security (see [OPC UA Server](OPC-UA-Server)).
2. Start the server. The runtime process starts and reports its endpoint.
3. Use *Open in Client* to connect the built-in client to the running server; the client connects to the local endpoint anonymously.
4. Browse the server, read and write variables, and subscribe to values (see [OPC UA Client](OPC-UA-Client)).

Because the server runs in its own process, you can stop, restart, or kill it while the client stays open — a realistic way to test client reconnect behavior.

## Test security and identities

Configure the server with signing and encryption and with username/password users, then connect the client using the matching security policy and identity. This exercises certificate exchange (using each side's PKI store) and access control end to end.

## Simulate live data

Attach simulations to variables (counter, sine, ramp, and so on) so the server emits changing values. Subscribe to those variables in the client and watch the *Data Access* view and trend panel update from real data-change notifications.

## Clone an existing server

Connect the client to a third-party server, browse the part of the address space you care about, and clone it into a new server project. You then have an editable `.uaserver` reproduction you can run locally, secure, and simulate.

Variables keep the data type of the source server. Vendor type aliases, such as the CODESYS IEC types STRING or UINT, are resolved through the server's type hierarchy to their OPC UA base type (String, UInt16, ...). Date/time values and types that cannot be resolved are created as String variables; the status message after the clone states how many variables use such a substitute type.

Structures keep their structure type. Its name is the name of the DataType node on the server (for CODESYS, for example `ST_HMI_Button`); a string member called `structType` is used only when the server does not name the type. The structure variable has no value of its own: its members, and the elements of an array of structures, are its child nodes, exactly as CODESYS publishes them. Arrays keep their element type, rank and dimensions, so an array of structures, an array of a simple type and a multi-dimensional array (for example `Int32[2,3]`) are reproduced as such. The type column of the server tree shows these types, for example `ST_HMI_Button[13]`. CODESYS provides no type for a structure that contains a function block instance; such a structure is cloned with the generic type `Structure`, its members are complete, and the property editor states that the server did not provide the type.

The clone runs with a progress dialog; *Cancel* stops it and leaves the current server project unchanged. The browse is bounded by the node limit chosen in the clone dialog (50 000, 200 000 or 1 000 000 nodes; 200 000 by default), a depth of 64 levels and 30 seconds without a server response; there is no overall time limit. When a limit ends the clone, or some nodes cannot be read or browsed, a dialog and the status message say so and the clone is incomplete.

The clone dialog also limits the elements cloned per array: the first 10 (default), the first 100, or all. Large arrays, such as a recipe table of 1000 structures, hold most nodes of a PLC, and a PLC answers its requests one at a time, so cloning all of them can take very long. The clone report names how many arrays were limited and how many elements were not cloned.

With all elements, an array of structures whose elements follow the NodeId pattern `<array>[index]` is cloned from its first element: only that element is browsed, the members of the others are derived from it and take its data types and array shapes; each of them is confirmed by reading its value from the server, so the values are the server's. An element that differs from the first is browsed on its own. The read requests are sized from the server's MaxNodesPerRead limit.

## Exchange address spaces

Use NodeSet2 import/export to move an address space between this tool and other OPC UA tooling, or to keep a versioned copy of a designed model.

## Emulate PLC request/response handshakes

Add behavior rules to a designed server so that a client write triggers a server-side response — for example `PageRequest` → `PageResponse` (see [OPC UA Server](OPC-UA-Server)). This emulates the handshakes an HMI expects from a PLC, letting you exercise an HMI or client against realistic request/response behavior that a static address space cannot provide.

## Autostart server

The server of Server Studio runs only while Studio is open. The *autostart server* keeps a deployed server project running in the background instead: a windowless host process, `OpcUaServerHost.exe`, starts the same `OpcUaServerRuntime.exe` that Studio uses and restarts it when it fails. Use it for a server that must be there without a window: a stand-in for a PLC on a test PC, or a static twin that other tools connect to.

The host is not a Windows service. There is one host per Windows user, and it runs only while that user is logged on; Windows ends it at logoff or shutdown. Variable values are not persisted, so the server starts with the initial values of the project each time.

### Deploy a project

1. Open the project in Server Studio and choose *Autostart server...*.
2. Choose *Deploy current project*. The project that is open in Studio is deployed, including edits that are not saved yet. When the host is not running, it is started.
3. Watch *State*, *Project*, *Endpoint*, *Restarts* and *Last error* in the dialog. *Open in Client* connects the built-in client to the endpoint.

The project is first prepared and validated in a staging folder. A project that fails validation is rejected and the running project is not touched. A twin also gets a copy of its snapshot file, so the deployed twin no longer depends on the original file. The previous project is kept as the fallback source. The same can be done from a script with `opcuamanager-cli host deploy` (see [Command Line and Agent Access](Command-Line-and-Agent-Access)).

The dialog shows the state of the host: *Not running*, *Starting…*, *Running*, *Waiting to restart*, *Failed*, *Stopping…*, *Stopped* or *No project deployed*. *Start*, *Stop* and *Restart* control the host. *Stop* is not remembered: when *Start at logon* is on, the host and its project start again at the next logon. To keep the server off, turn *Start at logon* off.

A client certificate that you trust in Studio applies to the autostart server after a restart.

### If a deploy fails

When the new project exits before it reports that it is ready, the deploy has failed. The host then restores the previous project, starts it, and shows a warning in the dialog: *Deploy of "%1" failed: %2. Running the previous project.* `opcuamanager-cli host deploy` exits with code 2 in this case. If there is no previous project, the state is *Failed*.

The warning is stored on disk, so it survives a restart of the host and a reboot. It is removed by *Dismiss*, by `opcuamanager-cli host clear-warning` or by the next successful deploy.

### Restart behavior

After a project has been ready once, the host restarts the runtime when it crashes or exits with the codes 2 to 5 (for example, the port is in use). It waits 1, 2, 5, 10, 30 and 60 seconds, and then 60 seconds between further attempts; the state is *Waiting to restart*. The delay starts again after 10 minutes without interruption. If the port is held by the Studio server, the autostart server takes it over once Studio releases it. When the runtime exits with a code from 6 to 9 (the project cannot be loaded, validated or built), the state is *Failed* and the host does not retry.

### Server Studio and the same port

A port can be used by only one server. When you start the Studio server on a port that the autostart server serves, Studio shows *Port %1 is used by the autostart server (project %2).* with the choices *Stop autostart server and start* and *Cancel*. Deploying while the Studio server uses the same port is refused until you stop the Studio server.

### Start at logon

Turn on *Start at logon* in the dialog, or run `opcuamanager-cli host autostart on`. This writes the value `OpcUaManagerServerHost` under `HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Run`; it contains the path of `OpcUaServerHost.exe` of this copy, followed by `--autostart`. It affects only your Windows account and needs no administrator rights. Turning it on or off does not start or stop the host.

A portable copy registers its own path. If the registration points to another copy or to a file that no longer exists, the dialog says so and offers *Register this copy*.

### Logs

The slot of the host holds its data:

|  | Installed | Portable |
| --- | --- | --- |
| Slot folder | `%LOCALAPPDATA%\OpcUaManager\OpcUaManager\server-host` | `<folder>\data\server-host` |

`current` holds the deployed project, `previous` the one before it, and `state.json` the metadata and the stored warning. The folder `logs` contains `host.log` (events of the host) and `runtime.log` (the output of the server runtime). Each file is limited to 1 MiB and three rotated files are kept (`host.log.1` to `host.log.3`, likewise for `runtime.log`). *Open folder* in the dialog opens the log folder.

### Firewall for remote clients

A client on another PC can connect only if Windows Firewall allows incoming connections for `OpcUaServerRuntime.exe`. When the dialog finds no such rule, it says *Remote clients need a firewall rule for OpcUaServerRuntime.exe.* *Show command* displays a PowerShell command that you can copy and run in an administrator console:

```
New-NetFirewallRule -DisplayName "OpcUaManager OPC UA Server" -Direction Inbound -Action Allow -Program "C:\Program Files\OPC UA Manager\OpcUaServerRuntime.exe" -Profile Domain,Private
```

The dialog fills in the path of the runtime of your copy. The installer can create the same rule, `OpcUaManager OPC UA Server`, for the profiles Domain and Private: select the optional component *Windows Firewall rule* (off by default) when you install, or later in the Maintenance Tool under *Add or remove components*. Adding or removing the rule asks for administrator rights. The rule is removed when you deselect the component or uninstall. A rule chosen with the installer of version 1.7.0 is kept on updates.

### Updating and uninstalling

To uninstall, choose *Remove all components* in the Maintenance Tool, or clear *OPC UA Manager* under *Add or remove components*. After a confirmation the tool removes the program completely, together with its components and the Maintenance Tool itself.

Before an update or an uninstall, the installer stops the host and its runtime, which would otherwise lock their files. After an update the host is not started again by the installer; it returns at the next logon, or when you choose *Start* in the dialog or run `opcuamanager-cli host start`. The dialog then shows autostart on and the host not running.

The uninstaller removes the logon value of the account that runs it, and only when the value points into the install folder. It cannot reach other Windows accounts. If other users turned on *Start at logon*, ask them to run `opcuamanager-cli host autostart off` before you uninstall; otherwise a stale entry stays in their account. The slot data of each user stays, like the other user data.
