[English](Command-Line-and-Agent-Access) · **Deutsch** · [Français](fr-Command-Line-and-Agent-Access) · [Italiano](it-Command-Line-and-Agent-Access) · [Русский](ru-Command-Line-and-Agent-Access) · [Українська](uk-Command-Line-and-Agent-Access)

# Kommandozeile und Agentenzugriff

`opcuamanager-cli.exe` ist der Konsolenclient von OPC UA Manager. Er beantwortet Fragen zu einem OPC-UA-Server oder zu einer Snapshot-Datei ohne grafische Oberfläche: aus einem Skript, aus einer Build-Pipeline oder für einen KI-Assistenten über das Model Context Protocol (MCP). Er schreibt nie Werte auf einen Server und ruft dort nie Methoden auf.

## Installationsort

Der Kommandozeilenclient wird neben der Anwendung installiert:

- **Installiert** — `C:\Program Files\OPC UA Manager\opcuamanager-cli.exe` (oder der bei der Installation gewählte Ordner).
- **Portabel** — `opcuamanager-cli.exe` im entpackten Ordner, neben `portable.ini`.

Er verwendet dieselben Datenorte wie die Anwendung (siehe [Konfiguration](de-Configuration)):

| Datei | Installiert | Portabel |
| --- | --- | --- |
| Serverprofile (`servers.json`) | `%LOCALAPPDATA%\OpcUaManager\OpcUaManager\servers.json` | `<folder>\config\servers.json` |
| MCP-Protokoll (`mcp-<date>.log`) | `%LOCALAPPDATA%\OpcUaManager\OpcUaManager\log` | `<folder>\logs` |
| Exportierte Snapshots | `%LOCALAPPDATA%\OpcUaManager\OpcUaManager\exports` | `<folder>\data\exports` |

Die Pfade der installierten Version enthalten Leerzeichen: Setzen Sie sie auf der Kommandozeile in Anführungszeichen.

## Befehle

Jeder Befehl gibt ein JSON-Objekt auf der Standardausgabe aus und schreibt seine Protokollzeilen auf die Standardfehlerausgabe. `opcuamanager-cli <command> --help` listet die Optionen eines Befehls.

| Befehl | Zweck |
| --- | --- |
| `endpoints` | Die Endpunkte eines Servers auflisten. |
| `snapshot` | Einen Adressraum-Snapshot (`*.uasnapshot.json`) eines Servers schreiben. |
| `diff` | Zwei Snapshot-Dateien nach Namespace-URI und Identifier vergleichen, einschließlich ihrer Typ-Dictionaries, wenn beide Dateien sie enthalten. |
| `twin` | Das Projekt eines statischen Zwillings (`*.uaserver`) schreiben, das einen Snapshot bereitstellt (siehe [OPC UA Server](de-OPC-UA-Server)). |
| `discover` | OPC-UA-Server im lokalen Netz oder in einem angegebenen Bereich suchen. |
| `find` | Knoten nach Namens- oder Pfadmuster suchen (`*` und `?`). |
| `describe` | Einen Knoten beschreiben: Attribute, Mitglieder und Eigenschaften. |
| `describe-type` | Einen DataType beschreiben: Felder mit ihren Array-Dimensionen, Layout und Instanzen. |
| `read` | Aktuelle Werte lesen; Strukturen werden dekodiert. |
| `export` | Einen Snapshot eines Teilbaums eines laufenden Servers schreiben. |
| `mcp` | Den schreibgeschützten MCP-Server über Standardein- und -ausgabe starten. |
| `host` | Den Autostart-Server-Host steuern: status, deploy, start, stop, restart, clear-warning und autostart. |

`find`, `describe`, `describe-type`, `read` und `export` erhalten den Server auf eine von drei Arten: `--endpoint <url>`, `--server <name>` (ein Profil aus `servers.json`, siehe unten) oder `--snapshot <file>` (eine Offline-Antwort aus einer Snapshot-Datei). Knoten werden als NodeId (`ns=4;s=...`), in der Namespace-URI-Form (`nsu=<uri>;s=...`) oder als `/path` unterhalb der Wurzel des Profils angegeben.

Für eine Anmeldung mit Benutzernamen übergeben Sie `--user <name>` zusammen mit `--password-stdin` und geben das Passwort als erste Zeile der Standardeingabe ein oder leiten es dorthin um. Das Passwort wird nie als Option angenommen und erscheint daher weder in der Prozessliste noch im Verlauf der Shell.

Die Beispiele gelten für PowerShell: Der Programmpfad steht in der Variablen `$cli` und wird mit dem Aufrufoperator `&` gestartet.

```
$cli = "C:\Program Files\OPC UA Manager\opcuamanager-cli.exe"
& $cli find --endpoint opc.tcp://192.0.2.10:4840 --pattern "*Speed*"
& $cli read --server plant-plc --node /Line1/stMotor
& $cli snapshot --endpoint opc.tcp://192.0.2.10:4840 --output plant.uasnapshot.json --values
```

### Exit-Codes

| Code | Bedeutung |
| --- | --- |
| 0 | Abgeschlossen; bei `diff`: keine Unterschiede. |
| 1 | Ein Snapshot wurde geschrieben, ist aber unvollständig, oder eine Antwort ist unvollständig (zum Beispiel hat `find` am Knotenbudget angehalten); bei `diff`: Unterschiede gefunden. |
| 2 | Die Operation ist fehlgeschlagen oder die Argumente waren ungültig. Der Grund steht im JSON-Ergebnis und auf der Standardfehlerausgabe. |
| 3 | Mit Strg+C abgebrochen; nichts wurde geschrieben. |

## Autostart-Server-Host

`host` steuert den Autostart-Server-Host des aktuellen Windows-Benutzers (siehe [Arbeiten mit einem Server](de-Working-with-a-Server)). Anders als die übrigen Befehle fragt er keinen OPC-UA-Server ab und funktioniert im installierten und im portablen Modus gleich. Jeder Befehl gibt ein JSON-Objekt aus.

| Befehl | Zweck |
| --- | --- |
| `host status` | Der Zustand des Hosts. Läuft kein Host, meldet er `"hostState": "notRunning"` sowie das Projekt im Slot, die gespeicherte Warnung und die Autostart-Registrierung, gelesen von Datenträger und Registrierung. |
| `host deploy <Datei.uaserver> [--start] [--timeout <s>]` | Ein Projekt prüfen und bereitstellen. Ein laufender Host wechselt auf das Projekt, und der Befehl wartet, bis das Projekt bereit ist, fehlgeschlagen ist oder auf das vorherige zurückgefallen ist; `--timeout` begrenzt das Warten in Sekunden. Läuft kein Host, wird das Projekt in den Slot dieser Kopie übernommen und beim nächsten Start des Hosts gestartet; `--start` startet den Host zusätzlich. |
| `host start` | Den Host abgekoppelt starten und bis zu 5 Sekunden warten, bis er antwortet. Läuft er bereits, geschieht nichts, und der Befehl ist erfolgreich. |
| `host stop` | Runtime und Host stoppen und bis zu 8 Sekunden warten. Ein nicht laufender Host gilt als gestoppt. Das Stoppen wird nicht gespeichert: Ein eingeschalteter Autostart startet den Host bei der nächsten Anmeldung erneut. |
| `host restart` | Die Runtime des bereitgestellten Projekts neu starten. Schlägt fehl, wenn kein Host läuft. |
| `host clear-warning` | Die gespeicherte Bereitstellungswarnung entfernen. Funktioniert auch ohne laufenden Host. |
| `host autostart on\|off` | Den Autostart bei Anmeldung für die `OpcUaServerHost.exe` neben diesem Programm registrieren oder entfernen. Der Host wird dabei nicht gestartet oder gestoppt. |

```
$cli = "C:\Program Files\OPC UA Manager\opcuamanager-cli.exe"
& $cli host deploy D:\Projects\Line3_Twin.uaserver --start
& $cli host status
& $cli host autostart on
```

Läuft bereits der Host einer anderen Kopie (zum Beispiel der installierte, während Sie die portable Kopie verwenden), legt `deploy` das Projekt im Slot dieses Hosts ab und fügt eine `note` hinzu, die die ausführbare Datei des Hosts nennt.

### Ergebnisse und Exit-Codes des Hosts

Jedes Ergebnis enthält `apiVersion`, `command` (`host`), `outcome` (`Ok` oder `Error`). Ein erfolgreiches Ergebnis enthält zusätzlich `action`; ein fehlgeschlagenes enthält stattdessen `error`. Eine Bereitstellung, die zurückgefallen ist, enthält `action`, `status`, `fellBack` und `error`. Der Hoststatus steht im Member `status`. Eine Bereitstellung ohne laufenden Host fügt `"deployed": "slot"` und `slotDir` hinzu.

Der Exit-Code ist 0 bei Erfolg und 2, wenn der Befehl fehlschlägt oder seine Argumente ungültig sind. Auch eine Bereitstellung, die auf das vorherige Projekt zurückgefallen ist, endet mit 2: Ihr Ergebnis enthält `"fellBack": true`, den `error` und den Status des laufenden Projekts. Ein laufender Host einer anderen Programmversion wird mit einer Fehlermeldung abgelehnt, die zum Beenden auffordert.

| Member von `status` | Bedeutung |
| --- | --- |
| `hostState` | `NoProject`, `Starting`, `Running`, `Backoff`, `Failed`, `Stopping`, `Stopped` oder `notRunning`, wenn kein Host antwortet. |
| `hostPid`, `hostExe`, `hostVersion`, `startedBy` | Prozess-ID, ausführbare Datei und Version des Hosts sowie die Art des Starts (`autostart` oder `manual`). |
| `project` | `name`, `sourcePath`, `deployedAt`, `port` und `isTwin` des bereitgestellten Projekts oder `null`. |
| `endpoints` | Die lokale URL der Runtime und die URL mit dem Computernamen für entfernte Clients, solange `Running` gilt. |
| `sessions`, `channels`, `uptimeMs` | Laufende Kennzahlen des Servers; `uptimeMs` ist in Millisekunden. |
| `restartCount`, `nextRestartAt`, `lastError` | Neustartzähler, Zeitpunkt des nächsten Versuchs im Zustand `Backoff` und der letzte Fehlertext. |
| `warning` | `failedProject`, `sourcePath`, `error` und `at` einer zurückgefallenen Bereitstellung oder `null`. |
| `slotDir`, `logDir` | Der Slot-Ordner des Hosts und sein Protokollordner. |
| `autostart` | `enabled`, `path` und `matches`; `matches` ist false, wenn die Registrierung auf eine fehlende Datei oder auf eine andere Kopie zeigt. |

## MCP-Server für KI-Assistenten

`opcuamanager-cli mcp` startet einen MCP-Server, den ein KI-Assistent als lokalen Prozess startet und über Standardein- und -ausgabe anspricht (der MCP-Transport *stdio*). Die Standardausgabe enthält nur Protokollnachrichten; das Protokoll geht in eine Datei (`--log <file>`, standardmäßig `mcp-<date>.log` im Protokollordner). `--config <file>` wählt eine andere Profildatei.

Der Assistent erreicht die Server aus der Profildatei und die Server, die er auf Ihren Wunsch gefunden hat, und nur lesend. Er hat diese Werkzeuge:

| Werkzeug | Zweck |
| --- | --- |
| `servers` | Die konfigurierten Server und die geöffneten Quellen. |
| `discover` | OPC-UA-Server im Netz suchen. |
| `connect`, `disconnect` | Eine Sitzung zu einem konfigurierten oder gefundenen Server öffnen oder schließen. |
| `snapshot_open` | Eine Snapshot-Datei als Offline-Quelle öffnen. |
| `server_info` | Namespaces, Build-Informationen, Betriebsgrenzen und Fähigkeiten. |
| `browse` | Kinder eines Knotens in Browse-Reihenfolge. |
| `find`, `index` | Knoten suchen; einen Teilbaum indizieren, damit spätere Suchen aus dem Speicher antworten. |
| `describe_node`, `describe_type` | Einen Knoten oder einen DataType beschreiben. |
| `read` | Aktuelle Werte mit Status und Zeitstempeln; Strukturen dekodiert. |
| `export` | Einen Teilbaum eines laufenden Servers als Snapshot-Datei speichern. |

Antworten von `find` und `index` enthalten ein `coverage`-Objekt. Steht dort `"complete": false`, hat die Suche an einer Knotengrenze aufgehört, und sein `hint` sagt dem Assistenten, welcher `index`-Aufruf sie vervollständigt. Ein großer SPS-Adressraum braucht Minuten zum Durchlaufen; geben Sie dem Assistenten daher ein großzügiges Werkzeug-Timeout (siehe die Beispiele unten). Das Öffnen eines großen Snapshots braucht während des Ladens etwa das Dreieinhalbfache der Dateigröße an Arbeitsspeicher.

### Server finden

Ein Server muss nicht erst in einer Datei stehen, damit Sie ihn verwenden können. Bitten Sie den Assistenten zum Beispiel:

1. **„Finde die OPC-UA-Server.“** Der Assistent ruft `discover` auf, das die Netze dieses PCs auf Port 4840 durchsucht, und zeigt eine nummerierte Liste. Andere Adressen nennen Sie ihm: „Suche in 192.168.1.0/24“ (höchstens 1024 Adressen, 16 Ports und 4096 Kombinationen aus beiden auf einmal).
2. **„Verbinde dich mit Nummer 2.“** Der Server ist nur für diese Sitzung erlaubt: Nach einem Neustart des Assistenten muss er erneut gefunden werden.
3. **„Verbinde dich mit Nummer 2 und merke ihn dir als line-3.“** Sobald die Verbindung steht, wird der Server auch in `servers.json` eingetragen. Danach genügt „Verbinde dich mit line-3“.

`discover` sucht nur nach Servern; es öffnet keine Sitzung. Durchsuchen Sie nur Netze, in denen Sie das dürfen: Ein überwachtes Anlagennetz kann die Suche als Portscan melden.

Ein Server ohne anonyme Anmeldung braucht einen Benutzernamen und ein Passwort. Legen Sie das Passwort in einer Umgebungsvariablen ab, deren Name mit `OPCUA_` beginnt, und starten Sie den Assistenten aus derselben Konsole:

```
$env:OPCUA_LINE3_PASSWORD = Read-Host "Passwort"
```

Sagen Sie dann: „Verbinde dich mit Nummer 2 als Benutzer operator, das Passwort steht in OPCUA_LINE3_PASSWORD, und merke ihn dir als line-3.“ Nennen Sie dem Assistenten nie das Passwort selbst.

Dieselbe Suche auf der Befehlszeile:

```
& "C:\Program Files\OPC UA Manager\opcuamanager-cli.exe" discover --range 192.168.1.0/24
```

### Serverprofile

`servers.json` listet die Server auf, die der Assistent immer verwenden darf. Fehlt die Datei, ist kein Server konfiguriert: Server lassen sich trotzdem finden und Snapshot-Dateien öffnen.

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

| Feld | Bedeutung |
| --- | --- |
| `name` | Eindeutiger Name, den der Assistent verwendet (Pflicht). |
| `endpoint` | Discovery-URL des Servers (Pflicht). |
| `securityMode` | `None` (Standard), `Sign` oder `SignAndEncrypt`. |
| `securityPolicy` | Richtlinien-Suffix wie `Basic256Sha256`; leer akzeptiert jede. |
| `auth` | `anonymous` (Standard) oder `username`. |
| `user`, `passwordEnv` | Für `username`: der Benutzername und der *Name* der Umgebungsvariablen, die das Passwort enthält. Das Passwort selbst wird nie in der Datei gespeichert. |
| `role` | `plc` (Standard), `test-plc` oder `twin`; sagt dem Assistenten, um welche Art Server es sich handelt. |
| `root` | Knoten, an dem `/paths` beginnen und Suchen starten; standardmäßig der Objects-Ordner. |
| `limits` | Überschreibungen: `findBudget` (Knoten, die eine Suche durchlaufen darf, Standard 20000, höchstens 200000), `indexNodes` und `exportNodes` (Standard 200000, höchstens 1000000), `connectTimeoutMs`. |
| `writeDirs` | Ordner, in die `export` neben dem Exportordner schreiben darf. |

Setzen Sie die Passwortvariable in der Umgebung des Assistenten, bevor Sie ihn starten, zum Beispiel in PowerShell:

```
$env:OPCUA_TEST_PLC_PASSWORD = Read-Host "Test PLC password"
```

### Den Server bei einem MCP-Client registrieren

Jeder MCP-Client, der lokale stdio-Server startet, kann den Kommandozeilenclient verwenden. Er braucht das Programm und seine Argumente:

```
command: C:\Program Files\OPC UA Manager\opcuamanager-cli.exe
args:    mcp
```

Für eine Profildatei an einem anderen Ort ergänzen Sie `--config` und den Dateipfad als zwei weitere Argumente. Die folgenden Beispiele zeigen drei Clients; Optionsnamen können sich zwischen Client-Versionen ändern, prüfen Sie daher die Dokumentation des Clients, wenn ein Befehl abgelehnt wird.

**Claude Code** — den Server für alle Ihre Projekte registrieren:

```
claude mcp add --scope user opcua-manager -- "C:\Program Files\OPC UA Manager\opcuamanager-cli.exe" mcp
```

Claude Code gibt seine Umgebung an den Server weiter. Speichern Sie das Passwort nicht mit `-e`: Es würde im Klartext in die Einstellungen des Clients geschrieben.

**Codex** — den Server in `~/.codex/config.toml` eintragen:

```
[mcp_servers.opcua-manager]
command = 'C:\Program Files\OPC UA Manager\opcuamanager-cli.exe'
args = ["mcp"]
env_vars = ["OPCUA_TEST_PLC_PASSWORD"]
tool_timeout_sec = 900
```

Codex bricht einen Werkzeugaufruf standardmäßig nach 60 Sekunden ab; das ist für eine Suche auf einer großen SPS zu kurz, `tool_timeout_sec` erhöht den Wert. `env_vars` reicht die Passwortvariable aus der Umgebung weiter; schreiben Sie das Passwort nicht in eine `env`-Tabelle. Die einfachen Anführungszeichen lassen die Backslashes des Windows-Pfads unverändert.

**OpenCode** — den Server in `opencode.jsonc` (Projekt) oder in die globale Konfiguration eintragen:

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

OpenCode gibt seine Umgebung an den Server weiter.

### Sicherheit

- Der Server schreibt nie Werte und ruft nie Methoden auf, egal, was der Assistent verlangt.
- Erreichbar sind nur Server aus der Profildatei und Server, die `discover` in derselben Sitzung gefunden hat; jede andere Adresse wird abgelehnt.
- Der Assistent ist angewiesen, nur auf Ihren Wunsch zu suchen, sich zu verbinden und Server zu merken. Wenn Sie jeden Schritt bestätigen möchten, behalten Sie die Rückfrage des Clients für `discover` und `connect` bei.
- Das Merken fügt `servers.json` nur Einträge hinzu; vorhandene werden nie geändert.
- Passwörter kommen nur aus Umgebungsvariablen; sie erscheinen nie in Werkzeugergebnissen, auf der Standardausgabe oder im Protokoll.
- `export` schreibt nur in den Exportordner oder einen `writeDirs`-Ordner.
- Was der Assistent liest (Namen, Werte, Struktur), wird an das KI-Modell gesendet, das er verwendet. Verbinden Sie nur Server, deren Daten Sie mit diesem Dienst teilen dürfen.

### Fehlerbehebung

- **Der Client meldet, dass der Server nicht gestartet ist.** Führen Sie `& "C:\Program Files\OPC UA Manager\opcuamanager-cli.exe" mcp` in einer Konsole aus: Eine fehlerhafte Profildatei wird auf der Standardfehlerausgabe gemeldet, und das Programm endet mit Code 2.
- **Eine Suche endet ohne alle Treffer.** Lesen Sie `hint` in `coverage`; erhöhen Sie `findBudget` oder lassen Sie den Assistenten `index` aufrufen.
- **Das Update kann das Programm nicht ersetzen.** Ein laufender Assistent hält `opcuamanager-cli.exe` geöffnet. Schließen Sie den Assistenten, bevor Sie OPC UA Manager aktualisieren.
- **Details.** Das MCP-Protokoll listet jeden Werkzeugaufruf mit seiner Dauer, ohne Passwörter.
