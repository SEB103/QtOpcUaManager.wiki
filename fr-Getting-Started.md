[English](Getting-Started) · [Deutsch](de-Getting-Started) · **Français** · [Italiano](it-Getting-Started) · [Русский](ru-Getting-Started) · [Українська](uk-Getting-Started)

# Prise en main

Ce chapitre décrit le démarrage de l’application jusqu’au point où vous pouvez parcourir un serveur ou en concevoir un.

## Installer l’application

OpcUaManager pour Windows x64 est publié sur la [page des versions du projet sur GitHub](https://github.com/SEB103/QtOpcUaManager/releases/latest). Chaque version propose trois possibilités :

- **Programme d’installation** — `OPC-UA-Manager-<version>-Setup.exe` installe l’application, crée les raccourcis du menu Démarrer et le Maintenance Tool, et reçoit les mises à jour via *Info > Rechercher des mises à jour…*.
- **ZIP portable** — extrayez `OPC-UA-Manager-<version>-win64.zip` dans un dossier accessible en écriture et lancez `appOpcUaManager.exe` ; toutes les données restent à côté de l’exécutable (voir [Configuration](fr-Configuration)).
- **Compiler depuis les sources** — téléchargez *Source code (zip)* depuis la même page ou clonez le dépôt, puis compilez avec CMake ou Qt Creator, ou créez votre propre programme d’installation avec `packaging/release.ps1`. Les prérequis figurent dans le README du projet.

### Avertissements de Windows pour les téléchargements non signés

OpcUaManager est un jeune projet open source, actuellement distribué sans certificat numérique de signature de code. Microsoft Edge, Microsoft Defender SmartScreen ou Windows peuvent donc signaler un éditeur inconnu ou un fichier non reconnu lors du téléchargement ou de l’exécution du programme d’installation. C’est normal pour les versions actuelles et cela n’indique pas en soi que le programme d’installation contient un logiciel malveillant.

Si Windows bloque le téléchargement ou le lancement du programme d’installation, utilisez les options que Windows propose pour les applications non reconnues (libellés de l’interface anglaise entre parenthèses) :

- Edge bloque le téléchargement : dans la liste des téléchargements, ouvrez le menu *…* du fichier, conservez le fichier (*Keep*), puis *Show more > Keep anyway*.
- *Windows a protégé votre ordinateur* : *Informations complémentaires* (*More info*), puis *Exécuter quand même* (*Run anyway*).
- ZIP portable : avant l’extraction, ouvrez les *Propriétés* du fichier ZIP et cochez *Débloquer* (*Unblock*).

Lorsque le contrôle intelligent des applications (Smart App Control, Windows 11) est activé, les applications non signées peuvent être bloquées sans option *Exécuter quand même*. Téléchargez les versions uniquement depuis la page GitHub Releases du projet. GitHub affiche une empreinte SHA-256 à côté de chaque fichier ; comparez-la avec la sortie de `Get-FileHash <file> -Algorithm SHA256`.

La signature du code pourra être ajoutée à l’avenir, à mesure que le projet se développe et gagne en adoption.

## Démarrer l’application

Lancez l’application installée (ou l’exécutable de la version portable). Au démarrage, le programme ouvre le *lanceur*, à partir duquel vous pouvez :

- créer un nouveau projet client ou en ouvrir un récent ;
- ouvrir un projet client existant (`.uaproj`) depuis le disque ;
- ouvrir *Server Studio* pour concevoir ou exécuter un serveur OPC UA local.

Un *projet* est facultatif pour un aperçu rapide : vous pouvez vous connecter à un serveur sans enregistrer de projet. Un projet devient utile lorsque vous souhaitez conserver une connexion et un ensemble de nœuds surveillés pour la prochaine fois. Voir [Configuration](fr-Configuration) pour savoir ce qu’un projet enregistre et où.

## Votre première connexion client

1. Depuis le lanceur, créez ou ouvrez un projet client (ou continuez sans).
2. Dans le formulaire de connexion, saisissez l’URL de découverte du serveur, par exemple `opc.tcp://127.0.0.1:4840`.
3. Choisissez la politique de sécurité et l’identité (anonyme, ou nom d’utilisateur/mot de passe) attendues par le serveur, puis connectez-vous.
4. Lorsque la connexion réussit, l’espace d’adressage du serveur apparaît dans l’arbre de navigation. Poursuivez avec [Client OPC UA](fr-OPC-UA-Client).

## Votre premier serveur local

1. Depuis le lanceur, ouvrez *Server Studio*.
2. Créez un projet serveur (`.uaserver`) et ajoutez un espace de noms, des objets et des variables à l’espace d’adressage.
3. Démarrez le serveur ; le studio lance le runtime headless en tant que processus séparé et signale son point de terminaison.
4. Utilisez *Open in Client* pour connecter le client intégré à votre serveur en cours d’exécution. Poursuivez avec [Serveur OPC UA](fr-OPC-UA-Server) et [Utiliser un serveur](fr-Working-with-a-Server).

## Choisir la langue de l’interface

L’application est fournie avec des interfaces en anglais, allemand, français, italien, russe et ukrainien. La langue peut être changée en cours d’exécution et est mémorisée d’une session à l’autre (voir [Configuration](fr-Configuration)). Cette documentation est disponible dans les mêmes langues ; la référence de l’API est en anglais.

## Choisir le thème de couleurs

À côté de la langue, la page de démarrage propose le thème de couleurs : *Système* suit le mode clair ou sombre de Windows, *Clair* et *Sombre* fixent le thème. L’espace de travail s’ouvre dans le même thème, et le choix est mémorisé d’une session à l’autre, avec la taille de la fenêtre et la disposition des panneaux (voir [Configuration](fr-Configuration)).

## Ouvrir cette documentation

Ce guide est fourni avec l’application et s’ouvre depuis *Info > Documentation*. Il s’affiche dans une fenêtre de documentation hors ligne qui ne nécessite aucune connexion Internet et suit le thème de l’application ; les commandes de navigation permettent de revenir en arrière, d’avancer, de recharger et de revenir à la page d’accueil du guide. La même fenêtre héberge aussi la OpcUaManager API Reference.
