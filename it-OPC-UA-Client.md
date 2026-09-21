[English](OPC-UA-Client) · [Deutsch](de-OPC-UA-Client) · [Français](fr-OPC-UA-Client) · **Italiano** · [Русский](ru-OPC-UA-Client) · [Українська](uk-OPC-UA-Client)

# Client OPC UA

La parte client dell’applicazione si connette a un server OPC UA, ne esplora lo spazio degli indirizzi e legge, scrive, sottoscrive e traccia valori di variabili. Internamente l’interfaccia dialoga con la facciata `OpcUaManager`, che delega il lavoro di rete al `OpcUaService` in esecuzione su un thread di lavoro (vedi [Architettura](it-Architecture)).

## Connettersi a un server

Una connessione è descritta da:

- un **URL di discovery/endpoint**, ad esempio `opc.tcp://127.0.0.1:4840`;
- una **politica di sicurezza** (ad esempio *None* o *Basic256Sha256* con firma e cifratura);
- un’**identità**: anonima, oppure un nome utente e una password.

Inseriscili nel modulo di connessione e connettiti. Il client esegue la discovery e la selezione dell’endpoint, quindi apre una sessione. La sicurezza basata su certificati usa l’archivio PKI dell’applicazione (vedi [Configurazione](it-Configuration)). Durante e dopo la connessione, lo stato è mostrato nell’area di stato e registrato nel pannello log.

## Esplorare lo spazio degli indirizzi

Una volta connesso, lo spazio degli indirizzi del server è mostrato come un albero di *nodi*, recuperati in modo lazy man mano che espandi i rami (tramite `OpcUaModel`). La selezione di un nodo ne mostra gli *attributi* — id del nodo, classe del nodo, tipo di dati, livello di accesso, valore e così via (`AttributesModel`).

I nodi variabile i cui valori sono strutturati (ad esempio strutture CODESYS che non pubblicano una definizione di tipo completa) vengono decodificati esplorando il loro sottoalbero di istanza, così da vedere i singoli campi anziché un blocco opaco.

## Leggere, scrivere e sottoscrivere

- **Lettura** — richiedere il valore corrente di un nodo variabile.
- **Scrittura** — inviare un nuovo valore a una variabile scrivibile (in base al suo livello di accesso).
- **Sottoscrizione** — registrare l’interesse per una variabile affinché il server invii le modifiche di valore. Le variabili sottoscritte compaiono nella vista *Data Access* (`DataAccessModel`), che mostra valore in tempo reale, stato e timestamp e può essere ordinata e filtrata (`DataViewFilterModel`).

Le variabili monitorate possono essere conservate per essere ripristinate alla connessione successiva (vedi [Configurazione](it-Configuration)).

## Tendenze

Le variabili selezionate possono essere tracciate nel tempo nel pannello delle tendenze. La tendenza mantiene una cronologia limitata di campioni e calcola la geometria del grafico (`TrendModel`); può essere sospesa e ripresa.

## Registrazione (log)

L’attività del client — stato della connessione, errori e operazioni rilevanti — viene scritta nel pannello log e nel file di log dell’applicazione. La cartella del file di log può essere aperta dall’interfaccia, punto di partenza per la [Risoluzione dei problemi](it-Troubleshooting).
