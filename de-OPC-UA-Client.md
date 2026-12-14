[English](OPC-UA-Client) · **Deutsch** · [Français](fr-OPC-UA-Client) · [Italiano](it-OPC-UA-Client) · [Русский](ru-OPC-UA-Client) · [Українська](uk-OPC-UA-Client)

# OPC UA Client

Die Client-Hälfte der Anwendung verbindet sich mit einem OPC-UA-Server, durchsucht dessen Adressraum und liest, schreibt, abonniert und zeichnet Variablenwerte auf. Intern spricht die Oberfläche mit der Fassade `OpcUaManager`, die die Netzwerkarbeit an den Worker-Thread `OpcUaService` delegiert (siehe [Architektur](de-Architecture)).

## Mit einem Server verbinden

Eine Verbindung wird beschrieben durch:

- eine **Discovery-/Endpunkt-URL**, zum Beispiel `opc.tcp://127.0.0.1:4840`;
- eine **Sicherheitsrichtlinie** (zum Beispiel *None* oder *Basic256Sha256* mit Signierung und Verschlüsselung);
- eine **Identität**: anonym oder Benutzername und Passwort.

Geben Sie diese im Verbindungsformular ein und verbinden Sie sich. Der Client führt Discovery und Endpunktauswahl durch und öffnet dann eine Sitzung. Zertifikatsbasierte Sicherheit nutzt den PKI-Speicher der Anwendung (siehe [Konfiguration](de-Configuration)). Während und nach dem Verbinden wird der Zustand im Statusbereich angezeigt und im Log-Panel protokolliert.

Das Feld **Discovery-URL** listet die zehn zuletzt verbundenen Server auf; Sie können auch einen Host, eine IP-Adresse oder eine `opc.tcp://`-URL eingeben.

## Server im Netzwerk finden

Wenn Sie die Adresse eines Servers nicht kennen, klicken Sie im Verbindungsformular auf **Netzwerk scannen…**. Der Scanner schlägt die IPv4-Subnetze vor, mit denen dieser PC verbunden ist, zum Beispiel `10.10.1.0/24 (Ethernet 3)`. Sie können auch einen Bereich wie `10.10.1.1-254`, `10.10.1.5-10.10.1.40` oder eine einzelne Adresse eingeben. Standardmäßig wird nur Port `4840`, der Standard-OPC-UA-Port, geprüft; weitere Ports geben Sie als Liste oder Bereich an, zum Beispiel `4840, 48010-48012`.

Ein Scan umfasst höchstens 1024 Adressen und 16 Ports. Der Scanner prüft zunächst, welche Adressen eine TCP-Verbindung annehmen, und fragt dann bei jeder von ihnen die OPC-UA-Serverbeschreibung und die Endpunkte ab. Zeilen erscheinen, während der Scan läuft: Ein OPC-UA-Server zeigt seinen Namen, seine Sicherheitsrichtlinien und die unterstützten Anmeldungen; ein Port, der Verbindungen annimmt, aber nicht als OPC-UA-Server antwortet, wird abgeblendet dargestellt.

Doppelklicken Sie auf einen Server oder wählen Sie ihn aus und klicken Sie auf **Verwenden**, um seine Adresse in das Feld **Discovery-URL** zu übernehmen. Der Client findet den Server dann und fordert seine Endpunkte automatisch an; wählen Sie die Authentifizierung und klicken Sie auf **Verbinden**.

## Adressraum durchsuchen

Nach dem Verbinden wird der Adressraum des Servers als Baum aus *Knoten* angezeigt, der beim Aufklappen der Zweige nachgeladen wird (gestützt auf `OpcUaModel`). Die Auswahl eines Knotens zeigt seine *Attribute* — Knoten-ID, Knotenklasse, Datentyp, Zugriffsebene, Wert usw. (`AttributesModel`).

Attributnamen und -werte lassen sich mit der Maus markieren und mit `Strg+C` kopieren; `Strg+A` markiert ein ganzes Feld.

Variablenknoten mit strukturierten Werten (zum Beispiel CODESYS-Strukturen ohne vollständige Typdefinition) werden durch Durchsuchen ihres Instanz-Teilbaums dekodiert, sodass Sie die einzelnen Felder statt eines undurchsichtigen Blocks sehen.

## Lesen, Schreiben und Abonnieren

- **Lesen** — den aktuellen Wert eines Variablenknotens anfordern.
- **Schreiben** — einen neuen Wert an eine schreibbare Variable senden (abhängig von ihrer Zugriffsebene).
- **Abonnieren** — Interesse an einer Variable anmelden, sodass der Server Wertänderungen sendet. Abonnierte Variablen erscheinen in der Ansicht *Data Access* (`DataAccessModel`), die Live-Wert, Status und Zeitstempel zeigt und sortiert und gefiltert werden kann (`DataViewFilterModel`).

Um eine Variable zur Ansicht *Data Access* hinzuzufügen, aktivieren Sie ihr Kontrollkästchen im Adressraum-Baum oder ziehen den Knoten aus dem Adressraum bzw. aus einem mit **Als Segment öffnen** geöffneten Segment auf das Panel **DATENANSICHT**. Während des Ziehens folgt eine Vorschau mit Symbol und Namen des Knotens dem Mauszeiger. Auf einem Touchscreen halten Sie den Knoten gedrückt, bis seine Zeile hervorgehoben ist, und ziehen ihn dann; eine normale Wischbewegung scrollt weiterhin den Baum. Ein Knoten, der bereits in der Ansicht ist, wird nicht erneut hinzugefügt.

Wenn Sie das Kontrollkästchen deaktivieren, wird die Variable aus der Ansicht entfernt. Wird eine Zeile aus der Ansicht entfernt, wird auch das Kontrollkästchen im Baum zurückgesetzt, sodass der Knoten später erneut hinzugefügt werden kann.

Die Spalte *Kontext* direkt nach *Anzeigename* unterscheidet Zeilen mit gleichem Namen: Sie zeigt, wo die Variable liegt, in IEC-Notation ab der GVL oder dem Programm, zum Beispiel `V_HMI.astTestPrepContainer[1].stRefOffset`. Bei schmaler Spalte bleibt das Ende des Pfads sichtbar; fahren Sie mit der Maus darüber, um den vollständigen Knotenpfad zu sehen.

Die Spalte **#** nummeriert die Zeilen in der Reihenfolge, in der sie hinzugefügt wurden; neue Zeilen werden immer am Ende angefügt. Ein Klick auf einen Spaltenkopf sortiert nach dieser Spalte, ein Klick auf **#** stellt die Reihenfolge des Hinzufügens wieder her. Die Sortierung wird nicht im Projekt gespeichert.

Um die Reihenfolge der Spalten zu ändern, ziehen Sie die Mitte eines Spaltenkopfs nach links oder rechts; in der Nähe seines Rands ändert Ziehen stattdessen die Spaltenbreite. Die Zeilennummer bleibt immer vorne. Mit der Augen-Schaltfläche werden Spalten ein- oder ausgeblendet. Die Spaltenanordnung wird mit dem Projekt gespeichert und dient außerdem als Ausgangsanordnung für jedes neue Projekt, sodass die Spalten nicht erneut angeordnet werden müssen.

Überwachte Variablen können gespeichert werden, sodass sie bei der nächsten Verbindung wiederhergestellt werden (siehe [Konfiguration](de-Configuration)).

## Server-Snapshot speichern

*Projekt > Server-Snapshot speichern…* schreibt eine schreibgeschützte Aufzeichnung des Adressraums des verbundenen Servers in eine Datei `*.uasnapshot.json`. Anders als ein Klon hält ein Snapshot alles so fest, wie der Server es meldet: ursprüngliche NodeIds und Namensräume, den Datentyp jeder Variablen mit seinem Basistyp, ValueRank, ArrayDimensions, Zugriffsrechte sowie typisierte Werte mit Status und Zeitstempeln. Die Knoten sind nach Browse-Pfad sortiert, sodass zwei Snapshots desselben Servers per Textvergleich verglichen werden können.

Die Optionen wählen den Bereich (den Objects-Ordner, den im Adressraum-Baum ausgewählten Knoten mit seinem Teilbaum oder den ganzen Server ab dem Root-Ordner), ob Werte gelesen werden, das Knotenlimit und wie viele Elemente je Array erhalten bleiben. Der Snapshot nutzt dieselbe Durchsuchung wie der Klon, mit einem Fortschrittsdialog zum Abbrechen; ein abgebrochener Snapshot schreibt keine Datei. Ein Snapshot, der ein Limit erreicht hat oder nicht jeden Knoten lesen konnte, wird trotzdem geschrieben, in seinem Abschnitt `completion` als unvollständig markiert und in einem Dialog gemeldet. Ein Snapshot kann Anlagendaten enthalten; er wird nur in die von Ihnen gewählte lokale Datei geschrieben.

Die OPC-Binary-Typ-Dictionaries des Servers, aus denen Clients den Aufbau von Strukturen erfahren, werden immer mit ihrem Inhalt gespeichert, auch ohne *Werte einschließen*. Sie enthalten keine Prozesswerte, nennen aber die Strukturtypen und Felder des SPS-Programms.

## Trends

Ausgewählte Variablen können im Trend-Panel über die Zeit dargestellt werden. Der Trend hält eine begrenzte Historie von Abtastwerten und berechnet die Plot-Geometrie (`TrendModel`); er kann angehalten und fortgesetzt werden.

## Protokollierung

Client-Aktivität — Verbindungszustand, Fehler und wichtige Vorgänge — wird ins Log-Panel und in die Protokolldatei der Anwendung geschrieben. Der Ordner der Protokolldatei kann aus der Oberfläche geöffnet werden; das ist der Ausgangspunkt für die [Fehlerbehebung](de-Troubleshooting).
