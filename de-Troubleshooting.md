[English](Troubleshooting) · **Deutsch** · [Français](fr-Troubleshooting) · [Italiano](it-Troubleshooting) · [Русский](ru-Troubleshooting) · [Українська](uk-Troubleshooting)

# Fehlerbehebung

Dieses Kapitel listet die häufigsten Probleme und wie man sie diagnostiziert. Erste Anlaufstelle bei jedem Problem sind das **Log-Panel** und die **Protokolldatei der Anwendung**, deren Ordner sich aus der Oberfläche öffnen lässt.

## Keine Verbindung zu einem Server

- **Falsche URL oder nicht erreichbarer Host.** Prüfen Sie die Endpunkt-URL (`opc.tcp://host:port`) und ob der Server läuft und erreichbar ist.
- **Sicherheitsrichtlinie passt nicht.** Die vom Client gewählte Sicherheitsrichtlinie muss eine sein, die der Server anbietet. Probieren Sie zuerst *None*, um ein Sicherheitsproblem einzugrenzen.
- **Zertifikat nicht vertrauenswürdig.** Bei Signierung/Verschlüsselung müssen sich beide Seiten gegenseitig vertrauen. Prüfen Sie den PKI-Speicher (siehe [Konfiguration](de-Configuration)).
- **Identität abgelehnt.** Anonymer Zugriff ist womöglich deaktiviert, oder Benutzername/Passwort ist falsch.

Viele Server, zum Beispiel SPS-Panels, melden ihren eigenen Hostnamen wie `opc.tcp://AOPT690:4840`. Der Client verwendet stets weiter die Adresse, die er tatsächlich erreicht hat; die Eingabe der IP-Adresse genügt daher. Wenn Sie einen Hostnamen eingeben, den dieser PC nicht auflösen kann, weist die Fehlermeldung darauf hin; geben Sie stattdessen die IP-Adresse des Servers ein oder verwenden Sie **Netzwerk scannen…**.

## Werte aktualisieren sich nicht

- Prüfen Sie, ob die Variable tatsächlich *abonniert* ist (nicht nur einmal gelesen).
- Prüfen Sie die Zugriffsebene der Variable — manche Knoten sind schreibgeschützt.
- Prüfen Sie bei einem entworfenen Server, ob die Variable eine *Simulation* hat, wenn Sie erwarten, dass sie sich von selbst ändert (siehe [OPC UA Server](de-OPC-UA-Server)).

## Der lokale Server startet nicht

- **Laufzeit nicht gefunden.** Die eigenständige ausführbare Datei **OpcUaServerRuntime** muss neben der Anwendung liegen; die übliche Ursache ist eine fehlerhafte Bereitstellung.
- **Port bereits belegt.** Ein anderer Server hält womöglich den konfigurierten Port; ändern Sie den Endpunkt-Port.
- **Ungültiges Projekt.** Der Validator meldet Probleme (zum Beispiel einen Knoten, der auf einen Namensraum verweist, den das Projekt nicht deklariert), bevor der Server startet.
- **Absturz beim Start.** Der Controller meldet einen Absturz, und die Ausgabe der Laufzeit wird im Protokoll erfasst; neu starten oder beenden und erneut versuchen.

## Konfigurations- oder Datenprobleme

- **Einstellungen bleiben nicht erhalten.** Prüfen Sie, ob die Anwendung installiert oder portabel läuft und ob der beschreibbare Datenort zugänglich ist (siehe [Konfiguration](de-Configuration)).
- **Beschädigte Projektdatei.** Projekte werden atomar geschrieben, aber eine extern bearbeitete `.uaproj-` / `.uaserver-Datei` kann fehlschlagen; der Lader meldet einen typisierten Fehler.

## Der Autostart-Server

- **Port bereits belegt.** Der Zustand ist *Wartet auf Neustart*, und *Letzter Fehler* nennt den Port. Ein anderes Programm oder der Studio-Server belegt den Port des bereitgestellten Projekts. Beenden Sie dieses Programm oder stellen Sie ein Projekt mit einem anderen Port bereit; der Host startet, sobald der Port frei ist. Das gilt für ein Projekt, das schon einmal bereit war. Ist der Port bereits bei der ersten Bereitstellung eines Projekts belegt, schlägt die Bereitstellung fehl: Das vorherige Projekt läuft wieder, mit einer Warnung, oder der Zustand ist *Fehlgeschlagen*, wenn es keines gibt (siehe die nächsten Einträge). Die Meldung *Port %1 wird vom Autostart-Server verwendet* in Studio bedeutet das Gegenteil: Der Autostart-Server belegt den Port (siehe [Arbeiten mit einem Server](de-Working-with-a-Server)).
- **Eine Warnung meldet, dass die Bereitstellung fehlgeschlagen ist.** Das neue Projekt wurde nicht bereit, und das vorherige Projekt läuft wieder. Lesen Sie den Fehler im Dialog oder im Member `warning` von `opcuamanager-cli host status` sowie in `runtime.log`. Korrigieren Sie das Projekt und stellen Sie es erneut bereit. *Schließen* oder `opcuamanager-cli host clear-warning` entfernt die Warnung.
- **Der Zustand ist Fehlgeschlagen.** Die Runtime endete mit einem Code von 6 bis 9, oder ein neues Projekt ist fehlgeschlagen, und es gibt kein vorheriges. Stellen Sie ein gültiges Projekt bereit.
- **Der Autostart bei Anmeldung zeigt auf eine andere Kopie.** Der Dialog meldet, dass die Registrierung zu einer anderen Kopie oder zu einer nicht mehr vorhandenen Datei gehört, und `host status` meldet `"matches": false`. Wählen Sie *Diese Kopie registrieren* oder führen Sie `opcuamanager-cli host autostart on` aus der Kopie aus, die Sie verwenden möchten.
- **Der Server läuft nach einer Aktualisierung oder einem Neustart nicht.** Das Installationsprogramm startet den Host nicht wieder. Wählen Sie im Dialog *Start* oder führen Sie `opcuamanager-cli host start` aus; schalten Sie *Bei Anmeldung starten* ein, damit er bei jeder Anmeldung startet.
- **Andere PCs können sich nicht verbinden.** Die Windows-Firewall blockiert eingehende Verbindungen für `OpcUaServerRuntime.exe`. Erstellen Sie die Regel mit dem Befehl aus dem Dialog oder fügen Sie im Maintenance Tool die Komponente *Windows Firewall rule* hinzu.
- **Details.** Öffnen Sie den Protokollordner über den Dialog und lesen Sie `host.log` und `runtime.log`.

## Diagnose sammeln

Geben Sie beim Melden eines Problems die Anwendungsversion an (siehe [Über und Versionsinformationen](de-About-and-Version-Information)) sowie den relevanten Abschnitt der Protokolldatei.
