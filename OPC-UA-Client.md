**English** · [Deutsch](de-OPC-UA-Client) · [Français](fr-OPC-UA-Client) · [Italiano](it-OPC-UA-Client) · [Русский](ru-OPC-UA-Client) · [Українська](uk-OPC-UA-Client)

# OPC UA Client

The client half of the application connects to an OPC UA server, browses its address space, and reads, writes, subscribes to, and plots variable values. Under the hood the UI talks to the `OpcUaManager` facade, which delegates the network work to the worker-thread `OpcUaService` (see [Architecture](Architecture)).

## Connecting to a server

A connection is described by:

- a **discovery/endpoint URL**, for example `opc.tcp://127.0.0.1:4840`;
- a **security policy** (for example *None* or *Basic256Sha256* with signing and encryption);
- an **identity**: anonymous, or a username and password.

Enter these in the connection form and connect. The client performs discovery and endpoint selection, then opens a session. Certificate-based security uses the application's PKI store (see [Configuration](Configuration)). While connecting and after connecting, the state is shown in the status area and logged in the log panel.

## Browsing the address space

Once connected, the server's address space is shown as a tree of *nodes*, fetched lazily as you expand branches (backed by `OpcUaModel`). Selecting a node shows its *attributes* — node id, node class, data type, access level, value, and so on (`AttributesModel`).

Variable nodes whose values are structured (for example CODESYS structures that do not publish a full type definition) are decoded by browsing their instance subtree, so you see the individual fields rather than an opaque blob.

## Reading, writing, and subscribing

- **Read** — request the current value of a variable node.
- **Write** — send a new value to a writable variable (subject to its access level).
- **Subscribe** — register interest in a variable so the server pushes value changes. Subscribed variables appear in the *Data Access* view (`DataAccessModel`), which shows live value, status, and timestamp, and can be sorted and filtered (`DataViewFilterModel`).

Monitored variables can be persisted so they are restored on the next connection (see [Configuration](Configuration)).

## Trends

Selected variables can be plotted over time in the trend panel. The trend keeps a bounded history of samples and computes the plot geometry (`TrendModel`); it can be paused and resumed.

## Logging

Client activity — connection state, errors, and notable operations — is written to the log panel and to the application log file. The log file's folder can be opened from the UI, which is the starting point for [Troubleshooting](Troubleshooting).
