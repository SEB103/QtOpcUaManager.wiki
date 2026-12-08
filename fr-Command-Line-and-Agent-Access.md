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
| `diff` | Comparer deux fichiers d’instantané par URI d’espace de noms et identifiant. |
| `twin` | Écrire un projet de jumeau statique (`*.uaserver`) qui sert un instantané. |
| `find` | Rechercher des nœuds par motif de nom ou de chemin (`*` et `?`). |
| `describe` | Décrire un nœud : attributs, membres et propriétés. |
| `describe-type` | Décrire un DataType : champs, disposition et instances. |
| `read` | Lire les valeurs actuelles ; les structures sont décodées. |
| `export` | Écrire un instantané d’une sous-arborescence d’un serveur en direct. |
| `mcp` | Lancer le serveur MCP en lecture seule sur l’entrée et la sortie standard. |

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

## Serveur MCP pour les assistants IA

`opcuamanager-cli mcp` lance un serveur MCP qu’un assistant IA démarre comme processus local et avec lequel il communique par l’entrée et la sortie standard (le transport MCP *stdio*). La sortie standard ne contient que des messages du protocole ; le journal va dans un fichier (`--log <file>`, par défaut `mcp-<date>.log` dans le dossier des journaux). `--config <file>` choisit un autre fichier de profils.

L’assistant n’atteint que les serveurs listés dans le fichier de profils, et uniquement en lecture. Il dispose de ces outils :

| Outil | Rôle |
| --- | --- |
| `servers` | Les serveurs configurés et les sources ouvertes. |
| `connect`, `disconnect` | Ouvrir ou fermer une session vers un serveur configuré. |
| `snapshot_open` | Ouvrir un fichier d’instantané comme source hors ligne. |
| `server_info` | Espaces de noms, informations de build, limites d’opération et capacités. |
| `browse` | Enfants d’un nœud, dans l’ordre de parcours. |
| `find`, `index` | Rechercher des nœuds ; indexer une sous-arborescence pour que les recherches suivantes répondent depuis la mémoire. |
| `describe_node`, `describe_type` | Décrire un nœud ou un DataType. |
| `read` | Valeurs actuelles avec statut et horodatages ; structures décodées. |
| `export` | Enregistrer une sous-arborescence d’un serveur en direct comme fichier d’instantané. |

Les réponses de `find` et `index` contiennent un objet `coverage`. Lorsqu’il indique `"complete": false`, la recherche s’est arrêtée à une limite de nœuds, et son `hint` indique à l’assistant quel appel `index` la complète. Le parcours d’un grand espace d’adressage d’automate prend des minutes ; accordez donc à l’assistant un délai d’outil généreux (voir les exemples ci-dessous). L’ouverture d’un grand instantané demande, pendant le chargement, environ trois fois et demie la taille du fichier en mémoire.

### Profils de serveurs

`servers.json` liste les serveurs que l’assistant peut utiliser. Un fichier absent signifie aucun serveur ; les fichiers d’instantané peuvent toujours être ouverts.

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
- Seuls les serveurs du fichier de profils sont accessibles ; l’assistant ne peut pas ajouter de points de terminaison.
- Les mots de passe ne proviennent que de variables d’environnement ; ils n’apparaissent jamais dans les résultats des outils, sur la sortie standard ni dans le journal.
- `export` n’écrit que dans le dossier des exports ou dans un dossier `writeDirs`.
- Ce que l’assistant lit (noms, valeurs, structure) est envoyé au modèle d’IA qu’il utilise. Ne connectez que des serveurs dont vous pouvez partager les données avec ce service.

### Dépannage

- **Le client signale que le serveur n’a pas démarré.** Exécutez `& "C:\Program Files\OPC UA Manager\opcuamanager-cli.exe" mcp` dans une console : un fichier de profils défectueux est signalé sur la sortie d’erreur, et le programme se termine avec le code 2.
- **Une recherche se termine sans toutes les correspondances.** Lisez le `hint` de `coverage` ; augmentez `findBudget` ou laissez l’assistant appeler `index`.
- **La mise à jour ne peut pas remplacer le programme.** Un assistant en cours d’exécution garde `opcuamanager-cli.exe` ouvert. Fermez l’assistant avant de mettre à jour OPC UA Manager.
- **Détails.** Le journal MCP liste chaque appel d’outil avec sa durée, sans mots de passe.
