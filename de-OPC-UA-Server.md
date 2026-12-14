[English](OPC-UA-Server) · **Deutsch** · [Français](fr-OPC-UA-Server) · [Italiano](it-OPC-UA-Server) · [Русский](ru-OPC-UA-Server) · [Українська](uk-OPC-UA-Server)

# OPC UA Server

Server Studio ermöglicht es, einen OPC-UA-Server zu entwerfen, lokal auszuführen, abzusichern und Werte zu simulieren — ohne zu programmieren. Der entworfene Server läuft als *separater* Prozess (die eigenständige **OpcUaServerRuntime**, die open62541 einbettet), gesteuert von der Oberfläche über `ServerStudio` und `ServerRuntimeController` (siehe [Architektur](de-Architecture)).

## Server-Projekte

Ein Server-Projekt (`.uaserver`) ist eine JSON-Datei mit allem, was die Laufzeit benötigt: die benutzerdefinierten Namensräume, die Adressraum-Knoten, etwaige benutzerdefinierte Enumerations-Datentypen, die Endpunktkonfiguration, die Sicherheitseinstellungen und die Verhaltensregeln (`ServerProject::ProjectData`). Projekte werden in Server Studio angelegt, geöffnet, gespeichert und geschlossen.

## Adressraum entwerfen

Im Studio bauen Sie einen Knotenbaum auf (`ServerNodeModel`):

- **Objekte** zur Gliederung des Adressraums;
- **Variablen** mit Datentyp und Anfangswert;
- benutzerdefinierte **Enumerations**-Datentypen, auf die Variablen verweisen;
- benutzerdefinierte **Namensräume**, denen Ihre Knoten gehören.

Ein Adressraum kann auch übernommen statt von Hand gezeichnet werden:

- **NodeSet2 importieren/exportieren** — das Modell als Standard-OPC-UA-NodeSet2-XML austauschen (`ServerProject::NodeSet`).
- **Von einem durchsuchten Server klonen** — den Adressraum eines Servers, mit dem Sie im Client verbunden sind, in ein neues Server-Projekt übernehmen.

Das Projekt wird vor dem Bauen oder Starten von einem Validator geprüft (`ServerProject::Validator`).

## Statischer Zwilling

Ein statischer Zwilling ist ein Server-Projekt, das statt selbst entworfener Knoten einen gespeicherten Snapshot bereitstellt. Damit lässt sich Client-Software ohne die Maschine gegen die Struktur einer echten SPS entwickeln und testen und danach einfach mit dem echten Server verbinden. Der Zwilling ist eine eigenständige Kopie; er hat keine Verbindung zur SPS.

1. Speichern Sie einen Snapshot des Servers mit eingeschaltetem *Werte einschließen* (siehe [OPC UA Client](de-OPC-UA-Client)).
2. Wählen Sie im Server Studio *Neuer Zwilling…*, dann den Snapshot und die Datei für das Zwillingsprojekt. Auf der Kommandozeile erledigt das `opcuamanager-cli twin`.
3. Starten Sie den Server wie bei jedem anderen Projekt.

Das Projekt verweist auf die Snapshot-Datei; lassen Sie diese daher an ihrem Ort. Der Adressraum wird nicht im Designer bearbeitet; Port, Sicherheit und Benutzer gelten wie bei jedem Projekt.

Der Zwilling stellt bereit:

- die Knoten mit ihren ursprünglichen NodeIds, Namen, Datentypen, Zugriffsrechten und erfassten Werten. Clients können die Variablen schreiben, die in der Quelle beschreibbar sind; ein Neustart stellt die erfassten Werte wieder her.
- Strukturen als Ganzes, zum Lesen und Schreiben, auch wenn sie zweidimensionale Arrays enthalten. Eine Struktur, deren Layout sich aus dem Snapshot nicht zuverlässig bestimmen lässt, ist nur Element für Element verfügbar; das Studio zeigt, wie viele Strukturtypen als Ganzes bereitgestellt werden.
- die Typ-Dictionaries der Quelle, unverändert, sodass ein Client, der das Layout der Strukturen daraus liest, wie mit der SPS arbeitet. Vor Version 1.7.0 gespeicherte Snapshots enthalten keine Typ-Dictionaries; speichern Sie dafür einen neuen.

## Endpunkt und Sicherheit

Die Endpunktkonfiguration legt Port und Anwendungsnamen fest. Die Sicherheitskonfiguration wählt die Sicherheitsrichtlinie und die akzeptierten Identitäten:

- **Keine Sicherheit** für schnelle lokale Tests;
- **Basic256Sha256** mit Signierung und Verschlüsselung unter Verwendung eines selbstsignierten Server-Zertifikats, das im eigenen PKI-Speicher des Servers erstellt wird;
- **anonymer** Zugriff und/oder **Benutzername/Passwort**-Benutzer.

Mit diesen Einstellungen lässt sich ein Client ohne externen Server gegen realistische Sicherheit prüfen.

## Server ausführen

Beim Starten des Servers wird der Laufzeitprozess gestartet; das Studio wartet, bis er seinen Endpunkt meldet, und zeigt ihn dann als laufend an. Live-Diagnose — Anzahl der Sitzungen, sichere Kanäle und Betriebszeit — wird über einen lokalen Seitenkanal an das Studio übertragen (`DiagnosticsServer`). Sie können die Laufzeit stoppen, neu starten oder erzwungen beenden; der Controller meldet Abstürze und erlaubt eine erneute Verbindung.

Der Server läuft nur, solange Studio geöffnet ist. Um ein Projekt im Hintergrund laufen zu lassen oder bei der Anmeldung zu starten, verwenden Sie *Autostart-Server …* (siehe [Arbeiten mit einem Server](de-Working-with-a-Server)).

## Werte simulieren

Variablen kann eine Simulation zugewiesen werden, sodass sich ihre Werte im laufenden Server über die Zeit ändern — Zähler, Umschalter, Zufall, Sinus oder Rampe (`SimulationEngine`). Die Laufzeit schreibt die simulierten Werte in den Server, sodass verbundene Clients echte Datenänderungs-Benachrichtigungen erhalten, was zum Testen von Trends und Abonnements nützlich ist.

## Auf Schreibvorgänge reagieren (Verhaltensregeln)

Einer Variablen lassen sich *Verhaltensregeln* zuweisen: Wenn ein Client die Variable schreibt, führt die Laufzeit eine oder mehrere Aktionen auf anderen Variablen aus. Eine Aktion schreibt entweder einen festen Wert oder kopiert den soeben geschriebenen Wert, optional nach einer Verzögerung. Damit lassen sich die Request/Response-Handshakes nachbilden, die eine HMI von einer SPS erwartet — etwa setzt der Server nach dem Schreiben von `PageRequest` den Wert `PageResponse` —, was eine statische Momentaufnahme des Adressraums nicht kann. Regeln werden im Projekt gespeichert und von der Laufzeit über OPC-UA-Schreib-Callbacks ausgewertet (`RuleEngine`).
