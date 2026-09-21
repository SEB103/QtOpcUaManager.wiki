**English** · [Deutsch](de-Configuration) · [Français](fr-Configuration) · [Italiano](it-Configuration) · [Русский](ru-Configuration) · [Українська](uk-Configuration)

# Configuration

This chapter describes what the application stores, where it stores it, and the settings that affect its behavior. The location policy is implemented once in `AppPaths` (see [Architecture](Architecture)).

## Installed versus portable

The application runs in one of two modes, decided once at startup:

- **Installed** — binaries live in the read-only install directory, while user data (settings, logs, cache, PKI, and the writable database) lives in the per-user Windows locations.
- **Portable** — when a `portable.ini` marker sits next to the executable, all user data lives under the application directory, so the whole installation can be moved together with its data.

Read-only material bundled next to the executable (the seed database and the PKI skeleton) is copied into writable storage on first run, so the program works even when its install directory is not writable.

## Application settings

General settings are kept in an INI store. These include the last connection, the pinned focus node, the recent-projects list, and the selected UI language.

## Client projects (`.uaproj`)

A client project stores the connection configuration and the set of monitored nodes so a session can be restored later (`ProjectData`). Projects are JSON files written atomically. Recent projects are remembered in the application settings rather than in the project file.

## Server projects (`.uaserver`)

A server project stores the full server definition — namespaces, nodes, enumeration types, endpoint, security, and behavior rules (`ServerProject::ProjectData`). It is a JSON file written atomically by its serializer.

## Monitored-node database

Monitored variables are persisted in a SQLite database (`NodeDatabase`), seeded from a bundled default on first run and never overwritten on later upgrades, so your data survives updates.

## Security material (PKI)

Certificate-based client security and server security each use a PKI store under the writable data directory. For a designed server, a self-signed certificate is created in the server's own store when you enable secure endpoints.

## Language

The UI language (English, German, French, Italian, Russian, Ukrainian) is applied at startup and can be switched at runtime; the choice is saved in the application settings (`LocaleController`).
