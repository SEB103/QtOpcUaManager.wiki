[English](Project-Structure) · [Deutsch](de-Project-Structure) · **Français** · [Italiano](it-Project-Structure) · [Русский](ru-Project-Structure) · [Українська](uk-Project-Structure)

# Structure du projet

Ce chapitre est une carte reliant *« où est implémenté X ? »* à l’arborescence des sources. Ce n’est volontairement pas une liste exhaustive des fichiers ; il pointe vers le répertoire et les quelques fichiers clés de chaque domaine, chacun renvoyant vers la OpcUaManager API Reference.

## Organisation de premier niveau

| Répertoire | Rôle |
| --- | --- |
| `app/` | Exécutable de l’interface : démarrage, enveloppe du moteur QML, services de l’application. |
| `src/` | Bibliothèques C++ réutilisables (cœur client, modèles, persistance, projets, façades). |
| `runtime/` | Exécutable serveur OPC UA open62541 headless. |
| `host/` | Exécutable hôte sans fenêtre du serveur à démarrage automatique. |
| `cli/` | Client en ligne de commande et serveur MCP. |
| `qml/` | Module QML de l’application (écrans/dialogues) et le module réutilisable `qml/Base`. |
| `resources/` | Images/SVG fournis et configuration du style QML. |
| `doc/` | Cette documentation (pages de manuel QDoc, sujets d’API, configuration). |
| `packaging/`, `installer/` | Pipeline de publication, installateur et métadonnées produit. |

## Où se trouve chaque fonctionnalité

| Pour travailler sur… | Voir dans… | Types clés |
| --- | --- | --- |
| Connexion client / découverte / abonnements | `src/core/opcuaservice.*` | `OpcUaService` |
| L’objet client auquel QML parle | `src/qmlapi/opcuamanager.*` | `OpcUaManager` |
| Arbre (navigation) de l’espace d’adressage | `src/models/opcuamodel.*`, `treeitem.*` | `OpcUaModel`, `TreeItem` |
| Attributs / valeurs / tendances des nœuds | `src/models/` | `AttributesModel`, `DataAccessModel`, `TrendModel` |
| Décodage des valeurs structurées (CODESYS) | `src/core/structurednodereader.*` | `StructuredNodeReader` |
| Conception du serveur + contrôle du runtime | `src/qmlapi/serverstudio.*`, `serverruntimecontroller.*` | `ServerStudio`, `ServerRuntimeController` |
| Modèle / fichier / validation / NodeSet2 du projet serveur | `src/serverproject/` | `ServerProject::*` |
| Le serveur headless lui-même | `runtime/` | `ProjectBuilder`, `SimulationEngine`, `SecuritySetup`, `DiagnosticsServer`, `RuleEngine` |
| Serveur à démarrage automatique (hôte, déploiement, supervision) | `host/`, `src/serverhost/`, `src/qmlapi/serverhostcontroller.*` | `ServerHost`, `ServerHostController` |
| Client en ligne de commande / serveur MCP | `cli/` | `SnapshotRunner`, `McpServer`, `AgentTools` |
| Projet client (`.uaproj`) | `src/project/` | `ProjectData`, `ProjectSerializer` |
| Persistance des nœuds surveillés | `src/persistence/nodedatabase.*` | `NodeDatabase` |
| Chemins installé/portable | `src/core/apppaths.*` | `AppPaths` |
| Démarrage de l’app / services | `app/` | `AppCore`, `AppEngine`, `AppInfo`, `LocaleController` |
| Coquille d’interface et écrans | `qml/Main.qml`, `qml/*Screen*.qml` | OpcUaManager QML Types |
| Contrôles d’interface réutilisables | `qml/Base/` | Base QML Types |

## Bibliothèques et leurs frontières

- **OpcUaCore** (`src/core`, `src/models`, `src/persistence`, `src/project`) — la pile client ; lie Qt Core/Network/OpcUa/Sql.
- **ServerProjectCore** (`src/serverproject`) — *Qt Core uniquement*, afin d’être partagé par l’interface et le runtime headless.
- **ServerHostCore** (`src/serverhost`) — *Qt Core et Network uniquement*, afin d’être partagé par l’hôte du serveur à démarrage automatique, l’interface et le client en ligne de commande.
- **OpcUaQmlApi** (`src/qmlapi`) — les façades QML ; dépend des trois bibliothèques ci-dessus.

Pour le raisonnement derrière ces frontières, threads et processus, voir [Architecture](fr-Architecture).
