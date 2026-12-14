[English](Troubleshooting) · [Deutsch](de-Troubleshooting) · **Français** · [Italiano](it-Troubleshooting) · [Русский](ru-Troubleshooting) · [Українська](uk-Troubleshooting)

# Dépannage

Ce chapitre recense les problèmes les plus courants et la manière de les diagnostiquer. Le premier réflexe pour tout problème est le **panneau de journal** et le **fichier journal de l’application**, dont le dossier peut être ouvert depuis l’interface.

## Impossible de se connecter à un serveur

- **URL erronée ou hôte injoignable.** Vérifiez l’URL du point de terminaison (`opc.tcp://hôte:port`) et que le serveur est en cours d’exécution et joignable.
- **Politique de sécurité incompatible.** La politique de sécurité sélectionnée par le client doit être l’une de celles proposées par le serveur. Essayez d’abord *None* pour isoler un problème de sécurité.
- **Certificat non approuvé.** Avec signature/chiffrement, les deux parties doivent approuver leurs certificats respectifs. Vérifiez le magasin PKI (voir [Configuration](fr-Configuration)).
- **Identité rejetée.** L’accès anonyme est peut-être désactivé, ou le nom d’utilisateur/mot de passe est peut-être incorrect.

De nombreux serveurs, par exemple les panneaux d’automates, signalent leur propre nom d’hôte, tel que `opc.tcp://AOPT690:4840`. Le client continue toujours d’utiliser l’adresse qu’il a réellement atteinte ; saisir l’adresse IP suffit donc. Si vous saisissez un nom d’hôte que ce PC ne sait pas résoudre, le message d’erreur l’indique ; saisissez plutôt l’adresse IP du serveur ou utilisez **Analyser le réseau…**.

## Les valeurs ne se mettent pas à jour

- Vérifiez que la variable est bien *abonnée* (et pas seulement lue une fois).
- Vérifiez le niveau d’accès de la variable — certains nœuds sont en lecture seule.
- Pour un serveur conçu, vérifiez que la variable possède une *simulation* si vous vous attendez à ce qu’elle change d’elle-même (voir [Serveur OPC UA](fr-OPC-UA-Server)).

## Le serveur local ne démarre pas

- **Runtime introuvable.** L’exécutable headless **OpcUaServerRuntime** doit se trouver à côté de l’application ; un déploiement défectueux en est la cause habituelle.
- **Port déjà utilisé.** Un autre serveur occupe peut-être le port configuré ; changez le port du point de terminaison.
- **Projet non valide.** Le validateur signale les problèmes (par exemple un nœud qui référence un espace de noms que le projet ne déclare pas) avant le démarrage du serveur.
- **Plantage au démarrage.** Le contrôleur signale un plantage et la sortie du runtime est capturée dans le journal ; redémarrez ou tuez le processus et réessayez.

## Problèmes de configuration ou de données

- **Réglages non conservés.** Vérifiez si l’application s’exécute en mode installé ou portable et que l’emplacement des données inscriptibles est accessible (voir [Configuration](fr-Configuration)).
- **Fichier de projet corrompu.** Les projets sont écrits de façon atomique, mais un fichier `.uaproj` / `.uaserver` modifié en externe peut échouer au chargement ; le chargeur signale une erreur typée.

## Le serveur à démarrage automatique

- **Port déjà utilisé.** L'état est *En attente de redémarrage* et *Dernière erreur* nomme le port. Un autre programme, ou le serveur de Studio, occupe le port du projet déployé. Arrêtez ce programme ou déployez un projet avec un autre port ; l'hôte démarre dès que le port est libre. Cela vaut pour un projet qui a déjà été prêt une fois. Si le port est occupé dès le premier déploiement d'un projet, le déploiement échoue : le projet précédent fonctionne de nouveau avec un avertissement, ou l'état est *Échec* s'il n'y en a pas (voir les entrées suivantes). Dans Studio, le message *Le port %1 est utilisé par le serveur à démarrage automatique* signifie le contraire : c'est le serveur à démarrage automatique qui occupe le port (voir [Utiliser un serveur](fr-Working-with-a-Server)).
- **Un avertissement indique que le déploiement a échoué.** Le nouveau projet n'est pas devenu prêt et le projet précédent fonctionne de nouveau. Lisez l'erreur dans la boîte de dialogue, ou dans le membre `warning` de `opcuamanager-cli host status`, et dans `runtime.log`. Corrigez le projet et déployez-le à nouveau. *Ignorer* ou `opcuamanager-cli host clear-warning` supprime l'avertissement.
- **L'état est Échec.** Le runtime s'est terminé avec un code de 6 à 9, ou un nouveau projet a échoué et il n'y a pas de projet précédent. Déployez un projet valide.
- **Le démarrage automatique pointe vers une autre copie.** La boîte de dialogue indique que l'enregistrement appartient à une autre copie ou à un fichier qui n'existe plus, et `host status` indique `"matches": false`. Choisissez *Enregistrer cette copie*, ou exécutez `opcuamanager-cli host autostart on` depuis la copie que vous voulez utiliser.
- **Le serveur ne fonctionne pas après une mise à jour ou un redémarrage.** L'installateur ne redémarre pas l'hôte. Choisissez *Démarrer* dans la boîte de dialogue ou exécutez `opcuamanager-cli host start` ; activez *Démarrer à l'ouverture de session* pour le lancer à chaque ouverture de session.
- **Les autres PC ne peuvent pas se connecter.** Le pare-feu Windows bloque les connexions entrantes pour `OpcUaServerRuntime.exe`. Créez la règle avec la commande de la boîte de dialogue, ou ajoutez le composant *Windows Firewall rule* dans le Maintenance Tool.
- **Détails.** Ouvrez le dossier des journaux depuis la boîte de dialogue et lisez `host.log` et `runtime.log`.

## Collecter des diagnostics

Lorsque vous signalez un problème, incluez la version de l’application (voir [À propos et informations de version](fr-About-and-Version-Information)) et la section pertinente du fichier journal.
