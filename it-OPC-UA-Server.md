[English](OPC-UA-Server) · [Deutsch](de-OPC-UA-Server) · [Français](fr-OPC-UA-Server) · **Italiano** · [Русский](ru-OPC-UA-Server) · [Українська](uk-OPC-UA-Server)

# Server OPC UA

Server Studio consente di progettare un server OPC UA, eseguirlo localmente, proteggerlo e simulare valori — senza scrivere codice. Il server progettato viene eseguito come processo *separato* (il runtime headless **OpcUaServerRuntime**, che integra open62541), controllato dall’interfaccia tramite `ServerStudio` e `ServerRuntimeController` (vedi [Architettura](it-Architecture)).

## Progetti server

Un progetto server (`.uaserver`) è un file JSON che contiene tutto ciò di cui il runtime ha bisogno: gli spazi dei nomi personalizzati, i nodi dello spazio degli indirizzi, gli eventuali tipi di dati di enumerazione personalizzati, la configurazione dell’endpoint, le impostazioni di sicurezza e le regole di comportamento (`ServerProject::ProjectData`). I progetti vengono creati, aperti, salvati e chiusi da Server Studio.

## Progettare lo spazio degli indirizzi

Nello studio si costruisce un albero di nodi (`ServerNodeModel`):

- **Oggetti** per organizzare lo spazio degli indirizzi;
- **Variabili** con un tipo di dati e un valore iniziale;
- tipi di dati di **enumerazione** personalizzati, referenziati dalle variabili;
- **spazi dei nomi** personalizzati che possiedono i tuoi nodi.

Uno spazio degli indirizzi può anche essere importato anziché disegnato a mano:

- **Import/export NodeSet2** — scambiare il modello come XML NodeSet2 OPC UA standard (`ServerProject::NodeSet`).
- **Clonare da un server esplorato** — catturare lo spazio degli indirizzi di un server a cui sei connesso nel client in un nuovo progetto server.

Il progetto viene verificato da un validatore prima di essere costruito o avviato (`ServerProject::Validator`).

## Gemello statico

Un gemello statico è un progetto server che serve uno snapshot salvato invece di nodi progettati a mano. Permette di sviluppare e provare il software client con la struttura di un PLC reale senza la macchina, e poi di collegarlo semplicemente al server reale. Il gemello è una copia autonoma; non ha alcuna connessione con il PLC.

1. Salva uno snapshot del server con *Includi i valori* attivo (vedi [Client OPC UA](it-OPC-UA-Client)).
2. In Server Studio scegli *Nuovo gemello…*, poi lo snapshot e il file del progetto gemello. Dalla riga di comando, `opcuamanager-cli twin` fa lo stesso.
3. Avvia il server come per qualsiasi altro progetto.

Il progetto fa riferimento al file di snapshot, quindi lascia quel file al suo posto. Lo spazio degli indirizzi non si modifica nel designer; porta, sicurezza e utenti valgono come per qualsiasi progetto.

Il gemello serve:

- i nodi con NodeId, nomi, tipi di dati, diritti di accesso e valori acquisiti originali. I client possono scrivere le variabili scrivibili nella sorgente; un riavvio ripristina i valori acquisiti.
- le strutture intere, in lettura e in scrittura, anche quando contengono array bidimensionali. Una struttura il cui layout non può essere determinato in modo affidabile dallo snapshot è disponibile solo membro per membro; Studio mostra quanti tipi di struttura sono serviti interi.
- i dizionari dei tipi della sorgente, invariati, così un client che vi legge il layout delle strutture funziona come con il PLC. Gli snapshot salvati prima della versione 1.7.0 non contengono dizionari dei tipi; per averli, salvane uno nuovo.

## Endpoint e sicurezza

La configurazione dell’endpoint imposta la porta e il nome dell’applicazione. La configurazione di sicurezza seleziona la politica di sicurezza e le identità accettate:

- **Nessuna sicurezza** per test locali rapidi;
- **Basic256Sha256** con firma e cifratura, usando un certificato server autofirmato creato nell’archivio PKI proprio del server;
- accesso **anonimo** e/o utenti tramite **nome utente/password**.

Queste impostazioni consentono di mettere alla prova un client con una sicurezza realistica senza un server esterno.

## Eseguire il server

L’avvio del server lancia il processo runtime; lo studio attende che segnali il proprio endpoint e poi lo mostra come in esecuzione. Diagnostiche in tempo reale — numero di sessioni, canali sicuri e tempo di attività — vengono trasmesse in streaming allo studio tramite un canale laterale locale (`DiagnosticsServer`). Puoi arrestare, riavviare o terminare forzatamente il runtime; il controller segnala gli arresti anomali e consente di riconnettersi.

Il server funziona solo finché Studio è aperto. Per mantenere un progetto in esecuzione in background o avviarlo all’accesso, usate *Server con avvio automatico…* (vedi [Utilizzo di un server](it-Working-with-a-Server)).

## Simulare valori

Alle variabili può essere assegnata una simulazione affinché i loro valori cambino nel tempo mentre il server è in esecuzione — contatore, commutazione, casuale, sinusoide o rampa (`SimulationEngine`). Il runtime scrive i valori simulati nel server, così i client connessi ricevono vere notifiche di modifica dei dati, utili per testare tendenze e sottoscrizioni.

## Reagire alle scritture (regole di comportamento)

A una variabile possono essere assegnate *regole di comportamento*: quando un client scrive la variabile, il runtime esegue una o più azioni su altre variabili. Un’azione scrive un valore fisso oppure copia il valore appena scritto, eventualmente dopo un ritardo. Questo riproduce gli handshake richiesta/risposta che un’HMI si aspetta da un PLC — per esempio, scrivere `PageRequest` fa impostare al server `PageResponse` —, cosa che un’istantanea statica dello spazio degli indirizzi non può fare. Le regole sono memorizzate nel progetto e valutate dal runtime tramite callback di scrittura OPC UA (`RuleEngine`).
