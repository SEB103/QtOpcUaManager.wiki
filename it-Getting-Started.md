[English](Getting-Started) · [Deutsch](de-Getting-Started) · [Français](fr-Getting-Started) · **Italiano** · [Русский](ru-Getting-Started) · [Українська](uk-Getting-Started)

# Per iniziare

Questo capitolo illustra l’avvio dell’applicazione fino al punto in cui è possibile esplorare un server o progettarne uno.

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

## Aprire questa documentazione

Questa guida è fornita con l’applicazione e si apre da *Info > Documentazione*. Viene mostrata in una finestra di documentazione offline che non richiede alcuna connessione a Internet e segue il tema dell’applicazione; i controlli di navigazione consentono di tornare indietro, andare avanti, ricaricare e tornare alla pagina iniziale della guida. La stessa finestra ospita anche il OpcUaManager API Reference.
