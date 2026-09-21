[English](Getting-Started) · [Deutsch](de-Getting-Started) · **Français** · [Italiano](it-Getting-Started) · [Русский](ru-Getting-Started) · [Українська](uk-Getting-Started)

# Prise en main

Ce chapitre décrit le démarrage de l’application jusqu’au point où vous pouvez parcourir un serveur ou en concevoir un.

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

## Ouvrir cette documentation

Ce guide est fourni avec l’application et s’ouvre depuis *Info > Documentation*. Il s’affiche dans une fenêtre de documentation hors ligne qui ne nécessite aucune connexion Internet et suit le thème de l’application ; les commandes de navigation permettent de revenir en arrière, d’avancer, de recharger et de revenir à la page d’accueil du guide. La même fenêtre héberge aussi la OpcUaManager API Reference.
