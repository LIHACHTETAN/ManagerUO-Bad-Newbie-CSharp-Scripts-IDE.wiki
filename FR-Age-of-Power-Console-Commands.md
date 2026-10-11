[Українська](Age-of-Power-Console-Commands) · [Русский](RU-Age-of-Power-Console-Commands) · [English](EN-Age-of-Power-Console-Commands) · [Deutsch](DE-Age-of-Power-Console-Commands) · [Français](FR-Age-of-Power-Console-Commands) · [Italiano](IT-Age-of-Power-Console-Commands) · [Español](ES-Age-of-Power-Console-Commands) · [繁體中文](ZH-TW-Age-of-Power-Console-Commands) · [日本語](JA-Age-of-Power-Console-Commands) · [한국어](KO-Age-of-Power-Console-Commands)

# Age of Power - équipes de joueurs sur console

[Age of Power](FR-Age-of-Power) · [Sources](FR-Age-of-Power-Sources)

[Quelles sont ces commandes](#quelles-sont-ces-commandes-) · [Commandes de base](#commandes-de-base) · [Commerçants](#marchands) · [Commandes générales](#commandes-générales) · [Communication](#communication) · [Artisanat](#artisanat) · [Caractère et compétences](#caractère-et-compétences) · [Prison et statistiques](#prison-et-statistiques) · [Gestion des animaux](#gestion-des-animaux) · [Gestion de la maison](#gestion-de-la-maison) · [Gestion des navires](#contrôle-des-navires) · [Compte bancaire](#compte-bancaire) · [Guilde](#guilde) · [Autres commandes personnage](#autres-commandes-de-caractères)


> La liste est normalisée pour la copie et ne décrit pas l'implémentation interne du serveur.

## Quelles sont ces commandes ?

Les commandes Age of Power sont des phrases que le personnage prononce dans le jeu. ClassicUO les envoie au serveur sous forme de paquet vocal normal, et le serveur décide si la ligne est une commande ou un discours normal. Ils ne sont pas inclus dans le Runtime API C# Scripts IDE et ne doivent pas être ajoutés au [Runtime API Manual](FR-Runtime-API-Manual).

Dans la liste originale, le caractère typographique `‘` est utilisé comme préfixe. Pour la copie, l'apostrophe ASCII habituelle `'` est utilisée ici.

### Saisie manuelle

Ouvrez la ligne de saisie du jeu, écrivez la commande entière et appuyez sur `Enter` :

```text
'pc status
```


Utilisez `UO.Say` pour vous assurer que la ligne est envoyée au serveur sous forme vocale :




## Commandes de base

| Commande/expression | Destination |
| --- | --- |
| `bank` | Près du banquier, il ouvre un coffre-fort bancaire personnel. |
| `guards` | Dans la zone de garde de la ville, un garde est appelé contre les meurtriers et les criminels. |

## Marchands

Remplacez `<имя>` par le nom exact du commerçant NPC.

| Commande/expression | Objet et conditions |
| --- | --- |
| `<имя> buy` | Ouvrez une liste de produits NPC à proximité. |
| `<имя> sell` | Afficher les articles de backpack que NPC est prêt à acheter. |
| `<имя> balance` | Découvrez la situation financière de votre propre commerçant. |
| `<имя> gold` | Prenez l'or gagné auprès de votre propre marchand. |
| `<имя> deed` | Supprimez votre propre marchand ; l'exigence 40 000 d'or est spécifiée sur le compte bancaire et les articles invendus sont transférés à la banque. |
| `'pc allprice` | Fixez un prix pour tous les articles du sac. |

## Commandes générales

| Équipe | Destination |
| --- | --- |
| `'time` | Afficher l'heure actuelle. |
| `'name` | Afficher le nom. |
| `'where` | Afficher les coordonnées actuelles du personnage. |
| `'changepack` | Changer le principal backpack ; le nouveau backpack doit être dans l'actuel. |
| `'rstats <radius>` | Afficher le nombre de choses dans un rayon donné. |
| `'allnames` | La commande est présente dans la liste, mais sa description n'y est pas indiquée. |
| `'resend` | Actualiser l'écran ; dans l'aide, il est recommandé pour les erreurs d'affichage des textures. |

## Communication

| Commande/préfixe | Destination |
| --- | --- |
| `! <текст>` | Crier : crier. Plage - Pas `SumStat / 10`. |
| `; <текст>` | Chuchoter : murmurer. Portée - plusieurs étapes ou `SumStat / 100`. |
| `'asay <текст>` | Message à tous les membres des guildes alliées. |
| `'gsay <текст>` | Message aux membres de votre guilde qui sont en ligne. |
| `'rsay <текст>` | Un message aux membres de sa propre race ; les hobbits, les elfes, les nains, les drows, les vampires et les orcs sont répertoriés. |

## Artisanat

| Équipe | Destination |
| --- | --- |
| `'pc craft <число>` | Après une tentative réussie, répétez la production de l'élément sélectionné le nombre de fois spécifié. |
| `'craftcreate 0` | Détruisez les choses créées ; la description définit cela comme un mode d'économie de ressources lors de la formation. |
| `'craftcreate 1` | Quittez à nouveau les choses créées. |
| `'pc craft pack` | Sélectionnez un sac pour stocker les éléments créés. Limite - 241 article par sac. |

## Caractère et compétences

| Équipe | Destination |
| --- | --- |
| `'pc heal self` | Offrez-vous des bandages. |
| `'pc heal lt` | Traitez avec les derniers bandages cibles. |
| `'pc quaf <тип>` | Buvez le type de potion indiqué. Types disponibles : `agile`, `cure`, `expl`, `heal`, `ns`, `posion`, `refresh`, `str`, `mana`, `lsd`. La commande est saisie exactement sous la forme `quaf` et le type de poison est saisi sous la forme `posion`. |
| `'pc follow start` | Choisissez un objectif à suivre ; un appel répété cesse de suivre. |
| `'pc recharge on` / `'pc recharge off` | Activez ou désactivez le mode de recharge des runes pour Mark. la chance indiquée est 30%. |
| `'pc repeat on` / `'pc repeat off` | Activez ou désactivez l'extraction de ressources à répétition automatique. |
| `'pc autoarm on` / `'pc autoarm off` | Activer ou désactiver l'équipement automatique des armes après `pc heal` et `pc quaf`. |
| `'pc mine <направление>` | Extrayez le minerai dans la direction sélectionnée par rapport au personnage. La liste s'écrit `center\|n\|s\|e\|w\|ne\|se\|sw\|ne` ; répéter `ne` est conservé car l'option `nw` n'est pas spécifiée. |
| `'pc <skill>` | Utilisez la compétence par son nom complet ou l'abréviation spécifiée dans le tableau suivant. |

### Noms et abréviations des compétences

| Compétence | Options valides |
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
| Identification de l'article | `ITEMID`, `II` |
| Meditation | `MEDITATION`, `MED` |
| Peacemaking | `PEACEMAKING`, `PM` |
| Poisoning | `POISONING`, `POISON` |
| Provocation | `PROVOCATION`, `PROV` |
| Remove Trap | `REMOVETRAPS`, `RTRAP`, `REMOVET`, `RT` |
| Spirit Speak | `SPIRITSPEAK`, `SPIRITS`, `SPIRIT`, `SS` |
| Stealing | `STEALING`, `STEAL` |
| Stealth | `STEALTH`, `STLTH` |
| Identification du goût | `TASTEID`, `TASTE` |
| Tracking | `TRACKING`, `TRACK` |

## Prison et statistiques

| Commande/expression | Destination |
| --- | --- |
| `jail time left` | En prison, affichez le temps restant en secondes. |
| `i want to be weakened` | Diminuez Strength de un près de l'humanoïde bleu NPC. **Important :** la page imprime l'option `weaked`, et dans la description - `weakened` ; La version exacte acceptée par le serveur doit être vérifiée dans le jeu. |
| `i want to be slower` | Diminuez l'Dexterity de un près du NPC approprié. |
| `i want to be stupid` | Diminuez l'Intelligence de un près du NPC approprié. |
| `i want to lock my <str\|dex\|int>` | Bloquez la croissance de la statistique sélectionnée. |
| `i want to unlock my <str\|dex\|int>` | Débloquez la croissance de la statistique sélectionnée. |

Le serveur peut traiter plusieurs tentatives de la commande de rétrogradation avec un délai. Ne le répétez pas aveuglément : il y a un avertissement indiquant que cinq répétitions peuvent réduire la statistique de cinq unités.

## Gestion des animaux

Remplacez `<имя>` par le nom de votre animal.

| Phrase | Destination |
| --- | --- |
| `<имя> come` | Appelez votre animal de compagnie. |
| `<имя> kill` | Ordonnez une attaque sur la cible sélectionnée. |
| `<имя> follow` | Ordre de suivre le propriétaire. |
| `<имя> stop` | Arrêtez l'animal. |
| `<имя> release` | Relâchez l'animal. |
| `<имя> transfer` | Transférez votre animal à un autre propriétaire via Target. |

## Gestion de la maison

Dites des phrases à l'intérieur de votre maison et sélectionnez l'objet souhaité parmi la cible qui apparaît.

| Phrase | Destination |
| --- | --- |
| `I wish to lock this down` | Sécurisez l'objet dans la maison. |
| `I wish to secure this` | Rendre le conteneur accessible uniquement au propriétaire et aux amis. |
| `I wish to release this` | Détachez ou sécurisez. |
| `I wish to remove this` | Supprimez l'élément sélectionné dans la maison selon les règles du serveur. |

## Contrôle des navires

| Phrase | Destination |
| --- | --- |
| `Forward` | Commencez à avancer. |
| `Backward` | Commencez à reculer. |
| `Turn left` | Tourner à gauche. |
| `Turn right` | Tournez à droite. |
| `Turn around` | Faites demi-tour de 180 degrés. |
| `One left` | Déplacez une cellule vers la gauche. |
| `One right` | Déplacez une cellule vers la droite. |
| `Drop anchor` | Jetez l’ancre et arrêtez-vous. |
| `Raise anchor` | Levez l’ancre. |
| `Convert to deed` | Faites rouler le navire à l'acte. |

## Compte bancaire

Ces équipes travaillent à proximité du banquier.

| Équipe | Objet et conditions |
| --- | --- |
| `'bank add` | Choisissez l’or et déposez-le sur votre compte bancaire ; le tarif indiqué est de 1%. |
| `'bank withdraw` | Retirer de l'or du compte ; le tarif indiqué est de 4%. |
| `'bank balance` | Afficher le solde du compte. |
| `'bank bill <число>` | Créez un chèque du montant spécifié ; Le prix indiqué est de 250 or. |

## Guilde

Les équipes travaillent près de la pierre de guilde.

| Équipe | Objet et conditions |
| --- | --- |
| `'guild cloak 1` | Achetez une cape de guilde ordinaire ; le prix indiqué est 1 000 or, 50% - au trésor. |
| `'guild cloak 2` | Achetez une cape avec `+5` défense physique et `+5` pour résister à toute magie ; le prix indiqué est 10 000 or, 50% - au trésor. |
| `'guild cloak 3` | A les mêmes propriétés et prix que l'option 2. |
| `'guild cloak 4` | Achetez une cape avec `+9` défense physique et `+9` pour résister à toute magie ; le prix indiqué est 100 000 or, 50% - au trésor. |
| `'guild cloak 5` | A les mêmes propriétés et prix que l'option 2. |
| `'guild pay` | Payez la taxe de guilde. |
| `'guild pay 0` | Remboursez toutes les dettes. |
| `'guild pay <число>` | Payez le montant spécifié. |
| `'guild balance` | Montrez l'état du trésor de la guilde. |

### Uniquement pour le maître de guilde

| Équipe | Objet et conditions |
| --- | --- |
| `'guild tax` | Supprimez la taxe établie pour tous les participants. |
| `'guild tax <число>` | Fixez une taxe pour tous les participants. |
| `'guild tax <число> <serial>` | Fixez une taxe pour un personnage spécifique. |
| `'guild showtax` | Afficher le tableau de la dette. |
| `'guild withdraw <число>` | Retirez de l'argent du trésor par chèque. Minimum - 1 000 or ; le coût du chèque est de 250 or. |

## Autres commandes de caractères

| Équipe | Destination |
| --- | --- |
| `'pc status` | Montrez le karma, la renommée, les meurtres, la satiété et la résistance magique. |
| `'pc net` | Ouvrez un ensemble de paramètres pour afficher les messages et les objets du serveur. |
| `'pc net all on` / `'pc net all off` | Activez ou désactivez tous les messages système. |
| `'pc norrobe on` / `'pc norrobe off` | Activer ou désactiver la résurrection en robe de résurrection. L'orthographe `norrobe` a été conservée sans correction. |
| `'pc lock <пароль>` | Bloquez l'accès d'un personnage à la banque. Le mot de passe ne peut pas être publié ou stocké dans le Wiki/script. |
| `'pc unlock <пароль>` | Débloquez l'accès à la banque. Le mot de passe ne peut pas être publié ou stocké dans le Wiki/script. |

Voir aussi : [Age of Power](FR-Age-of-Power), [Quêtes](FR-Age-of-Power-Quests), [Artisanat et ressources](FR-Age-of-Power-Crafting), [Sécurité et règles](FR-Security-and-Server-Rules).

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [API](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes)
