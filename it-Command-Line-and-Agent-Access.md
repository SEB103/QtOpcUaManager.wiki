[English](Command-Line-and-Agent-Access) · [Deutsch](de-Command-Line-and-Agent-Access) · [Français](fr-Command-Line-and-Agent-Access) · **Italiano** · [Русский](ru-Command-Line-and-Agent-Access) · [Українська](uk-Command-Line-and-Agent-Access)

# Riga di comando e accesso degli agenti

`opcuamanager-cli.exe` è il client da console di OPC UA Manager. Risponde a domande su un server OPC UA, o su un file di snapshot, senza interfaccia grafica: da uno script, da una pipeline di build o per un assistente IA tramite il Model Context Protocol (MCP). Non scrive mai valori su un server e non vi chiama mai metodi.

## Dove viene installato

Il client da riga di comando viene installato accanto all’applicazione:

- **Installato** — `C:\Program Files\OPC UA Manager\opcuamanager-cli.exe` (o la cartella scelta durante l’installazione).
- **Portabile** — `opcuamanager-cli.exe` nella cartella estratta, accanto a `portable.ini`.

Usa le stesse posizioni dei dati dell’applicazione (vedi [Configurazione](it-Configuration)):

| File | Installato | Portabile |
| --- | --- | --- |
| Profili dei server (`servers.json`) | `%LOCALAPPDATA%\OpcUaManager\OpcUaManager\servers.json` | `<folder>\config\servers.json` |
| Log MCP (`mcp-<date>.log`) | `%LOCALAPPDATA%\OpcUaManager\OpcUaManager\log` | `<folder>\logs` |
| Snapshot esportati | `%LOCALAPPDATA%\OpcUaManager\OpcUaManager\exports` | `<folder>\data\exports` |

I percorsi della versione installata contengono spazi: racchiudili tra virgolette sulla riga di comando.

## Comandi

Ogni comando stampa un oggetto JSON sull’output standard e scrive le righe di log sull’errore standard. `opcuamanager-cli <command> --help` elenca le opzioni di un comando.

| Comando | Scopo |
| --- | --- |
| `endpoints` | Elencare gli endpoint di un server. |
| `snapshot` | Scrivere uno snapshot dello spazio degli indirizzi (`*.uasnapshot.json`) di un server. |
| `diff` | Confrontare due file di snapshot per URI del namespace e identificatore, compresi i dizionari dei tipi quando entrambi i file li contengono. |
| `twin` | Scrivere un progetto di gemello statico (`*.uaserver`) che serve uno snapshot (vedi [Server OPC UA](it-OPC-UA-Server)). |
| `discover` | Cercare server OPC UA nella rete locale o in un intervallo indicato. |
| `find` | Cercare nodi per modello di nome o di percorso (`*` e `?`). |
| `describe` | Descrivere un nodo: attributi, membri e proprietà. |
| `describe-type` | Descrivere un DataType: campi con le loro dimensioni di array, layout e istanze. |
| `read` | Leggere i valori attuali; le strutture vengono decodificate. |
| `export` | Scrivere uno snapshot di un sottoalbero di un server in funzione. |
| `mcp` | Avviare il server MCP in sola lettura su input e output standard. |
| `host` | Controllare l'host del server con avvio automatico: status, deploy, start, stop, restart, clear-warning e autostart. |

`find`, `describe`, `describe-type`, `read` ed `export` ricevono il server in uno di tre modi: `--endpoint <url>`, `--server <name>` (un profilo di `servers.json`, vedi sotto) o `--snapshot <file>` (una risposta offline da un file di snapshot). I nodi si indicano come NodeId (`ns=4;s=...`), nella forma con URI del namespace (`nsu=<uri>;s=...`) o come `/path` sotto la radice del profilo.

Per un accesso con nome utente passa `--user <name>` insieme a `--password-stdin` e digita la password, o inviala tramite pipe, come prima riga dell’input standard. La password non è mai accettata come opzione, quindi non compare né nell’elenco dei processi né nella cronologia della shell.

Gli esempi sono per PowerShell: il percorso del programma è nella variabile `$cli` e viene avviato con l’operatore di chiamata `&`.

```
$cli = "C:\Program Files\OPC UA Manager\opcuamanager-cli.exe"
& $cli find --endpoint opc.tcp://192.0.2.10:4840 --pattern "*Speed*"
& $cli read --server plant-plc --node /Line1/stMotor
& $cli snapshot --endpoint opc.tcp://192.0.2.10:4840 --output plant.uasnapshot.json --values
```

### Codici di uscita

| Codice | Significato |
| --- | --- |
| 0 | Completato; per `diff`: nessuna differenza. |
| 1 | È stato scritto uno snapshot, ma è incompleto, oppure una risposta è incompleta (ad esempio, `find` si è fermato al budget di nodi); per `diff`: trovate differenze. |
| 2 | L’operazione è fallita o gli argomenti non erano validi. Il motivo è nel risultato JSON e sull’errore standard. |
| 3 | Annullato con Ctrl+C; non è stato scritto nulla. |

## Host del server con avvio automatico

`host` controlla l'host del server con avvio automatico dell'utente Windows corrente (vedere [Utilizzo di un server](it-Working-with-a-Server)). A differenza degli altri comandi, non interroga alcun server OPC UA e funziona allo stesso modo in modalità installata e portabile. Ogni comando stampa un oggetto JSON.

| Comando | Scopo |
| --- | --- |
| `host status` | Lo stato dell'host. Se nessun host è in esecuzione, riporta `"hostState": "notRunning"` insieme al progetto nello slot, all'avviso salvato e alla registrazione dell'avvio automatico, letti da disco e dal registro. |
| `host deploy <file.uaserver> [--start] [--timeout <s>]` | Convalidare un progetto e distribuirlo. Un host in esecuzione passa al progetto e il comando attende finché il progetto è pronto, non è riuscito o è tornato al precedente; `--timeout` limita l'attesa in secondi. Se nessun host è in esecuzione, il progetto viene registrato nello slot di questa copia e parte al successivo avvio dell'host; `--start` avvia anche l'host. |
| `host start` | Avviare l'host in modo distaccato e attendere fino a 5 secondi che risponda. Se è già in esecuzione, non succede nulla e il comando ha successo. |
| `host stop` | Arrestare runtime e host e attendere fino a 8 secondi. Un host non in esecuzione conta come arrestato. L'arresto non viene memorizzato: un avvio automatico attivo riavvia l'host al successivo accesso. |
| `host restart` | Riavviare il runtime del progetto distribuito. Non riesce se nessun host è in esecuzione. |
| `host clear-warning` | Rimuovere l'avviso di distribuzione salvato. Funziona anche senza host in esecuzione. |
| `host autostart on\|off` | Registrare o rimuovere l'avvio automatico all'accesso per `OpcUaServerHost.exe` accanto a questo programma. L'host non viene avviato né arrestato. |

```
$cli = "C:\Program Files\OPC UA Manager\opcuamanager-cli.exe"
& $cli host deploy D:\Projects\Line3_Twin.uaserver --start
& $cli host status
& $cli host autostart on
```

Se è già in esecuzione l'host di un'altra copia (ad esempio quella installata, mentre usate quella portabile), `deploy` colloca il progetto nello slot di quell'host e aggiunge una `note` che indica l'eseguibile dell'host.

### Risultati e codici di uscita dell'host

Ogni risultato contiene `apiVersion`, `command` (`host`), `outcome` (`Ok` o `Error`). Un risultato riuscito contiene anche `action`; un risultato non riuscito contiene invece `error`. Una distribuzione tornata indietro contiene `action`, `status`, `fellBack` e `error`. Lo stato dell'host si trova nel membro `status`. Una distribuzione senza host in esecuzione aggiunge `"deployed": "slot"` e `slotDir`.

Il codice di uscita è 0 in caso di successo e 2 quando il comando non riesce o i suoi argomenti non sono validi. Anche una distribuzione tornata al progetto precedente termina con 2: il suo risultato contiene `"fellBack": true`, l'`error` e lo stato del progetto in esecuzione. Un host in esecuzione di un'altra versione del programma viene rifiutato con un errore che chiede di arrestarlo.

| Membro di `status` | Significato |
| --- | --- |
| `hostState` | `NoProject`, `Starting`, `Running`, `Backoff`, `Failed`, `Stopping`, `Stopped`, oppure `notRunning` quando nessun host risponde. |
| `hostPid`, `hostExe`, `hostVersion`, `startedBy` | ID di processo, eseguibile e versione dell'host e modo di avvio (`autostart` o `manual`). |
| `project` | `name`, `sourcePath`, `deployedAt`, `port` e `isTwin` del progetto distribuito, oppure `null`. |
| `endpoints` | L'URL locale del runtime e l'URL con il nome del computer per i client remoti, finché lo stato è `Running`. |
| `sessions`, `channels`, `uptimeMs` | Valori in tempo reale del server; `uptimeMs` è in millisecondi. |
| `restartCount`, `nextRestartAt`, `lastError` | Contatore dei riavvii, ora del prossimo tentativo nello stato `Backoff` e ultimo testo di errore. |
| `warning` | `failedProject`, `sourcePath`, `error` e `at` di una distribuzione tornata indietro, oppure `null`. |
| `slotDir`, `logDir` | La cartella dello slot dell'host e la sua cartella dei log. |
| `autostart` | `enabled`, `path` e `matches`; `matches` è false quando la registrazione punta a un file mancante o a un'altra copia. |

## Server MCP per gli assistenti IA

`opcuamanager-cli mcp` esegue un server MCP che un assistente IA avvia come processo locale e con cui comunica tramite input e output standard (il trasporto MCP *stdio*). L’output standard contiene solo messaggi del protocollo; il log va in un file (`--log <file>`, per impostazione predefinita `mcp-<date>.log` nella cartella dei log). `--config <file>` seleziona un altro file di profili.

L’assistente raggiunge i server elencati nel file di profili e quelli che ha trovato su tua richiesta, e solo in lettura. Dispone di questi strumenti:

| Strumento | Scopo |
| --- | --- |
| `servers` | I server configurati e le sorgenti aperte. |
| `discover` | Cercare server OPC UA nella rete. |
| `connect`, `disconnect` | Aprire o chiudere una sessione verso un server configurato o trovato. |
| `snapshot_open` | Aprire un file di snapshot come sorgente offline. |
| `server_info` | Namespace, informazioni di build, limiti operativi e capacità. |
| `browse` | Figli di un nodo, nell’ordine di browse. |
| `find`, `index` | Cercare nodi; indicizzare un sottoalbero perché le ricerche successive rispondano dalla memoria. |
| `describe_node`, `describe_type` | Descrivere un nodo o un DataType. |
| `read` | Valori attuali con stato e timestamp; strutture decodificate. |
| `export` | Salvare un sottoalbero di un server in funzione come file di snapshot. |

Le risposte di `find` e `index` contengono un oggetto `coverage`. Quando indica `"complete": false`, la ricerca si è fermata a un limite di nodi, e il suo `hint` dice all’assistente quale chiamata `index` la completa. Attraversare un grande spazio degli indirizzi di un PLC richiede minuti, quindi dai all’assistente un timeout degli strumenti generoso (vedi gli esempi sotto). L’apertura di uno snapshot grande richiede, durante il caricamento, circa tre volte e mezza la dimensione del file in memoria.

### Trovare i server

Un server non deve per forza trovarsi già in un file per essere usato. Chiedi per esempio all’assistente:

1. **«Trova i server OPC UA.»** L’assistente chiama `discover`, che esplora le reti di questo PC sulla porta 4840, e mostra un elenco numerato. Per altri indirizzi, indicali: «cerca in 192.168.1.0/24» (al massimo 1024 indirizzi, 16 porte e 4096 combinazioni dei due alla volta).
2. **«Connettiti al numero 2.»** Il server è consentito solo per questa sessione: dopo un riavvio dell’assistente va trovato di nuovo.
3. **«Connettiti al numero 2 e ricordalo come line-3.»** Quando la connessione riesce, il server viene aggiunto anche a `servers.json`. Da quel momento basta «connettiti a line-3».

`discover` cerca soltanto i server; non apre alcuna sessione. Esplora solo reti in cui ti è permesso: una rete d’impianto sorvegliata può segnalare la ricerca come una scansione delle porte.

Un server senza accesso anonimo richiede un nome utente e una password. Metti la password in una variabile d’ambiente il cui nome inizia con `OPCUA_` e avvia l’assistente dalla stessa console:

```
$env:OPCUA_LINE3_PASSWORD = Read-Host "Password"
```

Poi chiedi: «connettiti al numero 2 come utente operator, la password è in OPCUA_LINE3_PASSWORD, e ricordalo come line-3.» Non comunicare mai all’assistente la password stessa.

La stessa ricerca dalla riga di comando:

```
& "C:\Program Files\OPC UA Manager\opcuamanager-cli.exe" discover --range 192.168.1.0/24
```

### Profili dei server

`servers.json` elenca i server che l’assistente può sempre usare. Se il file manca, nessun server è configurato: è comunque possibile trovarne e aprire file di snapshot.

```
{
  "servers": [
    {
      "name": "plant-plc",
      "endpoint": "opc.tcp://192.0.2.10:4840",
      "role": "plc",
      "root": "ns=4;s=|var|PLC.Application.GVL"
    },
    {
      "name": "test-plc",
      "endpoint": "opc.tcp://192.0.2.20:4840",
      "role": "test-plc",
      "auth": "username",
      "user": "operator",
      "passwordEnv": "OPCUA_TEST_PLC_PASSWORD",
      "limits": { "findBudget": 50000 }
    }
  ],
  "writeDirs": [ "D:/opcua-exports" ]
}
```

| Campo | Significato |
| --- | --- |
| `name` | Nome univoco usato dall’assistente (obbligatorio). |
| `endpoint` | URL di discovery del server (obbligatorio). |
| `securityMode` | `None` (predefinito), `Sign` o `SignAndEncrypt`. |
| `securityPolicy` | Suffisso della policy come `Basic256Sha256`; vuoto accetta qualsiasi. |
| `auth` | `anonymous` (predefinito) o `username`. |
| `user`, `passwordEnv` | Per `username`: il nome utente e il *nome* della variabile d’ambiente che contiene la password. La password stessa non viene mai salvata nel file. |
| `role` | `plc` (predefinito), `test-plc` o `twin`; dice all’assistente di che tipo di server si tratta. |
| `root` | Nodo da cui partono i `/paths` e le ricerche; per impostazione predefinita la cartella Objects. |
| `limits` | Sostituzioni: `findBudget` (nodi che una ricerca può attraversare, predefinito 20000, al massimo 200000), `indexNodes` ed `exportNodes` (predefinito 200000, al massimo 1000000), `connectTimeoutMs`. |
| `writeDirs` | Cartelle in cui `export` può scrivere oltre alla cartella delle esportazioni. |

Imposta la variabile della password nell’ambiente dell’assistente prima di avviarlo, per esempio in PowerShell:

```
$env:OPCUA_TEST_PLC_PASSWORD = Read-Host "Test PLC password"
```

### Registrare il server in un client MCP

Qualsiasi client MCP che avvia server stdio locali può usare il client da riga di comando. Gli servono il programma e i suoi argomenti:

```
command: C:\Program Files\OPC UA Manager\opcuamanager-cli.exe
args:    mcp
```

Per un file di profili in un’altra posizione, aggiungi `--config` e il percorso del file come due argomenti in più. Gli esempi seguenti mostrano tre client; i nomi delle opzioni possono cambiare tra le versioni del client, quindi consulta la documentazione del client se un comando viene rifiutato.

**Claude Code** — registrare il server per tutti i tuoi progetti:

```
claude mcp add --scope user opcua-manager -- "C:\Program Files\OPC UA Manager\opcuamanager-cli.exe" mcp
```

Claude Code passa il proprio ambiente al server. Non salvare la password con `-e`: verrebbe scritta in chiaro nelle impostazioni del client.

**Codex** — aggiungere il server in `~/.codex/config.toml`:

```
[mcp_servers.opcua-manager]
command = 'C:\Program Files\OPC UA Manager\opcuamanager-cli.exe'
args = ["mcp"]
env_vars = ["OPCUA_TEST_PLC_PASSWORD"]
tool_timeout_sec = 900
```

Per impostazione predefinita Codex interrompe una chiamata di strumento dopo 60 secondi, troppo poco per una ricerca su un PLC grande; `tool_timeout_sec` aumenta il limite. `env_vars` inoltra la variabile della password dall’ambiente; non mettere la password in una tabella `env`. Le virgolette singole mantengono letterali le barre rovesciate del percorso Windows.

**OpenCode** — aggiungere il server in `opencode.jsonc` (progetto) o nella configurazione globale:

```
{
  "mcp": {
    "opcua-manager": {
      "type": "local",
      "command": ["C:/Program Files/OPC UA Manager/opcuamanager-cli.exe", "mcp"]
    }
  }
}
```

OpenCode passa il proprio ambiente al server.

### Sicurezza

- Il server non scrive mai valori e non chiama mai metodi, qualunque cosa chieda l’assistente.
- Sono raggiungibili solo i server del file di profili e quelli trovati da `discover` nella stessa sessione; ogni altro indirizzo viene rifiutato.
- L’assistente ha l’istruzione di cercare, connettersi e ricordare un server solo su tua richiesta. Per confermare ogni passo, mantieni la richiesta di approvazione del client per `discover` e `connect`.
- Ricordare un server aggiunge soltanto una voce a `servers.json`; quelle esistenti non vengono mai modificate.
- Le password provengono solo da variabili d’ambiente; non compaiono mai nei risultati degli strumenti, sull’output standard o nel log.
- `export` scrive solo nella cartella delle esportazioni o in una cartella `writeDirs`.
- Ciò che l’assistente legge (nomi, valori, struttura) viene inviato al modello di IA che usa. Collega solo server i cui dati puoi condividere con quel servizio.

### Risoluzione dei problemi

- **Il client segnala che il server non si è avviato.** Esegui `& "C:\Program Files\OPC UA Manager\opcuamanager-cli.exe" mcp` in una console: un file di profili difettoso viene segnalato sull’errore standard e il programma termina con il codice 2.
- **Una ricerca termina senza tutti i risultati.** Leggi l’`hint` di `coverage`; aumenta `findBudget` o lascia che l’assistente chiami `index`.
- **L’aggiornamento non riesce a sostituire il programma.** Un assistente in esecuzione tiene aperto `opcuamanager-cli.exe`. Chiudi l’assistente prima di aggiornare OPC UA Manager.
- **Dettagli.** Il log MCP elenca ogni chiamata di strumento con la sua durata, senza password.
