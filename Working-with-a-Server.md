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
