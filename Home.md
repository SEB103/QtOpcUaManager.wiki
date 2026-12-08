**English** · [Deutsch](de-Home) · [Français](fr-Home) · [Italiano](it-Home) · [Русский](ru-Home) · [Українська](uk-Home)

# OpcUaManager Guide

![OpcUaManager](images/opcuamanager-logo.png)

OpcUaManager is a Qt desktop application for browsing, testing, and simulating OPC UA servers. It pairs an OPC UA *client* (connect to a server, browse its address space, read/write/subscribe to variables, plot trends) with a built-in OPC UA *server* studio (design an address space, run a local server, simulate values, test security).

This guide is both a user manual and a developer reference. The first chapters explain how to operate the program; the later chapters explain how it is built and where each piece of functionality lives in the source code, linking into the generated OpcUaManager API Reference.

## User guide

- [Introduction and Overview](Introduction-and-Overview) — what the program is and what it is for.
- [Getting Started](Getting-Started) — launch the app, create a project, connect.
- [OPC UA Client](OPC-UA-Client) — connect, browse, read, write, subscribe, trend.
- [OPC UA Server](OPC-UA-Server) — design, configure, run, secure, and simulate a server.
- [Working with a Server](Working-with-a-Server) — end-to-end scenarios through the program.
- [Configuration](Configuration) — settings for the app, client, and server.
- [Command Line and Agent Access](Command-Line-and-Agent-Access) — console client and MCP server for AI assistants.
- [Troubleshooting](Troubleshooting) — connection, startup, and configuration problems.

## Developer guide

- [Architecture](Architecture) — modules, threads, processes, and data flow.
- [Project Structure](Project-Structure) — directories and key source files.
- OpcUaManager API Reference — generated C++ and QML reference.

## About

- [About and Version Information](About-and-Version-Information) — application and documentation version.
