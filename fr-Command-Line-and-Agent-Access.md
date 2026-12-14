[English](Command-Line-and-Agent-Access) · [Deutsch](de-Command-Line-and-Agent-Access) · **Français** · [Italiano](it-Command-Line-and-Agent-Access) · [Русский](ru-Command-Line-and-Agent-Access) · [Українська](uk-Command-Line-and-Agent-Access)

# Ligne de commande et accès des agents

`opcuamanager-cli.exe` est le client console d’OPC UA Manager. Il répond aux questions sur un serveur OPC UA, ou sur un fichier d’instantané, sans interface graphique : depuis un script, depuis une chaîne de compilation, ou pour un assistant IA via le Model Context Protocol (MCP). Il n’écrit jamais de valeurs sur un serveur et n’y appelle jamais de méthodes.

## Emplacement de l’installation

Le client en ligne de commande est installé à côté de l’application :

- **Installé** — `C:\Program Files\OPC UA Manager\opcuamanager-cli.exe` (ou le dossier choisi lors de l’installation).
- **Portable** — `opcuamanager-cli.exe` dans le dossier extrait, à côté de `portable.ini`.

Il utilise les mêmes emplacements de données que l’application (voir [Configuration](fr-Configuration)) :

| Fichier | Installé | Portable |
| --- | --- | --- |
| Profils de serveurs (`servers.json`) | `%LOCALAPPDATA%\OpcUaManager\OpcUaManager\servers.json` | `<folder>\config\servers.json` |
| Journal MCP (`mcp-<date>.log`) | `%LOCALAPPDATA%\OpcUaManager\OpcUaManager\log` | `<folder>\logs` |
| Instantanés exportés | `%LOCALAPPDATA%\OpcUaManager\OpcUaManager\exports` | `<folder>\data\exports` |

Les chemins de la version installée contiennent des espaces : mettez-les entre guillemets sur la ligne de commande.

## Commandes

Chaque commande affiche un objet JSON sur la sortie standard et écrit ses lignes de journal sur la sortie d’erreur. `opcuamanager-cli <command> --help` liste les options d’une commande.

| Commande | Rôle |
| --- | --- |
| `endpoints` | Lister les points de terminaison d’un serveur. |
| `snapshot` | Écrire un instantané de l’espace d’adressage (`*.uasnapshot.json`) d’un serveur. |
| `diff` | Comparer deux fichiers d’instantané par URI d’espace de noms et identifiant, y compris leurs dictionnaires de types lorsque les deux fichiers en contiennent. |
| `twin` | Écrire un projet de jumeau statique (`*.uaserver`) qui sert un instantané (voir [Serveur OPC UA](fr-OPC-UA-Server)). |
| `discover` | Rechercher des serveurs OPC UA dans le réseau local ou une plage donnée. |
| `find` | Rechercher des nœuds par motif de nom ou de chemin (`*` et `?`). |
| `describe` | Décrire un nœud : attributs, membres et propriétés. |
| `describe-type` | Décrire un DataType : champs avec leurs dimensions de tableau, disposition et instances. |
| `read` | Lire les valeurs actuelles ; les structures sont décodées. |
| `export` | Écrire un instantané d’une sous-arborescence d’un serveur en direct. |
| `mcp` | Lancer le serveur MCP en lecture seule sur l’entrée et la sortie standard. |
| `host` | Piloter l'hôte du serveur à démarrage automatique : status, deploy, start, stop, restart, clear-warning et autostart. |

`find`, `describe`, `describe-type`, `read` et `export` reçoivent le serveur de l’une de trois façons : `--endpoint <url>`, `--server <name>` (un profil de `servers.json`, voir plus bas) ou `--snapshot <file>` (une réponse hors ligne à partir d’un fichier d’instantané). Les nœuds sont donnés sous forme de NodeId (`ns=4;s=...`), sous la forme avec URI d’espace de noms (`nsu=<uri>;s=...`) ou comme `/path` sous la racine du profil.

Pour une connexion par nom d’utilisateur, passez `--user <name>` avec `--password-stdin` et saisissez le mot de passe, ou redirigez-le, comme première ligne de l’entrée standard. Le mot de passe n’est jamais accepté comme option ; il n’apparaît donc ni dans la liste des processus ni dans l’historique du shell.

Les exemples sont pour PowerShell : le chemin du programme est placé dans la variable `$cli` et lancé avec l’opérateur d’appel `&`.

```
$cli = "C:\Program Files\OPC UA Manager\opcuamanager-cli.exe"
& $cli find --endpoint opc.tcp://192.0.2.10:4840 --pattern "*Speed*"
& $cli read --server plant-plc --node /Line1/stMotor
& $cli snapshot --endpoint opc.tcp://192.0.2.10:4840 --output plant.uasnapshot.json --values
```

### Codes de sortie

| Code | Signification |
| --- | --- |
| 0 | Terminé ; pour `diff` : aucune différence. |
| 1 | Un instantané a été écrit mais il est incomplet, ou une réponse est incomplète (par exemple, `find` s’est arrêté à son budget de nœuds) ; pour `diff` : des différences ont été trouvées. |
| 2 | L’opération a échoué ou les arguments étaient invalides. La raison figure dans le résultat JSON et sur la sortie d’erreur. |
| 3 | Annulé par Ctrl+C ; rien n’a été écrit. |

## Hôte du serveur à démarrage automatique

`host` pilote l'hôte du serveur à démarrage automatique de l'utilisateur Windows actuel (voir [Utiliser un serveur](fr-Working-with-a-Server)). Contrairement aux autres commandes, il n'interroge aucun serveur OPC UA et fonctionne de la même façon en mode installé et en mode portable. Chaque commande affiche un objet JSON.

| Commande | Rôle |
| --- | --- |
| `host status` | L'état de l'hôte. Si aucun hôte ne fonctionne, il indique `"hostState": "notRunning"` ainsi que le projet du slot, l'avertissement enregistré et l'enregistrement du démarrage automatique, lus sur disque et dans le registre. |
| `host deploy <fichier.uaserver> [--start] [--timeout <s>]` | Valider un projet et le déployer. Un hôte en cours d'exécution passe au projet et la commande attend que le projet soit prêt, ait échoué ou soit revenu au précédent ; `--timeout` limite l'attente en secondes. Sans hôte en cours d'exécution, le projet est enregistré dans le slot de cette copie et démarre au prochain démarrage de l'hôte ; `--start` démarre aussi l'hôte. |
| `host start` | Démarrer l'hôte de façon détachée et attendre jusqu'à 5 secondes qu'il réponde. S'il fonctionne déjà, rien ne se passe et la commande réussit. |
| `host stop` | Arrêter le runtime et l'hôte, et attendre jusqu'à 8 secondes. Un hôte qui ne fonctionne pas est considéré comme arrêté. L'arrêt n'est pas mémorisé : un démarrage automatique activé relance l'hôte à la prochaine ouverture de session. |
| `host restart` | Redémarrer le runtime du projet déployé. Échoue si aucun hôte ne fonctionne. |
| `host clear-warning` | Supprimer l'avertissement de déploiement enregistré. Fonctionne aussi sans hôte en cours d'exécution. |
| `host autostart on\|off` | Enregistrer ou supprimer le démarrage automatique à l'ouverture de session pour le `OpcUaServerHost.exe` situé à côté de ce programme. L'hôte n'est ni démarré ni arrêté. |

```
$cli = "C:\Program Files\OPC UA Manager\opcuamanager-cli.exe"
& $cli host deploy D:\Projects\Line3_Twin.uaserver --start
& $cli host status
& $cli host autostart on
```

Si l'hôte d'une autre copie (par exemple la copie installée, alors que vous utilisez la copie portable) fonctionne déjà, `deploy` place le projet dans le slot de cet hôte et ajoute une `note` qui nomme l'exécutable de l'hôte.

### Résultats et codes de sortie de l'hôte

Chaque résultat contient `apiVersion`, `command` (`host`), `outcome` (`Ok` ou `Error`). Un résultat réussi contient aussi `action` ; un résultat en échec contient `error` à la place. Un déploiement revenu en arrière contient `action`, `status`, `fellBack` et `error`. L'état de l'hôte se trouve dans le membre `status`. Un déploiement sans hôte en cours d'exécution ajoute `"deployed": "slot"` et `slotDir`.

Le code de sortie est 0 en cas de réussite et 2 lorsque la commande échoue ou que ses arguments sont invalides. Un déploiement revenu au projet précédent se termine aussi avec 2 : son résultat contient `"fellBack": true`, l'`error` et l'état du projet en cours d'exécution. Un hôte en cours d'exécution d'une autre version du programme est refusé avec une erreur qui demande de l'arrêter.

| Membre de `status` | Signification |
| --- | --- |
| `hostState` | `NoProject`, `Starting`, `Running`, `Backoff`, `Failed`, `Stopping`, `Stopped`, ou `notRunning` lorsqu'aucun hôte ne répond. |
| `hostPid`, `hostExe`, `hostVersion`, `startedBy` | Identifiant de processus, exécutable et version de l'hôte, et mode de démarrage (`autostart` ou `manual`). |
| `project` | `name`, `sourcePath`, `deployedAt`, `port` et `isTwin` du projet déployé, ou `null`. |
| `endpoints` | L'URL locale du runtime et l'URL avec le nom de l'ordinateur pour les clients distants, tant que l'état est `Running`. |
| `sessions`, `channels`, `uptimeMs` | Chiffres en direct du serveur ; `uptimeMs` est en millisecondes. |
| `restartCount`, `nextRestartAt`, `lastError` | Compteur de redémarrages, heure de la prochaine tentative à l'état `Backoff` et dernier texte d'erreur. |
| `warning` | `failedProject`, `sourcePath`, `error` et `at` d'un déploiement revenu en arrière, ou `null`. |
| `slotDir`, `logDir` | Le dossier du slot de l'hôte et son dossier de journaux. |
| `autostart` | `enabled`, `path` et `matches` ; `matches` vaut false lorsque l'enregistrement pointe vers un fichier manquant ou vers une autre copie. |

## Serveur MCP pour les assistants IA

`opcuamanager-cli mcp` lance un serveur MCP qu’un assistant IA démarre comme processus local et avec lequel il communique par l’entrée et la sortie standard (le transport MCP *stdio*). La sortie standard ne contient que des messages du protocole ; le journal va dans un fichier (`--log <file>`, par défaut `mcp-<date>.log` dans le dossier des journaux). `--config <file>` choisit un autre fichier de profils.

L’assistant atteint les serveurs listés dans le fichier de profils et ceux qu’il a trouvés à votre demande, uniquement en lecture. Il dispose de ces outils :

| Outil | Rôle |
| --- | --- |
| `servers` | Les serveurs configurés et les sources ouvertes. |
| `discover` | Rechercher des serveurs OPC UA dans le réseau. |
| `connect`, `disconnect` | Ouvrir ou fermer une session vers un serveur configuré ou trouvé. |
| `snapshot_open` | Ouvrir un fichier d’instantané comme source hors ligne. |
| `server_info` | Espaces de noms, informations de build, limites d’opération et capacités. |
| `browse` | Enfants d’un nœud, dans l’ordre de parcours. |
| `find`, `index` | Rechercher des nœuds ; indexer une sous-arborescence pour que les recherches suivantes répondent depuis la mémoire. |
| `describe_node`, `describe_type` | Décrire un nœud ou un DataType. |
| `read` | Valeurs actuelles avec statut et horodatages ; structures décodées. |
| `export` | Enregistrer une sous-arborescence d’un serveur en direct comme fichier d’instantané. |

Les réponses de `find` et `index` contiennent un objet `coverage`. Lorsqu’il indique `"complete": false`, la recherche s’est arrêtée à une limite de nœuds, et son `hint` indique à l’assistant quel appel `index` la complète. Le parcours d’un grand espace d’adressage d’automate prend des minutes ; accordez donc à l’assistant un délai d’outil généreux (voir les exemples ci-dessous). L’ouverture d’un grand instantané demande, pendant le chargement, environ trois fois et demie la taille du fichier en mémoire.

### Trouver des serveurs

Un serveur n’a pas besoin de figurer d’abord dans un fichier pour être utilisé. Demandez par exemple à l’assistant :

1. **« Trouve les serveurs OPC UA. »** L’assistant appelle `discover`, qui parcourt les réseaux de ce PC sur le port 4840, et affiche une liste numérotée. Pour d’autres adresses, indiquez-les : « cherche dans 192.168.1.0/24 » (au plus 1024 adresses, 16 ports et 4096 combinaisons des deux à la fois).
2. **« Connecte-toi au numéro 2. »** Le serveur n’est autorisé que pour cette session : après un redémarrage de l’assistant, il faut le retrouver.
3. **« Connecte-toi au numéro 2 et retiens-le sous le nom line-3. »** Une fois la connexion établie, le serveur est aussi ajouté à `servers.json`. Ensuite, « connecte-toi à line-3 » suffit.

`discover` cherche seulement des serveurs ; il n’ouvre aucune session. Ne parcourez que des réseaux où vous en avez le droit : un réseau d’installation surveillé peut signaler la recherche comme un balayage de ports.

Un serveur sans connexion anonyme exige un nom d’utilisateur et un mot de passe. Placez le mot de passe dans une variable d’environnement dont le nom commence par `OPCUA_` et démarrez l’assistant depuis la même console :

```
$env:OPCUA_LINE3_PASSWORD = Read-Host "Mot de passe"
```

Demandez ensuite : « connecte-toi au numéro 2 avec l’utilisateur operator, le mot de passe est dans OPCUA_LINE3_PASSWORD, et retiens-le sous le nom line-3. » Ne donnez jamais le mot de passe lui-même à l’assistant.

La même recherche en ligne de commande :

```
& "C:\Program Files\OPC UA Manager\opcuamanager-cli.exe" discover --range 192.168.1.0/24
```

### Profils de serveurs

`servers.json` énumère les serveurs que l’assistant peut toujours utiliser. Sans ce fichier, aucun serveur n’est configuré : il reste possible d’en trouver et d’ouvrir des fichiers d’instantané.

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

| Champ | Signification |
| --- | --- |
| `name` | Nom unique utilisé par l’assistant (obligatoire). |
| `endpoint` | URL de découverte du serveur (obligatoire). |
| `securityMode` | `None` (par défaut), `Sign` ou `SignAndEncrypt`. |
| `securityPolicy` | Suffixe de politique tel que `Basic256Sha256` ; vide accepte toutes. |
| `auth` | `anonymous` (par défaut) ou `username`. |
| `user`, `passwordEnv` | Pour `username` : le nom d’utilisateur et le *nom* de la variable d’environnement qui contient le mot de passe. Le mot de passe lui-même n’est jamais stocké dans le fichier. |
| `role` | `plc` (par défaut), `test-plc` ou `twin` ; indique à l’assistant de quel type de serveur il s’agit. |
| `root` | Nœud où commencent les `/paths` et les recherches ; par défaut le dossier Objects. |
| `limits` | Surcharges : `findBudget` (nœuds qu’une recherche peut parcourir, 20000 par défaut, au plus 200000), `indexNodes` et `exportNodes` (200000 par défaut, au plus 1000000), `connectTimeoutMs`. |
| `writeDirs` | Dossiers où `export` peut écrire en plus du dossier des exports. |

Définissez la variable du mot de passe dans l’environnement de l’assistant avant de le lancer, par exemple dans PowerShell :

```
$env:OPCUA_TEST_PLC_PASSWORD = Read-Host "Test PLC password"
```

### Enregistrer le serveur auprès d’un client MCP

Tout client MCP qui lance des serveurs stdio locaux peut utiliser le client en ligne de commande. Il lui faut le programme et ses arguments :

```
command: C:\Program Files\OPC UA Manager\opcuamanager-cli.exe
args:    mcp
```

Pour un fichier de profils placé ailleurs, ajoutez `--config` et le chemin du fichier comme deux arguments supplémentaires. Les exemples ci-dessous montrent trois clients ; les noms d’options peuvent changer d’une version de client à l’autre, consultez donc la documentation du client si une commande est refusée.

**Claude Code** — enregistrer le serveur pour tous vos projets :

```
claude mcp add --scope user opcua-manager -- "C:\Program Files\OPC UA Manager\opcuamanager-cli.exe" mcp
```

Claude Code transmet son environnement au serveur. N’enregistrez pas le mot de passe avec `-e` : il serait écrit en clair dans les réglages du client.

**Codex** — ajouter le serveur dans `~/.codex/config.toml` :

```
[mcp_servers.opcua-manager]
command = 'C:\Program Files\OPC UA Manager\opcuamanager-cli.exe'
args = ["mcp"]
env_vars = ["OPCUA_TEST_PLC_PASSWORD"]
tool_timeout_sec = 900
```

Par défaut, Codex interrompt un appel d’outil après 60 secondes, ce qui est trop court pour une recherche sur un grand automate ; `tool_timeout_sec` augmente ce délai. `env_vars` transmet la variable du mot de passe depuis l’environnement ; ne mettez pas le mot de passe dans une table `env`. Les guillemets simples conservent telles quelles les barres obliques inverses du chemin Windows.

**OpenCode** — ajouter le serveur dans `opencode.jsonc` (projet) ou dans la configuration globale :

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

OpenCode transmet son environnement au serveur.

### Sécurité

- Le serveur n’écrit jamais de valeurs et n’appelle jamais de méthodes, quoi que demande l’assistant.
- Seuls sont accessibles les serveurs du fichier de profils et ceux que `discover` a trouvés dans la même session ; toute autre adresse est refusée.
- L’assistant a pour consigne de ne chercher, se connecter et retenir un serveur qu’à votre demande. Pour confirmer chaque étape, conservez la demande d’approbation du client pour `discover` et `connect`.
- Retenir un serveur ne fait qu’ajouter une entrée à `servers.json` ; les entrées existantes ne sont jamais modifiées.
- Les mots de passe ne proviennent que de variables d’environnement ; ils n’apparaissent jamais dans les résultats des outils, sur la sortie standard ni dans le journal.
- `export` n’écrit que dans le dossier des exports ou dans un dossier `writeDirs`.
- Ce que l’assistant lit (noms, valeurs, structure) est envoyé au modèle d’IA qu’il utilise. Ne connectez que des serveurs dont vous pouvez partager les données avec ce service.

### Dépannage

- **Le client signale que le serveur n’a pas démarré.** Exécutez `& "C:\Program Files\OPC UA Manager\opcuamanager-cli.exe" mcp` dans une console : un fichier de profils défectueux est signalé sur la sortie d’erreur, et le programme se termine avec le code 2.
- **Une recherche se termine sans toutes les correspondances.** Lisez le `hint` de `coverage` ; augmentez `findBudget` ou laissez l’assistant appeler `index`.
- **La mise à jour ne peut pas remplacer le programme.** Un assistant en cours d’exécution garde `opcuamanager-cli.exe` ouvert. Fermez l’assistant avant de mettre à jour OPC UA Manager.
- **Détails.** Le journal MCP liste chaque appel d’outil avec sa durée, sans mots de passe.
