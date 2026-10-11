[Українська](API-UO-MassMove) · [Русский](RU-API-UO-MassMove) · [English](EN-API-UO-MassMove) · [Deutsch](DE-API-UO-MassMove) · [Français](FR-API-UO-MassMove) · [Italiano](IT-API-UO-MassMove) · [Español](ES-API-UO-MassMove) · [繁體中文](ZH-TW-API-UO-MassMove) · [日本語](JA-API-UO-MassMove) · [한국어](KO-API-UO-MassMove)

# UO.MassMove

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.MassMove();
void UO.MassMove(object? arg0);
void UO.MassMove(object? arg0, object? arg1);
void UO.MassMove(object? arg0, object? arg1, object? arg2);
void UO.MassMove(object? arg0, object? arg1, object? arg2, object? arg3);
void UO.MassMove(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
```

Permet un transfert de masse unique d'éléments du type sélectionné. Après avoir activé MassMove, faites glisser un élément approprié avec la souris : le conteneur source en est déterminé. D'autres éléments de ce type provenant de la même source suivent automatiquement. Le troisième paramètre est TYPE/Graphic, pas le ID de l'élément. Tous les formulaires incluent l'attente du premier transfert manuel ; la destination explicite précise où il ira.

## Paramètres

- `delay` — Le premier paramètre est le délai entre les demandes de transfert en millisecondes, un entier compris entre 0 et 2147483647. 350 signifie 0,35 secondes. Avec 0, pas plus d'un prochain report n'est envoyé par image de jeu. Aucun délai n'est ajouté à GrabDelay. Une valeur négative désactive le mode et efface la file d'attente ; pour l'extinction, une notation claire UO.MassMove() est préférable.
- `quantity` - Le deuxième paramètre est la limite TOTALE des éléments individuels (éléments), y compris le premier transfert manuel. Une pile/pile est considérée comme un article, quelle que soit la quantité à l'intérieur. 50 signifie jusqu'à 50 piles entières ou 50 éléments uniques. La pile n'est PAS divisée à cette limite. 0 ou aucun paramètre - tous les éléments appropriés. Les valeurs négatives ne sont pas autorisées.
- `type` - Le troisième paramètre est le code du type d'élément (Graphique/Type), l'entier 0..65535, par exemple 0x0EED ou la chaîne "0x0EED" pour l'or. Ce n'est PAS serial/ID et PAS le nom AddObject. 0 ou absence détermine le type par le premier transfert manuel. Avec un type explicite, faire glisser un autre type n'active pas la file d'attente ; Le mode continue d'attendre un élément approprié.
- `destination` — Le quatrième paramètre est le but. La série du coffre (numéro/chaîne hexadécimale) ou le nom stocké AddObject sélectionne le conteneur ; X/Y est une place à l'intérieur de sa fenêtre. backpack, self et my sélectionnent le sac à dos du personnage actuel, également avec les coordonnées à l'intérieur du sac à dos. ground ou 0 sélectionne le terrain : X/Y/Z - position absolue sur la carte, les trois paramètres sont requis. lastcontainer — dernier conteneur ouvert ; lastobject, lasttarget, lastcorpse, finditem, laststatus sont valides s'ils pointent vers un conteneur disponible. receiving et catchbag sélectionnent le conteneur SetCatchBag installé, et s'il n'est pas installé, le sac à dos. self/my signifie ici le sac à dos, bien que GetX(self) indique la position du personnage. Les noms sont comparés sans tenir compte de la casse ; un nom inconnu ou pas encore défini donne une erreur plutôt que de laisser tomber l'objet au sol. Sans destination, la localisation est mémorisée dès la première remise à zéro manuelle : vous pouvez déposer l'échantillon soit à l'intérieur du conteneur, soit au sol. Pour la terre, le monde X/Y/Z de la première réinitialisation est mémorisé.
- `x` — Cinquième paramètre. Pour un conteneur, les coordonnées à l'intérieur du conteneur ; -1 ou 65535 signifie placement automatique. Pour les terres, les coordonnées absolues de la carte, de 0 à 65535. Pour un formulaire sans X/Y/Z, -1 est utilisé dans un conteneur explicite.
- `y` — Sixième paramètre. Pour un conteneur - les coordonnées à l'intérieur du conteneur, -1/65535 pour le placement automatique ; pour le sol - la coordonnée absolue de la carte 0..65535. Pour un formulaire sans coordonnées dans un conteneur explicite, utilisez -1.
- `z` — Le septième paramètre est la hauteur de destination, entier -128..127. Le conteneur contient généralement 0 ; au sol indiquent la hauteur réelle. Dans la forme courte, la hauteur et X/Y sont issus du transfert manuel.

## Valeur de retour

void : aucune valeur. Activer MassMove signifie activer l'attente de transfert manuel. La ligne Total indique le nombre d'éléments individuels pour lesquels des demandes ont été envoyées, y compris le premier. Une pile est considérée comme un élément ; le résultat ne confirme pas l'acceptation de chaque demande par le serveur.

## Comportement

- Les formulaires avec les arguments 0, 1, 2, 3, 4 et 7 sont enregistrés. X/Y/Z sont spécifiés uniquement ensemble. Les formulaires avec les arguments 5, 6 ou 8 ne sont pas pris en charge. Commande : délai, quantité, type, destination, x, y, z.
- Activez le mode de capture de la souris AVANT. Le premier transfert manuel est considéré comme un élément : la pile de 1000 est entièrement transférée et ne consomme qu'un seul espace de la limite 50. Le mode activé prend des piles complètes sans boîte de dialogue fractionnée. Si une partie de la pile a été prélevée avant inclusion, le transfert est refusé : remettez la partie et recommencez.
- Une activation fait référence à un transfert manuel. Après avoir sélectionné un échantillon, le mode de sélection est désactivé ; la file d'attente restante est traitée automatiquement. Un appel normal à MoveItem depuis un autre script ne compte pas comme une sélection manuelle d'échantillons.
- Le type Graphique est comparé. La couleur n'est pas filtrée dans cette commande. Seul le contenu direct du conteneur source est traité ; Les sacs fermés ne s'ouvrent pas. Les nouveaux éléments qui apparaissent après la création de la file d'attente n'y sont pas ajoutés. Si l'échantillon reposait au sol, les objets chargés du même type dans le rayon de capture sont pris en compte.
- La quantité est la limite supérieure des demandes. La commande ne réessaye pas automatiquement les transferts rejetés par le serveur. Si le serveur tombe en panne, la destination n'est pas disponible, le personnage meurt ou s'il est impossible de prendre l'élément suivant, l'opération est terminée. Lorsque le curseur est occupé, la file d'attente attend jusqu'à 5 secondes pour se libérer.
- UO.MassMove() désactive le mode et annule la file d'attente restante. UO.TerminateAll() et quitter le personnage l'annule également. Une demande déjà envoyée n'est pas annulée par annulation. La file d'attente est exécutée par le client après le retour de la commande ; la ligne suivante du script ne signifie pas que le serveur a déjà terminé le transfert.
- Pour migrer complètement différents types de contenu, utilisez EmptyContainer. Pour transporter un objet spécifique - MoveItem. Les huit arguments source, type, couleur, destination, x, y, z, délai font référence à MoveItems, et non à MassMove.
- Appeler correctement et à plusieurs reprises la même commande, alors que le mode attend toujours le premier glissement de la souris, désactive l'attente : Désactiver MassMove/MassPriceMove apparaît directement dans la fenêtre de jeu. L'appel suivant réactive le mode. Après le premier transfert, utilisez le formulaire sans argument pour arrêter la file d'attente restante. Les demandes déjà envoyées ne sont pas annulées.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Activer le transfert de la souris sans limiter le nombre - script direct

**Paramètres et déroulement de l’exécution :**

- delay=350 : Les requêtes suivantes sont séparées d'au moins 350 ms. quantité=0 : Il n'y a pas de limite supérieure d'utilisateurs.
- type, destination et X/Y/Z ne sont pas transmis. Après avoir activé MassMove, faites glisser l'échantillon du sac vers le coffre : le type et la source en sont extraits, la destination est celle du lieu de dépôt.
- Si l'échantillon est de l'or, les piles d'or chargées du même conteneur d'origine sont déplacées. Les objets d'autres types restent. Print explique uniquement l'action manuelle ultérieure.

```csharp
UO.MassMove(350, 0);
UO.Print("Drag one sample item to the destination container");
```

### 2. Transférer 50 des piles entières depuis 100 - fonction de script

**Paramètres et déroulement de l’exécution :**

- le délai définit 350 ms. Le total est transmis au deuxième paramètre de quantité et limite l'opération ENTIÈRE 50 aux éléments individuels.
- Si la source contient des 100 piles du même type, des 50 piles entières seront transférées : la première manuelle et une autre 49. Chaque pile peut contenir un montant différent ; cela n'affecte pas le compteur. S'il s'agit d'éléments uniques, les éléments uniques 50 sont transférés.
- Il n'y a pas d'autres options : la première capture et l'affectation sont sélectionnées par la souris après appel.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var delay = 350;
    var total = 50;
    UO.MassMove(delay, total);
    return null;
}
```

### 3. Sélectionnez le type d'or et configurez le coffre à l'avance - classe de scénario

**Paramètres et déroulement de l’exécution :**

- goldType - TYPE or, pas ID une pile séparée. AddObject sauvegarde serial du coffre dans le coffre ; remplacez 0x40005678 par votre ID.
- delay=350 ms, quantité=50 articles individuels, type=0x0EED, destination=coffre. La limite inclut la première pile et pas plus de 49 ; le tout.
- x=-1 et y=-1 définissent le placement automatique dans la poitrine, z=0. Ce sont tous les sept paramètres.
- La file d'attente commencera après avoir fait glisser manuellement l'or. Son sac d'origine deviendra la source. Un coffre explicite remplace l'emplacement de réinitialisation de la souris ; un élément d'un autre type ne démarre pas la file d'attente.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var goldType = "0x0EED";
        UO.AddObject("chest", "0x40005678");
        UO.MassMove(350, 50, goldType, "chest", -1, -1, 0);
        UO.Print("Now drag one gold stack from the source bag");
        return null;
    }
}
```

### 4. Sélectionnez un échantillon avec la souris, mais définissez le terrain à l'avance - script direct

**Paramètres et déroulement de l’exécution :**

- delay=350 ms, quantité=0 — tous les éléments appropriés. type=0 prend le type du futur transfert manuel.
- destination=0 signifie terre, donc le triple complet x, y, z est donné. GetX/GetY/GetZ renvoie ici la position actuelle du personnage.
- Après avoir appelé, récupérez et déposez l'échantillon avec la souris. La commande l'enverra ainsi que les autres éléments correspondants aux coordonnées spécifiées, même si la souris était sur le conteneur. Le serveur vérifie la disponibilité du terrain.

```csharp
var x = UO.GetX();
var y = UO.GetY();
var z = UO.GetZ();
UO.MassMove(350, 0, 0, 0, x, y, z);
```

### 5. Déplacez jusqu'à dix objets d'un type connu dans un sac à dos - fonction de script

**Paramètres et déroulement de l’exécution :**

- delay=500 — une demi-seconde ; quantité=10 - dix éléments/piles individuels pour l'ensemble de l'opération.
- type=0x0F7A – type graphique de l'élément. Veuillez indiquer votre type ; le numéro de série du formulaire 0x40001234 n'est pas autorisé ici.
- destination=backpack — le sac à dos du personnage. Les coordonnées ne sont pas transmises, donc x=-1, y=-1, z=0 sont utilisés à l'intérieur.
- La source est sélectionnée en transférant d'abord manuellement un élément approprié. Si la source est déjà un sac à dos, choisissez un autre sac source pour un transport utile.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.MassMove(500, 10, "0x0F7A", "backpack");
    UO.Print("Drag one matching item from the source chest");
    return null;
}
```

### 6. Sélectionner une place à l'intérieur d'un coffre en fonction d'un objet déjà posé - classe de scénario

**Paramètres et déroulement de l’exécution :**

- Tout d’abord, placez manuellement l’objet à l’emplacement souhaité dans le coffre. Le premier AddObject sélectionne le coffre lui-même et le stocke ID dans le coffre. Le second sélectionne l'élément à l'intérieur et stocke ID dans position_sample.
- GetX/GetY pour un élément à l'intérieur d'un conteneur renvoie ses coordonnées à l'intérieur de ce conteneur. Ils ne dépendent pas de l'endroit où se trouve la fenêtre du coffre sur l'écran.
- delay=350 ms, quantité=50 éléments entiers, type=0 déterminé par le futur transfert manuel depuis la source, destination=chest.
- x et y définissent l'emplacement sélectionné à l'intérieur du coffre, le dernier z=0. L'objet position_sample sert uniquement à lire les coordonnées ; la source et le type à migrer sont déterminés par une migration manuelle ultérieure.
- Pour un sac à dos, remplacez le coffre par backpack ou self. Pour le terrain, utilisez ground et les coordonnées cartographiques telles que UO.GetX(), UO.GetY(), UO.GetZ() sans arguments pour la position actuelle du personnage.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        UO.Print("Select the destination chest");
        UO.AddObject("chest");
        UO.Print("Select an item already at the desired position inside that chest");
        UO.AddObject("position_sample");
        var x = UO.GetX("position_sample");
        var y = UO.GetY("position_sample");
        UO.MassMove(350, 50, 0, "chest", x, y, 0);
        UO.Print("Drag one source item to start the transfer");
        return null;
    }
}
```

### 7. Du coffre au sol : sélectionnez un endroit avec la souris - script direct

**Paramètres et déroulement de l’exécution :**

- delay=350 — au moins 350 ms entre les requêtes suivantes. quantité=50 - jusqu'à 50 articles individuels/piles entières, y compris un échantillon ; ce ne sont pas des unités 50 de la même pile.
- Après avoir activé MassMove, récupérez l'objet dans le coffre ouvert et placez-le au sol avec votre souris. Son type et sa poitrine originale sont déterminés par le motif ; Les destinations mondiales X/Y/Z sont mémorisées à l'emplacement de cette réinitialisation.
- Les objets chargés restants du même type dans ce coffre sont envoyés au même point au sol. Le contenu des sacs emboîtés et autres types n'est pas affecté. Pour tous les éléments correspondants, remplacez 50 par 0.
- MassMove n'a pas de valeur de retour. La procédure se termine une fois le mode activé, la file d'attente continue de fonctionner dans le client. Le message final compte les demandes envoyées, pas les confirmations du serveur. Pour annuler la file d'attente restante, appelez UO.MassMove().

```csharp
UO.MassMove(350, 50);
UO.Print("Drag one item from the chest onto the ground");
```
