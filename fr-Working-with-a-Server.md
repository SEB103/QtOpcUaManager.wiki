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
