[English](Getting-Started) · [Deutsch](de-Getting-Started) · [Français](fr-Getting-Started) · **Italiano** · [Русский](ru-Getting-Started) · [Українська](uk-Getting-Started)

# Per iniziare

Questo capitolo illustra l’avvio dell’applicazione fino al punto in cui è possibile esplorare un server o progettarne uno.

## Installare l’applicazione

OpcUaManager per Windows x64 è pubblicato nella [pagina delle release del progetto su GitHub](https://github.com/SEB103/QtOpcUaManager/releases/latest). Ogni release offre tre possibilità:

- **Programma di installazione** — `OPC-UA-Manager-<version>-Setup.exe` installa l’applicazione, crea i collegamenti nel menu Start e il Maintenance Tool e riceve gli aggiornamenti tramite *Info > Controlla aggiornamenti…*.
- **ZIP portable** — estrai `OPC-UA-Manager-<version>-win64.zip` in una cartella scrivibile e avvia `appOpcUaManager.exe`; tutti i dati restano accanto all’eseguibile (vedi [Configurazione](it-Configuration)).
- **Compilare dai sorgenti** — scarica *Source code (zip)* dalla stessa pagina o clona il repository, quindi compila con CMake o Qt Creator, oppure crea un programma di installazione con `packaging/release.ps1`. I prerequisiti sono elencati nel README del progetto.

### Avvisi di Windows per download non firmati

OpcUaManager è un giovane progetto open source ed è attualmente distribuito senza un certificato digitale di firma del codice. Microsoft Edge, Microsoft Defender SmartScreen o Windows possono quindi segnalare un autore sconosciuto o un file non riconosciuto durante il download o l’esecuzione del programma di installazione. È previsto per le release attuali e di per sé non indica che il programma di installazione contenga software dannoso.

Se Windows blocca il download o l’avvio del programma di installazione, usa le opzioni che Windows offre per le applicazioni non riconosciute (etichette dell’interfaccia inglese tra parentesi):

- Edge blocca il download: nell’elenco dei download apri il menu *…* del file, mantieni il file (*Keep*), quindi *Show more > Keep anyway*.
- *PC protetto da Windows*: *Ulteriori informazioni* (*More info*), quindi *Esegui comunque* (*Run anyway*).
- ZIP portable: prima dell’estrazione apri le *Proprietà* del file ZIP e seleziona *Annulla blocco* (*Unblock*).

Con Smart App Control attivo (Windows 11) le applicazioni non firmate possono essere bloccate senza l’opzione *Esegui comunque*. Scarica le release solo dalla pagina GitHub Releases del progetto. GitHub mostra un digest SHA-256 accanto a ogni file; confrontalo con l’output di `Get-FileHash <file> -Algorithm SHA256`.

La firma del codice potrà essere aggiunta in futuro, man mano che il progetto cresce e si diffonde.

## Avviare l’applicazione

Avvia l’applicazione installata (o l’eseguibile della versione portable). All’avvio il programma apre l’*avviatore*, dal quale è possibile:

- creare un nuovo progetto client o aprirne uno recente;
- aprire un progetto client esistente (`.uaproj`) dal disco;
- aprire *Server Studio* per progettare o eseguire un server OPC UA locale.

Un *progetto* è facoltativo per un’occhiata rapida: puoi connetterti a un server senza salvare un progetto. Un progetto diventa utile quando vuoi conservare una connessione e un insieme di nodi monitorati per la volta successiva. Vedi [Configurazione](it-Configuration) per sapere cosa memorizza un progetto e dove.

## La tua prima connessione client

1. Dall’avviatore, crea o apri un progetto client (oppure continua senza).
2. Nel modulo di connessione, inserisci l’URL di discovery del server, ad esempio `opc.tcp://127.0.0.1:4840`.
3. Scegli la politica di sicurezza e l’identità (anonima, oppure nome utente/password) attese dal server, quindi connettiti.
4. Quando la connessione riesce, lo spazio degli indirizzi del server compare nell’albero di navigazione. Prosegui con [Client OPC UA](it-OPC-UA-Client).

## Il tuo primo server locale

1. Dall’avviatore, apri *Server Studio*.
2. Crea un progetto server (`.uaserver`) e aggiungi uno spazio dei nomi, oggetti e variabili allo spazio degli indirizzi.
3. Avvia il server; lo studio lancia il runtime headless come processo separato e ne segnala l’endpoint.
4. Usa *Open in Client* per connettere il client integrato al server in esecuzione. Prosegui con [Server OPC UA](it-OPC-UA-Server) e [Utilizzo di un server](it-Working-with-a-Server).

## Scegliere la lingua dell’interfaccia

L’applicazione include interfacce in inglese, tedesco, francese, italiano, russo e ucraino. La lingua può essere cambiata durante l’esecuzione e viene ricordata tra le sessioni (vedi [Configurazione](it-Configuration)). Questa documentazione è disponibile nelle stesse lingue; il riferimento dell’API è in inglese.

## Scegliere il tema colori

Accanto alla lingua, la pagina iniziale offre il tema colori: *Sistema* segue la modalità chiara o scura di Windows, *Chiaro* e *Scuro* fissano il tema. L’area di lavoro si apre con lo stesso tema e la scelta viene ricordata tra le sessioni, insieme alla dimensione della finestra e al layout dei pannelli (vedi [Configurazione](it-Configuration)).

## Aprire questa documentazione

Questa guida è fornita con l’applicazione e si apre da *Info > Documentazione*. Viene mostrata in una finestra di documentazione offline che non richiede alcuna connessione a Internet e segue il tema dell’applicazione; i controlli di navigazione consentono di tornare indietro, andare avanti, ricaricare e tornare alla pagina iniziale della guida. La stessa finestra ospita anche il OpcUaManager API Reference.
