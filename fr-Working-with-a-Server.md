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

## Échanger des espaces d’adressage

Utilisez l’import/export NodeSet2 pour déplacer un espace d’adressage entre cet outil et d’autres outils OPC UA, ou pour conserver une copie versionnée d’un modèle conçu.

## Émuler les échanges requête/réponse d’un automate

Ajoutez des règles de comportement à un serveur conçu afin qu’une écriture du client déclenche une réponse côté serveur — par exemple `PageRequest` → `PageResponse` (voir [Serveur OPC UA](fr-OPC-UA-Server)). Cela émule les échanges qu’une IHM attend d’un automate, ce qui vous permet d’exercer une IHM ou un client face à un comportement requête/réponse réaliste qu’un espace d’adressage statique ne peut pas fournir.
