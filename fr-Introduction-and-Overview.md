[English](Introduction-and-Overview) · [Deutsch](de-Introduction-and-Overview) · **Français** · [Italiano](it-Introduction-and-Overview) · [Русский](ru-Introduction-and-Overview) · [Українська](uk-Introduction-and-Overview)

# Introduction et présentation

OpcUaManager est un outil de bureau Qt 6 pour travailler avec des serveurs [OPC UA](https://opcfoundation.org). Il est destiné à la mise en service, aux tests et au diagnostic — par exemple surveiller les variables exposées par un automate (comme un runtime CODESYS), vérifier qu’un espace d’adressage correspond aux attentes, ou monter un petit serveur OPC UA pour tester un client.

## Ce que fait le programme

L’application comporte deux moitiés qui partagent une même fenêtre :

- **Client OPC UA.** Se connecter à un serveur OPC UA, parcourir son espace d’adressage, inspecter les attributs des nœuds, lire et écrire des valeurs de variables, s’abonner aux mises à jour en direct et tracer des variables sélectionnées sous forme de tendances. Voir [Client OPC UA](fr-OPC-UA-Client).
- **Serveur OPC UA (Server Studio).** Concevoir un espace d’adressage, configurer un point de terminaison et la sécurité, exécuter un serveur OPC UA local en tant que processus séparé et simuler des valeurs de variables. Voir [Serveur OPC UA](fr-OPC-UA-Server).

Un *projet* relie une session. Un projet client (`.uaproj`) enregistre la connexion et les nœuds surveillés ; un projet serveur (`.uaserver`) enregistre l’espace d’adressage conçu et la configuration du serveur. Voir [Prise en main](fr-Getting-Started) et [Configuration](fr-Configuration).

## À qui il s’adresse

- **Utilisateurs** — ingénieurs de mise en service et de test qui ont besoin de voir et d’exercer un serveur OPC UA sans écrire de code.
- **Développeurs** — ingénieurs qui étendent le programme lui-même ; les chapitres [Architecture](fr-Architecture) et [Structure du projet](fr-Project-Structure) ainsi que la OpcUaManager API Reference en expliquent les rouages internes.

## Concepts clés

- **Espace d’adressage, nœuds, variables.** Un serveur OPC UA expose un arbre de *nœuds* ; les nœuds *variable* portent des valeurs que l’on peut lire, écrire ou auxquelles on peut s’abonner.
- **Point de terminaison et sécurité.** On atteint un serveur via une URL de point de terminaison (`opc.tcp://hôte:port`) avec une politique de sécurité et une identité utilisateur.
- **Abonnements.** Au lieu d’interroger, le client s’abonne et le serveur envoie les changements de valeur.
