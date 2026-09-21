[English](Introduction-and-Overview) · [Deutsch](de-Introduction-and-Overview) · [Français](fr-Introduction-and-Overview) · **Italiano** · [Русский](ru-Introduction-and-Overview) · [Українська](uk-Introduction-and-Overview)

# Introduzione e panoramica

OpcUaManager è uno strumento desktop Qt 6 per lavorare con server [OPC UA](https://opcfoundation.org). È pensato per la messa in servizio, i test e la diagnostica — ad esempio monitorare le variabili esposte da un PLC (come un runtime CODESYS), verificare che uno spazio degli indirizzi corrisponda alle aspettative o avviare un piccolo server OPC UA per testare un client.

## Cosa fa il programma

L’applicazione ha due parti che condividono un’unica finestra:

- **Client OPC UA.** Connettersi a un server OPC UA, esplorarne lo spazio degli indirizzi, ispezionare gli attributi dei nodi, leggere e scrivere valori di variabili, sottoscrivere aggiornamenti in tempo reale e tracciare le variabili selezionate come tendenze. Vedi [Client OPC UA](it-OPC-UA-Client).
- **Server OPC UA (Server Studio).** Progettare uno spazio degli indirizzi, configurare un endpoint e la sicurezza, eseguire un server OPC UA locale come processo separato e simulare valori di variabili. Vedi [Server OPC UA](it-OPC-UA-Server).

Un *progetto* lega insieme una sessione. Un progetto client (`.uaproj`) memorizza la connessione e i nodi monitorati; un progetto server (`.uaserver`) memorizza lo spazio degli indirizzi progettato e la configurazione del server. Vedi [Per iniziare](it-Getting-Started) e [Configurazione](it-Configuration).

## A chi è rivolto

- **Utenti** — tecnici di messa in servizio e di test che devono vedere e usare un server OPC UA senza scrivere codice.
- **Sviluppatori** — tecnici che estendono il programma stesso; i capitoli [Architettura](it-Architecture) e [Struttura del progetto](it-Project-Structure) e il OpcUaManager API Reference ne spiegano gli aspetti interni.

## Concetti chiave

- **Spazio degli indirizzi, nodi, variabili.** Un server OPC UA espone un albero di *nodi*; i nodi *variabile* portano valori che si possono leggere, scrivere o sottoscrivere.
- **Endpoint e sicurezza.** Un server viene raggiunto tramite un URL di endpoint (`opc.tcp://host:porta`) con una politica di sicurezza e un’identità utente.
- **Sottoscrizioni.** Invece di interrogare, il client si sottoscrive e il server invia le modifiche di valore.
