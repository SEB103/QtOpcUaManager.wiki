**English** · [Deutsch](de-Getting-Started) · [Français](fr-Getting-Started) · [Italiano](it-Getting-Started) · [Русский](ru-Getting-Started) · [Українська](uk-Getting-Started)

# Getting Started

This chapter walks through starting the application and reaching the point where you can browse a server or design one.

## Starting the application

Launch the installed application (or the portable build's executable). On start the program opens the *launcher*, from which you can:

- create a new client project or open a recent one;
- open an existing client project (`.uaproj`) from disk;
- open *Server Studio* to design or run a local OPC UA server.

A *project* is optional for a quick look: you can connect to a server without saving a project. A project becomes useful when you want to keep a connection and a set of monitored nodes for next time. See [Configuration](Configuration) for what a project stores and where.

## Your first client connection

1. From the launcher, create or open a client project (or continue without one).
2. In the connection form, enter the server's discovery URL, for example `opc.tcp://127.0.0.1:4840`.
3. Choose the security policy and the identity (anonymous, or username/password) the server expects, then connect.
4. When the connection succeeds, the server's address space appears in the browse tree. Continue in [OPC UA Client](OPC-UA-Client).

## Your first local server

1. From the launcher, open *Server Studio*.
2. Create a server project (`.uaserver`) and add a namespace, objects, and variables to the address space.
3. Start the server; the studio launches the headless runtime as a separate process and reports its endpoint.
4. Use *Open in Client* to connect the built-in client to your running server. Continue in [OPC UA Server](OPC-UA-Server) and [Working with a Server](Working-with-a-Server).

## Choosing the UI language

The application ships with English, German, French, Italian, Russian, and Ukrainian user interfaces. The language can be switched at runtime and is remembered between sessions (see [Configuration](Configuration)). This documentation is available in the same languages; the API reference is English.

## Opening this documentation

This guide ships with the application and opens from *Info > Documentation*. It is shown in an offline documentation window that needs no internet connection and follows the application theme; navigation controls let you go back, forward, reload, and return to the guide's home page. The same window also hosts the OpcUaManager API Reference.
