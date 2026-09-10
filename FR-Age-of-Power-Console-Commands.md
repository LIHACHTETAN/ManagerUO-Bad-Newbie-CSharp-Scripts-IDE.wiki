# Age of Power — commandes console des joueurs

<!-- LOCALIZED-NAVIGATION:START -->
**Navigation:**
- [Guide](Manual-FR)
- [Installation](FR-Installation)
- [Bad Newbie](FR-Bad-Newbie)
- [Runtime et IDE Basic](FR-Basic)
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

## Fonctionnement de ces commandes

Les commandes Age of Power sont des phrases prononcées par le personnage dans le jeu. ClassicUO les envoie au serveur comme des paquets de parole ordinaires, puis le serveur détermine si la chaîne est une commande ou un message normal. Elles ne font pas partie de l’API Runtime de Basic IDE et ne doivent pas être ajoutées au [Manuel API Basic](FR-API-Manual).

Utilisez l’apostrophe ASCII ordinaire `'` comme préfixe afin de pouvoir copier les commandes sans erreur.

### Saisie manuelle

Ouvrez la ligne de saisie du jeu, entrez la commande complète et appuyez sur `Enter` :

```text
'pc status
```

### Appel depuis un script Basic

Utilisez `UO.Say` afin que la chaîne soit envoyée au serveur sous forme de parole :

```basic
SUB Main()
    UO.Say("'pc status")
END SUB
```

N’utilisez pas l’appel local `UO.Exec(...)` pour une commande serveur ; il est destiné aux commandes du Runtime Basic.

## Commandes principales

| Commande ou phrase | Fonction |
| --- | --- |
| `bank` | Ouvre le coffre bancaire personnel du personnage près d’un banquier. |
| `guards` | Appelle un garde contre un Murderer ou un Criminal dans une Guard Zone urbaine. |

## Vendeurs

Remplacez `<name>` par le nom exact du NPC vendeur.

| Commande ou phrase | Fonction et conditions |
| --- | --- |
| `<name> buy` | Ouvre la liste des marchandises du NPC proche. |
| `<name> sell` | Affiche les objets du backpack que le NPC accepte d’acheter. |
| `<name> balance` | Affiche le solde financier de votre propre vendeur. |
| `<name> gold` | Récupère l’or gagné par votre propre vendeur. |
| `<name> deed` | Retire votre propre vendeur ; cette action exige 40 000 gold sur le compte bancaire et déplace les objets invendus vers la banque. |
| `'pc allprice` | Définit le prix de toutes les marchandises du sac. |

## Commandes générales

| Commande | Fonction |
| --- | --- |
| `'time` | Affiche l’heure actuelle. |
| `'name` | Affiche le nom. |
| `'where` | Affiche les coordonnées actuelles du personnage. |
| `'changepack` | Change le backpack principal ; le nouveau backpack doit se trouver dans celui qui est utilisé actuellement. |
| `'rstats <radius>` | Affiche le nombre d’objets dans le rayon indiqué. |
| `'allnames` | Aucune description n’est indiquée. |
| `'resend` | Actualise l’écran ; utilisez cette commande lorsque les textures s’affichent incorrectement. |

## Communication

| Commande ou préfixe | Fonction |
| --- | --- |
| `! <text>` | Yell. Portée : `SumStat / 10` pas. |
| `; <text>` | Whisper. Portée : quelques pas ou `SumStat / 100`. |
| `'asay <text>` | Envoie un message à tous les membres des guildes alliées. |
| `'gsay <text>` | Envoie un message aux membres connectés de votre guilde. |
| `'rsay <text>` | Envoie un message aux membres de votre race : hobbits, elfes, nains, drow, vampires et orcs. |

## Artisanat

| Commande | Fonction |
| --- | --- |
| `'pc craft <number>` | Après une tentative réussie, répète la fabrication de l’objet sélectionné le nombre de fois indiqué. |
| `'craftcreate 0` | Détruit les objets fabriqués pour économiser des ressources pendant l’entraînement. |
| `'craftcreate 1` | Conserve de nouveau les objets fabriqués. |
| `'pc craft pack` | Sélectionne le sac destiné aux objets fabriqués. Limite : 241 objets par sac. |

## Personnage et compétences

| Commande | Fonction |
| --- | --- |
| `'pc heal self` | Utilise des bandages sur le personnage. |
| `'pc heal lt` | Utilise des bandages sur la last target. |
| `'pc quaf <type>` | Boit le type de potion indiqué : `agile`, `cure`, `expl`, `heal`, `ns`, `posion`, `refresh`, `str`, `mana` ou `lsd`. Les formes acceptées comprennent `quaf` et `posion`. |
| `'pc follow start` | Sélectionne une cible à suivre ; un nouvel appel arrête le suivi. |
| `'pc recharge on` / `'pc recharge off` | Active ou désactive la recharge des runes pendant Mark. Probabilité : 30%. |
| `'pc repeat on` / `'pc repeat off` | Active ou désactive la répétition automatique de la collecte de ressources. |
| `'pc autoarm on` / `'pc autoarm off` | Active ou désactive le rééquipement automatique de l’arme après `pc heal` et `pc quaf`. |
| `'pc mine <direction>` | Extrait du minerai dans la direction choisie par rapport au personnage : `center\|n\|s\|e\|w\|ne\|se\|sw\|ne`. |
| `'pc <skill>` | Utilise une compétence avec son nom complet ou l’une des abréviations du tableau suivant. |

### Noms et abréviations des compétences

| Compétence | Formes acceptées |
| --- | --- |
| Anatomy | `ANATOMY`, `ANAT` |
| Animal Lore | `ANIMALLORE`, `ANLORE`, `ANL` |
| Animal Taming | `TAMING`, `TAME` |
| Arms Lore | `ARMSLORE`, `ARLORE`, `ARL` |
| Begging | `BEGGING`, `BEG` |
| Blacksmithing | `BLACKSMITHING`, `BLACKSMITH`, `BS` |
| Cartography | `CARTOGRAPHY`, `CT`, `CART` |
| Detecting Hidden | `DETECTINGHIDDEN`, `DETECTH`, `DH` |
| Enticement | `ENTICEMENT`, `ENT` |
| Evaluating Intelligence | `EVALUATINGINTEL`, `EVALINT`, `EI` |
| Forensic Evaluation | `FORENSICS`, `FR` |
| Hiding | `HIDING`, `HIDE` |
| Inscription | `INSCRIPTION`, `INSCRIPT`, `INSCR` |
| Item Identification | `ITEMID`, `II` |
| Meditation | `MEDITATION`, `MED` |
| Peacemaking | `PEACEMAKING`, `PM` |
| Poisoning | `POISONING`, `POISON` |
| Provocation | `PROVOCATION`, `PROV` |
| Remove Trap | `REMOVETRAPS`, `RTRAP`, `REMOVET`, `RT` |
| Spirit Speak | `SPIRITSPEAK`, `SPIRITS`, `SPIRIT`, `SS` |
| Stealing | `STEALING`, `STEAL` |
| Stealth | `STEALTH`, `STLTH` |
| Taste Identification | `TASTEID`, `TASTE` |
| Tracking | `TRACKING`, `TRACK` |

## Prison et caractéristiques

| Commande ou phrase | Fonction |
| --- | --- |
| `jail time left` | Affiche le temps de prison restant en secondes lorsque le personnage est emprisonné. |
| `i want to be weakened` | Réduit Strength de un près d’un NPC humanoïde bleu. |
| `i want to be slower` | Réduit Dexterity de un près du NPC approprié. |
| `i want to be stupid` | Réduit Intelligence de un près du NPC approprié. |
| `i want to lock my <str\|dex\|int>` | Bloque la progression de la caractéristique choisie. |
| `i want to unlock my <str\|dex\|int>` | Débloque la progression de la caractéristique choisie. |

Le serveur peut traiter plusieurs répétitions d’une commande de réduction après un délai. Ne la répétez pas sans contrôle : cinq répétitions peuvent réduire la caractéristique de cinq points.

## Contrôle des animaux

Remplacez `<name>` par le nom de l’animal.

| Phrase | Fonction |
| --- | --- |
| `<name> come` | Appelle l’animal auprès de vous. |
| `<name> kill` | Ordonne à l’animal d’attaquer la cible sélectionnée. |
| `<name> follow` | Ordonne à l’animal de suivre son propriétaire. |
| `<name> stop` | Arrête l’animal. |
| `<name> release` | Libère l’animal. |
| `<name> transfer` | Transfère l’animal à un autre propriétaire au moyen d’un curseur de cible. |

## Contrôle de la maison

Prononcez ces phrases dans votre maison, puis sélectionnez l’objet requis avec le curseur de cible qui apparaît.

| Phrase | Fonction |
| --- | --- |
| `I wish to lock this down` | Verrouille un objet dans la maison. |
| `I wish to secure this` | Rend un conteneur accessible uniquement au propriétaire et à ses amis. |
| `I wish to release this` | Libère un objet verrouillé ou sécurisé. |
| `I wish to remove this` | Retire l’objet sélectionné de la maison conformément aux règles du serveur. |

## Contrôle du navire

| Phrase | Fonction |
| --- | --- |
| `Forward` | Commence à avancer. |
| `Backward` | Commence à reculer. |
| `Turn left` | Tourne à gauche. |
| `Turn right` | Tourne à droite. |
| `Turn around` | Fait pivoter le navire de 180 degrés. |
| `One left` | Se déplace d’une case vers la gauche. |
| `One right` | Se déplace d’une case vers la droite. |
| `Drop anchor` | Jette l’ancre et arrête le navire. |
| `Raise anchor` | Relève l’ancre. |
| `Convert to deed` | Reconvertit le navire en deed. |

## Compte bancaire

Ces commandes fonctionnent près d’un banquier.

| Commande | Fonction et conditions |
| --- | --- |
| `'bank add` | Sélectionne de l’or et le dépose sur le compte bancaire ; frais : 1%. |
| `'bank withdraw` | Retire de l’or du compte ; frais : 4%. |
| `'bank balance` | Affiche le solde du compte. |
| `'bank bill <number>` | Crée un chèque du montant indiqué ; coût : 250 gold. |

## Guilde

Ces commandes fonctionnent près de la guild stone.

| Commande | Fonction et conditions |
| --- | --- |
| `'guild cloak 1` | Achète une guild cloak ordinaire ; prix : 1 000 gold, dont 50% sont versés au trésor. |
| `'guild cloak 2` | Achète une cloak avec `+5` physical defence et `+5` à toutes les magic resistances ; prix : 10 000 gold, dont 50% sont versés au trésor. |
| `'guild cloak 3` | Possède les mêmes propriétés et le même prix que la variante 2. |
| `'guild cloak 4` | Achète une cloak avec `+9` physical defence et `+9` à toutes les magic resistances ; prix : 100 000 gold, dont 50% sont versés au trésor. |
| `'guild cloak 5` | Possède les mêmes propriétés et le même prix que la variante 2. |
| `'guild pay` | Paie la taxe de guilde. |
| `'guild pay 0` | Paie la totalité de la dette. |
| `'guild pay <number>` | Paie le montant indiqué. |
| `'guild balance` | Affiche le solde du trésor de la guilde. |

### Guild Master uniquement

| Commande | Fonction et conditions |
| --- | --- |
| `'guild tax` | Perçoit la taxe définie auprès de tous les membres. |
| `'guild tax <number>` | Définit la taxe pour tous les membres. |
| `'guild tax <number> <serial>` | Définit la taxe pour un personnage particulier. |
| `'guild showtax` | Affiche le tableau des dettes. |
| `'guild withdraw <number>` | Retire de l’argent du trésor sous forme de chèque. Minimum : 1 000 gold ; coût du chèque : 250 gold. |

## Autres commandes du personnage

| Commande | Fonction |
| --- | --- |
| `'pc status` | Affiche karma, fame, kills, satiété et résistances magiques. |
| `'pc net` | Ouvre les paramètres d’affichage des messages et objets du serveur. |
| `'pc net all on` / `'pc net all off` | Active ou désactive tous les messages système. |
| `'pc norrobe on` / `'pc norrobe off` | Active ou désactive la résurrection dans une resurrection robe. La forme `norrobe` est conservée. |
| `'pc lock <password>` | Verrouille l’accès du personnage à la banque. Ne placez jamais le mot de passe dans le Wiki ou dans un script. |
| `'pc unlock <password>` | Déverrouille l’accès à la banque. Ne placez jamais le mot de passe dans le Wiki ou dans un script. |

Voir aussi : [Age of Power](FR-Age-of-Power), [quêtes](FR-Age-of-Power-Quests), [artisanat et ressources](FR-Age-of-Power-Crafting), [guide en français](Manual-FR).

<!-- LOCALIZED-NAVIGATION:START -->
**Navigation:**
- [Guide](Manual-FR)
- [Installation](FR-Installation)
- [Bad Newbie](FR-Bad-Newbie)
- [Runtime et IDE Basic](FR-Basic)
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
