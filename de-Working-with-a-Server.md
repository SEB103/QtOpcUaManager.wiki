[English](Working-with-a-Server) · **Deutsch** · [Français](fr-Working-with-a-Server) · [Italiano](it-Working-with-a-Server) · [Русский](ru-Working-with-a-Server) · [Українська](uk-Working-with-a-Server)

# Arbeiten mit einem Server

Dieses Kapitel beschreibt die üblichen durchgängigen Abläufe, die die Client- und die Server-Hälfte der Anwendung kombinieren.

## Einen Server lokal entwerfen, ausführen und testen

1. Entwerfen Sie in Server Studio einen Adressraum und legen Sie Endpunkt und Sicherheit fest (siehe [OPC UA Server](de-OPC-UA-Server)).
2. Starten Sie den Server. Der Laufzeitprozess startet und meldet seinen Endpunkt.
3. Nutzen Sie *Open in Client*, um den integrierten Client mit dem laufenden Server zu verbinden; der Client verbindet sich anonym mit dem lokalen Endpunkt.
4. Durchsuchen Sie den Server, lesen und schreiben Sie Variablen und abonnieren Sie Werte (siehe [OPC UA Client](de-OPC-UA-Client)).

Da der Server in einem eigenen Prozess läuft, können Sie ihn stoppen, neu starten oder beenden, während der Client geöffnet bleibt — ein realistischer Weg, das Wiederverbindungsverhalten des Clients zu testen.

## Sicherheit und Identitäten testen

Konfigurieren Sie den Server mit Signierung und Verschlüsselung sowie mit Benutzername/Passwort-Benutzern und verbinden Sie den Client mit passender Sicherheitsrichtlinie und Identität. Das prüft den Zertifikatsaustausch (über den PKI-Speicher beider Seiten) und die Zugriffssteuerung durchgängig.

## Live-Daten simulieren

Weisen Sie Variablen Simulationen zu (Zähler, Sinus, Rampe usw.), sodass der Server wechselnde Werte ausgibt. Abonnieren Sie diese Variablen im Client und beobachten Sie, wie sich die Ansicht *Data Access* und das Trend-Panel aus echten Datenänderungs-Benachrichtigungen aktualisieren.

## Einen vorhandenen Server klonen

Verbinden Sie den Client mit einem Server eines Drittanbieters, durchsuchen Sie den interessierenden Teil des Adressraums und klonen Sie ihn in ein neues Server-Projekt. Sie erhalten dann eine bearbeitbare `.uaserver-Nachbildung`, die Sie lokal ausführen, absichern und simulieren können.

Variablen behalten den Datentyp des Quellservers. Hersteller-Typaliase wie die CODESYS-IEC-Typen STRING oder UINT werden über die Typhierarchie des Servers auf ihren OPC-UA-Basistyp (String, UInt16, ...) zurückgeführt. Datums-/Zeitwerte und nicht auflösbare Typen werden als String-Variablen angelegt; die Statusmeldung nach dem Klonen nennt, wie viele Variablen einen solchen Ersatztyp verwenden.

Strukturen behalten ihren Strukturtyp. Sein Name ist der Name des DataType-Knotens auf dem Server (bei CODESYS zum Beispiel `ST_HMI_Button`); ein String-Mitglied namens `structType` wird nur verwendet, wenn der Server den Typ nicht benennt. Die Strukturvariable hat keinen eigenen Wert: Ihre Mitglieder und die Elemente eines Arrays von Strukturen sind ihre Kindknoten, genau wie CODESYS sie veröffentlicht. Arrays behalten Elementtyp, Rang und Dimensionen, sodass ein Array von Strukturen, ein Array eines einfachen Typs und ein mehrdimensionales Array (zum Beispiel `Int32[2,3]`) als solche nachgebildet werden. Der Serverbaum zeigt diese Typen an, zum Beispiel `ST_HMI_Button[13]`. Für eine Struktur, die eine Funktionsbaustein-Instanz enthält, liefert CODESYS keinen Typ; eine solche Struktur wird mit dem allgemeinen Typ `Structure` geklont, ihre Mitglieder sind vollständig, und der Eigenschaftseditor weist darauf hin, dass der Server den Typ nicht geliefert hat.

Das Klonen läuft mit einem Fortschrittsdialog; *Abbrechen* beendet es und lässt das aktuelle Server-Projekt unverändert. Das Durchsuchen ist durch das im Klon-Dialog gewählte Knotenlimit (50 000, 200 000 oder 1 000 000 Knoten; Standard 200 000), eine Tiefe von 64 Ebenen und 30 Sekunden ohne Serverantwort begrenzt; eine Gesamtzeitgrenze gibt es nicht. Beendet ein Limit das Klonen oder können einzelne Knoten nicht gelesen oder durchsucht werden, nennen ein Dialog und die Statusmeldung dies, und der Klon ist unvollständig.

Der Klon-Dialog begrenzt außerdem die Elemente, die je Array geklont werden: die ersten 10 (Standard), die ersten 100 oder alle. Große Arrays, etwa eine Rezepttabelle aus 1000 Strukturen, enthalten die meisten Knoten einer SPS, und eine SPS beantwortet ihre Anfragen nacheinander, sodass das Klonen aller Elemente sehr lange dauern kann. Der Klonbericht nennt, wie viele Arrays begrenzt und wie viele Elemente nicht geklont wurden.

Mit allen Elementen wird ein Array von Strukturen, dessen Elemente dem NodeId-Muster `<Array>[Index]` folgen, aus seinem ersten Element geklont: Nur dieses Element wird durchsucht, die Mitglieder der übrigen werden daraus abgeleitet und übernehmen seine Datentypen und Array-Formen; jedes wird durch Lesen seines Werts vom Server bestätigt, sodass die Werte die des Servers sind. Ein Element, das vom ersten abweicht, wird einzeln durchsucht. Die Leseanfragen richten sich nach dem MaxNodesPerRead-Limit des Servers.

## Adressräume austauschen

Verwenden Sie NodeSet2-Import/-Export, um einen Adressraum zwischen diesem Werkzeug und anderer OPC-UA-Software zu verschieben oder eine versionierte Kopie eines entworfenen Modells zu behalten.

## SPS-Request/Response-Handshakes nachbilden

Fügen Sie einem entworfenen Server Verhaltensregeln hinzu, sodass ein Client-Schreibvorgang eine serverseitige Antwort auslöst — zum Beispiel `PageRequest` → `PageResponse` (siehe [OPC UA Server](de-OPC-UA-Server)). Das bildet die Handshakes nach, die eine HMI von einer SPS erwartet, sodass Sie eine HMI oder einen Client gegen realistisches Request/Response-Verhalten prüfen können, das ein statischer Adressraum nicht bietet.

## Autostart-Server

Der Server von Server Studio läuft nur, solange Studio geöffnet ist. Der *Autostart-Server* hält stattdessen ein bereitgestelltes Serverprojekt im Hintergrund am Laufen: Ein fensterloser Host-Prozess, `OpcUaServerHost.exe`, startet dieselbe `OpcUaServerRuntime.exe`, die auch Studio verwendet, und startet sie neu, wenn sie ausfällt. Er eignet sich für einen Server, der ohne Fenster vorhanden sein muss: als Ersatz für eine SPS auf einem Test-PC oder als statischer Zwilling, mit dem sich andere Werkzeuge verbinden.

Der Host ist kein Windows-Dienst. Es gibt einen Host pro Windows-Benutzer, und er läuft nur, solange dieser Benutzer angemeldet ist; Windows beendet ihn bei Abmeldung oder Herunterfahren. Variablenwerte werden nicht gespeichert, der Server startet daher jedes Mal mit den Anfangswerten des Projekts.

### Projekt bereitstellen

1. Öffnen Sie das Projekt in Server Studio und wählen Sie *Autostart-Server …*.
2. Wählen Sie *Aktuelles Projekt bereitstellen*. Bereitgestellt wird das in Studio geöffnete Projekt, auch mit noch nicht gespeicherten Änderungen. Läuft der Host nicht, wird er gestartet.
3. Beobachten Sie im Dialog *Status*, *Projekt*, *Endpunkt*, *Neustarts* und *Letzter Fehler*. *Im Client öffnen* verbindet den integrierten Client mit dem Endpunkt.

Das Projekt wird zuerst in einem Staging-Ordner vorbereitet und geprüft. Ein Projekt, das die Prüfung nicht besteht, wird abgelehnt, und das laufende Projekt bleibt unberührt. Ein Zwilling erhält außerdem eine Kopie seiner Snapshot-Datei, sodass der bereitgestellte Zwilling nicht mehr von der Originaldatei abhängt. Das vorherige Projekt bleibt als Rückfallquelle erhalten. Dasselbe ist aus einem Skript mit `opcuamanager-cli host deploy` möglich (siehe [Kommandozeile und Agentenzugriff](de-Command-Line-and-Agent-Access)).

Der Dialog zeigt den Zustand des Hosts: *Nicht gestartet*, *Wird gestartet…*, *Läuft*, *Wartet auf Neustart*, *Fehlgeschlagen*, *Wird gestoppt…*, *Gestoppt* oder *Kein Projekt bereitgestellt*. Mit *Start*, *Stopp* und *Neu starten* steuern Sie den Host. *Stopp* wird nicht gemerkt: Ist *Bei Anmeldung starten* eingeschaltet, starten Host und Projekt bei der nächsten Anmeldung erneut. Schalten Sie *Bei Anmeldung starten* aus, damit der Server aus bleibt.

Ein Clientzertifikat, dem Sie in Studio vertrauen, gilt nach einem Neustart auch für den Autostart-Server.

### Wenn die Bereitstellung fehlschlägt

Beendet sich das neue Projekt, bevor es Bereitschaft meldet, ist die Bereitstellung fehlgeschlagen. Der Host stellt dann das vorherige Projekt wieder her, startet es und zeigt im Dialog eine Warnung: *Die Bereitstellung von „%1“ ist fehlgeschlagen: %2. Das vorherige Projekt läuft weiter.* `opcuamanager-cli host deploy` endet in diesem Fall mit Code 2. Gibt es kein vorheriges Projekt, lautet der Zustand *Fehlgeschlagen*.

Die Warnung wird auf dem Datenträger gespeichert und überdauert daher einen Neustart des Hosts und einen Neustart des PCs. Sie verschwindet durch *Schließen*, durch `opcuamanager-cli host clear-warning` oder durch die nächste erfolgreiche Bereitstellung.

### Neustartverhalten

Nachdem ein Projekt einmal bereit war, startet der Host die Runtime neu, wenn sie abstürzt oder mit den Codes 2 bis 5 endet (zum Beispiel, weil der Port belegt ist). Er wartet 1, 2, 5, 10, 30 und 60 Sekunden und danach jeweils 60 Sekunden zwischen weiteren Versuchen; der Zustand ist *Wartet auf Neustart*. Nach 10 Minuten ununterbrochenem Betrieb beginnt die Folge von vorn. Hält der Studio-Server den Port, übernimmt ihn der Autostart-Server, sobald Studio ihn freigibt. Endet die Runtime mit einem Code von 6 bis 9 (das Projekt lässt sich nicht laden, prüfen oder aufbauen), lautet der Zustand *Fehlgeschlagen*, und der Host versucht es nicht erneut.

### Server Studio und derselbe Port

Ein Port kann nur von einem Server verwendet werden. Starten Sie den Studio-Server auf einem Port, den der Autostart-Server bedient, zeigt Studio *Port %1 wird vom Autostart-Server verwendet (Projekt %2).* mit den Optionen *Autostart-Server beenden und starten* und *Abbrechen*. Eine Bereitstellung, während der Studio-Server denselben Port verwendet, wird abgelehnt, bis Sie den Studio-Server beenden.

### Bei Anmeldung starten

Schalten Sie im Dialog *Bei Anmeldung starten* ein oder führen Sie `opcuamanager-cli host autostart on` aus. Dadurch wird der Wert `OpcUaManagerServerHost` unter `HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Run` geschrieben; er enthält den Pfad der `OpcUaServerHost.exe` dieser Kopie, gefolgt von `--autostart`. Er betrifft nur Ihr Windows-Konto und erfordert keine Administratorrechte. Ein- oder Ausschalten startet oder stoppt den Host nicht.

Eine portable Kopie registriert ihren eigenen Pfad. Verweist die Registrierung auf eine andere Kopie oder auf eine nicht mehr vorhandene Datei, weist der Dialog darauf hin und bietet *Diese Kopie registrieren* an.

### Protokolle

Der Slot des Hosts enthält seine Daten:

|  | Installiert | Portabel |
| --- | --- | --- |
| Slot-Ordner | `%LOCALAPPDATA%\OpcUaManager\OpcUaManager\server-host` | `<Ordner>\data\server-host` |

`current` enthält das bereitgestellte Projekt, `previous` das vorherige und `state.json` die Metadaten und die gespeicherte Warnung. Der Ordner `logs` enthält `host.log` (Ereignisse des Hosts) und `runtime.log` (Ausgabe der Server-Runtime). Jede Datei ist auf 1 MiB begrenzt, und drei rotierte Dateien bleiben erhalten (`host.log.1` bis `host.log.3`, ebenso für `runtime.log`). *Ordner öffnen* im Dialog öffnet den Protokollordner.

### Firewall für entfernte Clients

Ein Client auf einem anderen PC kann sich nur verbinden, wenn die Windows-Firewall eingehende Verbindungen für `OpcUaServerRuntime.exe` zulässt. Findet der Dialog keine solche Regel, meldet er *Entfernte Clients benötigen eine Firewall-Regel für OpcUaServerRuntime.exe.* *Befehl anzeigen* zeigt einen PowerShell-Befehl, den Sie in einer Administratorkonsole kopieren und ausführen können:

```
New-NetFirewallRule -DisplayName "OpcUaManager OPC UA Server" -Direction Inbound -Action Allow -Program "C:\Program Files\OPC UA Manager\OpcUaServerRuntime.exe" -Profile Domain,Private
```

Der Dialog trägt den Pfad der Runtime Ihrer Kopie ein. Das Installationsprogramm kann dieselbe Regel, `OpcUaManager OPC UA Server`, für die Profile Domain und Private anlegen: Wählen Sie bei der Installation die optionale Komponente *Windows Firewall rule* (standardmäßig aus) oder später im Maintenance Tool unter *Komponenten hinzufügen oder entfernen*. Das Hinzufügen und Entfernen der Regel fragt nach Administratorrechten. Die Regel wird entfernt, wenn Sie die Komponente abwählen oder das Programm deinstallieren. Eine mit dem Installationsprogramm der Version 1.7.0 gewählte Regel bleibt bei Updates erhalten.

### Aktualisieren und Deinstallieren

Zum Deinstallieren wählen Sie im Maintenance Tool *Alle Komponenten entfernen* oder wählen unter *Komponenten hinzufügen oder entfernen* *OPC UA Manager* ab. Nach einer Rückfrage entfernt das Tool das Programm vollständig, mit seinen Komponenten und dem Maintenance Tool selbst.

Vor einer Aktualisierung oder Deinstallation beendet das Installationsprogramm den Host und seine Runtime, die sonst ihre Dateien sperren würden. Nach einer Aktualisierung startet das Installationsprogramm den Host nicht wieder; er kehrt bei der nächsten Anmeldung zurück oder wenn Sie im Dialog *Start* wählen oder `opcuamanager-cli host start` ausführen. Der Dialog zeigt dann Autostart ein und den Host nicht gestartet.

Das Deinstallationsprogramm entfernt den Anmeldewert des Kontos, unter dem es läuft, und nur dann, wenn der Wert in den Installationsordner zeigt. Andere Windows-Konten erreicht es nicht. Haben andere Benutzer *Bei Anmeldung starten* eingeschaltet, bitten Sie sie, vor der Deinstallation `opcuamanager-cli host autostart off` auszuführen; sonst bleibt ein veralteter Eintrag in ihrem Konto. Die Slot-Daten jedes Benutzers bleiben wie die übrigen Benutzerdaten erhalten.
