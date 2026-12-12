[Українська](Bad-Newbie-Features) · [Русский](RU-Bad-Newbie-Features) · [English](EN-Bad-Newbie-Features) · [Deutsch](DE-Bad-Newbie-Features) · [Français](FR-Bad-Newbie-Features) · [Italiano](IT-Bad-Newbie-Features) · [Español](ES-Bad-Newbie-Features) · [繁體中文](ZH-TW-Bad-Newbie-Features) · [日本語](JA-Bad-Newbie-Features) · [한국어](KO-Bad-Newbie-Features)

# BadNewbie : Présentation des fonctionnalités




La section **Options → BadNewbie** combine des paramètres avancés pour l'interface, l'affichage du monde, le mouvement et l'automatisation. Les modifications sont appliquées via **Appliquer** et enregistrées dans le profil.

## Raccourcis des livres de capacités

Faites glisser une icône utilisable avec le bouton gauche depuis le livre de sorts, le livre des capacités de combat ou le livre des capacités raciales. Le raccourci détaché reste sous le pointeur. Relâchez le bouton pour le déposer.

Pour déplacer le livre, faites glisser son cadre ou maintenez `Alt` pendant le glisser. Si votre profil exige `Alt` pour déplacer les fenêtres, maintenez aussi cette touche pour faire glisser le cadre.

## Mouvement et visibilité

- ignorer le test d'endurance ;
- plage de visibilité dans les tuiles ;
- ligne territoriale à rayon, épaisseur et couleur variables ;
- évitement automatique des obstacles ;
- une réserve de cellules supplémentaires pour le calcul du parcours `1–5`.

<!-- CLIENT-AUTO-CLOSE-DOORS -->
## Fermeture automatique des portes

Dans **Options → BadNewbie → Déplacement et visibilité**, activez **Close doors behind me** et réglez **Close-door delay (ms)** entre 0 et 5 000 ms. Le client suit les portes qu’il ouvre en déplacement et envoie la demande de fermeture après la sortie du personnage de l’embrasure. Il attend que le serveur signale l’ouverture de la porte et tient compte du fait que le battant ouvert peut occuper une autre case. La fermeture peut être ignorée si le personnage s’éloigne trop. Le délai par défaut est de 0 ms.

Pour les déplacements par script, voir [UO.AutoCloseDoors](FR-UO-Topic-gameplay-settings#uo-autoclosedoors) et [UO.AutoCloseDoorDelayMs](FR-UO-Topic-gameplay-settings#uo-autoclosedoordelayms).

**Implémentation** `Project_Full/src/ClassicUO.Client/Game/UI/Gumps/OptionsGump.cs:3595` · `Project_Full/src/ClassicUO.Client/Game/GameObjects/PlayerMobile.cs:453` · `Project_Full/src/ClassicUO.Client/Game/GameObjects/PlayerMobile.cs:604`

## Indicateurs de fonte

- des paramètres séparés pour votre personnage ;
- paramètres séparés pour les autres joueurs ;
- paramètres séparés pour NPC et les monstres ;
- positionner à gauche, à droite, en haut ou en bas ;
- `0–200` longueur de pixel et épaisseur réglable ;
- séparer la couleur, la police et la taille de la signature ;
- horaires pour les cercles Magery et les écoles supplémentaires.

## Typographie

Vous pouvez configurer indépendamment la police, la taille et la couleur des groupes de texte de l'interface, du journal, du chat, du monde, des noms, des dégâts, des info-bulles et des castes. Les `.ttf`/`.otf` personnalisés sont chargés à partir de `Fonts`.

## Survol du monde

La carte de survol peut afficher le nom du serveur, la légende locale, serial, graphic/body, hue, la quantité, les coordonnées, le conteneur, la couche et les propriétés de l'objet disponible. Délai, mise en page, arrière-plan, transparence et texte réglables.

## Info Barre

Les paramètres de jeu de personnages 25 sont pris en charge. Les cellules sont mesurées par contenu, séparées par des délimiteurs et enveloppées à mesure que la largeur diminue. Pour les armes, la plage de dégâts disponibles est affichée ; si aucune donnée n'est disponible, `N/A` est utilisé plutôt qu'une valeur fictive.

## Automatisation des articles

- AutoLoot;
- AutoBuy;
- AutoSell;
- règles pour graphic, hue, quantité, prix et nom ;
- sélectionner un objet via la cible du jeu.

## Paramètres expérimentaux

L'enregistrement des indicateurs se fait via **Appliquer**. Ce groupe comprend également la gestion des raccourcis clavier standard, des portes ouvertes automatiques, du déplacement automatique des clics et d'autres fonctions client supplémentaires.

Plus de détails :

- [Polices et couleurs](FR-Typography-and-Fonts)
- [Cartes de survol et barre Info](FR-Hover-Cards-and-Info-Bar)
- [Indicateurs de diffusion et mouvement](FR-Cast-Indicators-and-Movement)
- [Paramètres et profils](FR-Settings-and-Profiles)

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [API](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes)

## Indicateurs de bandage et de potion

Ouvrez Options → BadNewbie → Indicateurs de bandage et de potion pour régler activation, couleurs et durées. Leur position commune se règle au-dessus dans Indicateurs de sort → Position de mon indicateur : gauche, droite, dessus ou dessous. Une longueur de 0 masque toutes les barres. Les barres actives et leurs libellés sont séparés.

Le bandage commence après le choix du patient et estime la durée des soins. La potion affiche l’utilisation pendant la durée choisie. Les deux fonctionnent sans sort actif. Manager enregistre les mêmes paramètres BadNewbie pour le profil sélectionné.

<!-- CLIENT-ACTION-INDICATOR-LIMITS -->
Chaque curseur accepte une valeur de 100 à 20 000 ms. Pour un nouveau profil, les valeurs par défaut sont de 6 000 ms pour les bandages et de 1 000 ms pour les potions. Ces réglages déterminent la durée d’affichage. Le serveur fixe la durée des soins et les délais de réutilisation.

**Implémentation** `Project_Full/src/ClassicUO.Client/Game/Constants.cs:89` · `Project_Full/src/ClassicUO.Client/Configuration/Profile.cs:452` · `Project_Full/src/ClassicUO.Client/Game/UI/Gumps/OptionsGump.cs:3759`

## Maisons de joueurs sur la carte

Activez Loaded house footprints dans le menu contextuel de la carte du client, ou Maisons chargées dans Manager. Les contours des maisons classiques et personnalisées reçues du serveur incluent les espaces intérieurs et les changements de forme. Les deux cartes partagent ces données.

Les maisons lointaines que le serveur n’a pas encore transmises sont inconnues. Une connexion EnhancedMap échange les données prises en charge des participants ; elle ne télécharge pas automatiquement toutes les maisons du monde.
