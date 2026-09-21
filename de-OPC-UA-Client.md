[English](OPC-UA-Client) · **Deutsch** · [Français](fr-OPC-UA-Client) · [Italiano](it-OPC-UA-Client) · [Русский](ru-OPC-UA-Client) · [Українська](uk-OPC-UA-Client)

# OPC UA Client

Die Client-Hälfte der Anwendung verbindet sich mit einem OPC-UA-Server, durchsucht dessen Adressraum und liest, schreibt, abonniert und zeichnet Variablenwerte auf. Intern spricht die Oberfläche mit der Fassade `OpcUaManager`, die die Netzwerkarbeit an den Worker-Thread `OpcUaService` delegiert (siehe [Architektur](de-Architecture)).

## Mit einem Server verbinden

Eine Verbindung wird beschrieben durch:

- eine **Discovery-/Endpunkt-URL**, zum Beispiel `opc.tcp://127.0.0.1:4840`;
- eine **Sicherheitsrichtlinie** (zum Beispiel *None* oder *Basic256Sha256* mit Signierung und Verschlüsselung);
- eine **Identität**: anonym oder Benutzername und Passwort.

Geben Sie diese im Verbindungsformular ein und verbinden Sie sich. Der Client führt Discovery und Endpunktauswahl durch und öffnet dann eine Sitzung. Zertifikatsbasierte Sicherheit nutzt den PKI-Speicher der Anwendung (siehe [Konfiguration](de-Configuration)). Während und nach dem Verbinden wird der Zustand im Statusbereich angezeigt und im Log-Panel protokolliert.

## Adressraum durchsuchen

Nach dem Verbinden wird der Adressraum des Servers als Baum aus *Knoten* angezeigt, der beim Aufklappen der Zweige nachgeladen wird (gestützt auf `OpcUaModel`). Die Auswahl eines Knotens zeigt seine *Attribute* — Knoten-ID, Knotenklasse, Datentyp, Zugriffsebene, Wert usw. (`AttributesModel`).

Variablenknoten mit strukturierten Werten (zum Beispiel CODESYS-Strukturen ohne vollständige Typdefinition) werden durch Durchsuchen ihres Instanz-Teilbaums dekodiert, sodass Sie die einzelnen Felder statt eines undurchsichtigen Blocks sehen.

## Lesen, Schreiben und Abonnieren

- **Lesen** — den aktuellen Wert eines Variablenknotens anfordern.
- **Schreiben** — einen neuen Wert an eine schreibbare Variable senden (abhängig von ihrer Zugriffsebene).
- **Abonnieren** — Interesse an einer Variable anmelden, sodass der Server Wertänderungen sendet. Abonnierte Variablen erscheinen in der Ansicht *Data Access* (`DataAccessModel`), die Live-Wert, Status und Zeitstempel zeigt und sortiert und gefiltert werden kann (`DataViewFilterModel`).

Überwachte Variablen können gespeichert werden, sodass sie bei der nächsten Verbindung wiederhergestellt werden (siehe [Konfiguration](de-Configuration)).

## Trends

Ausgewählte Variablen können im Trend-Panel über die Zeit dargestellt werden. Der Trend hält eine begrenzte Historie von Abtastwerten und berechnet die Plot-Geometrie (`TrendModel`); er kann angehalten und fortgesetzt werden.

## Protokollierung

Client-Aktivität — Verbindungszustand, Fehler und wichtige Vorgänge — wird ins Log-Panel und in die Protokolldatei der Anwendung geschrieben. Der Ordner der Protokolldatei kann aus der Oberfläche geöffnet werden; das ist der Ausgangspunkt für die [Fehlerbehebung](de-Troubleshooting).
