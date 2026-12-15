[English](Working-with-a-Server) · [Deutsch](de-Working-with-a-Server) · **Français** · [Italiano](it-Working-with-a-Server) · [Русский](ru-Working-with-a-Server) · [Українська](uk-Working-with-a-Server)

# Utiliser un serveur

Ce chapitre décrit les scénarios de bout en bout courants qui combinent les parties client et serveur de l’application.

## Concevoir, exécuter et tester un serveur localement

1. Dans Server Studio, concevez un espace d’adressage et définissez un point de terminaison et la sécurité (voir [Serveur OPC UA](fr-OPC-UA-Server)).
2. Démarrez le serveur. Le processus runtime démarre et signale son point de terminaison.
3. Utilisez *Open in Client* pour connecter le client intégré au serveur en cours d’exécution ; le client se connecte anonymement au point de terminaison local.
4. Parcourez le serveur, lisez et écrivez des variables et abonnez-vous aux valeurs (voir [Client OPC UA](fr-OPC-UA-Client)).

Comme le serveur s’exécute dans son propre processus, vous pouvez l’arrêter, le redémarrer ou le tuer pendant que le client reste ouvert — une façon réaliste de tester le comportement de reconnexion du client.

## Tester la sécurité et les identités

Configurez le serveur avec signature et chiffrement et avec des utilisateurs par nom d’utilisateur/mot de passe, puis connectez le client en utilisant la politique de sécurité et l’identité correspondantes. Cela exerce l’échange de certificats (à l’aide du magasin PKI de chaque côté) et le contrôle d’accès de bout en bout.

## Simuler des données en direct

Attachez des simulations à des variables (compteur, sinusoïde, rampe, etc.) afin que le serveur émette des valeurs changeantes. Abonnez-vous à ces variables dans le client et observez la vue *Data Access* et le panneau de tendances se mettre à jour à partir de vraies notifications de changement de données.

## Cloner un serveur existant

Connectez le client à un serveur tiers, parcourez la partie de l’espace d’adressage qui vous intéresse et clonez-la dans un nouveau projet serveur. Vous disposez alors d’une reproduction `.uaserver` modifiable que vous pouvez exécuter localement, sécuriser et simuler.

Les variables conservent le type de données du serveur source. Les alias de types d’un fabricant, comme les types IEC CODESYS STRING ou UINT, sont ramenés à leur type de base OPC UA (String, UInt16, ...) via la hiérarchie de types du serveur. Les valeurs de date/heure et les types non résolus sont créés comme variables String ; le message d’état après le clonage indique combien de variables utilisent un tel type de substitution.

Les structures conservent leur type de structure. Son nom est celui du nœud DataType sur le serveur (pour CODESYS, par exemple `ST_HMI_Button`) ; un membre chaîne nommé `structType` n’est utilisé que lorsque le serveur ne nomme pas le type. La variable de structure n’a pas de valeur propre : ses membres, et les éléments d’un tableau de structures, sont ses nœuds enfants, exactement comme CODESYS les publie. Les tableaux conservent leur type d’élément, leur rang et leurs dimensions ; un tableau de structures, un tableau d’un type simple et un tableau multidimensionnel (par exemple `Int32[2,3]`) sont reproduits comme tels. L’arborescence du serveur affiche ces types, par exemple `ST_HMI_Button[13]`. CODESYS ne fournit pas de type pour une structure qui contient une instance de bloc fonctionnel ; une telle structure est clonée avec le type générique `Structure`, ses membres sont complets et l’éditeur de propriétés indique que le serveur n’a pas fourni le type.

Le clonage s’exécute avec une boîte de dialogue de progression ; *Annuler* l’interrompt et laisse le projet serveur actuel inchangé. Le parcours est limité par la limite de nœuds choisie dans la boîte de dialogue de clonage (50 000, 200 000 ou 1 000 000 nœuds ; 200 000 par défaut), une profondeur de 64 niveaux et 30 secondes sans réponse du serveur ; il n’y a pas de limite de durée totale. Lorsqu’une limite met fin au clonage, ou que certains nœuds ne peuvent pas être lus ou parcourus, une boîte de dialogue et le message d’état l’indiquent et le clone est incomplet.

La boîte de dialogue de clonage limite aussi les éléments clonés par tableau : les 10 premiers (par défaut), les 100 premiers ou tous. Les grands tableaux, comme une table de recettes de 1000 structures, contiennent la plupart des nœuds d’un automate, et un automate répond à ses requêtes une par une ; tout cloner peut donc être très long. Le rapport de clonage indique combien de tableaux ont été limités et combien d’éléments n’ont pas été clonés.

Avec tous les éléments, un tableau de structures dont les éléments suivent le modèle de NodeId `<tableau>[index]` est cloné à partir de son premier élément : seul cet élément est parcouru, les membres des autres en sont déduits et reprennent ses types de données et formes de tableaux ; chacun est confirmé par la lecture de sa valeur sur le serveur, de sorte que les valeurs sont celles du serveur. Un élément qui diffère du premier est parcouru séparément. Les requêtes de lecture sont dimensionnées selon la limite MaxNodesPerRead du serveur.

## Échanger des espaces d’adressage

Utilisez l’import/export NodeSet2 pour déplacer un espace d’adressage entre cet outil et d’autres outils OPC UA, ou pour conserver une copie versionnée d’un modèle conçu.

## Émuler les échanges requête/réponse d’un automate

Ajoutez des règles de comportement à un serveur conçu afin qu’une écriture du client déclenche une réponse côté serveur — par exemple `PageRequest` → `PageResponse` (voir [Serveur OPC UA](fr-OPC-UA-Server)). Cela émule les échanges qu’une IHM attend d’un automate, ce qui vous permet d’exercer une IHM ou un client face à un comportement requête/réponse réaliste qu’un espace d’adressage statique ne peut pas fournir.

## Serveur à démarrage automatique

Le serveur de Server Studio ne fonctionne que tant que Studio est ouvert. Le *serveur à démarrage automatique* maintient à la place un projet de serveur déployé en arrière-plan : un processus hôte sans fenêtre, `OpcUaServerHost.exe`, lance le même `OpcUaServerRuntime.exe` que Studio et le relance en cas de défaillance. Il convient à un serveur qui doit être présent sans fenêtre : un remplaçant d'automate sur un PC de test, ou un jumeau statique auquel d'autres outils se connectent.

L'hôte n'est pas un service Windows. Il y a un hôte par utilisateur Windows, et il ne fonctionne que tant que cet utilisateur est connecté ; Windows l'arrête à la fermeture de session ou à l'arrêt. Les valeurs des variables ne sont pas conservées : le serveur démarre donc chaque fois avec les valeurs initiales du projet.

### Déployer un projet

1. Ouvrez le projet dans Server Studio et choisissez *Serveur à démarrage automatique…*.
2. Choisissez *Déployer le projet actuel*. Le projet ouvert dans Studio est déployé, y compris les modifications non enregistrées. Si l'hôte ne fonctionne pas, il est démarré.
3. Surveillez *État*, *Projet*, *Point de terminaison*, *Redémarrages* et *Dernière erreur* dans la boîte de dialogue. *Ouvrir dans le client* connecte le client intégré au point de terminaison.

Le projet est d'abord préparé et validé dans un dossier intermédiaire. Un projet qui échoue à la validation est refusé et le projet en cours n'est pas modifié. Un jumeau reçoit en outre une copie de son fichier d'instantané, de sorte que le jumeau déployé ne dépend plus du fichier d'origine. Le projet précédent est conservé comme source de repli. La même opération est possible depuis un script avec `opcuamanager-cli host deploy` (voir [Ligne de commande et accès des agents](fr-Command-Line-and-Agent-Access)).

La boîte de dialogue affiche l'état de l'hôte : *Arrêté*, *Démarrage…*, *En cours d'exécution*, *En attente de redémarrage*, *Échec*, *Arrêt…* ou *Aucun projet déployé*. *Démarrer*, *Arrêter* et *Redémarrer* pilotent l'hôte. *Arrêter* n'est pas mémorisé : lorsque *Démarrer à l'ouverture de session* est activé, l'hôte et son projet redémarrent à la prochaine ouverture de session. Pour garder le serveur éteint, désactivez *Démarrer à l'ouverture de session*.

Un certificat client que vous approuvez dans Studio s'applique au serveur à démarrage automatique après un redémarrage.

### Si un déploiement échoue

Lorsque le nouveau projet se termine avant d'indiquer qu'il est prêt, le déploiement a échoué. L'hôte restaure alors le projet précédent, le démarre et affiche un avertissement dans la boîte de dialogue : *Le déploiement de « %1 » a échoué : %2. Le projet précédent reste en cours d'exécution.* `opcuamanager-cli host deploy` se termine alors avec le code 2. S'il n'y a pas de projet précédent, l'état est *Échec*.

L'avertissement est enregistré sur disque ; il survit donc à un redémarrage de l'hôte et du PC. Il disparaît avec *Ignorer*, avec `opcuamanager-cli host clear-warning` ou lors du prochain déploiement réussi.

### Comportement de redémarrage

Une fois qu'un projet a été prêt une fois, l'hôte relance le runtime lorsqu'il plante ou se termine avec les codes 2 à 5 (par exemple, le port est occupé). Il attend 1, 2, 5, 10, 30 puis 60 secondes, puis 60 secondes entre les tentatives suivantes ; l'état est *En attente de redémarrage*. Le délai repart de zéro après 10 minutes sans interruption. Si le port est occupé par le serveur de Studio, le serveur à démarrage automatique le reprend dès que Studio le libère. Lorsque le runtime se termine avec un code de 6 à 9 (le projet ne peut être ni chargé, ni validé, ni construit), l'état est *Échec* et l'hôte ne réessaie pas.

### Server Studio et le même port

Un port ne peut être utilisé que par un seul serveur. Si vous démarrez le serveur de Studio sur un port que sert le serveur à démarrage automatique, Studio affiche *Le port %1 est utilisé par le serveur à démarrage automatique (projet %2).* avec les choix *Arrêter le serveur automatique et démarrer* et *Annuler*. Un déploiement est refusé tant que le serveur de Studio utilise le même port, jusqu'à ce que vous l'arrêtiez.

### Démarrer à l'ouverture de session

Activez *Démarrer à l'ouverture de session* dans la boîte de dialogue, ou exécutez `opcuamanager-cli host autostart on`. Cela écrit la valeur `OpcUaManagerServerHost` sous `HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Run` ; elle contient le chemin du `OpcUaServerHost.exe` de cette copie, suivi de `--autostart`. Elle ne concerne que votre compte Windows et ne nécessite pas de droits d'administrateur. L'activer ou la désactiver ne démarre ni n'arrête l'hôte.

Une copie portable enregistre son propre chemin. Si l'enregistrement pointe vers une autre copie ou vers un fichier qui n'existe plus, la boîte de dialogue le signale et propose *Enregistrer cette copie*.

### Journaux

Le slot de l'hôte contient ses données :

|  | Installé | Portable |
| --- | --- | --- |
| Dossier du slot | `%LOCALAPPDATA%\OpcUaManager\OpcUaManager\server-host` | `<dossier>\data\server-host` |

`current` contient le projet déployé, `previous` le précédent, et `state.json` les métadonnées et l'avertissement enregistré. Le dossier `logs` contient `host.log` (événements de l'hôte) et `runtime.log` (sortie du runtime du serveur). Chaque fichier est limité à 1 Mio et trois fichiers archivés sont conservés (`host.log.1` à `host.log.3`, de même pour `runtime.log`). *Ouvrir le dossier* dans la boîte de dialogue ouvre le dossier des journaux.

### Pare-feu pour les clients distants

Un client sur un autre PC ne peut se connecter que si le pare-feu Windows autorise les connexions entrantes pour `OpcUaServerRuntime.exe`. Si la boîte de dialogue ne trouve pas de règle, elle indique *Les clients distants ont besoin d'une règle de pare-feu pour OpcUaServerRuntime.exe.* *Afficher la commande* montre une commande PowerShell que vous pouvez copier et exécuter dans une console d'administrateur :

```
New-NetFirewallRule -DisplayName "OpcUaManager OPC UA Server" -Direction Inbound -Action Allow -Program "C:\Program Files\OPC UA Manager\OpcUaServerRuntime.exe" -Profile Domain,Private
```

La boîte de dialogue renseigne le chemin du runtime de votre copie. L'installateur peut créer la même règle, `OpcUaManager OPC UA Server`, pour les profils Domain et Private : sélectionnez le composant facultatif *Windows Firewall rule* (désactivé par défaut) lors de l'installation, ou plus tard dans le Maintenance Tool, en ajoutant ou supprimant des composants. L'ajout et la suppression de la règle demandent des droits d'administrateur. La règle est supprimée lorsque vous désélectionnez le composant ou désinstallez le programme. Une règle choisie avec l'installateur de la version 1.7.0 est conservée lors des mises à jour.

### Mise à jour et désinstallation

Pour désinstaller, choisissez dans le Maintenance Tool la suppression de tous les composants, ou décochez *OPC UA Manager* en ajoutant ou supprimant des composants. Après confirmation, l'outil supprime entièrement le programme, avec ses composants et le Maintenance Tool lui-même.

Avant une mise à jour ou une désinstallation, l'installateur arrête l'hôte et son runtime, qui verrouilleraient sinon leurs fichiers. Après une mise à jour, l'installateur ne redémarre pas l'hôte ; il revient à la prochaine ouverture de session, ou lorsque vous choisissez *Démarrer* dans la boîte de dialogue ou exécutez `opcuamanager-cli host start`. La boîte de dialogue indique alors le démarrage automatique activé et l'hôte arrêté.

Le programme de désinstallation supprime la valeur d'ouverture de session du compte qui l'exécute, et seulement si la valeur pointe vers le dossier d'installation. Il ne peut pas atteindre les autres comptes Windows. Si d'autres utilisateurs ont activé *Démarrer à l'ouverture de session*, demandez-leur d'exécuter `opcuamanager-cli host autostart off` avant la désinstallation ; sinon une entrée obsolète reste dans leur compte. Les données du slot de chaque utilisateur sont conservées, comme les autres données utilisateur.
