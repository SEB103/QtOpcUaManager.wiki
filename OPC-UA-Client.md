**English** · [Deutsch](de-OPC-UA-Client) · [Français](fr-OPC-UA-Client) · [Italiano](it-OPC-UA-Client) · [Русский](ru-OPC-UA-Client) · [Українська](uk-OPC-UA-Client)

# OPC UA Client

The client half of the application connects to an OPC UA server, browses its address space, and reads, writes, subscribes to, and plots variable values. Under the hood the UI talks to the `OpcUaManager` facade, which delegates the network work to the worker-thread `OpcUaService` (see [Architecture](Architecture)).

## Connecting to a server

A connection is described by:

- a **discovery/endpoint URL**, for example `opc.tcp://127.0.0.1:4840`;
- a **security policy** (for example *None* or *Basic256Sha256* with signing and encryption);
- an **identity**: anonymous, or a username and password.

Enter these in the connection form and connect. The client performs discovery and endpoint selection, then opens a session. Certificate-based security uses the application's PKI store (see [Configuration](Configuration)). While connecting and after connecting, the state is shown in the status area and logged in the log panel.

The **Discovery URL** field lists the ten most recently connected servers; you can also type a host, an IP address, or an `opc.tcp://` URL.

## Finding servers on the network

If you do not know the address of a server, click **Scan network…** in the connection form. The scanner suggests the IPv4 subnets this PC is connected to, for example `10.10.1.0/24 (Ethernet 3)`. You can also enter a range such as `10.10.1.1-254`, `10.10.1.5-10.10.1.40`, or a single address. Only port `4840`, the standard OPC UA port, is checked by default; enter further ports as a list or range, for example `4840, 48010-48012`.

One scan covers at most 1024 addresses and 16 ports. The scanner first checks which addresses accept a TCP connection and then asks each of them for its OPC UA server description and endpoints. Rows appear while the scan runs: an OPC UA server shows its name, security policies, and supported logins; a port that accepts connections but does not answer as an OPC UA server is shown dimmed.

Double-click a server, or select it and click **Use**, to copy its address into the **Discovery URL** field. The client then finds the server and requests its endpoints automatically; choose the authentication and click **Connect**.

## Browsing the address space

Once connected, the server's address space is shown as a tree of *nodes*, fetched lazily as you expand branches (backed by `OpcUaModel`). Selecting a node shows its *attributes* — node id, node class, data type, access level, value, and so on (`AttributesModel`).

Attribute names and values can be selected with the mouse and copied with `Ctrl+C`; `Ctrl+A` selects a whole field.

Variable nodes whose values are structured (for example CODESYS structures that do not publish a full type definition) are decoded by browsing their instance subtree, so you see the individual fields rather than an opaque blob.

## Reading, writing, and subscribing

- **Read** — request the current value of a variable node.
- **Write** — send a new value to a writable variable (subject to its access level).
- **Subscribe** — register interest in a variable so the server pushes value changes. Subscribed variables appear in the *Data Access* view (`DataAccessModel`), which shows live value, status, and timestamp, and can be sorted and filtered (`DataViewFilterModel`).

To add a variable to the *Data Access* view, tick its check box in the address space tree, or drag the node from the address space, or from a segment opened with **Open as segment**, and drop it onto the **DATA VIEW** panel. While you drag, a preview with the node's icon and name follows the pointer. On a touch screen, press and hold the node until its row is highlighted, then drag it; a plain swipe keeps scrolling the tree. A node that is already in the view is not added again.

Unticking the check box removes the variable from the view. Removing a row from the view also clears the check box in the tree, so the node can be added again later.

The *Context* column, right after *Display Name*, tells rows with the same name apart: it shows where the variable lives, in IEC notation starting at the GVL or program, for example `V_HMI.astTestPrepContainer[1].stRefOffset`. A narrow column keeps the end of the path visible; hover over it to see the full node path.

The **#** column numbers the rows in the order they were added, and new rows are always appended at the end. Click a column header to sort by that column; click **#** to return to the order the rows were added in. The sort is not saved with the project.

To change the order of the columns, drag the middle of a column header to the left or right; dragging near its edge resizes the column instead. The row number always stays first. Columns are shown or hidden with the eye button. The column layout is saved with the project and is also used as the starting layout of every new project, so the columns do not have to be arranged again.

Monitored variables can be persisted so they are restored on the next connection (see [Configuration](Configuration)).

## Saving a server snapshot

*Project > Save Server Snapshot…* writes a read-only record of the connected server's address space to a `*.uasnapshot.json` file. Unlike a clone, a snapshot keeps everything as the server reports it: original NodeIds and namespaces, the data type of every variable with its base type, ValueRank, ArrayDimensions, access levels, and typed values with their status and timestamps. Nodes are sorted by browse path, so two snapshots of the same server can be compared with a text diff.

The options choose the scope (the Objects folder, the node selected in the address-space tree with its subtree, or the whole server from the Root folder), whether values are read, the node limit and how many elements per array are kept. The snapshot uses the same traversal as the clone, with a progress dialog that can cancel it; a cancelled snapshot writes no file. A snapshot that reached a limit or could not read every node is still written, marked as incomplete in its `completion` section, and reported in a dialog. A snapshot may contain plant data; it is only written to the local file you choose.

The OPC Binary type dictionaries of the server, from which clients learn how structures are laid out, are always saved with their content, even without *Include values*. They hold no process values, but they do name the structure types and fields of the PLC program.

## Trends

Selected variables can be plotted over time in the trend panel. The trend keeps a bounded history of samples and computes the plot geometry (`TrendModel`); it can be paused and resumed.

## Logging

Client activity — connection state, errors, and notable operations — is written to the log panel and to the application log file. The log file's folder can be opened from the UI, which is the starting point for [Troubleshooting](Troubleshooting).
