[English](Working-with-a-Server) · [Deutsch](de-Working-with-a-Server) · [Français](fr-Working-with-a-Server) · **Italiano** · [Русский](ru-Working-with-a-Server) · [Українська](uk-Working-with-a-Server)

# Utilizzo di un server

Questo capitolo descrive gli scenari end-to-end più comuni che combinano le parti client e server dell’applicazione.

## Progettare, eseguire e testare un server localmente

1. In Server Studio, progetta uno spazio degli indirizzi e imposta un endpoint e la sicurezza (vedi [Server OPC UA](it-OPC-UA-Server)).
2. Avvia il server. Il processo runtime si avvia e segnala il proprio endpoint.
3. Usa *Open in Client* per connettere il client integrato al server in esecuzione; il client si connette all’endpoint locale in modo anonimo.
4. Esplora il server, leggi e scrivi variabili e sottoscrivi valori (vedi [Client OPC UA](it-OPC-UA-Client)).

Poiché il server viene eseguito in un proprio processo, puoi arrestarlo, riavviarlo o terminarlo mentre il client resta aperto — un modo realistico per testare il comportamento di riconnessione del client.

## Testare sicurezza e identità

Configura il server con firma e cifratura e con utenti tramite nome utente/password, quindi connetti il client usando la politica di sicurezza e l’identità corrispondenti. Questo mette alla prova lo scambio di certificati (usando l’archivio PKI di ciascun lato) e il controllo degli accessi end-to-end.

## Simulare dati in tempo reale

Assegna simulazioni alle variabili (contatore, sinusoide, rampa e così via) affinché il server emetta valori variabili. Sottoscrivi queste variabili nel client e osserva la vista *Data Access* e il pannello delle tendenze aggiornarsi da vere notifiche di modifica dei dati.

## Clonare un server esistente

Connetti il client a un server di terze parti, esplora la parte dello spazio degli indirizzi che ti interessa e clonala in un nuovo progetto server. Ottieni così una riproduzione `.uaserver` modificabile che puoi eseguire localmente, proteggere e simulare.

Le variabili mantengono il tipo di dati del server di origine. Gli alias di tipo di un produttore, come i tipi IEC CODESYS STRING o UINT, vengono ricondotti al loro tipo base OPC UA (String, UInt16, ...) tramite la gerarchia dei tipi del server. I valori data/ora e i tipi non risolvibili vengono creati come variabili String; il messaggio di stato dopo la clonazione indica quante variabili usano un tale tipo sostitutivo.

Le strutture mantengono il loro tipo di struttura. Il suo nome è quello del nodo DataType sul server (per CODESYS, ad esempio `ST_HMI_Button`); un membro stringa chiamato `structType` viene usato solo quando il server non nomina il tipo. La variabile di struttura non ha un valore proprio: i suoi membri, e gli elementi di un array di strutture, sono i suoi nodi figli, esattamente come li pubblica CODESYS. Gli array mantengono tipo di elemento, rango e dimensioni, così un array di strutture, un array di un tipo semplice e un array multidimensionale (ad esempio `Int32[2,3]`) vengono riprodotti come tali. L’albero del server mostra questi tipi, ad esempio `ST_HMI_Button[13]`. CODESYS non fornisce un tipo per una struttura che contiene un’istanza di blocco funzionale; tale struttura viene clonata con il tipo generico `Structure`, i suoi membri sono completi e l’editor delle proprietà indica che il server non ha fornito il tipo.

La clonazione si svolge con una finestra di avanzamento; *Annulla* la interrompe e lascia invariato il progetto server attuale. L’esplorazione è limitata dal limite di nodi scelto nella finestra di clonazione (50 000, 200 000 o 1 000 000 nodi; 200 000 per impostazione predefinita), una profondità di 64 livelli e 30 secondi senza risposta del server; non c’è un limite di tempo complessivo. Quando un limite termina la clonazione, o alcuni nodi non possono essere letti o esplorati, una finestra di dialogo e il messaggio di stato lo indicano e il clone è incompleto.

La finestra di clonazione limita anche gli elementi clonati per array: i primi 10 (predefinito), i primi 100 o tutti. Gli array grandi, come una tabella di ricette di 1000 strutture, contengono la maggior parte dei nodi di un PLC, e un PLC risponde alle richieste una alla volta, quindi clonarli tutti può richiedere molto tempo. Il rapporto di clonazione indica quanti array sono stati limitati e quanti elementi non sono stati clonati.

Con tutti gli elementi, un array di strutture i cui elementi seguono lo schema di NodeId `<array>[indice]` viene clonato dal suo primo elemento: solo quell’elemento viene esplorato, i membri degli altri vengono derivati da esso e ne riprendono tipi di dati e forme degli array; ciascuno è confermato leggendo il suo valore dal server, così i valori sono quelli del server. Un elemento diverso dal primo viene esplorato a parte. Le richieste di lettura sono dimensionate in base al limite MaxNodesPerRead del server.

## Scambiare spazi degli indirizzi

Usa l’import/export NodeSet2 per spostare uno spazio degli indirizzi tra questo strumento e altri strumenti OPC UA, o per conservare una copia con versione di un modello progettato.

## Emulare gli handshake richiesta/risposta di un PLC

Aggiungi regole di comportamento a un server progettato in modo che una scrittura del client attivi una risposta lato server — per esempio `PageRequest` → `PageResponse` (vedi [Server OPC UA](it-OPC-UA-Server)). Questo emula gli handshake che un’HMI si aspetta da un PLC, permettendoti di mettere alla prova un’HMI o un client con un comportamento richiesta/risposta realistico che uno spazio degli indirizzi statico non può fornire.

## Server con avvio automatico

Il server di Server Studio funziona solo finché Studio è aperto. Il *server con avvio automatico* mantiene invece in esecuzione in background un progetto server distribuito: un processo host senza finestra, `OpcUaServerHost.exe`, avvia lo stesso `OpcUaServerRuntime.exe` usato da Studio e lo riavvia quando si interrompe. Si usa per un server che deve essere presente senza finestra: un sostituto di PLC su un PC di prova, oppure un gemello statico a cui si collegano altri strumenti.

L'host non è un servizio di Windows. Esiste un host per utente Windows e funziona solo finché quell'utente è connesso; Windows lo termina alla disconnessione o all'arresto. I valori delle variabili non vengono salvati: il server parte quindi ogni volta con i valori iniziali del progetto.

### Distribuire un progetto

1. Aprite il progetto in Server Studio e scegliete *Server con avvio automatico…*.
2. Scegliete *Distribuisci il progetto corrente*. Viene distribuito il progetto aperto in Studio, comprese le modifiche non ancora salvate. Se l'host non è in esecuzione, viene avviato.
3. Osservate nella finestra *Stato*, *Progetto*, *Endpoint*, *Riavvii* e *Ultimo errore*. *Apri nel client* collega il client integrato all'endpoint.

Il progetto viene prima preparato e convalidato in una cartella temporanea. Un progetto che non supera la convalida viene rifiutato e il progetto in esecuzione non viene toccato. Un gemello riceve inoltre una copia del proprio file di snapshot, così il gemello distribuito non dipende più dal file originale. Il progetto precedente viene conservato come origine di ripiego. La stessa operazione è possibile da uno script con `opcuamanager-cli host deploy` (vedere [Riga di comando e accesso degli agenti](it-Command-Line-and-Agent-Access)).

La finestra mostra lo stato dell'host: *Non in esecuzione*, *Avvio…*, *In esecuzione*, *In attesa del riavvio*, *Non riuscito*, *Arresto…*, *Arrestato* o *Nessun progetto distribuito*. *Avvia*, *Arresta* e *Riavvia* controllano l'host. *Arresta* non viene memorizzato: se *Avvia all'accesso* è attivo, host e progetto ripartono al successivo accesso. Per tenere spento il server, disattivate *Avvia all'accesso*.

Un certificato client considerato attendibile in Studio vale per il server con avvio automatico dopo un riavvio.

### Se una distribuzione non riesce

Se il nuovo progetto termina prima di segnalare di essere pronto, la distribuzione non è riuscita. L'host ripristina allora il progetto precedente, lo avvia e mostra un avviso nella finestra: *La distribuzione di "%1" non è riuscita: %2. Il progetto precedente resta in esecuzione.* In questo caso `opcuamanager-cli host deploy` termina con il codice 2. Se non esiste un progetto precedente, lo stato è *Non riuscito*.

L'avviso viene salvato su disco e sopravvive quindi al riavvio dell'host e del PC. Scompare con *Ignora*, con `opcuamanager-cli host clear-warning` o con la successiva distribuzione riuscita.

### Comportamento di riavvio

Dopo che un progetto è stato pronto una volta, l'host riavvia il runtime quando va in crash o termina con i codici da 2 a 5 (ad esempio perché la porta è occupata). Attende 1, 2, 5, 10, 30 e 60 secondi, poi 60 secondi tra i tentativi successivi; lo stato è *In attesa del riavvio*. L'attesa ricomincia dopo 10 minuti senza interruzioni. Se la porta è occupata dal server di Studio, il server con avvio automatico la prende non appena Studio la libera. Quando il runtime termina con un codice da 6 a 9 (il progetto non può essere caricato, convalidato o costruito), lo stato è *Non riuscito* e l'host non riprova.

### Server Studio e la stessa porta

Una porta può essere usata da un solo server. Se avviate il server di Studio su una porta servita dal server con avvio automatico, Studio mostra *La porta %1 è usata dal server con avvio automatico (progetto %2).* con le scelte *Arresta il server automatico e avvia* e *Annulla*. Una distribuzione mentre il server di Studio usa la stessa porta viene rifiutata finché non lo arrestate.

### Avvio all'accesso

Attivate *Avvia all'accesso* nella finestra oppure eseguite `opcuamanager-cli host autostart on`. Viene scritto il valore `OpcUaManagerServerHost` sotto `HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Run`; contiene il percorso di `OpcUaServerHost.exe` di questa copia, seguito da `--autostart`. Riguarda solo il vostro account Windows e non richiede diritti di amministratore. Attivarlo o disattivarlo non avvia né arresta l'host.

Una copia portabile registra il proprio percorso. Se la registrazione punta a un'altra copia o a un file che non esiste più, la finestra lo segnala e propone *Registra questa copia*.

### Log

Lo slot dell'host contiene i suoi dati:

|  | Installata | Portabile |
| --- | --- | --- |
| Cartella dello slot | `%LOCALAPPDATA%\OpcUaManager\OpcUaManager\server-host` | `<cartella>\data\server-host` |

`current` contiene il progetto distribuito, `previous` quello precedente e `state.json` i metadati e l'avviso salvato. La cartella `logs` contiene `host.log` (eventi dell'host) e `runtime.log` (output del runtime del server). Ogni file è limitato a 1 MiB e vengono conservati tre file ruotati (da `host.log.1` a `host.log.3`, e lo stesso per `runtime.log`). *Apri cartella* nella finestra apre la cartella dei log.

### Firewall per i client remoti

Un client su un altro PC può collegarsi solo se Windows Firewall consente le connessioni in ingresso per `OpcUaServerRuntime.exe`. Se la finestra non trova una regola, indica *I client remoti richiedono una regola del firewall per OpcUaServerRuntime.exe.* *Mostra comando* visualizza un comando PowerShell che potete copiare ed eseguire in una console di amministratore:

```
New-NetFirewallRule -DisplayName "OpcUaManager OPC UA Server" -Direction Inbound -Action Allow -Program "C:\Program Files\OPC UA Manager\OpcUaServerRuntime.exe" -Profile Domain,Private
```

La finestra inserisce il percorso del runtime della vostra copia. Il programma di installazione può creare la stessa regola, `OpcUaManager OPC UA Server`, per i profili Domain e Private: selezionate il componente facoltativo *Windows Firewall rule* (disattivato per impostazione predefinita) durante l'installazione, oppure più tardi nel Maintenance Tool, aggiungendo o rimuovendo componenti. L'aggiunta e la rimozione della regola richiedono i diritti di amministratore. La regola viene rimossa quando deselezionate il componente o disinstallate il programma. Una regola scelta con il programma di installazione della versione 1.7.0 viene mantenuta negli aggiornamenti.

### Aggiornamento e disinstallazione

Per disinstallare, scegliere nel Maintenance Tool la rimozione di tutti i componenti, oppure deselezionare *OPC UA Manager* aggiungendo o rimuovendo componenti. Dopo una conferma lo strumento rimuove completamente il programma, con i suoi componenti e lo stesso Maintenance Tool.

Prima di un aggiornamento o di una disinstallazione, il programma di installazione arresta l'host e il suo runtime, che altrimenti bloccherebbero i propri file. Dopo un aggiornamento l'host non viene riavviato dal programma di installazione; torna al successivo accesso, oppure quando scegliete *Avvia* nella finestra o eseguite `opcuamanager-cli host start`. La finestra mostra allora l'avvio automatico attivo e l'host non in esecuzione.

Il programma di disinstallazione rimuove il valore di accesso dell'account che lo esegue, e solo se il valore punta alla cartella di installazione. Non può raggiungere gli altri account Windows. Se altri utenti hanno attivato *Avvia all'accesso*, chiedete loro di eseguire `opcuamanager-cli host autostart off` prima della disinstallazione; altrimenti nel loro account resta una voce obsoleta. I dati dello slot di ogni utente vengono conservati, come gli altri dati utente.
