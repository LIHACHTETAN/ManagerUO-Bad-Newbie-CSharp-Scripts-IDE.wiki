[Українська](UO-API-by-Topic) · [Русский](RU-UO-API-by-Topic) · [English](EN-UO-API-by-Topic) · [Deutsch](DE-UO-API-by-Topic) · [Français](FR-UO-API-by-Topic) · [Italiano](IT-UO-API-by-Topic) · [Español](ES-UO-API-by-Topic) · [繁體中文](ZH-TW-UO-API-by-Topic) · [日本語](JA-UO-API-by-Topic) · [한국어](KO-UO-API-by-Topic)

# UO API par sujet

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

Choisissez un sujet selon la tâche à accomplir. La page de chaque commande présente ses paramètres, sa valeur de retour et des exemples.

[Appels du moteur et fonctions internes](FR-Runtime-Call-Flow)

[Quand utiliser les commandes UO](FR-API-When-to-Use)

<!-- UO-TOPIC-NAV -->

- [Personnages, équipement et créatures](#uo-task-character)
- [Objets, conteneurs et échanges](#uo-task-items)
- [Déplacements, cartes et monde](#uo-task-movement)
- [Ciblage, combat et magie](#uo-task-targeting)
- [Communication et journal](#uo-task-journal)
- [Interface et commandes du client](#uo-task-client-ui)
- [Sessions, profils et scripts](#uo-task-client-connection)
- [Données, intégrations et diagnostic](#uo-task-http)

<a name="uo-task-character"></a>

## Personnages, équipement et créatures

| Rubrique | Destination |
| --- | --- |
| [Personnage](FR-UO-Topic-character) | L'état de votre personnage, ses caractéristiques, ses résistances et son équipement. Pour une entité spécifique, utilisez une surcharge avec serial si elle est sur la carte de commande. [UO.Equipt](FR-UO-Topic-character#uo-equipt-integer). |
| [Personnages et créatures](FR-UO-Topic-mobiles) | Personnages, NPC, monstres et familiers déjà connus du client. Serial définit une créature spécifique, body/type ses graphismes ; ce sont des significations différentes. [UO.IsNPC](FR-UO-Topic-mobiles#uo-isnpc-explicit). |
| [Buffs et effets](FR-UO-Topic-buffs-effects) | Panneau de vérification des effets et de l'état. Un contrôle de statut négatif ne signifie pas que tous les effets possibles sont absents. |
| [Compétences](FR-UO-Topic-skills) | Appliquer les compétences, lire les valeurs et gérer les verrous de compétences. Le nom de la compétence et la disponibilité de l'action dépendent des données supportées par le client/serveur. |

<a name="uo-task-items"></a>

## Objets, conteneurs et échanges

| Rubrique | Destination |
| --- | --- |
| [Objets](FR-UO-Topic-items) | Propriétés, utilisation et transfert des objets. Serial sélectionne un élément spécifique ; type/graphic sélectionne la vue. Le transfert d'unités de pile et le nombre d'éléments transférés ont des paramètres différents. |
| [Conteneurs](FR-UO-Topic-containers) | Lisez le contenu, ouvrez et sélectionnez le conteneur de destination. Un conteneur fermé ou pas encore chargé ne fournit pas au client une liste complète des éléments. |
| [Recherche](FR-UO-Topic-search) | Sélection d'une zone de recherche et de filtres, traitement du résultat, liste des éléments trouvés et exceptions. Vérifiez la valeur « non trouvé » sur la fiche de commande : serial, quantité et liste - résultats différents. |
| [Magasins et vendeurs](FR-UO-Topic-shops-vendors) | Achats, ventes, listes de magasins, retards et prix marchands personnels. AllPrice et MassPriceMove utilisent le type d'élément spécifié dans leurs paramètres. |
| [Commerce](FR-UO-Topic-trade) | Fenêtre d'échange sécurisée entre joueurs : participant, conteneur, statut, confirmation et annulation. |

<a name="uo-task-movement"></a>

## Déplacements, cartes et monde

| Rubrique | Destination |
| --- | --- |
| [Mouvement](FR-UO-Topic-movement) | Mouvement des personnages, construction de chemins, portes, obstacles et retards de pas. Les commandes pour déplacer des objets se trouvent dans Objets → Moving Objets. [UO.LimitMove](FR-API-UO-LimitMove) — Limite de distance du déplacement. |
| [Monde et géométrie](FR-UO-Topic-world-geometry) | Coordonnées, distances, ligne de vue, capacité de cross-country et données cartographiques. L'obtention d'un itinéraire est décrite séparément dans Mouvement. |
| [Multis & Maisons](FR-UO-Topic-multis-houses) | Objets composites du monde : maisons et autres multi, leurs parties et position sur la carte. |
| [Bateaux](FR-UO-Topic-boats) | Contrôler le mouvement et l'arrêt du bateau ; La disponibilité des équipes est déterminée par le bateau et le serveur actuels. |

<a name="uo-task-targeting"></a>

## Ciblage, combat et magie

| Rubrique | Destination |
| --- | --- |
| [Targeting](FR-UO-Topic-targeting) | Réponse manuelle avec curseur cible et réponse prédéfinie WaitTarget. Fixer un objectif attendu et effectuer une action sont des opérations distinctes. |
| [Combat](FR-UO-Topic-combat) | Attaque, mode de combat, capacités des armes et guérison des bandages. La demande du client et l'action entreprise par le serveur sont différentes. |
| [Magie](FR-UO-Topic-magic) | Sorts, capacités et mouvements avec magie. Pour une action ciblée, fixez l’objectif à l’avance et vérifiez les conditions d’application. |
| [Quêtes & Vertus](FR-UO-Topic-quests-virtues) | Demandes générales des clients pour les quêtes et les vertus. Les missions du serveur Age of Power sont décrites dans une section distincte du Wiki. |

<a name="uo-task-journal"></a>

## Communication et journal

| Rubrique | Destination |
| --- | --- |
| [Journal](FR-UO-Topic-journal) | Recherchez et attendez les messages, les index de ligne, l'heure, la couleur et l'auteur serial. Séparez les anciennes lignes de journal du message que vous attendez après l'action. |
| [Discours et discussion](FR-UO-Topic-speech-chat) | Discours des personnages, émotions, canaux de discussion et filtres. L'impression locale des messages dans le client se situe dans le client UI. |
| [Groupe](FR-UO-Topic-party) | Invitations de groupe, membres, sortie et messages. Ces transactions diffèrent du discours général et des échanges commerciaux. |
| [Livres](FR-UO-Topic-books) | Lecture et édition de livres de jeux : titre, pages et texte. Consultez la carte pour connaître les numéros de page valides et l'effet d'enregistrement. |

<a name="uo-task-client-ui"></a>

## Interface et commandes du client

| Rubrique | Destination |
| --- | --- |
| [Client UI](FR-UO-Topic-client-ui) | Affichage des messages, des fenêtres de service, affichage des objets et ouverture de IDE. Ces étapes ne remplacent pas l'envoi de la parole au serveur. |
| [Fenêtres Gump](FR-UO-Topic-gumps) | Lecture des fenêtres du serveur et envoi des réponses : boutons, cases à cocher, boutons radio et champs. La fenêtre ID, le propriétaire serial et l'index de la fenêtre ouverte ne sont pas interchangeables. |
| [Menus et menus contextuels](FR-UO-Topic-menus-context-menus) | Anciens menus, menus contextuels et saisie de texte. Ce sont des mécanismes distincts ; prenez le numéro d’article de la réponse du menu souhaité. |
| [Souris et clavier](FR-UO-Topic-mouse-keyboard) | Saisie à la souris et au clavier. Les coordonnées de l'écran, les cellules du monde et les coordonnées à l'intérieur d'un Gump ont des significations différentes. |
| [Sound & Environnement visuel](FR-UO-Topic-sound-visual-environment) | Sons, éclairage, effets de saison et météo client. |

<a name="uo-task-client-connection"></a>

## Sessions, profils et scripts

| Rubrique | Destination |
| --- | --- |
| [Client et connexion](FR-UO-Topic-client-connection) | Connexion, statut d'entrée dans le monde, latence, adresse du serveur et liste des personnages. |
| [Proxy](FR-UO-Topic-proxy) | Noms compatibles API pour les proxys. La simple présence d'un nom dans le registre ne prouve pas la prise en charge du transport : les restrictions réelles sont indiquées sur chaque fiche. |
| [Profils et configuration](FR-UO-Topic-profiles-configuration) | Profils, paramètres d'enregistrement, valeurs globales et raccourcis clavier. La valeur d'exécution globale et la variable de procédure locale ont des durées de vie différentes. [UO.GetGlobalShared](FR-API-UO-GetGlobalShared) · [UO.SetGlobalShared](FR-API-UO-SetGlobalShared). |
| [Scripts et exécution](FR-UO-Topic-scripts-runtime) | Démarrez, mettez en pause, arrêtez les scripts et les procédures, les informations sur les instances, les événements et attendez. Terminate et StopScript fonctionnent à différents niveaux d'exécution. |
| [Enregistrement/Lecture](FR-UO-Topic-record-playback) | Enregistrez et répétez les actions prises en charge. La composition des restrictions d'enregistrement et de lecture est déterminée par la mise en œuvre des commandes. |

<a name="uo-task-http"></a>

## Données, intégrations et diagnostic

| Rubrique | Destination |
| --- | --- |
| [HTTP](FR-UO-Topic-http) | HTTP-requêtes et lecture de la réponse. Le code d'état, l'en-tête et le corps de la réponse sont des données distinctes. [UO.Messenger](FR-UO-Topic-http#uo-messenger) - messages texte sur Telegram, Discord et Viber. |
| [Fichiers/JSON/Données](FR-UO-Topic-files-json-data) | Fichiers, tableaux et collections JSON, C# et assistants UO compatibles. Les fonctions intégrées C# sont écrites sans UO. |
| [Conversion et compatibilité](FR-UO-Topic-conversion-compatibility) | Convertit les nombres, les formats de script serial et hérités. Un nom compatible peut avoir des restrictions ou une opération explicitement interdite - ceci est indiqué sur la carte. |
| [Localisation](FR-UO-Topic-localization) | Récupération du texte cliloc localisé et des informations de codage. Les noms de commandes API ne sont pas traduits lors du changement de langue. |
| [Diagnostic & Introspection](FR-UO-Topic-diagnostics-introspection) | Inspection des objets, tuiles et gommes, vérification des noms, paramètres et signatures API. La présence d'une signature ne confirme pas la possibilité d'une action de jeu dans l'état actuel. [Info / Hide / Mount / Global](FR-Information-and-Shared-Globals). |

<!-- EXECUTION-OWNERSHIP -->

## État d’exécution et paramètres de jeu

Ce paramètre appartient à l’exécution actuelle du script. Un nouveau lancement copie une fois les valeurs indépendantes du moteur/chat, jamais le Profile graphique. Le setter d’un script ne modifie ni l’interface ni les autres scripts en cours. Les objets nommés, types, ensembles d’équipement, listes Ignore et valeurs globales gardent volontairement leur portée partagée documentée.

Une commande isolée du chat modifie le contexte durable du moteur. Les commandes suivantes lisent cette valeur et les nouveaux lancements la copient ; les scripts déjà actifs conservent leurs valeurs. L’automatisation du chat possède son propre contrôleur, actif après le retour de la commande. L’automatisation graphique a des paramètres distincts.

La case C# IDE graphique commande l’éditeur et non l’exécution du moteur. L’autorisation explicite du module d’une session dans Manager est un contrôle distinct.

[État d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings)
