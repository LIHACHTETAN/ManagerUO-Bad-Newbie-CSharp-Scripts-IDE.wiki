# ClassicUO — Guide français

<!-- LOCALIZED-NAVIGATION:START -->
## Démarrage rapide

- [Accueil](Manual-FR)
- [À propos du projet](Manual-FR)
- [Installation](FR-Installation)
- [Éditions et contenu du paquet](Manual-FR)
- [Langues](Languages)

## ClassicUO / Bad Newbie

- [Fonctionnalités de Bad Newbie](FR-Bad-Newbie)
- [Polices et couleurs](FR-Bad-Newbie)
- [Hover Cards et Info Bar](FR-Bad-Newbie)
- [Incantation et déplacement](FR-Bad-Newbie)
- [Localisation](FR-Bad-Newbie)
- [Paramètres et profils](FR-Bad-Newbie)

## Age of Power

- [Présentation du monde](FR-Age-of-Power)
- [Commandes console](FR-Age-of-Power-Console-Commands)
- [Quêtes et PNJ](FR-Age-of-Power-Quests)
- [Artisanat — sommaire](FR-Age-of-Power-Crafting)
- [Catalogue d’objets : ressources, compétences et outils](FR-Item-Guide-Age-of-Power)
- [Ressources et méthodes d’obtention](FR-Age-of-Power-Resources)

## Yoko Injection

- [Runtime](FR-Yoko)
- [Yoko IDE](FR-Yoko)
- [Démarrage rapide des scripts](FR-Yoko)
- [AutoLoad et macros](FR-AutoLoad)
- [Manuel API et Inspector](FR-API-Manual)
- [API Runtime complète](Runtime-API-Manual)
- [Index alphabétique de l’API](Runtime-API-Alphabetical-Index)
- [Audit de l’API Runtime](Runtime-API-Audit)

## Développement et publication

- [Architecture](FR-Build-and-Testing)
- [Compilation depuis les sources](FR-Build-and-Testing)
- [Tests](FR-Build-and-Testing)
- [Dépannage](FR-Troubleshooting)
- [FAQ](FR-Troubleshooting)
- [Sécurité et règles](FR-Troubleshooting)
- [Ordre d’envoi des fichiers](FR-Build-and-Testing)
- [Publication du Wiki](FR-Build-and-Testing)
<!-- LOCALIZED-NAVIGATION:END -->

![ClassicUO Age of Power — Kyiv, guerrier et symboles ukrainiens](images/wiki-hero-kyiv-warrior.png)

## Rubriques détaillées en français

- [Installation](FR-Installation)
- [Réglages Bad Newbie](FR-Bad-Newbie)
- [Présentation d’Age of Power](FR-Age-of-Power)
- [Commandes console du serveur](FR-Age-of-Power-Console-Commands)
- [Quêtes](FR-Age-of-Power-Quests)
- [Artisanat](FR-Age-of-Power-Crafting)
- [Ressources](FR-Age-of-Power-Resources)
- [Yoko Injection Runtime et IDE](FR-Yoko)
- [AutoLoad et macros](FR-AutoLoad)
- [API Manual et Inspector](FR-API-Manual)
- [Compilation et tests](FR-Build-and-Testing)
- [Dépannage](FR-Troubleshooting)

## Présentation

**ClassicUO — Bad Newbie & Yoko Injection Edition** est une version non officielle pour Windows x64. Elle regroupe ClassicUO, les réglages Bad Newbie, le Runtime Yoko Injection, une IDE Eclipse Theia séparée et un manuel API généré à partir de l’enregistrement réel du Runtime.

Les données du jeu Ultima Online ne sont pas incluses. Ce projet n’est pas un produit officiel d’Electronic Arts, de Broadsword, d’Ultima Online ou de l’équipe ClassicUO.

## Contenu de l’archive

- `client` — client complet prêt à lancer avec Yoko;
- `project` — sources de l’édition complète;
- `client-without-yoko` — client Bad Newbie sans Yoko;
- `project-without-yoko` — sources sans Yoko;
- `open-font-pack` — polices facultatives sous licences ouvertes;
- `verification` — rapports de compilation et de tests.

## Installation

1. Extrayez l’archive de la build dans un dossier accessible en écriture.
2. Choisissez `client` ou `client-without-yoko`.
3. Lancez `ClassicUO.exe`.
4. Sélectionnez votre dossier de données Ultima Online obtenu légalement.
5. Configurez le serveur et le compte.

Comparez le SHA-256 de l’archive avec la valeur du fichier `.sha256.txt` adjacent.

## Bad Newbie

Ouvrez **Options → Bad Newbie**. Cette page propose:

- portée de visibilité et ligne de territoire;
- contournement des obstacles avec jusqu’à cinq cases supplémentaires;
- indicateurs de lancement séparés pour soi-même, les autres joueurs et les NPC/monstres;
- longueur de barre de `0` à `200` pixels, `0` masquant la barre;
- police, taille et couleur indépendantes pour l’interface, le journal, le chat, les textes overhead, les noms, les dégâts, les tooltips, les cartes hover et les libellés de sort;
- polices `.ttf` et `.otf` dans le dossier `Fonts`;
- cartes au survol pour personnages, objets, backpack, conteneurs imbriqués, équipement et tuiles;
- Info Bar, AutoLoot, AutoBuy et AutoSell.

Avec **Use original game/source color**, changer la police conserve le hue UO dynamique d’origine au lieu de rendre le texte noir.

Les cartes hover n’affichent que les données réellement disponibles: nom du serveur, étiquette locale, serial, graphic/body/tile ID, hue, quantité, coordonnées, conteneur, layer et propriétés reçues. Les valeurs serveur cachées ne sont jamais inventées.

## Yoko Runtime

Le point d’entrée Yoko BASIC est:

```vb
SUB Main()
    UO.Print('Yoko démarré')
END SUB
```

Le document entier est indexé dès son ouverture ou sa modification. Il n’est pas nécessaire de le faire défiler jusqu’en bas. Plusieurs scripts peuvent fonctionner en parallèle avec des états indépendants.

Utilisez `UO.Wait(...)` dans les longues boucles afin de laisser l’interface répondre.

## Yoko IDE

L’IDE utilise **Eclipse Theia** avec Monaco. Elle comprend Explorer, Editor, Outline, Problems, Output, Debug Console, API Inspector, Variables, Watch, Call Stack et API Manual.

État du script: vert — en cours, jaune — en pause, noir/couleur normale du thème — sélectionné et arrêté.

| Action | Touche |
| --- | --- |
| Exécuter le script actuel | `F5` |
| Démarrer `SUB Main` sans débogage | `Ctrl+F5` |
| Démarrer le débogage | `F4` |
| Valider | `F6` |
| Pause/reprise | `F7` |
| Continuer | `F8` |
| Point d’arrêt | `F9` |
| Step Over | `F10` |
| Step Into | `F11` |
| Step Out | `Shift+F11` |
| Arrêter | `Shift+F5` |
| Redémarrer le débogage | `Ctrl+Shift+F5` |
| Documentation du symbole | `Ctrl+F1` |

Les commandes pas à pas sont actives quand le débogueur est arrêté sur une instruction. La ligne courante est surlignée.

## AutoLoad et macros

Les fichiers AutoLoad se trouvent directement dans `Autoload`; les scripts ordinaires sont dans `Autoload\Scripts`. Extensions acceptées: `.sc`, `.inj`, `.bas` et `.txt`.

Choisissez le fichier actif dans **Options → Yoko Injection**. Le choix est enregistré séparément pour chaque personnage. À l’entrée dans le jeu, seul `SUB Main()` du fichier choisi est lancé.

Dans **Options → Macros → Classic**:

- **Yoko Auto Load** liste les procédures du fichier sélectionné et permet de les associer à une touche;
- **Yoko Example** enregistre un script complet `SUB Main() ... END SUB` dans le profil normal des macros.

Un nouveau fichier IDE est enregistré dans `Autoload\Scripts`; un fichier ouvert est réenregistré à son emplacement d’origine.

## API Manual

L’enregistrement Runtime est l’unique source de vérité. Le manuel affiche les signatures réelles, paramètres, valeurs par défaut, retour/effet, valeurs autorisées, route de données et exemples Yoko. Les `SUB` et `FUNCTION` utilisateur restent dans Outline.

Audit API: aucun élément manquant ou non enregistré, aucune signature invalide, aucun doublon et aucun exemple invalide.

## Dépannage rapide

- Manual vide: vérifiez l’intégrité du client complet et n’ajoutez pas d’anciens fichiers IDE.
- `Already running: Main`: arrêtez l’instance active avant de relancer.
- F10/F11 inactifs: lancez Debug et arrêtez-vous sur un breakpoint.
- Interface figée: ajoutez `UO.Wait(...)` aux boucles.
- Indicateur NPC absent: vérifiez l’option NPC/Monster, la longueur, la visibilité et les événements fournis par le serveur.

Vérifiez les règles de votre serveur avant toute automatisation. Ne publiez jamais vos identifiants, profils privés, journaux ou données de jeu protégées.

<!-- LOCALIZED-NAVIGATION:START -->
**Navigation:**
- [Guide](Manual-FR)
- [Installation](FR-Installation)
- [Bad Newbie](FR-Bad-Newbie)
- [Runtime et IDE Yoko](FR-Yoko)
- [AutoLoad et macros](FR-AutoLoad)
- [Manuel API](FR-API-Manual)
- [API Runtime complète](Runtime-API-Manual)
- [Compilation et tests](FR-Build-and-Testing)
- [Dépannage](FR-Troubleshooting)
- [Langues](Languages)

**Age of Power:**
- [Présentation](FR-Age-of-Power)
- [Commandes du serveur](FR-Age-of-Power-Console-Commands)
- [Quêtes](FR-Age-of-Power-Quests)
- [Artisanat](FR-Age-of-Power-Crafting)
- [Ressources](FR-Age-of-Power-Resources)
- [Catalogue des objets](FR-Item-Guide-Age-of-Power)
<!-- LOCALIZED-NAVIGATION:END -->
