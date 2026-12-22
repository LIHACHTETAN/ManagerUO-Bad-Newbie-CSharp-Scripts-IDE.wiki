# Commandes UO 16

<a name="entry-api-uo-grab"></a>

[Українська](UO-Commands-18#entry-api-uo-grab) · [Русский](RU-UO-Commands-18#entry-api-uo-grab) · [English](EN-UO-Commands-14#entry-api-uo-grab) · [Deutsch](DE-UO-Commands-15#entry-api-uo-grab) · [Français](FR-UO-Commands-16#entry-api-uo-grab) · [Italiano](IT-UO-Commands-15#entry-api-uo-grab) · [Español](ES-UO-Commands-15#entry-api-uo-grab) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-grab) · [日本語](JA-UO-Commands-16#entry-api-uo-grab) · [한국어](KO-UO-Commands-16#entry-api-uo-grab)

<a name="entry-api-uo-grab-uograb"></a>
## UO.Grab

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-grab-signatures-c"></a>
### Signatures C

```csharp
int UO.Grab();
int UO.Grab(object? id);
int UO.Grab(object? amount, object? id);
int UO.Grab(object? amount, object? item, object? container);
int UO.Grab(object? amount, object? item, object? container, object? timeout);
```

Transfère un élément vers le conteneur spécifié/récepteur ou ouvre la sélection d'éléments.

<a name="entry-api-uo-grab-paramètres"></a>
### Paramètres

- `id` — Numéro de série/alias de l'article. Sans arguments, la sélection interactive commence ; avec un argument exactement 1 l'unité de cet élément est prise.
- `item` — Numéro de série/alias de l'article. Sans arguments, la sélection interactive commence ; avec un argument exactement 1 l'unité de cet élément est prise.
- `id / item` — Numéro de série/alias de l'article. Sans arguments, la sélection interactive commence ; avec un argument exactement 1 l'unité de cet élément est prise.
- `amount` - Dans les formulaires 2..4 - quantité comme premier argument, puis article. 0 désigne la pile entière selon les règles MoveItem ; ne modifiez pas l'ordre avec le formulaire Grab(item).
- `container` - Formulaires 3/4 uniquement : Affectation explicite. Sans cela - état.ReceivingContainer, si >0, sinon backpack. Les lignes self/my/backpack dans la destination signifient sac à dos ; ground - masse.
- `timeout` - 4 formulaire uniquement, millisecondes. Envoyé à CompactMoveItem en attente de confirmation ; les coordonnées ground sont tirées de self, conteneur - 0xFFFF/0xFFFF/0.

<a name="entry-api-uo-grab-valeur-de-retour"></a>
### Valeur de retour

Indicateur numérique int : 1 — sélection interactive acceptée, ou transfert accepté/confirmé selon la forme sélectionnée ; 0 - échec/aucun élément approprié. Un résultat sans argument ne signifie pas que l'élément a déjà été transféré.

<a name="entry-api-uo-grab-comportement"></a>
### Comportement

- CompactGrab conserve la forme historique Grab(item)=1 unité. Les formulaires sans délai d'attente utilisent CompactMoveItem sans forcer une attente de confirmation ; le formulaire avec timeout précise UO.Wait=true.
- La série 0 donne immédiatement 0. Les objets non résolus/inappropriés sont vérifiés davantage par MoveItem. Les règles du serveur, la quantité de pile et le conteneur actuel affectent le résultat. Trois/quatre arguments ne sont pas des coordonnées de dépôt.
- montant<=0 demande la pile entière. Dans un formulaire avec timeout, une pause négative devient 0, mais au moins une vérification locale est effectuée ; entre les chèques UO.Wait(10). Le transfert partiel est confirmé par une diminution de la quantité initiale, le transfert complet est confirmé par l'affectation et pour ground X/Y/Z. Il s'agit d'une observation de l'état du monde, pas d'une nouvelle réponse protocolaire à la demande ID ; un état déjà adapté peut donner 1 immédiatement. Le délai d'attente donne 0 même si la demande a déjà été envoyée.

<a name="entry-api-uo-grab-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-grab-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.Grab();
UO.Print("Grab: " + Convert.ToString(result));
```

<a name="entry-api-uo-grab-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Transfère un élément vers le conteneur spécifié/récepteur ou ouvre la sélection d'éléments.

```csharp
var accepted = UO.Grab();
UO.Print(accepted);
```

<a name="entry-api-uo-grab-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- CompactGrab conserve la forme historique Grab(item)=1 unité. Les formulaires sans délai d'attente utilisent CompactMoveItem sans forcer une attente de confirmation ; le formulaire avec timeout précise UO.Wait=true.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Exists("lastobject")))
    {
        UO.Print(UO.Grab("lastobject"));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-grab-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- La série 0 donne immédiatement 0. Les objets non résolus/inappropriés sont vérifiés davantage par MoveItem. Les règles du serveur, la quantité de pile et le conteneur actuel affectent le résultat. Trois/quatre arguments ne sont pas des coordonnées de dépôt.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        if (Truth(UO.Exists("lastobject")))
        {
            UO.Print(UO.Grab(0, "lastobject", "backpack", 2000));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-grab-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-grab-uograb--uograb"></a>
#### `UO.Grab()` — `UO.Grab()`

**Paramètres:** Aucun paramètre.

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Grab`](FR-Runtime-Helpers-1#helper-1f5633265a73bcf9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestInteractiveGrabTarget`](FR-Runtime-Helpers-9#helper-94efdc1846dbdcf6): `bridge.RequestInteractiveGrabTarget()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int Grab() => bridge.RequestInteractiveGrabTarget();
```

<a name="entry-api-uo-grab-uograbid--uograbany"></a>
#### `UO.Grab(id)` — `UO.Grab(Any)`

**Paramètres:** `id` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Grab`](FR-Runtime-Helpers-7#helper-788f5e1f7de35554).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGrab`](FR-Runtime-Helpers-9#helper-9a437a5b5760ecd5): `CompactGrab(new[] { id })`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int Grab(InjectionValue id) => CompactGrab(new[] { id });
```

<a name="entry-api-uo-grab-uograbamount-id--uograbanyany"></a>
#### `UO.Grab(amount, id)` — `UO.Grab(Any,Any)`

**Paramètres:** `amount` (Any/Integer/String), `id` (Any/Integer/String)

**Résultat:** `int` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-1#helper-122342286e4d804c).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGrab`](FR-Runtime-Helpers-9#helper-9a437a5b5760ecd5): `CompactGrab(arguments)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "grab": return new InjectionValue(CompactGrab(arguments));
```

<a name="entry-api-uo-grab-uograbamount-id--uograbintegerinteger"></a>
#### `UO.Grab(amount, id)` — `UO.Grab(Integer,Integer)`

**Paramètres:** `amount` (Any/Integer/String), `id` (Any/Integer/String)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Grab`](FR-Runtime-Helpers-9#helper-9de25da214ad407a).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGrab`](FR-Runtime-Helpers-9#helper-9a437a5b5760ecd5): `CompactGrab(new[] { new InjectionValue(amount), new InjectionValue(id) })`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int Grab(int amount, int id) => CompactGrab(new[] { new InjectionValue(amount), new InjectionValue(id) });
```

<a name="entry-api-uo-grab-uograbamount-id--uograbintegerstring"></a>
#### `UO.Grab(amount, id)` — `UO.Grab(Integer,String)`

**Paramètres:** `amount` (Any/Integer/String), `id` (Any/Integer/String)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Grab`](FR-Runtime-Helpers-2#helper-2a5f4d88b41ec552).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGrab`](FR-Runtime-Helpers-9#helper-9a437a5b5760ecd5): `CompactGrab(new[] { new InjectionValue(amount), new InjectionValue(id) })`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int Grab(int amount, string id) => CompactGrab(new[] { new InjectionValue(amount), new InjectionValue(id) });
```

<a name="entry-api-uo-grab-uograbamount-id--uograbstringstring"></a>
#### `UO.Grab(amount, id)` — `UO.Grab(String,String)`

**Paramètres:** `amount` (Any/Integer/String), `id` (Any/Integer/String)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Grab`](FR-Runtime-Helpers-C#helper-cb7addcb2c79b773).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGrab`](FR-Runtime-Helpers-9#helper-9a437a5b5760ecd5): `CompactGrab(new[] { new InjectionValue(amount), new InjectionValue(id) })`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int Grab(string amount, string id) => CompactGrab(new[] { new InjectionValue(amount), new InjectionValue(id) });
```

<a name="entry-api-uo-grab-uograbamount-item-container--uograbanyanyany"></a>
#### `UO.Grab(amount, item, container)` — `UO.Grab(Any,Any,Any)`

**Paramètres:** `amount` (Any), `item` (Any), `container` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Grab]`](FR-Runtime-Helpers-A#helper-aecfe80af7fdacd9).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGrab`](FR-Runtime-Helpers-9#helper-9a437a5b5760ecd5): `CompactGrab(values)`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactGrab(values))
```

<a name="entry-api-uo-grab-uograbamount-item-container-timeout--uograbanyanyanyany"></a>
#### `UO.Grab(amount, item, container, timeout)` — `UO.Grab(Any,Any,Any,Any)`

**Paramètres:** `amount` (Any), `item` (Any), `container` (Any), `timeout` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Grab]`](FR-Runtime-Helpers-A#helper-aecfe80af7fdacd9).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGrab`](FR-Runtime-Helpers-9#helper-9a437a5b5760ecd5): `CompactGrab(values)`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactGrab(values))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-ground"></a>

[Українська](UO-Commands-18#entry-api-uo-ground) · [Русский](RU-UO-Commands-18#entry-api-uo-ground) · [English](EN-UO-Commands-14#entry-api-uo-ground) · [Deutsch](DE-UO-Commands-15#entry-api-uo-ground) · [Français](FR-UO-Commands-16#entry-api-uo-ground) · [Italiano](IT-UO-Commands-15#entry-api-uo-ground) · [Español](ES-UO-Commands-15#entry-api-uo-ground) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-ground) · [日本語](JA-UO-Commands-16#entry-api-uo-ground) · [한국어](KO-UO-Commands-16#entry-api-uo-ground)

<a name="entry-api-uo-ground-uoground"></a>
## UO.Ground

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-ground-signatures-c"></a>
### Signatures C

```csharp
int UO.Ground();
```

Renvoie un indicatif de terrain spécial pour le paramètre de conteneur de recherche ou la destination de transfert.

<a name="entry-api-uo-ground-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="entry-api-uo-ground-valeur-de-retour"></a>
### Valeur de retour

int, toujours 0. Ce zéro est un indicateur de sol valide, pas false, pas une erreur de recherche, pas un élément ID, graphic, un numéro de carte ou des coordonnées. Ne cochez pas Ground() comme signe de succès ; vérifiez le résultat de la recherche ou du transfert qui a transmis cette valeur.

<a name="entry-api-uo-ground-comportement"></a>
### Comportement

- Il n'y a pas de paramètres. L'appel Ground() lui-même ne recherche rien, ne déplace rien, n'ouvre pas de cible, n'envoie pas de paquets et ne modifie pas les résultats de la recherche précédente. Avant d'entrer dans le jeu, il renvoie également 0.
- Envoyez les commandes FindType, FindList, Count, FindTypeEx, FindTypesArrayEx, CountEx ou MoveItem à la position du conteneur/destination. La recherche voit les objets du monde chargés, mais ne charge pas les cellules distantes. Pour le transfert au sol, X/Y/Z sont les coordonnées du monde, pas les pixels de la fenêtre du conteneur.
- FindType(type, couleur) apparaît toujours dans l'inventaire : le deuxième paramètre est la couleur. Pour le terrain, écrivez FindType(type, couleur, UO.Ground()). Dans l'ancien compact FindType/MoveItem le numéro -1 indique l'inventaire ; en compatible FindTypeEx/FindTypesArrayEx/CountEx - 1 est également autorisé comme masse. Utilisez UO.Ground() ou le nom explicite ground, ne transférez pas de désignations numériques entre différentes commandes sans vérifier.
- Les différences de notation entre les commandes et les exemples ci-dessus décrivent ce client.

<a name="entry-api-uo-ground-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-ground-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.Ground();
UO.Print("Ground: " + Convert.ToString(result));
```

<a name="entry-api-uo-ground-1-lire-le-symbole-de-la-terre---écriture-directe"></a>
#### 1. Lire le symbole de la terre - écriture directe

**Paramètres et déroulement de l’exécution :**

- la destination reçoit int 0, Print génère ce numéro. L’appel en lui-même ne jette rien.

```csharp
var destination = UO.Ground();
UO.Print(Convert.ToString(destination));
```

<a name="entry-api-uo-ground-2-trouver-une-pile-dor-au-sol---fonction-script"></a>
#### 2. Trouver une pile d'or au sol - fonction script

**Paramètres et déroulement de l’exécution :**

- 0x0EED - graphiques dorés ; le second -1 signifie n'importe quel hue. Ground() définit une recherche dans le monde, false désactive la récursion du conteneur. FindTypeEx renvoie un serial ou 0 s'il n'y a aucun résultat. != 0 vérifie ce serial. Le courant FindDistance/FindVertical et la liste Ignore sont utilisés.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.FindTypeEx(0x0EED, -1, UO.Ground(), false);
    if (Truth(id != 0))
    {
        UO.Print(Hex(id));
    }
    else
    {
        UO.Print("0");
    }

    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-ground-3-fonction-complète-pour-trouver-deux-graphiques-sur-terre---classe-de-script"></a>
#### 3. Fonction complète pour trouver deux graphiques sur Terre - classe de script

**Paramètres et déroulement de l’exécution :**

- FindGroundTypes(firstType, secondType, rayon, hauteur) recherche l'or 0x0EED et la perle noire 0x0F7A avec rayon=5 et hauteur=10. déclarer les types de variables[1] crée deux cellules ; couleurs[0] et conteneurs[0] - un chacun. La pile entière compte pour un résultat ; les types/couleurs sont des alternatives, les conteneurs qui se croisent ne dupliquent pas ID. La fonction renvoie le tableau enregistré serial ; Restaure enfin les deux limites. Sorties principales tous les ID. Le code fonction est donné dans son intégralité.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var ids = FindGroundTypes(0x0EED, 0x0F7A, 5, 10);
        foreach (var id in ids)
        {
            UO.Print(Hex(id));
        }

        return null;
    }

    dynamic FindGroundTypes(dynamic firstType, dynamic secondType, dynamic radius, dynamic height)
    {
        var oldDistance = UO.FindDistance();
        var oldVertical = UO.FindVertical();
        dynamic[] types = new dynamic[checked((int)(1) + 1)];
        types[0] = firstType;
        types[1] = secondType;
        dynamic[] colors = new dynamic[checked((int)(0) + 1)];
        colors[0] = -1;
        dynamic[] containers = new dynamic[checked((int)(0) + 1)];
        containers[0] = UO.Ground();
        try
        {
            UO.FindDistance(radius);
            UO.FindVertical(height);
            UO.FindTypesArrayEx(types, colors, containers, false);
            return UO.GetFoundItems();
        }
        finally
        {
            UO.FindDistance(oldDistance);
            UO.FindVertical(oldVertical);
        }
    }

    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
}
```

<a name="entry-api-uo-ground-4-déplacer-un-élément-connu-vers-la-cellule-dun-personnage---script-direct"></a>
#### 4. Déplacer un élément connu vers la cellule d'un personnage - script direct

**Paramètres et déroulement de l’exécution :**

- Remplacez 0x40001001 par serial d'un élément disponible. IsObjectExists vérifie d'abord l'objet chargé. MoveItem(article, montant, destination, X, Y, Z) : montant=0 - la pile entière, Ground() - le terrain, GetX/GetY/GetZ - la cellule du monde du personnage. le résultat est 1 si le client a accepté la demande de transfert, sinon 0. C'est le résultat de MoveItem, pas de Ground(), et non d'une confirmation de livraison du serveur.

```csharp
var item = 0x40001001;
if (Truth(UO.IsObjectExists(item)))
{
    var result = UO.MoveItem(item, 0, UO.Ground(), UO.GetX("self"), UO.GetY("self"), UO.GetZ("self"));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-ground-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-ground-uoground--uoground"></a>
#### `UO.Ground()` — `UO.Ground()`

**Paramètres:** Aucun paramètre.

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-1#helper-1da3669ea6f4da62).

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "ground": return new InjectionValue(0);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-gumpautocheckbox"></a>

[Українська](UO-Commands-18#entry-api-uo-gumpautocheckbox) · [Русский](RU-UO-Commands-18#entry-api-uo-gumpautocheckbox) · [English](EN-UO-Commands-14#entry-api-uo-gumpautocheckbox) · [Deutsch](DE-UO-Commands-15#entry-api-uo-gumpautocheckbox) · [Français](FR-UO-Commands-16#entry-api-uo-gumpautocheckbox) · [Italiano](IT-UO-Commands-15#entry-api-uo-gumpautocheckbox) · [Español](ES-UO-Commands-15#entry-api-uo-gumpautocheckbox) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-gumpautocheckbox) · [日本語](JA-UO-Commands-16#entry-api-uo-gumpautocheckbox) · [한국어](KO-UO-Commands-16#entry-api-uo-gumpautocheckbox)

<a name="entry-api-uo-gumpautocheckbox-uogumpautocheckbox"></a>
## UO.GumpAutoCheckBox

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-gumpautocheckbox-signatures-c"></a>
### Signatures C

```csharp
void UO.GumpAutoCheckBox(object? checkBoxID, object? value);
```

Définit la valeur de l'élément une fois dans le premier Gump de serveur approprié ; si l'élément n'existe pas encore, enregistre l'attente.

<a name="entry-api-uo-gumpautocheckbox-paramètres"></a>
### Paramètres

- `checkBoxID` - int - exact ID de l'élément du type correspondant. Ce n'est pas un index, ni un GumpID, ni une fenêtre serial ; 0 est l'habituel ID, sans substitution du premier élément.
- `value` - int - 1 activer, 0 désactiver. Les valeurs numériques non nulles incluent également : 0/1 sont recommandés. La sélection d'un bouton radio désélectionne les boutons radio voisins de son groupe.

<a name="entry-api-uo-gumpautocheckbox-valeur-de-retour"></a>
### Valeur de retour

void - ne renvoie rien : ni succès, ni nouvelle valeur, ni confirmation du serveur.

<a name="entry-api-uo-gumpautocheckbox-comportement"></a>
### Comportement

- Vérifie d’abord les fenêtres existantes dans l’ordre actuel de l’interface, puis les dispositions de serveur nouvelles ou mises à jour. Se déclenche une fois lors de la première correspondance de type et ID. Pour une fenêtre spécifique, utilisez NumGump* avec un index.
- Tous les champs en attente sont appliqués avant les réponses automatiques des boutons. Répétez le même type et ID dans un script remplace une valeur qui n'a pas encore été exécutée. Limite — 1024 champs client en attente ; le dépassement provoque une erreur de script.
- L'achèvement normal de la procédure évite l'attente. Annuler le propriétaire ou Terminate avec son nom supprime ses attentes ; TerminateAll supprime tout, y compris ceux qui restent après la fin des procédures. Changer le monde libère la file d’attente. Les attentes ne sont pas enregistrées dans le profil.

<a name="entry-api-uo-gumpautocheckbox-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-gumpautocheckbox-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.GumpAutoCheckBox");
UO.GumpAutoCheckBox(33, 1);
```

<a name="entry-api-uo-gumpautocheckbox-1-remplissage-immédiat---script-direct"></a>
#### 1. Remplissage immédiat - script direct

**Paramètres et déroulement de l’exécution :**

- Le premier paramètre 33 est un exemple ID de l'élément souhaité ; remplacez-le par le vrai ID de InfoGump. La seconde est la valeur à définir. S'il n'y a aucun élément, l'action reste en attente.

```csharp
UO.GumpAutoCheckBox(33, 1);
```

<a name="entry-api-uo-gumpautocheckbox-2-remplir-avant-douvrir---fonction-de-script"></a>
#### 2. Remplir avant d'ouvrir - Fonction de script

**Paramètres et déroulement de l’exécution :**

- 33 est ID de l'élément, 100 est un exemple de ButtonID de confirmation, 0x40001234 est serial de l'objet qui ouvre le formulaire. Remplacez les trois valeurs par les vôtres. Le champ sera rempli avant la réponse, même si la fenêtre arrive plus tard.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.GumpAutoCheckBox(33, 1);
    UO.WaitGump(100);
    UO.UseObject("0x40001234");
    return null;
}
```

<a name="entry-api-uo-gumpautocheckbox-3-remplacement-dune-valeur-en-attente---classe-de-script"></a>
#### 3. Remplacement d'une valeur en attente - Classe de script

**Paramètres et déroulement de l’exécution :**

- Les deux appels utilisent ID 33. Si l'élément n'est pas encore apparu, la dernière valeur s'applique. Si la fenêtre est déjà ouverte, les deux modifications sont effectuées immédiatement dans l'ordre.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.GumpAutoCheckBox(33, 1);
        UO.GumpAutoCheckBox(33, 0);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-gumpautocheckbox-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-gumpautocheckbox-uogumpautocheckboxcheckboxid-value--uogumpautocheckboxanyany"></a>
#### `UO.GumpAutoCheckBox(checkBoxID, value)` — `UO.GumpAutoCheckBox(Any,Any)`

**Paramètres:** `checkBoxID` (Any), `value` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-2#helper-28cfda0722e95f0b).
- [`InjectionScript.Runtime.InjectionApiUO.QueueGumpControl`](FR-Runtime-Helpers-D#helper-dd5498a9e1de6347): `QueueGumpControl("checkbox", Arg(0), Text(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](FR-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(1)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "gumpautocheckbox": QueueGumpControl("checkbox", Arg(0), Text(1)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-gumpautoradiobutton"></a>

[Українська](UO-Commands-18#entry-api-uo-gumpautoradiobutton) · [Русский](RU-UO-Commands-18#entry-api-uo-gumpautoradiobutton) · [English](EN-UO-Commands-14#entry-api-uo-gumpautoradiobutton) · [Deutsch](DE-UO-Commands-15#entry-api-uo-gumpautoradiobutton) · [Français](FR-UO-Commands-16#entry-api-uo-gumpautoradiobutton) · [Italiano](IT-UO-Commands-15#entry-api-uo-gumpautoradiobutton) · [Español](ES-UO-Commands-15#entry-api-uo-gumpautoradiobutton) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-gumpautoradiobutton) · [日本語](JA-UO-Commands-17#entry-api-uo-gumpautoradiobutton) · [한국어](KO-UO-Commands-16#entry-api-uo-gumpautoradiobutton)

<a name="entry-api-uo-gumpautoradiobutton-uogumpautoradiobutton"></a>
## UO.GumpAutoRadiobutton

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-gumpautoradiobutton-signatures-c"></a>
### Signatures C

```csharp
void UO.GumpAutoRadiobutton(object? radiobuttonID, object? value);
```

Définit la valeur de l'élément une fois dans le premier Gump de serveur approprié ; si l'élément n'existe pas encore, enregistre l'attente.

<a name="entry-api-uo-gumpautoradiobutton-paramètres"></a>
### Paramètres

- `radiobuttonID` - int - exact ID de l'élément du type correspondant. Ce n'est pas un index, ni un GumpID, ni une fenêtre serial ; 0 est l'habituel ID, sans substitution du premier élément.
- `value` - int - 1 activer, 0 désactiver. Les valeurs numériques non nulles incluent également : 0/1 sont recommandés. La sélection d'un bouton radio désélectionne les boutons radio voisins de son groupe.

<a name="entry-api-uo-gumpautoradiobutton-valeur-de-retour"></a>
### Valeur de retour

void - ne renvoie rien : ni succès, ni nouvelle valeur, ni confirmation du serveur.

<a name="entry-api-uo-gumpautoradiobutton-comportement"></a>
### Comportement

- Vérifie d’abord les fenêtres existantes dans l’ordre actuel de l’interface, puis les dispositions de serveur nouvelles ou mises à jour. Se déclenche une fois lors de la première correspondance de type et ID. Pour une fenêtre spécifique, utilisez NumGump* avec un index.
- Tous les champs en attente sont appliqués avant les réponses automatiques des boutons. Répétez le même type et ID dans un script remplace une valeur qui n'a pas encore été exécutée. Limite — 1024 champs client en attente ; le dépassement provoque une erreur de script.
- L'achèvement normal de la procédure évite l'attente. Annuler le propriétaire ou Terminate avec son nom supprime ses attentes ; TerminateAll supprime tout, y compris ceux qui restent après la fin des procédures. Changer le monde libère la file d’attente. Les attentes ne sont pas enregistrées dans le profil.

<a name="entry-api-uo-gumpautoradiobutton-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-gumpautoradiobutton-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.GumpAutoRadiobutton");
UO.GumpAutoRadiobutton(33, 1);
```

<a name="entry-api-uo-gumpautoradiobutton-1-remplissage-immédiat---script-direct"></a>
#### 1. Remplissage immédiat - script direct

**Paramètres et déroulement de l’exécution :**

- Le premier paramètre 33 est un exemple ID de l'élément souhaité ; remplacez-le par le vrai ID de InfoGump. La seconde est la valeur à définir. S'il n'y a aucun élément, l'action reste en attente.

```csharp
UO.GumpAutoRadiobutton(33, 1);
```

<a name="entry-api-uo-gumpautoradiobutton-2-remplir-avant-douvrir---fonction-de-script"></a>
#### 2. Remplir avant d'ouvrir - Fonction de script

**Paramètres et déroulement de l’exécution :**

- 33 est ID de l'élément, 100 est un exemple de ButtonID de confirmation, 0x40001234 est serial de l'objet qui ouvre le formulaire. Remplacez les trois valeurs par les vôtres. Le champ sera rempli avant la réponse, même si la fenêtre arrive plus tard.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.GumpAutoRadiobutton(33, 1);
    UO.WaitGump(100);
    UO.UseObject("0x40001234");
    return null;
}
```

<a name="entry-api-uo-gumpautoradiobutton-3-remplacement-dune-valeur-en-attente---classe-de-script"></a>
#### 3. Remplacement d'une valeur en attente - Classe de script

**Paramètres et déroulement de l’exécution :**

- Les deux appels utilisent ID 33. Si l'élément n'est pas encore apparu, la dernière valeur s'applique. Si la fenêtre est déjà ouverte, les deux modifications sont effectuées immédiatement dans l'ordre.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.GumpAutoRadiobutton(33, 1);
        UO.GumpAutoRadiobutton(33, 0);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-gumpautoradiobutton-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-gumpautoradiobutton-uogumpautoradiobuttonradiobuttonid-value--uogumpautoradiobuttonanyany"></a>
#### `UO.GumpAutoRadiobutton(radiobuttonID, value)` — `UO.GumpAutoRadiobutton(Any,Any)`

**Paramètres:** `radiobuttonID` (Any), `value` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-F#helper-fd308f0d26dad287).
- [`InjectionScript.Runtime.InjectionApiUO.QueueGumpControl`](FR-Runtime-Helpers-D#helper-dd5498a9e1de6347): `QueueGumpControl("radio", Arg(0), Text(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](FR-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(1)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "gumpautoradiobutton": QueueGumpControl("radio", Arg(0), Text(1)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-gumpautotextentry"></a>

[Українська](UO-Commands-18#entry-api-uo-gumpautotextentry) · [Русский](RU-UO-Commands-18#entry-api-uo-gumpautotextentry) · [English](EN-UO-Commands-14#entry-api-uo-gumpautotextentry) · [Deutsch](DE-UO-Commands-15#entry-api-uo-gumpautotextentry) · [Français](FR-UO-Commands-16#entry-api-uo-gumpautotextentry) · [Italiano](IT-UO-Commands-15#entry-api-uo-gumpautotextentry) · [Español](ES-UO-Commands-15#entry-api-uo-gumpautotextentry) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-gumpautotextentry) · [日本語](JA-UO-Commands-17#entry-api-uo-gumpautotextentry) · [한국어](KO-UO-Commands-16#entry-api-uo-gumpautotextentry)

<a name="entry-api-uo-gumpautotextentry-uogumpautotextentry"></a>
## UO.GumpAutoTextEntry

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-gumpautotextentry-signatures-c"></a>
### Signatures C

```csharp
void UO.GumpAutoTextEntry(object? textEntryID, object? value);
```

Définit la valeur de l'élément une fois dans le premier Gump de serveur approprié ; si l'élément n'existe pas encore, enregistre l'attente.

<a name="entry-api-uo-gumpautotextentry-paramètres"></a>
### Paramètres

- `textEntryID` - int - exact ID de l'élément du type correspondant. Ce n'est pas un index, ni un GumpID, ni une fenêtre serial ; 0 est l'habituel ID, sans substitution du premier élément.
- `value` - string - texte du champ, comprenant une ligne vide à effacer. Les restrictions sur la longueur et les caractères autorisés du champ lui-même sont conservées.

<a name="entry-api-uo-gumpautotextentry-valeur-de-retour"></a>
### Valeur de retour

void - ne renvoie rien : ni succès, ni nouvelle valeur, ni confirmation du serveur.

<a name="entry-api-uo-gumpautotextentry-comportement"></a>
### Comportement

- Vérifie d’abord les fenêtres existantes dans l’ordre actuel de l’interface, puis les dispositions de serveur nouvelles ou mises à jour. Se déclenche une fois lors de la première correspondance de type et ID. Pour une fenêtre spécifique, utilisez NumGump* avec un index.
- Tous les champs en attente sont appliqués avant les réponses automatiques des boutons. Répétez le même type et ID dans un script remplace une valeur qui n'a pas encore été exécutée. Limite — 1024 champs client en attente ; le dépassement provoque une erreur de script.
- L'achèvement normal de la procédure évite l'attente. Annuler le propriétaire ou Terminate avec son nom supprime ses attentes ; TerminateAll supprime tout, y compris ceux qui restent après la fin des procédures. Changer le monde libère la file d’attente. Les attentes ne sont pas enregistrées dans le profil.
- Le texte délimité par un champ peut être raccourci ou rejeté ; l'élément trouvé consomme toujours une action unique. La commande n'envoie pas de réponse de bouton et n'attend pas le serveur. Pour vérifier, utilisez GetGumpInfo/NumGumpTextEntry.

<a name="entry-api-uo-gumpautotextentry-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-gumpautotextentry-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.GumpAutoTextEntry");
UO.GumpAutoTextEntry(33, "500");
```

<a name="entry-api-uo-gumpautotextentry-1-remplissage-immédiat---script-direct"></a>
#### 1. Remplissage immédiat - script direct

**Paramètres et déroulement de l’exécution :**

- Le premier paramètre 33 est un exemple ID de l'élément souhaité ; remplacez-le par le vrai ID de InfoGump. La seconde est la valeur à définir. S'il n'y a aucun élément, l'action reste en attente.

```csharp
UO.GumpAutoTextEntry(33, "500");
```

<a name="entry-api-uo-gumpautotextentry-2-remplir-avant-douvrir---fonction-de-script"></a>
#### 2. Remplir avant d'ouvrir - Fonction de script

**Paramètres et déroulement de l’exécution :**

- 33 est ID de l'élément, 100 est un exemple de ButtonID de confirmation, 0x40001234 est serial de l'objet qui ouvre le formulaire. Remplacez les trois valeurs par les vôtres. Le champ sera rempli avant la réponse, même si la fenêtre arrive plus tard.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.GumpAutoTextEntry(33, "500");
    UO.WaitGump(100);
    UO.UseObject("0x40001234");
    return null;
}
```

<a name="entry-api-uo-gumpautotextentry-3-remplacement-dune-valeur-en-attente---classe-de-script"></a>
#### 3. Remplacement d'une valeur en attente - Classe de script

**Paramètres et déroulement de l’exécution :**

- Les deux appels utilisent ID 33. Si l'élément n'est pas encore apparu, la dernière valeur s'applique. Si la fenêtre est déjà ouverte, les deux modifications sont effectuées immédiatement dans l'ordre.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.GumpAutoTextEntry(33, "500");
        UO.GumpAutoTextEntry(33, "");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-gumpautotextentry-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-gumpautotextentry-uogumpautotextentrytextentryid-value--uogumpautotextentryanyany"></a>
#### `UO.GumpAutoTextEntry(textEntryID, value)` — `UO.GumpAutoTextEntry(Any,Any)`

**Paramètres:** `textEntryID` (Any), `value` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-B#helper-b811916c34614a7a).
- [`InjectionScript.Runtime.InjectionApiUO.QueueGumpControl`](FR-Runtime-Helpers-D#helper-dd5498a9e1de6347): `QueueGumpControl("textentry", Arg(0), Text(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](FR-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(1)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "gumpautotextentry": QueueGumpControl("textentry", Arg(0), Text(1)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-gumpexists"></a>

[Українська](UO-Commands-18#entry-api-uo-gumpexists) · [Русский](RU-UO-Commands-18#entry-api-uo-gumpexists) · [English](EN-UO-Commands-14#entry-api-uo-gumpexists) · [Deutsch](DE-UO-Commands-15#entry-api-uo-gumpexists) · [Français](FR-UO-Commands-16#entry-api-uo-gumpexists) · [Italiano](IT-UO-Commands-15#entry-api-uo-gumpexists) · [Español](ES-UO-Commands-15#entry-api-uo-gumpexists) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-gumpexists) · [日本語](JA-UO-Commands-17#entry-api-uo-gumpexists) · [한국어](KO-UO-Commands-16#entry-api-uo-gumpexists)

<a name="entry-api-uo-gumpexists-uogumpexists"></a>
## UO.GumpExists

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-gumpexists-signatures-c"></a>
### Signatures C

```csharp
int UO.GumpExists(object? id);
int UO.GumpExists(object? firstId, object? secondId);
```

Vérifie la présence d'un serveur Gump à l'aide d'un sélecteur ou de la paire exacte serial/GumpID.

<a name="entry-api-uo-gumpexists-paramètres"></a>
### Paramètres

- `id` — Forme à un argument : numérique serial, GumpID ou index avec 0. -1 ne sélectionne pas ici le dernier gump.
- `firstId` — Forme à deux arguments : numérique 32-bit serial, y compris négatif int avec le bit le plus significatif.
- `secondId` — Forme à deux arguments : GumpID exact de 32 bits. 0 est un nombre exact, pas un caractère générique. Seul -1 revient à la vérification à un argument de firstId comme serial/GumpID/index.

<a name="entry-api-uo-gumpexists-valeur-de-retour"></a>
### Valeur de retour

int - 1, si la fenêtre correspondante existe maintenant ; 0 sinon. Ne renvoie pas l'index, serial ou le nombre de correspondances.

<a name="entry-api-uo-gumpexists-comportement"></a>
### Comportement

- Fonctionne avec les Gumps de serveur actifs. Le sac à dos, la carte, les paramètres et autres fenêtres locales ne sont pas inclus dans cette liste. Un appel lit les données dans le fil de jeu ; différents appels peuvent voir différents états de la liste.
- Le contrôle ne sélectionne pas de fenêtre et ne la réserve pas. Le couple ID est vérifié dans son ensemble ; ID avec le bit le plus significatif ne désactive pas le filtre.

<a name="entry-api-uo-gumpexists-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-gumpexists-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.GumpExists(0x87654321);
UO.Print("GumpExists: " + Convert.ToString(result));
```

<a name="entry-api-uo-gumpexists-1-vérifiez-id-connu---script-direct"></a>
#### 1. Vérifiez ID connu - script direct

**Paramètres et déroulement de l’exécution :**

- 0x87654321 — le GumpID ou serial souhaité. Un argument ne fait pas de distinction entre ces espaces ID.

```csharp
var exists = UO.GumpExists(0x87654321);
UO.Print(Convert.ToString(exists));
```

<a name="entry-api-uo-gumpexists-2-vérifier-la-paire-exacte---fonction-de-script"></a>
#### 2. Vérifier la paire exacte - fonction de script

**Paramètres et déroulement de l’exécution :**

- Le premier numéro est serial, le second est GumpID. Les deux sont négatifs dans le int signé, mais la comparaison préserve tous les bits 32.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var exists = UO.GumpExists(0x87654321, 0x98765432);
    if (Truth(exists))
    {
        UO.Print("Matching pair exists");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-gumpexists-3-vérifier-les-identifiants-enregistrés---classe-de-script"></a>
#### 3. Vérifier les identifiants enregistrés - Classe de script

**Paramètres et déroulement de l’exécution :**

- info[0]/info[1] appartiennent à la même image. exist=1 signifie que la paire existe maintenant ; une fenêtre rouverte avec la même paire n'est pas différente de la précédente.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var info = UO.GetGumpInfo(0);
        if (Truth(ArrayLength(info) == 5))
        {
            var exists = UO.GumpExists(info[0], info[1]);
            UO.Print(Convert.ToString(exists));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-gumpexists-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-gumpexists-uogumpexistsid--uogumpexistsany"></a>
#### `UO.GumpExists(id)` — `UO.GumpExists(Any)`

**Paramètres:** `id` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.GumpExists`](FR-Runtime-Helpers-D#helper-d270ddca2ddf12db).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GumpExists`](FR-Runtime-Helpers-E#helper-e77a925469838189): `bridge.GumpExists(NumberConversions.ToInt(id), -1)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(id)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int GumpExists(InjectionValue id) => bridge.GumpExists(NumberConversions.ToInt(id), -1);
```

<a name="entry-api-uo-gumpexists-uogumpexistsfirstid-secondid--uogumpexistsanyany"></a>
#### `UO.GumpExists(firstId, secondId)` — `UO.GumpExists(Any,Any)`

**Paramètres:** `firstId` (Any), `secondId` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.GumpExists`](FR-Runtime-Helpers-7#helper-77759895f17add8d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GumpExists`](FR-Runtime-Helpers-E#helper-e77a925469838189): `bridge.GumpExists(NumberConversions.ToInt(firstId), NumberConversions.ToInt(secondId))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(firstId)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int GumpExists(InjectionValue firstId, InjectionValue secondId)

            => bridge.GumpExists(NumberConversions.ToInt(firstId), NumberConversions.ToInt(secondId));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-gumpobject"></a>

[Українська](UO-Commands-18#entry-api-uo-gumpobject) · [Русский](RU-UO-Commands-19#entry-api-uo-gumpobject) · [English](EN-UO-Commands-14#entry-api-uo-gumpobject) · [Deutsch](DE-UO-Commands-15#entry-api-uo-gumpobject) · [Français](FR-UO-Commands-16#entry-api-uo-gumpobject) · [Italiano](IT-UO-Commands-15#entry-api-uo-gumpobject) · [Español](ES-UO-Commands-15#entry-api-uo-gumpobject) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-gumpobject) · [日本語](JA-UO-Commands-17#entry-api-uo-gumpobject) · [한국어](KO-UO-Commands-16#entry-api-uo-gumpobject)

<a name="entry-api-uo-gumpobject-uogumpobject"></a>
## UO.GumpObject

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-gumpobject-signatures-c"></a>
### Signatures C

```csharp
void UO.GumpObject(object? gumpId);
```

Sélectionne un serveur Gump existant pour les appels ultérieurs.

<a name="entry-api-uo-gumpobject-paramètres"></a>
### Paramètres

- `gumpId` - int : correspond d'abord à LocalSerial ou ServerSerial, puis indexe zéro dans la liste de Gumps actuelle. Ce ne sont pas des boutons ID.

<a name="entry-api-uo-gumpobject-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

<a name="entry-api-uo-gumpobject-comportement"></a>
### Comportement

- Bridge.SelectGump enregistre _selectedServerGump. Si serial ne correspond pas, prend l'index 0..count-1. Introuvable - le Gump sélectionné devient null et un message s'affiche.
- Gump ne s'ouvre pas et aucune réponse n'est envoyée au serveur. Les index changent lorsque les fenêtres sont ouvertes/fermées ; pour une sélection stable, utilisez le serial/id actuel.

<a name="entry-api-uo-gumpobject-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-gumpobject-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.GumpObject");
UO.GumpObject(0);
```

<a name="entry-api-uo-gumpobject-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Sélectionne un serveur Gump existant pour les appels ultérieurs.

```csharp
if (Truth(UO.GumpExists(0)))
{
    UO.GumpObject(0);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-gumpobject-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- Bridge.SelectGump enregistre _selectedServerGump. Si serial ne correspond pas, prend l'index 0..count-1. Introuvable - le Gump sélectionné devient null et un message s'affiche.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.GetGumpsCount() > 0))
    {
        var serial = UO.GetGumpSerial(0);
        UO.GumpObject(serial);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-gumpobject-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Gump ne s'ouvre pas et aucune réponse n'est envoyée au serveur. Les index changent lorsque les fenêtres sont ouvertes/fermées ; pour une sélection stable, utilisez le serial/id actuel.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        if (Truth(UO.GetGumpsCount() > 0))
        {
            UO.GumpObject(0);
            UO.Print(UO.LastGump("gumpid"));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-gumpobject-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-gumpobject-uogumpobjectgumpid--uogumpobjectany"></a>
#### `UO.GumpObject(gumpId)` — `UO.GumpObject(Any)`

**Paramètres:** `gumpId` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](FR-Runtime-Helpers-7#helper-7332653f8ee70df2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SelectGump`](FR-Runtime-Helpers-7#helper-75060c8b443810f6): `bridge.SelectGump(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](FR-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "gumpobject": bridge.SelectGump(Arg(0)); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-hp"></a>

[Українська](UO-Commands-18#entry-api-uo-hp) · [Русский](RU-UO-Commands-19#entry-api-uo-hp) · [English](EN-UO-Commands-14#entry-api-uo-hp) · [Deutsch](DE-UO-Commands-15#entry-api-uo-hp) · [Français](FR-UO-Commands-16#entry-api-uo-hp) · [Italiano](IT-UO-Commands-15#entry-api-uo-hp) · [Español](ES-UO-Commands-15#entry-api-uo-hp) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-hp) · [日本語](JA-UO-Commands-17#entry-api-uo-hp) · [한국어](KO-UO-Commands-16#entry-api-uo-hp)

<a name="entry-api-uo-hp-uohp"></a>
## UO.HP

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-hp-signatures-c"></a>
### Signatures C

```csharp
int UO.HP();
```

Lit l’état de santé actuel à partir du modèle local.

<a name="entry-api-uo-hp-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="entry-api-uo-hp-valeur-de-retour"></a>
### Valeur de retour

int est la valeur du champ Hits, pas le pourcentage et non bool. 0 peut être une valeur réelle ou une indication de données manquantes. Le maximum zéro ne peut pas être utilisé comme diviseur. Pour le mobile de quelqu'un d'autre, les significations peuvent être inconnues. HP/HitsMax peut contenir une échelle relative du serveur au lieu de points exacts. HP=0 ne prouve pas la mort ; il y a Dead/IsDead pour ça.

<a name="entry-api-uo-hp-comportement"></a>
### Comportement

- La commande n'ouvre pas le statut et ne demande pas de mise à jour du serveur. Le client lit uniquement les données déjà chargées. Ne change pas les caractéristiques et n'envoie pas de paquets.
- Le résultat est une lecture séparée. Le monde peut changer entre Exists et le prochain défi ; plusieurs requêtes ne forment pas un instantané atomique.
- Lors de la lecture d'un objet, World.Get rejette le ou IsDestroyed manquant et aboutit à 0. HP/HitsMax sont lus à partir de l'Entité, y compris les éléments avec ces champs ; Mana/Stamina - uniquement pour mobile. Sans argument, lisez self. La variante du même nom sans paramètres n'a pas forcément de variante avec ID : voir signatures.
- La lecture sans arguments renvoie également 0 pour un joueur manquant ou détruit. Cela s'applique aux directs Mana/Stamina et à leurs maxima, pas seulement aux formulaires via World.Get. Un personnage mort présent peut conserver des valeurs.

<a name="entry-api-uo-hp-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-hp-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.HP();
UO.Print("HP: " + Convert.ToString(result));
```

<a name="entry-api-uo-hp-1-imprimez-la-valeur-de-votre-personnage---script-direct"></a>
#### 1. Imprimez la valeur de votre personnage - script direct

**Paramètres et déroulement de l’exécution :**

- L'appel sans arguments se lit self. value stocke un nombre, Convert.ToString le convertit uniquement pour le message.

```csharp
var value = UO.HP();
UO.Print("HP: " + Convert.ToString(value));
```

<a name="entry-api-uo-hp-2-appliquer-la-valeur-lors-du-contrôle-ou-du-calcul---fonction-de-script"></a>
#### 2. Appliquer la valeur lors du contrôle ou du calcul - fonction de script

**Paramètres et déroulement de l’exécution :**

- Le seuil ou le calcul appliqué pour ce champ est affiché. Les nombres dans la condition sont des exemples de paramètres et non des limites du serveur. Avant de diviser par le maximum, sa positivité est vérifiée.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.HP();
    var maximum = UO.GetMaxHP();
    if (Truth(maximum > 0) && Truth(value * 100 / maximum < 50))
    {
        UO.Print("Health below half of the known maximum");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-hp-3-fonction-dassistance-complète-readvalue---classe-de-script"></a>
#### 3. Fonction d'assistance complète ReadValue - Classe de script

**Paramètres et déroulement de l’exécution :**

- Ce nom n'a pas de forme avec ID. ReadValue sans paramètres lit self ; les deux appels sont séparés par UO.Wait(1000). La comparaison de deux instantanés peut manquer des modifications intermédiaires.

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
        var before = ReadValue();
        await Delay(1000);
        var after = ReadValue();
        UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        return null;
    }

    dynamic ReadValue()
    {
        return UO.HP();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-hp-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-hp-uohp--uohp"></a>
#### `UO.HP()` — `UO.HP()`

**Paramètres:** Aucun paramètre.

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [HP]`](FR-Runtime-Helpers-C#helper-c761fc769fa9a1d3).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetHP`](FR-Runtime-Helpers-7#helper-7b13f416bc6d88d7): `bridge.GetHP(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](FR-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetHP(bridge.Self)
```

**Création de l’API:** Ces fonctions enregistrent l’API. Elles ne sont pas exécutées à nouveau pour chaque appel de commande.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](FR-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-http_body"></a>

[Українська](UO-Commands-18#entry-api-uo-http_body) · [Русский](RU-UO-Commands-19#entry-api-uo-http_body) · [English](EN-UO-Commands-14#entry-api-uo-http_body) · [Deutsch](DE-UO-Commands-15#entry-api-uo-http_body) · [Français](FR-UO-Commands-16#entry-api-uo-http_body) · [Italiano](IT-UO-Commands-15#entry-api-uo-http_body) · [Español](ES-UO-Commands-15#entry-api-uo-http_body) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-http_body) · [日本語](JA-UO-Commands-17#entry-api-uo-http_body) · [한국어](KO-UO-Commands-16#entry-api-uo-http_body)

<a name="entry-api-uo-http_body-uohttp_body"></a>
## UO.HTTP_Body

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-http_body-signatures-c"></a>
### Signatures C

```csharp
dynamic UO.HTTP_Body();
```

Lit le texte de la dernière réponse HTTP de ce script. Par exemple, après HTTP_Get, vous pouvez analyser JSON avec les paramètres ou comparer la réponse de votre service avec la chaîne attendue. La lecture elle-même ne va pas au réseau.

<a name="entry-api-uo-http_body-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="entry-api-uo-http_body-valeur-de-retour"></a>
### Valeur de retour

string — texte enregistré. Avant la première requête dans ce runtime, après GET dans le flux et après l'erreur réseau - une ligne vide. Une réponse normale a également un corps vide, par exemple HTTP 204. Ne comparez pas le résultat avec true/false comme indication de livraison.

<a name="entry-api-uo-http_body-comportement"></a>
### Comportement

- La dernière réponse est stockée uniquement dans le runtime actuel du script. Le prochain GET/POST de ce runtime le remplace ; les autres scripts exécutés simultanément ne le modifient pas. La réponse n'est pas enregistrée dans le profil. Si vous en avez besoin après la prochaine requête, copiez au préalable le corps et les en-têtes dans les variables.
- GET/POST attendez une réponse dans le fil de script en cours d'exécution. Le temps total pour demander et lire le corps est de 20 secondes. L'arrêt du script annule l'attente ; HTTP_Body/HTTP_Header n'attendez rien. Le corps entier est chargé en mémoire même lorsque FileStream est transféré ; Il ne s’agit pas d’un téléchargement en continu de fichiers volumineux.
- Le texte est décodé selon le jeu de caractères de la réponse, en l'absence/encodage inconnu - UTF-8. Les réponses HTTP 4xx/5xx sont également lues. Lorsqu'il y a une erreur réseau ou un délai d'attente, le client écrit une erreur, le corps et les en-têtes deviennent vides ; Try/Catch ne remplace pas la vérification de la réponse attendue. L'annulation du script s'étend plus loin. Une erreur d'écriture de fichier local ou d'argument non valide peut être détectée par Try/Catch.
- HTTP_Body ne lit que le dernier tampon : il ne répète pas la requête, n'efface pas la réponse et ne renvoie pas les données d'un autre script. Après le binaire GET, utilisez MemoryStream.ToArray() ou un fichier stocké, pas ce tampon de texte.

<a name="entry-api-uo-http_body-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-http_body-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
UO.HTTP_Get("https://example.com/");
object? result = UO.HTTP_Body();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-http_body-1-autoriser-laction-uniquement-avec-le-texte-attendu---script-direct"></a>
#### 1. Autoriser l'action uniquement avec le texte attendu - script direct

**Paramètres et déroulement de l’exécution :**

- Le service doit revenir permettre. Une autre réponse, y compris une réponse vide, donne false. L'exemple calcule simplement la résolution ; ne déclenche ni mouvement ni combat.
- Les adresses example.com sont illustratives et ne fournissent pas un tel service. Remplacez-les par les vôtres ; l'exécution de l'exemple crée une véritable requête HTTP. L'exemple n'effectue pas d'actions de jeu.

```csharp
UO.HTTP_Get("https://example.com/C#-permission");
var permission = TrimText(UO.HTTP_Body());
return Truth(permission == "allow");

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;

string TrimText(object? value) => (Convert.ToString(value) ?? "").Trim();
```

<a name="entry-api-uo-http_body-2-recueillir-une-description-à-partir-de-deux-réponses---fonction-de-script"></a>
#### 2. Recueillir une description à partir de deux réponses - fonction de script

**Paramètres et déroulement de l’exécution :**

- Tout d'abord, le nom de l'itinéraire est enregistré, puis une description est demandée. Sans routeName, le deuxième GET remplacerait la première réponse.
- Les adresses example.com sont illustratives et ne fournissent pas un tel service. Remplacez-les par les vôtres ; l'exécution de l'exemple crée une véritable requête HTTP. L'exemple n'effectue pas d'actions de jeu.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.HTTP_Get("https://example.com/route-name");
    var routeName = UO.HTTP_Body();
    UO.HTTP_Get("https://example.com/route-description");
    return routeName + ": " + UO.HTTP_Body();
    return null;
}
```

<a name="entry-api-uo-http_body-3-séparer-le-flux-binaire-du-tampon-de-texte---classe-de-script"></a>
#### 3. Séparer le flux binaire du tampon de texte - classe de script

**Paramètres et déroulement de l’exécution :**

- Après GET avec System.IO.MemoryStream les octets sont dans le flux et HTTP_Body est vide. Cette règle s'applique également à une réponse binaire correcte ; un texte vide ne signifie pas qu'il n'y a pas d'octets.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        using (var data = new System.IO.MemoryStream())
        {
            UO.HTTP_Get("https://example.com/route-data.bin", data);
            string body = Convert.ToString(UO.HTTP_Body()) ?? "";
            UO.Print($"Binary bytes: {data.Length}; text-body characters: {body.Length}");
            return body;
        }

        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-http_body-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-http_body-uohttp_body--uohttp_body"></a>
#### `UO.HTTP_Body()` — `UO.HTTP_Body()`

**Paramètres:** Aucun paramètre.

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-2#helper-2ea1efdd7dc33b9b).

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "http_body": return new InjectionValue(httpBody);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-http_get"></a>

[Українська](UO-Commands-19#entry-api-uo-http_get) · [Русский](RU-UO-Commands-19#entry-api-uo-http_get) · [English](EN-UO-Commands-14#entry-api-uo-http_get) · [Deutsch](DE-UO-Commands-15#entry-api-uo-http_get) · [Français](FR-UO-Commands-16#entry-api-uo-http_get) · [Italiano](IT-UO-Commands-15#entry-api-uo-http_get) · [Español](ES-UO-Commands-15#entry-api-uo-http_get) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-http_get) · [日本語](JA-UO-Commands-17#entry-api-uo-http_get) · [한국어](KO-UO-Commands-16#entry-api-uo-http_get)

<a name="entry-api-uo-http_get-uohttp_get"></a>
## UO.HTTP_Get

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-http_get-signatures-c"></a>
### Signatures C

```csharp
void UO.HTTP_Get(object? url);
void UO.HTTP_Get(object? url, object? lStream);
```

Charge les données sur HTTP/HTTPS. Convient pour lire les paramètres de votre service ou recevoir un fichier ; ne gère pas la connexion du jeu et n'exécute pas le code téléchargé.

<a name="entry-api-uo-http_get-paramètres"></a>
### Paramètres

- `url` - Obligatoire string : adresse complète http:// ou https://. Remplacez exemple.com par l'adresse de votre service. Le jeu et le serveur de jeu ne sont pas nécessaires pour cette requête ; La connexion réseau normale du processus est utilisée, et non le profil proxy du jeu.
- `lStream` est un standard facultatif .NET System.IO.Stream, inscriptible : par exemple new System.IO.MemoryStream() ou System.IO.File.Create(path). Sans cela ou avec 0/null le texte se lit HTTP_Body(). Le thread reçoit les octets d'origine. Pour un flux recherché, le contenu précédent est réinitialisé à zéro et la position avant et après l'écriture devient 0 ; Le thread non recherché reçoit une écriture à la position actuelle. La création de FileStream via File.Create annule immédiatement le fichier ; le répertoire parent doit exister. Un argument inapproprié ou un flux en lecture seule est rejeté avant la requête.

<a name="entry-api-uo-http_get-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur de retour. Appelez sur une ligne séparée ; le résultat ne peut pas être utilisé comme bool, ID ou nombre d'octets. Le texte après une requête normale est lu par HTTP_Body(), les données binaires sont lues à partir du flux transmis.

<a name="entry-api-uo-http_get-comportement"></a>
### Comportement

- La dernière réponse est stockée uniquement dans le runtime actuel du script. Le prochain GET/POST de ce runtime le remplace ; les autres scripts exécutés simultanément ne le modifient pas. La réponse n'est pas enregistrée dans le profil. Si vous en avez besoin après la prochaine requête, copiez au préalable le corps et les en-têtes dans les variables.
- GET/POST attendez une réponse dans le fil de script en cours d'exécution. Le temps total pour demander et lire le corps est de 20 secondes. L'arrêt du script annule l'attente ; HTTP_Body/HTTP_Header n'attendez rien. Le corps entier est chargé en mémoire même lorsque FileStream est transféré ; Il ne s’agit pas d’un téléchargement en continu de fichiers volumineux.
- Le texte est décodé selon le jeu de caractères de la réponse, en l'absence/encodage inconnu - UTF-8. Les réponses HTTP 4xx/5xx sont également lues. Lorsqu'il y a une erreur réseau ou un délai d'attente, le client écrit une erreur, le corps et les en-têtes deviennent vides ; Try/Catch ne remplace pas la vérification de la réponse attendue. L'annulation du script s'étend plus loin. Une erreur d'écriture de fichier local ou d'argument non valide peut être détectée par Try/Catch.
- GET sans fil met à jour le texte et les titres. GET avec le flux écrit des octets, efface HTTP_Body et enregistre les en-têtes. Même une réponse vide/erreur réseau remplace le contenu du flux par des données vides : pour enregistrer l'ancien fichier, téléchargez-le d'abord sur MemoryStream et vérifiez les données.

<a name="entry-api-uo-http_get-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-http_get-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.HTTP_Get");
UO.HTTP_Get("https://example.com/");
```

<a name="entry-api-uo-http_get-1-lire-la-configuration-json-avec-vérification-de-plage---script-direct"></a>
#### 1. Lire la configuration JSON avec vérification de plage - script direct

**Paramètres et déroulement de l’exécution :**

- example.com - adresse de démonstration ; remplacez-le par le vôtre. System.Text.Json lit le corps de la réponse et n'accepte que l'entier minMana de 0 à 100. Un JSON vide/invalide donne la valeur par défaut 30.

```csharp
UO.HTTP_Get("https://example.com/csharp-config.json");
try
{
    string body = Convert.ToString(UO.HTTP_Body()) ?? "";
    using (var document = System.Text.Json.JsonDocument.Parse(body))
    {
        if (document.RootElement.TryGetProperty("minMana", out var value) &&
            value.TryGetInt32(out int threshold) && threshold is >= 0 and <= 100)
            return threshold;
    }
}
catch (System.Text.Json.JsonException)
{
    UO.Print("Response is not a valid configuration; using the default.");
}
return 30;
```

<a name="entry-api-uo-http_get-2-vérifiez-les-octets-binaires-avant-denregistrer-le-fichier---fonction-de-script"></a>
#### 2. Vérifiez les octets binaires avant d'enregistrer le fichier - fonction de script

**Paramètres et déroulement de l’exécution :**

- Le standard System.IO.MemoryStream est transmis. Il reçoit les octets originaux de la réponse ; HTTP_Body devient vide. Le download.bin existant n'est remplacé qu'après réception de données non vides. Vérifier la longueur ne prouve pas que le contenu est correct.

```csharp
return  RunScenario();
 object? RunScenario()
{
    using (var data = new System.IO.MemoryStream())
    {
        UO.HTTP_Get("https://example.com/route-data.bin", data);
        if (data.Length == 0)
        {
            UO.Print("The response is empty; no file was written.");
            return false;
        }

        System.IO.File.WriteAllBytes("download.bin", data.ToArray());
        return true;
    }

    return null;
}
```

<a name="entry-api-uo-http_get-3-téléchargez-la-réponse-binaire-directement-dans-filestream---classe-de-script"></a>
#### 3. Téléchargez la réponse binaire directement dans FileStream - classe de script

**Paramètres et déroulement de l’exécution :**

- System.IO.File.Create crée ou annule immédiatement un fichier ; GET écrit les octets d'origine. Si la réponse est vide, le fichier restera vide. Pour enregistrer la version précédente, utilisez d'abord MemoryStream comme dans le script précédent. using ferme le flux.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        using (var output = System.IO.File.Create("http-download.bin"))
        {
            UO.HTTP_Get("https://example.com/route-data.bin", output);
        }

        return UO.HTTP_Header();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-http_get-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-http_get-uohttp_geturl--uohttp_getany"></a>
#### `UO.HTTP_Get(url)` — `UO.HTTP_Get(Any)`

**Paramètres:** `url` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-C#helper-c4186dd529d7b722).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.HttpRequest`](FR-Runtime-Helpers-0#helper-0ff8fdf48bbec27a): `bridge.HttpRequest("GET", Text(0), string.Empty)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](FR-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`InjectionScript.Runtime.ObjectTypes.MemoryStreamObject.ReplaceBytes`](FR-Runtime-Helpers-6#helper-6c6377ba1abc9714): `memoryStream.ReplaceBytes(raw)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "http_get":

                {

                    bool hasStream = arguments.Length > 1

                        && !(arguments[1].Kind == InjectionValueKind.Integer && arguments[1].Integer == 0)

                        && arguments[1].Kind != InjectionValueKind.Unit;

                    // Validate before network side effects and before changing the last response.

                    if (hasStream && !(arguments[1].Object is MemoryStreamObject))

                        throw new NativeSubrutineException("UO.HTTP_Get: LStream must be a writable System.IO.Stream, 0, or omitted.");



                    string[] response = bridge.HttpRequest("GET", Text(0), string.Empty);

                    httpHeader = response.Length > 1 ? response[1] : string.Empty;

                    httpBody = hasStream ? string.Empty : response.Length > 0 ? response[0] : string.Empty;

                    if (!hasStream)

                    {

                        return InjectionValue.Unit;

                    }



                    byte[] raw = response.Length > 3 && !string.IsNullOrEmpty(response[3])

                        ? Convert.FromBase64String(response[3])

                        : Array.Empty<byte>();

                    if (arguments[1].Object is MemoryStreamObject memoryStream)

                        memoryStream.ReplaceBytes(raw);

                    else

                        throw new NativeSubrutineException("UO.HTTP_Get: LStream must be a writable System.IO.Stream.");



                    // Stream overloads keep the response as bytes, not cached text.

                    return InjectionValue.Unit;

                }
```

<a name="entry-api-uo-http_get-uohttp_geturl-lstream--uohttp_getanyany"></a>
#### `UO.HTTP_Get(url, lStream)` — `UO.HTTP_Get(Any,Any)`

**Paramètres:** `url` (Any), `lStream` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`ClassicUO.CSharp.CSharpScriptGlobals.CSharpScriptGlobals`](FR-Runtime-Helpers-A#helper-a70b7441b189e55a).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-C#helper-c4186dd529d7b722).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.HttpRequest`](FR-Runtime-Helpers-0#helper-0ff8fdf48bbec27a): `bridge.HttpRequest("GET", Text(0), string.Empty)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](FR-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`InjectionScript.Runtime.ObjectTypes.MemoryStreamObject.ReplaceBytes`](FR-Runtime-Helpers-6#helper-6c6377ba1abc9714): `memoryStream.ReplaceBytes(raw)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
if (name == "HTTP_Get" && arguments.Length == 2 && arguments[1] is Stream stream)
            {
                if (!stream.CanWrite) throw new ArgumentException("HTTP_Get requires a writable .NET stream.");
                // Adapt the existing binary response path without fetching the
                // response twice or converting its bytes through text encoding.
                var type = typeof(InjectionValue).Assembly.GetType("InjectionScript.Runtime.ObjectTypes.MemoryStreamObject", throwOnError: true)!;
                using var native = (IDisposable)Activator.CreateInstance(type, nonPublic: true)!;
                value = Invoke(name, [arguments[0], native]);
                var bytes = (InjectionValue)type.GetMethod("ToArray")!.Invoke(native, null)!;
                byte[] payload = bytes.Array.Select(item => checked((byte)item.Integer)).ToArray();
                if (stream.CanSeek) { stream.SetLength(0); stream.Position = 0; }
                stream.Write(payload);
                if (stream.CanSeek) stream.Position = 0;
            }
            else value = Invoke(name, arguments);
```

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "http_get":

                {

                    bool hasStream = arguments.Length > 1

                        && !(arguments[1].Kind == InjectionValueKind.Integer && arguments[1].Integer == 0)

                        && arguments[1].Kind != InjectionValueKind.Unit;

                    // Validate before network side effects and before changing the last response.

                    if (hasStream && !(arguments[1].Object is MemoryStreamObject))

                        throw new NativeSubrutineException("UO.HTTP_Get: LStream must be a writable System.IO.Stream, 0, or omitted.");



                    string[] response = bridge.HttpRequest("GET", Text(0), string.Empty);

                    httpHeader = response.Length > 1 ? response[1] : string.Empty;

                    httpBody = hasStream ? string.Empty : response.Length > 0 ? response[0] : string.Empty;

                    if (!hasStream)

                    {

                        return InjectionValue.Unit;

                    }



                    byte[] raw = response.Length > 3 && !string.IsNullOrEmpty(response[3])

                        ? Convert.FromBase64String(response[3])

                        : Array.Empty<byte>();

                    if (arguments[1].Object is MemoryStreamObject memoryStream)

                        memoryStream.ReplaceBytes(raw);

                    else

                        throw new NativeSubrutineException("UO.HTTP_Get: LStream must be a writable System.IO.Stream.");



                    // Stream overloads keep the response as bytes, not cached text.

                    return InjectionValue.Unit;

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-http_header"></a>

[Українська](UO-Commands-19#entry-api-uo-http_header) · [Русский](RU-UO-Commands-19#entry-api-uo-http_header) · [English](EN-UO-Commands-14#entry-api-uo-http_header) · [Deutsch](DE-UO-Commands-15#entry-api-uo-http_header) · [Français](FR-UO-Commands-16#entry-api-uo-http_header) · [Italiano](IT-UO-Commands-15#entry-api-uo-http_header) · [Español](ES-UO-Commands-15#entry-api-uo-http_header) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-http_header) · [日本語](JA-UO-Commands-17#entry-api-uo-http_header) · [한국어](KO-UO-Commands-16#entry-api-uo-http_header)

<a name="entry-api-uo-http_header-uohttp_header"></a>
## UO.HTTP_Header

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-http_header-signatures-c"></a>
### Signatures C

```csharp
dynamic UO.HTTP_Header();
```

Lit les en-têtes de la dernière réponse HTTP de ce script : par exemple, Content-Type, pour connaître le format de données déclaré. Il ne s'agit pas du corps de la réponse, des en-têtes de requête ou du code numérique HTTP.

<a name="entry-api-uo-http_header-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="entry-api-uo-http_header-valeur-de-retour"></a>
### Valeur de retour

string — chaînes de la forme Nom : valeur, séparées par CRLF. Avant la première requête et après l'erreur réseau - une ligne vide. Les lignes HTTP/1.1 200 OK ne sont pas ici ; Le code d'état n'est pas représenté par une commande distincte. L'ordre et la casse des noms ne sont pas garantis.

<a name="entry-api-uo-http_header-comportement"></a>
### Comportement

- La dernière réponse est stockée uniquement dans le runtime actuel du script. Le prochain GET/POST de ce runtime le remplace ; les autres scripts exécutés simultanément ne le modifient pas. La réponse n'est pas enregistrée dans le profil. Si vous en avez besoin après la prochaine requête, copiez au préalable le corps et les en-têtes dans les variables.
- GET/POST attendez une réponse dans le fil de script en cours d'exécution. Le temps total pour demander et lire le corps est de 20 secondes. L'arrêt du script annule l'attente ; HTTP_Body/HTTP_Header n'attendez rien. Le corps entier est chargé en mémoire même lorsque FileStream est transféré ; Il ne s’agit pas d’un téléchargement en continu de fichiers volumineux.
- Le texte est décodé selon le jeu de caractères de la réponse, en l'absence/encodage inconnu - UTF-8. Les réponses HTTP 4xx/5xx sont également lues. Lorsqu'il y a une erreur réseau ou un délai d'attente, le client écrit une erreur, le corps et les en-têtes deviennent vides ; Try/Catch ne remplace pas la vérification de la réponse attendue. L'annulation du script s'étend plus loin. Une erreur d'écriture de fichier local ou d'argument non valide peut être détectée par Try/Catch.
- HTTP_Header combine les en-têtes de la réponse et son contenu. Après le binaire GET, ils sont également disponibles. Le nom doit être vérifié sans tenir compte de la casse. Content-Type est une instruction de serveur, pas une vérification de contenu ; n'exécutez pas le texte téléchargé sous forme de code.

<a name="entry-api-uo-http_header-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-http_header-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
UO.HTTP_Get("https://example.com/");
object? result = UO.HTTP_Header();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-http_header-1-lire-len-tête-de-réponse-sans-respecter-la-casse---script-direct"></a>
#### 1. Lire l'en-tête de réponse sans respecter la casse - script direct

**Paramètres et déroulement de l’exécution :**

- Les titres sont analysés ligne par ligne. Le nom Content-Type est comparé sans tenir compte de la casse ; s'il n'y a pas de chaîne, une chaîne vide est renvoyée.

```csharp
UO.HTTP_Get("https://example.com/csharp-status");
return ReadHeader(Convert.ToString(UO.HTTP_Header()) ?? "", "Content-Type");

string ReadHeader(string headers, string name)
{
    foreach (string line in headers.Split(new[] { "\r\n", "\n" }, StringSplitOptions.RemoveEmptyEntries))
    {
        int separator = line.IndexOf(':');
        if (separator > 0 && line[..separator].Trim().Equals(name, StringComparison.OrdinalIgnoreCase))
            return line[(separator + 1)..].Trim();
    }
    return "";
}
```

<a name="entry-api-uo-http_header-2-vérifiez-déclaré-json-content-type---fonction-de-script"></a>
#### 2. Vérifiez déclaré JSON Content-Type - fonction de script

**Paramètres et déroulement de l’exécution :**

- Le texte d'en-tête enregistré localement est vérifié. Content-Type lui-même ne garantit pas l'exactitude de JSON ; vérifiez le contenu séparément System.Text.Json.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.HTTP_Get("https://example.com/csharp-status");
    string headers = Convert.ToString(UO.HTTP_Header()) ?? "";
    return headers.Contains("application/json", StringComparison.OrdinalIgnoreCase);
    return null;
}
```

<a name="entry-api-uo-http_header-3-enregistrer-les-en-têtes-de-réponse-binaire---classe-de-script"></a>
#### 3. Enregistrer les en-têtes de réponse binaire - Classe de script

**Paramètres et déroulement de l’exécution :**

- GET transmet les octets sources à System.IO.MemoryStream. Les derniers en-têtes de réponse indiquent toujours HTTP_Header ; le texte HTTP_Body de ce formulaire est vide. Seuls les en-têtes sont enregistrés dans le fichier.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        using (var data = new System.IO.MemoryStream())
        {
            UO.HTTP_Get("https://example.com/route-data.bin", data);
            string headers = Convert.ToString(UO.HTTP_Header()) ?? "";
            System.IO.File.WriteAllText("http-response-headers.txt", headers);
            UO.Print($"Saved response headers; downloaded {data.Length} binary bytes.");
            return headers;
        }

        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-http_header-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-http_header-uohttp_header--uohttp_header"></a>
#### `UO.HTTP_Header()` — `UO.HTTP_Header()`

**Paramètres:** Aucun paramètre.

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-1#helper-17577a5a2b5bfda3).

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "http_header": return new InjectionValue(httpHeader);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-http_post"></a>

[Українська](UO-Commands-19#entry-api-uo-http_post) · [Русский](RU-UO-Commands-19#entry-api-uo-http_post) · [English](EN-UO-Commands-15#entry-api-uo-http_post) · [Deutsch](DE-UO-Commands-15#entry-api-uo-http_post) · [Français](FR-UO-Commands-16#entry-api-uo-http_post) · [Italiano](IT-UO-Commands-15#entry-api-uo-http_post) · [Español](ES-UO-Commands-15#entry-api-uo-http_post) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-http_post) · [日本語](JA-UO-Commands-17#entry-api-uo-http_post) · [한국어](KO-UO-Commands-16#entry-api-uo-http_post)

<a name="entry-api-uo-http_post-uohttp_post"></a>
## UO.HTTP_Post

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-http_post-signatures-c"></a>
### Signatures C

```csharp
dynamic UO.HTTP_Post(object? url, object? postData);
```

Envoie un texte à son service HTTP en utilisant la méthode POST et renvoie le texte de réponse. Par exemple, un script peut signaler un arrêt d'itinéraire. Il ne s'agit pas d'une commande Telegram/Discord toute faite : leur protocole, leur autorisation et leur format de demande nécessitent un support séparé.

<a name="entry-api-uo-http_post-paramètres"></a>
### Paramètres

- `url` - Obligatoire string : adresse complète http:// ou https://. Remplacez exemple.com par l'adresse de votre service. Le jeu et le serveur de jeu ne sont pas nécessaires pour cette requête ; La connexion réseau normale du processus est utilisée, et non le profil proxy du jeu.
- `postData` — Obligatoire string avec le corps de la demande. Envoyé par UTF-8 avec Content-Type : text/plain ; charset=utf-8. Il n'y a pas d'encodage de formulaire automatique ni de passage à application/json. System.Text.Json.JsonSerializer.Serialize génère uniquement du texte : l'exemple de serveur doit accepter JSON exactement comme text/plain. Vous ne pouvez pas configurer d'en-têtes personnalisés à l'aide de ces commandes.

<a name="entry-api-uo-http_post-valeur-de-retour"></a>
### Valeur de retour

string — texte de réponse ; il est également accessible via HTTP_Body(). Ce n'est pas bool ni le code HTTP. Une chaîne vide n'indique pas une erreur, mais une chaîne non vide n'indique pas la réussite de l'opération sur le serveur.

<a name="entry-api-uo-http_post-comportement"></a>
### Comportement

- La dernière réponse est stockée uniquement dans le runtime actuel du script. Le prochain GET/POST de ce runtime le remplace ; les autres scripts exécutés simultanément ne le modifient pas. La réponse n'est pas enregistrée dans le profil. Si vous en avez besoin après la prochaine requête, copiez au préalable le corps et les en-têtes dans les variables.
- GET/POST attendez une réponse dans le fil de script en cours d'exécution. Le temps total pour demander et lire le corps est de 20 secondes. L'arrêt du script annule l'attente ; HTTP_Body/HTTP_Header n'attendez rien. Le corps entier est chargé en mémoire même lorsque FileStream est transféré ; Il ne s’agit pas d’un téléchargement en continu de fichiers volumineux.
- Le texte est décodé selon le jeu de caractères de la réponse, en l'absence/encodage inconnu - UTF-8. Les réponses HTTP 4xx/5xx sont également lues. Lorsqu'il y a une erreur réseau ou un délai d'attente, le client écrit une erreur, le corps et les en-têtes deviennent vides ; Try/Catch ne remplace pas la vérification de la réponse attendue. L'annulation du script s'étend plus loin. Une erreur d'écriture de fichier local ou d'argument non valide peut être détectée par Try/Catch.
- POST met à jour le corps et les en-têtes et renvoie le même corps sous forme de chaîne. Ne répétez pas POST automatiquement simplement parce que la réponse est vide : le serveur a peut-être déjà effectué l'action. La vérification d'acceptation/de statut dans les exemples est un accord avec votre service, et non un signe intégré de réussite HTTP.

<a name="entry-api-uo-http_post-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-http_post-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.HTTP_Post("https://example.com/", "Hello from C#");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-http_post-1-vérifiez-la-réponse-convenue-du-service---script-direct"></a>
#### 1. Vérifiez la réponse convenue du service - script direct

**Paramètres et déroulement de l’exécution :**

- Le service accepte le texte Route arrêtée et, par accord, répond par accepté. Main renvoie true uniquement avec ce texte ; Il s'agit d'une vérification du protocole de votre service, pas d'une vérification du code HTTP.
- Les adresses example.com sont illustratives et ne fournissent pas un tel service. Remplacez-les par les vôtres ; l'exécution de l'exemple crée une véritable requête HTTP. L'exemple n'effectue pas d'actions de jeu.

```csharp
var reply = UO.HTTP_Post("https://example.com/C#-event", "Route stopped");
return Truth(TrimText(reply) == "accepted");

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;

string TrimText(object? value) => (Convert.ToString(value) ?? "").Trim();
```

<a name="entry-api-uo-http_post-2-envoyer-la-réponse-json-sérialisée-et-analyser-la-réponse-json---fonction-de-script"></a>
#### 2. Envoyer la réponse JSON sérialisée et analyser la réponse JSON - fonction de script

**Paramètres et déroulement de l’exécution :**

- System.Text.Json.JsonSerializer échappe aux chaînes du dictionnaire. La valeur d'état est lue après vérification de JSON ; Remplacez l'adresse de démonstration par la vôtre.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var report = new Dictionary<string, string>
    {
        ["event"] = "route-stopped",
        ["text"] = "line one\nline two"
    };
    string payload = System.Text.Json.JsonSerializer.Serialize(report);
    string reply = Convert.ToString(UO.HTTP_Post("https://example.com/csharp-report", payload)) ?? "";
    try
    {
        using (var document = System.Text.Json.JsonDocument.Parse(reply))
        {
            return document.RootElement.TryGetProperty("status", out var value) ? value.GetString() : "unknown";
        }
    }
    catch (System.Text.Json.JsonException)
    {
        return "invalid response";
    }

    return null;
}
```

<a name="entry-api-uo-http_post-3-enregistrer-la-réponse-jusquà-la-prochaine-requête---classe-de-script"></a>
#### 3. Enregistrer la réponse jusqu'à la prochaine requête - classe de script

**Paramètres et déroulement de l’exécution :**

- firstReply et firstHeaders stockent la réponse POST. Le GET suivant remplace les tampons internes, mais les variables locales contiennent toujours la première réponse.
- Les adresses example.com sont illustratives et ne fournissent pas un tel service. Remplacez-les par les vôtres ; l'exécution de l'exemple crée une véritable requête HTTP. L'exemple n'effectue pas d'actions de jeu.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var firstReply = UO.HTTP_Post("https://example.com/C#-event", "Route stopped");
        var firstHeaders = UO.HTTP_Header();
        UO.HTTP_Get("https://example.com/C#-status");
        return firstReply + "|" + firstHeaders;
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-http_post-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-http_post-uohttp_posturl-postdata--uohttp_postanyany"></a>
#### `UO.HTTP_Post(url, postData)` — `UO.HTTP_Post(Any,Any)`

**Paramètres:** `url` (Any), `postData` (Any)

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-A#helper-a7652629a4d66010).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.HttpRequest`](FR-Runtime-Helpers-0#helper-0ff8fdf48bbec27a): `bridge.HttpRequest("POST", Text(0), Text(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](FR-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "http_post":

                {

                    string[] response = bridge.HttpRequest("POST", Text(0), Text(1));

                    httpBody = response.Length > 0 ? response[0] : string.Empty;

                    httpHeader = response.Length > 1 ? response[1] : string.Empty;

                    return new InjectionValue(httpBody);

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-help"></a>

[Українська](UO-Commands-19#entry-api-uo-help) · [Русский](RU-UO-Commands-19#entry-api-uo-help) · [English](EN-UO-Commands-15#entry-api-uo-help) · [Deutsch](DE-UO-Commands-16#entry-api-uo-help) · [Français](FR-UO-Commands-16#entry-api-uo-help) · [Italiano](IT-UO-Commands-15#entry-api-uo-help) · [Español](ES-UO-Commands-15#entry-api-uo-help) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-help) · [日本語](JA-UO-Commands-17#entry-api-uo-help) · [한국어](KO-UO-Commands-16#entry-api-uo-help)

<a name="entry-api-uo-help-uohelp"></a>
## UO.Help

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-help-signatures-c"></a>
### Signatures C

```csharp
void UO.Help();
```

<a name="entry-api-uo-help-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="entry-api-uo-help-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

<a name="entry-api-uo-help-comportement"></a>
### Comportement

- Modifie ou affiche uniquement les données locales spécifiées. Cette commande n'a pas de confirmation du serveur.

<a name="entry-api-uo-help-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-help-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.Help");
UO.Help();
```

<a name="entry-api-uo-help-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Affiche un indice local sur C# IDE.

```csharp
UO.Help();
```

<a name="entry-api-uo-help-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- ExecuteLegacyManualAlias affiche une ligne sur UO.*, le préfixe de discussion configuré et Options > C# IDE > Manuel via SystemMessage. Aucune demande d'aide n'est envoyée au serveur.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Help();
    UO.OpenIDE();
    return null;
}
```

<a name="entry-api-uo-help-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Modifie ou affiche uniquement les données locales spécifiées. Cette commande n'a pas de confirmation du serveur.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.Help();
        UO.Print("Options > C# IDE > Manual");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-help-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-help-uohelp--uohelp"></a>
#### `UO.Help()` — `UO.Help()`

**Paramètres:** Aucun paramètre.

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](FR-Runtime-Helpers-F#helper-f515f9c3254e6c2f).
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](FR-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("C# Scripts IDE: use UO.* in scripts or the configured chat prefix. Open Options > C# Scripts IDE > Manual.")`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "help": SystemMessage("C# Scripts IDE: use UO.* in scripts or the configured chat prefix. Open Options > C# Scripts IDE > Manual."); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-helprequest"></a>

[Українська](UO-Commands-19#entry-api-uo-helprequest) · [Русский](RU-UO-Commands-19#entry-api-uo-helprequest) · [English](EN-UO-Commands-15#entry-api-uo-helprequest) · [Deutsch](DE-UO-Commands-16#entry-api-uo-helprequest) · [Français](FR-UO-Commands-16#entry-api-uo-helprequest) · [Italiano](IT-UO-Commands-15#entry-api-uo-helprequest) · [Español](ES-UO-Commands-15#entry-api-uo-helprequest) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-helprequest) · [日本語](JA-UO-Commands-17#entry-api-uo-helprequest) · [한국어](KO-UO-Commands-16#entry-api-uo-helprequest)

<a name="entry-api-uo-helprequest-uohelprequest"></a>
## UO.HelpRequest

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-helprequest-signatures-c"></a>
### Signatures C

```csharp
void UO.HelpRequest();
```

Demande le menu d'aide du serveur.

<a name="entry-api-uo-helprequest-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="entry-api-uo-helprequest-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

<a name="entry-api-uo-helprequest-comportement"></a>
### Comportement

- ExecuteClientApiCompatibility appelle HelpRequest, qui envoie GameActions.RequestHelp via Invoke. Le contenu du menu est déterminé par le serveur.
- Dans les exemples, UO.Wait spécifie uniquement une pause de script ; la fin de la pause ne prouve pas que le serveur a complété la requête.

<a name="entry-api-uo-helprequest-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-helprequest-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.HelpRequest");
UO.HelpRequest();
```

<a name="entry-api-uo-helprequest-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Demande le menu d'aide du serveur.

```csharp
UO.HelpRequest();
```

<a name="entry-api-uo-helprequest-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- ExecuteClientApiCompatibility appelle HelpRequest, qui envoie GameActions.RequestHelp via Invoke. Le contenu du menu est déterminé par le serveur.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.IsOnline()))
    {
        UO.HelpRequest();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-helprequest-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Dans les exemples, UO.Wait spécifie uniquement une pause de script ; la fin de la pause ne prouve pas que le serveur a complété la requête.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        if (Truth(UO.IsOnline()))
        {
            UO.HelpRequest();
            UO.Print("Help requested");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-helprequest-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-helprequest-uohelprequest--uohelprequest"></a>
#### `UO.HelpRequest()` — `UO.HelpRequest()`

**Paramètres:** Aucun paramètre.

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-4#helper-4f826a5e374c9f15).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.HelpRequest`](FR-Runtime-Helpers-F#helper-fd3c134a852fbffb): `bridge.HelpRequest()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "helprequest": bridge.HelpRequest(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-hex2int"></a>

[Українська](UO-Commands-19#entry-api-uo-hex2int) · [Русский](RU-UO-Commands-19#entry-api-uo-hex2int) · [English](EN-UO-Commands-15#entry-api-uo-hex2int) · [Deutsch](DE-UO-Commands-16#entry-api-uo-hex2int) · [Français](FR-UO-Commands-16#entry-api-uo-hex2int) · [Italiano](IT-UO-Commands-15#entry-api-uo-hex2int) · [Español](ES-UO-Commands-16#entry-api-uo-hex2int) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-hex2int) · [日本語](JA-UO-Commands-17#entry-api-uo-hex2int) · [한국어](KO-UO-Commands-16#entry-api-uo-hex2int)

<a name="entry-api-uo-hex2int-uohex2int"></a>
## UO.Hex2Int

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-hex2int-signatures-c"></a>
### Signatures C

```csharp
int UO.Hex2Int(object? value);
```

Convertit une valeur numérique ou un texte numérique en int.

<a name="entry-api-uo-hex2int-paramètres"></a>
### Paramètres

- `value` — int, double, double-texte ou texte hexadécimal avec 0x. Les espaces sur les bords et le panneau sont autorisés. Les chaînes d'alias "self"/"lasttarget" ne sont pas autorisées ici.

<a name="entry-api-uo-hex2int-valeur-de-retour"></a>
### Valeur de retour

int avec les bits 32 ; l'hexagone 0xFFFFFFFF donne -1. double est tronqué à zéro avec une vérification de plage. Tableau et null dans NumberConversions.ToInt donnent 0.

<a name="entry-api-uo-hex2int-comportement"></a>
### Comportement

- Malgré le nom, le texte décimal est accepté. Un texte invalide donne FormatException, le type non pris en charge donne InvalidCastException ; double débordement : erreur de conversion.
- Le formatage inversé est UO.Int2Hex. Une transformation ne prouve pas l'existence d'un objet.

<a name="entry-api-uo-hex2int-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-hex2int-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.Hex2Int("0x40001234");
UO.Print("Hex2Int: " + Convert.ToString(result));
```

<a name="entry-api-uo-hex2int-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Convertit une valeur numérique ou un texte numérique en int.

```csharp
UO.Print(UO.Hex2Int("0x40001234"));
```

<a name="entry-api-uo-hex2int-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- Malgré le nom, le texte décimal est accepté. Un texte invalide donne FormatException, le type non pris en charge donne InvalidCastException ; double débordement : erreur de conversion.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.Hex2Int("255"));
    UO.Print(UO.Hex2Int("0xFFFFFFFF"));
    return null;
}
```

<a name="entry-api-uo-hex2int-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Le formatage inversé est UO.Int2Hex. Une transformation ne prouve pas l'existence d'un objet.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var number = UO.Hex2Int("0x000000FF");
        UO.Print(UO.Int2Hex(number));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-hex2int-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-hex2int-uohex2intvalue--uohex2intany"></a>
#### `UO.Hex2Int(value)` — `UO.Hex2Int(Any)`

**Paramètres:** `value` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Hex2Int`](FR-Runtime-Helpers-A#helper-a02791b3a003926a).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(value)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int Hex2Int(InjectionValue value) => NumberConversions.ToInt(value);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-hidden"></a>

[Українська](UO-Commands-19#entry-api-uo-hidden) · [Русский](RU-UO-Commands-19#entry-api-uo-hidden) · [English](EN-UO-Commands-15#entry-api-uo-hidden) · [Deutsch](DE-UO-Commands-16#entry-api-uo-hidden) · [Français](FR-UO-Commands-16#entry-api-uo-hidden) · [Italiano](IT-UO-Commands-15#entry-api-uo-hidden) · [Español](ES-UO-Commands-16#entry-api-uo-hidden) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-hidden) · [日本語](JA-UO-Commands-17#entry-api-uo-hidden) · [한국어](KO-UO-Commands-16#entry-api-uo-hidden)

<a name="entry-api-uo-hidden-uohidden"></a>
## UO.Hidden

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-hidden-signatures-c"></a>
### Signatures C

```csharp
int UO.Hidden();
int UO.Hidden(object? id);
```

Teste la furtivité du personnage.

<a name="entry-api-uo-hidden-paramètres"></a>
### Paramètres

- `id` — Objet facultatif sous les formes affichées : serial par numéro/chaîne hexadécimale, self, lasttarget ou nom enregistré AddObject. Ce n'est pas type. Sans argument, lisez self. Un texte inconnu dans certains formulaires provoque une erreur de conversion ; vérifiez le nom avant d'appeler.

<a name="entry-api-uo-hidden-valeur-de-retour"></a>
### Valeur de retour

Flag numérique int : 1 (condition remplie), 0 (condition non remplie). Il s'agit d'un indicateur numérique : dans C#, vérifiez le résultat != 0 ou le résultat == 0. La comparaison directe de int avec true/false et if (résultat) n'est pas autorisée. 1 - mobile a IsHidden, 0 n'a pas d'indicateur ou mobile est manquant. Il s'agit d'un drapeau de serveur, pas d'une visibilité derrière un mur.

Le résultat de la commande est un indicateur numérique : 1 signifie une condition remplie, 0 signifie une condition non remplie. Après var result = command(...) vérifiez si (result != 0) ou if (result == 0). Enregistrez le résultat d'un appel : un appel répété peut effectuer à nouveau l'action ou lire l'état qui a déjà changé.

<a name="entry-api-uo-hidden-comportement"></a>
### Comportement

- Lit le modèle local : n'ouvre pas la cible, ne demande pas de statut, ne modifie pas l'indicateur et n'envoie pas le paquet. Un objet détruit est considéré comme manquant avant même que l'entrée ne soit supprimée du dictionnaire.
- Le résultat est une lecture séparée. Le monde peut changer entre Exists et le prochain défi ; plusieurs requêtes ne forment pas un instantané atomique.

<a name="entry-api-uo-hidden-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-hidden-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.Hidden();
UO.Print("Hidden: " + Convert.ToString(result));
```

<a name="entry-api-uo-hidden-1-vérifiez-votre-propre-état---script-direct"></a>
#### 1. Vérifiez votre propre état - script direct

**Paramètres et déroulement de l’exécution :**

- Les parenthèses vides indiquent self. active enregistre le résultat une fois ; true et false définissent deux branches. Print affiche uniquement un exemple de message.

```csharp
var active = UO.Hidden();
if (Truth(Truth(active) == true))
{
    UO.Print("State is active");
}
else
{
    UO.Print("State is inactive or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-hidden-2-objet-sélectionné-et-fonction-complète-readstate---fonction-de-script"></a>
#### 2. Objet sélectionné et fonction complète ReadState - fonction de script

**Paramètres et déroulement de l’exécution :**

- lasttarget – objet précédemment sélectionné. Exists vérifie sa présence. obj est le seul paramètre ReadState ; la fonction renvoie le résultat de la commande sans modification. Sa définition est incluse dans le code copié.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        var observed = ReadState("lasttarget");
        UO.Print("State 1/0: " + Convert.ToString(observed));
    }

    return null;
}

dynamic ReadState(dynamic obj)
{
    return UO.Hidden(obj);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-hidden-3-remarquez-un-changement-en-une-demi-seconde---classe-de-script"></a>
#### 3. Remarquez un changement en une demi-seconde - classe de script

**Paramètres et déroulement de l’exécution :**

- Deux appels sans arguments lisent self, UO.Wait(500) définit 500 millisecondes. Deux images sont comparées ; les transitions intermédiaires peuvent être ignorées. Il n’y a pas d’attente interminable.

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
        var before = UO.Hidden();
        await Delay(500);
        var after = UO.Hidden();
        if (Truth(before != after))
        {
            UO.Print("State changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-hidden-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-hidden-uohidden--uohidden"></a>
#### `UO.Hidden()` — `UO.Hidden()`

**Paramètres:** Aucun paramètre.

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Hidden`](FR-Runtime-Helpers-6#helper-6c9510d369830259).
- [`InjectionScript.Runtime.InjectionApiUO.Hidden`](FR-Runtime-Helpers-1#helper-11ddd0f7e4a8abc0): `Hidden("self")`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int Hidden() => Hidden("self");
```

<a name="entry-api-uo-hidden-uohiddenid--uohiddeninteger"></a>
#### `UO.Hidden(id)` — `UO.Hidden(Integer)`

**Paramètres:** `id` (Integer/String)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Hidden`](FR-Runtime-Helpers-F#helper-fb1ebcc94971dab1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Hidden`](FR-Runtime-Helpers-4#helper-4279efbf302dcf28): `bridge.Hidden(id)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int Hidden(int id) => bridge.Hidden(id);
```

<a name="entry-api-uo-hidden-uohiddenid--uohiddenstring"></a>
#### `UO.Hidden(id)` — `UO.Hidden(String)`

**Paramètres:** `id` (Integer/String)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Hidden`](FR-Runtime-Helpers-1#helper-11ddd0f7e4a8abc0).
- [`InjectionScript.Runtime.InjectionApiUO.Hidden`](FR-Runtime-Helpers-F#helper-fb1ebcc94971dab1): `Hidden(GetObject(idText))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](FR-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(idText)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int Hidden(string idText) => Hidden(GetObject(idText));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-highjournal"></a>

[Українська](UO-Commands-19#entry-api-uo-highjournal) · [Русский](RU-UO-Commands-19#entry-api-uo-highjournal) · [English](EN-UO-Commands-15#entry-api-uo-highjournal) · [Deutsch](DE-UO-Commands-16#entry-api-uo-highjournal) · [Français](FR-UO-Commands-16#entry-api-uo-highjournal) · [Italiano](IT-UO-Commands-15#entry-api-uo-highjournal) · [Español](ES-UO-Commands-16#entry-api-uo-highjournal) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-highjournal) · [日本語](JA-UO-Commands-17#entry-api-uo-highjournal) · [한국어](KO-UO-Commands-16#entry-api-uo-highjournal)

<a name="entry-api-uo-highjournal-uohighjournal"></a>
## UO.HighJournal

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-highjournal-signatures-c"></a>
### Signatures C

```csharp
dynamic UO.HighJournal();
```

Renvoie l'index de journal maximum disponible.

<a name="entry-api-uo-highjournal-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="entry-api-uo-highjournal-valeur-de-retour"></a>
### Valeur de retour
int : -1 lorsque le magasin est vide ; sinon, le nombre d'enregistrements stockés moins 1 est l'index du plus ancien enregistrement disponible. Journal/GetJournal utilise des index zéro du nouvel enregistrement à l'ancien ; un résultat positif InJournal utilise un compte unique différent.

<a name="entry-api-uo-highjournal-comportement"></a>
### Comportement

- Les nouveaux messages et le nettoyage changent les limites. L'ordre ici est Journal(0) de la nouvelle entrée à l'ancienne entrée.

<a name="entry-api-uo-highjournal-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-highjournal-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.HighJournal();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-highjournal-1-vérifier-les-entrées---script-direct"></a>
#### 1. Vérifier les entrées - script direct

**Paramètres et déroulement de l’exécution :**

- Une limite négative signifie un tampon vide.
- Si le tampon n'est pas vide, Journal(0) lit une nouvelle entrée.

```csharp
if (Truth(UO.HighJournal() >= 0))
{
    var text = UO.Journal(0);
    UO.Print(text);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-highjournal-2-nombre-de-lignes-disponibles---fonction-script"></a>
#### 2. Nombre de lignes disponibles - fonction script

**Paramètres et déroulement de l’exécution :**

- HighJournal=-1 lorsque le log est vide, donc total=0. LowJournal décrit la limite inférieure, pas le nombre de lignes.
- Il s'agit du nombre total de lignes stockées localement ; LineCount fait référence à la dernière recherche.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var total = UO.HighJournal() + 1;
    UO.Print("Rows: " + Convert.ToString(total));
    return null;
}
```

<a name="entry-api-uo-highjournal-3-lire-la-ligne-sur-la-bordure---classe-de-script"></a>
#### 3. Lire la ligne sur la bordure - Classe de script

**Paramètres et déroulement de l’exécution :**

- L'index est transmis directement au Journal, sans en soustraire un.
- L'index peut changer avec les messages entrants ; Le tampon n'est pas gelé entre les appels.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var index = UO.HighJournal();
        if (Truth(index >= 0))
        {
            var text = UO.Journal(index);
            UO.Print(text);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-highjournal-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-highjournal-uohighjournal--uohighjournal"></a>
#### `UO.HighJournal()` — `UO.HighJournal()`

**Paramètres:** Aucun paramètre.

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-D#helper-d9c13e4475dd62d7).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalEntryCount`](FR-Runtime-Helpers-6#helper-6a5f444900d40366): `bridge.JournalEntryCount()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "highjournal": return new InjectionValue(bridge.JournalEntryCount() == 0 ? -1 : bridge.JournalEntryCount() - 1);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-ignore"></a>

[Українська](UO-Commands-19#entry-api-uo-ignore) · [Русский](RU-UO-Commands-19#entry-api-uo-ignore) · [English](EN-UO-Commands-15#entry-api-uo-ignore) · [Deutsch](DE-UO-Commands-16#entry-api-uo-ignore) · [Français](FR-UO-Commands-16#entry-api-uo-ignore) · [Italiano](IT-UO-Commands-16#entry-api-uo-ignore) · [Español](ES-UO-Commands-16#entry-api-uo-ignore) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-ignore) · [日本語](JA-UO-Commands-17#entry-api-uo-ignore) · [한국어](KO-UO-Commands-16#entry-api-uo-ignore)

<a name="entry-api-uo-ignore-uoignore"></a>
## UO.Ignore

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-ignore-signatures-c"></a>
### Signatures C

```csharp
void UO.Ignore(object? objID);
void UO.Ignore(object? id, object? stateValue);
```

Ajoute ou supprime serial de la liste des ignorés de recherche normale.

<a name="entry-api-uo-ignore-paramètres"></a>
### Paramètres

- `id` — Objet série/ID : int, chaîne numérique/hexadécimale ou alias établi, par exemple "lasttarget". Ce n'est pas graphic/type. Vérifiez l’objet chargé avant d’agir.
- `objID` — Objet série/ID : int, chaîne numérique/hexadécimale ou alias établi, par exemple "lasttarget". Ce n'est pas graphic/type. Vérifiez l’objet chargé avant d’agir.
- `stateValue` — Mode facultatif. Le nombre 0 s'éteint, les nombres non nuls s'allument. Les lignes "off", "false" (insensible à la casse) et exactement "0" sont désactivées ; toute autre ligne inclut. Sans argument de mode - ajoutez.

<a name="entry-api-uo-ignore-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

<a name="entry-api-uo-ignore-comportement"></a>
### Comportement

- Ignore(id) appelle bridge.Ignore(serial), ce qui ajoute serial à State.IgnoredSerials. Ignore(id,stateValue) sélectionne Ignore ou Unignore. Toute chaîne non vide ne peut pas être considérée comme vraie : les mots d'échappement répertoriés sont traités séparément.
- Il s'agit d'un filtre de recherche qui ne masque ni ne supprime un objet. Les filtres nommés de types AddIgnoreList sont stockés séparément.
- Ce paramètre appartient à l’exécution actuelle du script. Un nouveau lancement copie une fois les valeurs indépendantes du moteur/chat, jamais le Profile graphique. Le setter d’un script ne modifie ni l’interface ni les autres scripts en cours. Les objets nommés, types, ensembles d’équipement, listes Ignore et valeurs globales gardent volontairement leur portée partagée documentée. Une commande isolée du chat modifie le contexte durable du moteur. Les commandes suivantes lisent cette valeur et les nouveaux lancements la copient ; les scripts déjà actifs conservent leurs valeurs. L’automatisation du chat possède son propre contrôleur, actif après le retour de la commande. L’automatisation graphique a des paramètres distincts.

<a name="entry-api-uo-ignore-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-ignore-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.Ignore");
UO.Ignore("lasttarget");
```

<a name="entry-api-uo-ignore-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Ajoute ou supprime serial de la liste des ignorés de recherche normale.

```csharp
UO.Ignore("lasttarget");
```

<a name="entry-api-uo-ignore-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- Ignore(id) appelle bridge.Ignore(serial), ce qui ajoute serial à State.IgnoredSerials. Ignore(id,stateValue) sélectionne Ignore ou Unignore. Toute chaîne non vide ne peut pas être considérée comme vraie : les mots d'échappement répertoriés sont traités séparément.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Ignore("lasttarget", "off");
    return null;
}
```

<a name="entry-api-uo-ignore-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Il s'agit d'un filtre de recherche qui ne masque ni ne supprime un objet. Les filtres nommés de types AddIgnoreList sont stockés séparément.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var id = UO.GetSerial("lasttarget");
        if (Truth(UO.Exists(id)))
        {
            UO.Ignore(id, 1);
            UO.Print(UO.GetIgnoreList());
            UO.Ignore(id, 0);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-ignore-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-ignore-uoignoreobjid--uoignoreany"></a>
#### `UO.Ignore(objID)` — `UO.Ignore(Any)`

**Paramètres:** `objID` (Any/Integer/String)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-7#helper-7548cbe7e24542d9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Ignore`](FR-Runtime-Helpers-5#helper-5126554ba770d524): `bridge.Ignore(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "ignore": bridge.Ignore(Arg(0)); return InjectionValue.Unit;
```

<a name="entry-api-uo-ignore-uoignoreobjid--uoignoreinteger"></a>
#### `UO.Ignore(objID)` — `UO.Ignore(Integer)`

**Paramètres:** `objID` (Any/Integer/String)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Ignore`](FR-Runtime-Helpers-6#helper-648ab5d0b9c490ae).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Ignore`](FR-Runtime-Helpers-5#helper-5126554ba770d524): `bridge.Ignore(id)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void Ignore(int id) => bridge.Ignore(id);
```

<a name="entry-api-uo-ignore-uoignoreobjid--uoignorestring"></a>
#### `UO.Ignore(objID)` — `UO.Ignore(String)`

**Paramètres:** `objID` (Any/Integer/String)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Ignore`](FR-Runtime-Helpers-F#helper-f539198b3c3c5dc6).
- [`InjectionScript.Runtime.InjectionApiUO.Ignore`](FR-Runtime-Helpers-6#helper-648ab5d0b9c490ae): `Ignore(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](FR-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void Ignore(string id) => Ignore(GetObject(id));
```

<a name="entry-api-uo-ignore-uoignoreid-statevalue--uoignoreanyany"></a>
#### `UO.Ignore(id, stateValue)` — `UO.Ignore(Any,Any)`

**Paramètres:** `id` (Any), `stateValue` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Ignore`](FR-Runtime-Helpers-C#helper-c16646f8f796896c).
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](FR-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(stateValue)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Ignore`](FR-Runtime-Helpers-5#helper-5126554ba770d524): `bridge.Ignore(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Unignore`](FR-Runtime-Helpers-A#helper-a8c1df64624a4cf0): `bridge.Unignore(serial)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void Ignore(InjectionValue id, InjectionValue stateValue)

        {

            int serial = GetObject(id);

            bool enabled = stateValue.Kind != InjectionValueKind.String

                ? NumberConversions.ToInt(stateValue) != 0

                : !stateValue.String.Equals("off", StringComparison.OrdinalIgnoreCase)

                    && !stateValue.String.Equals("false", StringComparison.OrdinalIgnoreCase)

                    && stateValue.String != "0";



            if (enabled)

                bridge.Ignore(serial);

            else

                bridge.Unignore(serial);

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-ignoredistancecheck"></a>

<a name="entry-api-uo-ignoredistancecheck-uo-ignoredistancecheck"></a>
<a name="entry-api-uo-ignoredistancecheck-uoignoredistancecheck"></a>
## UO.IgnoreDistanceCheck

[Implémentation du point d’entrée](FR-Runtime-Entry-Points#entry-uo-ignoredistancecheck)

[Українська](UO-Topic-gameplay-settings#uo-ignoredistancecheck) · [English](EN-UO-Topic-gameplay-settings#uo-ignoredistancecheck) · [Русский](RU-UO-Topic-gameplay-settings#uo-ignoredistancecheck) · [Deutsch](DE-UO-Topic-gameplay-settings#uo-ignoredistancecheck) · [Français](FR-UO-Topic-gameplay-settings#uo-ignoredistancecheck) · [Italiano](IT-UO-Topic-gameplay-settings#uo-ignoredistancecheck) · [Español](ES-UO-Topic-gameplay-settings#uo-ignoredistancecheck) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uo-ignoredistancecheck) · [日本語](JA-UO-Topic-gameplay-settings#uo-ignoredistancecheck) · [한국어](KO-UO-Topic-gameplay-settings#uo-ignoredistancecheck)

<a name="entry-api-uo-ignoredistancecheck-uo-ignoredistancecheck-signatures"></a>
<a name="entry-api-uo-ignoredistancecheck-signatures-c"></a>
### Signatures C

```csharp
bool UO.IgnoreDistanceCheck();
void UO.IgnoreDistanceCheck(bool value);
```

<a name="entry-api-uo-ignoredistancecheck-uo-ignoredistancecheck-purpose"></a>
<a name="entry-api-uo-ignoredistancecheck-rôle"></a>
### Rôle

Lire sans argument ; modifier avec un argument — désactivation de la vérification locale de distance.

<a name="entry-api-uo-ignoredistancecheck-uo-ignoredistancecheck-parameters"></a>
<a name="entry-api-uo-ignoredistancecheck-paramètres"></a>
### Paramètres

| Paramètre | Type | Signification |
| --- | --- | --- |
| `value` | `bool` | `true` active la politique indiquée ; `false` la désactive. |

Aucun paramètre. → getter.

<a name="entry-api-uo-ignoredistancecheck-uo-ignoredistancecheck-returns"></a>
<a name="entry-api-uo-ignoredistancecheck-valeur-renvoyée"></a>
### Valeur renvoyée

`bool` — La valeur actuelle ; la lecture ne déclenche aucune action. Le setter ne renvoie rien.

Valeur initiale: `false`.

<a name="entry-api-uo-ignoredistancecheck-uo-ignoredistancecheck-ownership"></a>
<a name="entry-api-uo-ignoredistancecheck-portée"></a>
### Portée

Ce paramètre appartient à l’exécution actuelle du script. Un nouveau lancement copie une fois les valeurs indépendantes du moteur/chat, jamais le Profile graphique. Le setter d’un script ne modifie ni l’interface ni les autres scripts en cours. Les objets nommés, types, ensembles d’équipement, listes Ignore et valeurs globales gardent volontairement leur portée partagée documentée.

Une commande isolée du chat modifie le contexte durable du moteur. Les commandes suivantes lisent cette valeur et les nouveaux lancements la copient ; les scripts déjà actifs conservent leurs valeurs. L’automatisation du chat possède son propre contrôleur, actif après le retour de la commande. L’automatisation graphique a des paramètres distincts.

Voir [état d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings).

<a name="entry-api-uo-ignoredistancecheck-uo-ignoredistancecheck-behavior"></a>
<a name="entry-api-uo-ignoredistancecheck-comportement-réel"></a>
### Comportement réel

Le drapeau ignore les vérifications locales de distance correspondantes pour le ramassage, le glisser et Follow. Il ne charge aucun objet inconnu ; `DropCheckCoord` et les vérifications du serveur restent actifs.

`InjectionRuntimeState.IgnoreDistanceCheck → GameActions.PickUp / NativeFollowController`.

<a name="entry-api-uo-ignoredistancecheck-uo-ignoredistancecheck-examples"></a>
<a name="entry-api-uo-ignoredistancecheck-exemples-autonomes"></a>
### Exemples autonomes

Remplacez les identifiants et noms de démonstration avant l’exécution. Chaque bloc est un fichier `.csx` autonome complet, sans enveloppe cachée.

```csharp
bool current = UO.IgnoreDistanceCheck();
UO.Print("IgnoreDistanceCheck: " + current);
```

```csharp
bool previous = UO.IgnoreDistanceCheck();
UO.IgnoreDistanceCheck(true);
UO.Print("Local distance override: " + UO.IgnoreDistanceCheck());
UO.IgnoreDistanceCheck(previous);
```

<a name="entry-api-uo-ignoredistancecheck-uo-ignoredistancecheck-chat"></a>
<a name="entry-api-uo-ignoredistancecheck-dans-le-chat"></a>
### Dans le chat

Utilisez le préfixe actuel du chat, initialement `,`. Séparez les arguments par des espaces. Une lecture affiche la valeur ; une écriture ne renvoie pas de texte. Bool accepte `true`/`false` ou `1`/`0`. Mettez entre guillemets les chaînes contenant des espaces et l’argument JSON entier. C# et le chat utilisent le même registre natif.

```text
,IgnoreDistanceCheck
,IgnoreDistanceCheck true
```

<a name="entry-api-uo-ignoredistancecheck-uo-ignoredistancecheck-related"></a>
<a name="entry-api-uo-ignoredistancecheck-commandes-associées"></a>
### Commandes associées

[État d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings)


<a name="entry-api-uo-ignoreoff"></a>

[Українська](UO-Commands-19#entry-api-uo-ignoreoff) · [Русский](RU-UO-Commands-19#entry-api-uo-ignoreoff) · [English](EN-UO-Commands-15#entry-api-uo-ignoreoff) · [Deutsch](DE-UO-Commands-16#entry-api-uo-ignoreoff) · [Français](FR-UO-Commands-16#entry-api-uo-ignoreoff) · [Italiano](IT-UO-Commands-16#entry-api-uo-ignoreoff) · [Español](ES-UO-Commands-16#entry-api-uo-ignoreoff) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-ignoreoff) · [日本語](JA-UO-Commands-17#entry-api-uo-ignoreoff) · [한국어](KO-UO-Commands-16#entry-api-uo-ignoreoff)

<a name="entry-api-uo-ignoreoff-uoignoreoff"></a>
## UO.IgnoreOff

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-ignoreoff-signatures-c"></a>
### Signatures C

```csharp
void UO.IgnoreOff(object? objID);
```

Supprime un serial de la liste des ignorés normaux.

<a name="entry-api-uo-ignoreoff-paramètres"></a>
### Paramètres

- `objID` — Objet série/ID : int, chaîne numérique/hexadécimale ou alias établi, par exemple "lasttarget". Ce n'est pas graphic/type. Vérifiez l’objet chargé avant d’agir.

<a name="entry-api-uo-ignoreoff-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

<a name="entry-api-uo-ignoreoff-comportement"></a>
### Comportement

- Bridge.Unignore supprime ID de State.IgnoredSerials. Les autres filtres serial et nommés AddIgnoreList ne sont pas effacés ; les objets ne sont pas supprimés du monde.
- Changement local du filtre de recherche ; les paquets ne sont pas envoyés.
- Ce paramètre appartient à l’exécution actuelle du script. Un nouveau lancement copie une fois les valeurs indépendantes du moteur/chat, jamais le Profile graphique. Le setter d’un script ne modifie ni l’interface ni les autres scripts en cours. Les objets nommés, types, ensembles d’équipement, listes Ignore et valeurs globales gardent volontairement leur portée partagée documentée. Une commande isolée du chat modifie le contexte durable du moteur. Les commandes suivantes lisent cette valeur et les nouveaux lancements la copient ; les scripts déjà actifs conservent leurs valeurs. L’automatisation du chat possède son propre contrôleur, actif après le retour de la commande. L’automatisation graphique a des paramètres distincts.

<a name="entry-api-uo-ignoreoff-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-ignoreoff-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.IgnoreOff");
UO.IgnoreOff(UO.GetSerial("lasttarget"));
```

<a name="entry-api-uo-ignoreoff-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Supprime un serial de la liste des ignorés normaux.

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(id)))
{
    UO.IgnoreOff(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-ignoreoff-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- Bridge.Unignore supprime ID de State.IgnoredSerials. Les autres filtres serial et nommés AddIgnoreList ne sont pas effacés ; les objets ne sont pas supprimés du monde.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.GetSerial("self");
    if (Truth(UO.Exists(id)))
    {
        UO.IgnoreOff(id);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-ignoreoff-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Changement local du filtre de recherche ; les paquets ne sont pas envoyés.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        ApplyToLoaded(UO.GetSerial("lasttarget"));
        return null;
    }

    void ApplyToLoaded(dynamic id)
    {
        if (Truth(UO.Exists(id)))
        {
            UO.IgnoreOff(id);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-ignoreoff-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-ignoreoff-uoignoreoffobjid--uoignoreoffany"></a>
#### `UO.IgnoreOff(objID)` — `UO.IgnoreOff(Any)`

**Paramètres:** `objID` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-7#helper-773dbe2e8f23effc).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Unignore`](FR-Runtime-Helpers-A#helper-a8c1df64624a4cf0): `bridge.Unignore(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "ignoreoff": bridge.Unignore(Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-ignorereset"></a>

[Українська](UO-Commands-19#entry-api-uo-ignorereset) · [Русский](RU-UO-Commands-19#entry-api-uo-ignorereset) · [English](EN-UO-Commands-15#entry-api-uo-ignorereset) · [Deutsch](DE-UO-Commands-16#entry-api-uo-ignorereset) · [Français](FR-UO-Commands-16#entry-api-uo-ignorereset) · [Italiano](IT-UO-Commands-16#entry-api-uo-ignorereset) · [Español](ES-UO-Commands-16#entry-api-uo-ignorereset) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-ignorereset) · [日本語](JA-UO-Commands-17#entry-api-uo-ignorereset) · [한국어](KO-UO-Commands-16#entry-api-uo-ignorereset)

<a name="entry-api-uo-ignorereset-uoignorereset"></a>
## UO.IgnoreReset

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-ignorereset-signatures-c"></a>
### Signatures C

```csharp
void UO.IgnoreReset();
```

Efface la liste normale des serial ignorés.

<a name="entry-api-uo-ignorereset-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="entry-api-uo-ignorereset-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

<a name="entry-api-uo-ignorereset-comportement"></a>
### Comportement

- Bridge.IgnoreReset appelle State.IgnoredSerials.Clear. Supprime tous les serial de ce filtre, y compris ceux ajoutés par une autre recherche dans la session de pont globale.
- N'efface pas le nom AddIgnoreList, ne supprime pas les objets ou ne réinitialise pas les résultats de FindType.
- Ce paramètre appartient à l’exécution actuelle du script. Un nouveau lancement copie une fois les valeurs indépendantes du moteur/chat, jamais le Profile graphique. Le setter d’un script ne modifie ni l’interface ni les autres scripts en cours. Les objets nommés, types, ensembles d’équipement, listes Ignore et valeurs globales gardent volontairement leur portée partagée documentée. Une commande isolée du chat modifie le contexte durable du moteur. Les commandes suivantes lisent cette valeur et les nouveaux lancements la copient ; les scripts déjà actifs conservent leurs valeurs. L’automatisation du chat possède son propre contrôleur, actif après le retour de la commande. L’automatisation graphique a des paramètres distincts.

<a name="entry-api-uo-ignorereset-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-ignorereset-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.IgnoreReset");
UO.IgnoreReset();
```

<a name="entry-api-uo-ignorereset-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Efface la liste normale des serial ignorés.

```csharp
UO.IgnoreReset();
```

<a name="entry-api-uo-ignorereset-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- Bridge.IgnoreReset appelle State.IgnoredSerials.Clear. Supprime tous les serial de ce filtre, y compris ceux ajoutés par une autre recherche dans la session de pont globale.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.GetIgnoreList());
    UO.IgnoreReset();
    return null;
}
```

<a name="entry-api-uo-ignorereset-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- N'efface pas le nom AddIgnoreList, ne supprime pas les objets ou ne réinitialise pas les résultats de FindType.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.Ignore("lasttarget");
        UO.IgnoreReset();
        UO.Print(UO.GetIgnoreList());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-ignorereset-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-ignorereset-uoignorereset--uoignorereset"></a>
#### `UO.IgnoreReset()` — `UO.IgnoreReset()`

**Paramètres:** Aucun paramètre.

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.IgnoreReset`](FR-Runtime-Helpers-5#helper-54efd6ebcecd42b1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IgnoreReset`](FR-Runtime-Helpers-B#helper-be6aa4f1671a990d): `bridge.IgnoreReset()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void IgnoreReset() => bridge.IgnoreReset();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-ignorestaminacheck"></a>

<a name="entry-api-uo-ignorestaminacheck-uo-ignorestaminacheck"></a>
<a name="entry-api-uo-ignorestaminacheck-uoignorestaminacheck"></a>
## UO.IgnoreStaminaCheck

[Implémentation du point d’entrée](FR-Runtime-Entry-Points#entry-uo-ignorestaminacheck)

[Українська](UO-Topic-gameplay-settings#uo-ignorestaminacheck) · [English](EN-UO-Topic-gameplay-settings#uo-ignorestaminacheck) · [Русский](RU-UO-Topic-gameplay-settings#uo-ignorestaminacheck) · [Deutsch](DE-UO-Topic-gameplay-settings#uo-ignorestaminacheck) · [Français](FR-UO-Topic-gameplay-settings#uo-ignorestaminacheck) · [Italiano](IT-UO-Topic-gameplay-settings#uo-ignorestaminacheck) · [Español](ES-UO-Topic-gameplay-settings#uo-ignorestaminacheck) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uo-ignorestaminacheck) · [日本語](JA-UO-Topic-gameplay-settings#uo-ignorestaminacheck) · [한국어](KO-UO-Topic-gameplay-settings#uo-ignorestaminacheck)

<a name="entry-api-uo-ignorestaminacheck-uo-ignorestaminacheck-signatures"></a>
<a name="entry-api-uo-ignorestaminacheck-signatures-c"></a>
### Signatures C

```csharp
bool UO.IgnoreStaminaCheck();
void UO.IgnoreStaminaCheck(bool value);
```

<a name="entry-api-uo-ignorestaminacheck-uo-ignorestaminacheck-purpose"></a>
<a name="entry-api-uo-ignorestaminacheck-rôle"></a>
### Rôle

Lire sans argument ; modifier avec un argument — désactivation du seuil local d’endurance.

<a name="entry-api-uo-ignorestaminacheck-uo-ignorestaminacheck-parameters"></a>
<a name="entry-api-uo-ignorestaminacheck-paramètres"></a>
### Paramètres

| Paramètre | Type | Signification |
| --- | --- | --- |
| `value` | `bool` | `true` active la politique indiquée ; `false` la désactive. |

Aucun paramètre. → getter.

<a name="entry-api-uo-ignorestaminacheck-uo-ignorestaminacheck-returns"></a>
<a name="entry-api-uo-ignorestaminacheck-valeur-renvoyée"></a>
### Valeur renvoyée

`bool` — La valeur actuelle ; la lecture ne déclenche aucune action. Le setter ne renvoie rien.

Valeur initiale: `true`.

<a name="entry-api-uo-ignorestaminacheck-uo-ignorestaminacheck-ownership"></a>
<a name="entry-api-uo-ignorestaminacheck-portée"></a>
### Portée

Ce paramètre appartient à l’exécution actuelle du script. Un nouveau lancement copie une fois les valeurs indépendantes du moteur/chat, jamais le Profile graphique. Le setter d’un script ne modifie ni l’interface ni les autres scripts en cours. Les objets nommés, types, ensembles d’équipement, listes Ignore et valeurs globales gardent volontairement leur portée partagée documentée.

Une commande isolée du chat modifie le contexte durable du moteur. Les commandes suivantes lisent cette valeur et les nouveaux lancements la copient ; les scripts déjà actifs conservent leurs valeurs. L’automatisation du chat possède son propre contrôleur, actif après le retour de la commande. L’automatisation graphique a des paramètres distincts.

Voir [état d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings).

<a name="entry-api-uo-ignorestaminacheck-uo-ignorestaminacheck-behavior"></a>
<a name="entry-api-uo-ignorestaminacheck-comportement-réel"></a>
### Comportement réel

Pour cette exécution, true fixe `moveCheckStamina=0`, false fixe 1. Le passage entre personnages utilise le seuil distinct `moveThroughNPC`, que GUI IgnoreStamina ne remplace pas. Le serveur peut refuser le mouvement.

`InjectionRuntimeState.MoveCheckStamina → ScriptGameActionContext → PlayerMobile.Walk / Pathfinder`.

<a name="entry-api-uo-ignorestaminacheck-uo-ignorestaminacheck-examples"></a>
<a name="entry-api-uo-ignorestaminacheck-exemples-autonomes"></a>
### Exemples autonomes

Remplacez les identifiants et noms de démonstration avant l’exécution. Chaque bloc est un fichier `.csx` autonome complet, sans enveloppe cachée.

```csharp
bool current = UO.IgnoreStaminaCheck();
UO.Print("IgnoreStaminaCheck: " + current);
```

```csharp
UO.IgnoreStaminaCheck(true);
UO.moveThroughNPC(1000);
UO.Print("Ignore stamina: " + UO.IgnoreStaminaCheck());
UO.Print("NPC threshold: " + UO.moveThroughNPC());
```

<a name="entry-api-uo-ignorestaminacheck-uo-ignorestaminacheck-chat"></a>
<a name="entry-api-uo-ignorestaminacheck-dans-le-chat"></a>
### Dans le chat

Utilisez le préfixe actuel du chat, initialement `,`. Séparez les arguments par des espaces. Une lecture affiche la valeur ; une écriture ne renvoie pas de texte. Bool accepte `true`/`false` ou `1`/`0`. Mettez entre guillemets les chaînes contenant des espaces et l’argument JSON entier. C# et le chat utilisent le même registre natif.

```text
,IgnoreStaminaCheck
,IgnoreStaminaCheck false
```

<a name="entry-api-uo-ignorestaminacheck-uo-ignorestaminacheck-related"></a>
<a name="entry-api-uo-ignorestaminacheck-commandes-associées"></a>
### Commandes associées

[État d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings)


<a name="entry-api-uo-injournal"></a>

[Українська](UO-Commands-19#entry-api-uo-injournal) · [Русский](RU-UO-Commands-19#entry-api-uo-injournal) · [English](EN-UO-Commands-15#entry-api-uo-injournal) · [Deutsch](DE-UO-Commands-16#entry-api-uo-injournal) · [Français](FR-UO-Commands-16#entry-api-uo-injournal) · [Italiano](IT-UO-Commands-16#entry-api-uo-injournal) · [Español](ES-UO-Commands-16#entry-api-uo-injournal) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-injournal) · [日本語](JA-UO-Commands-17#entry-api-uo-injournal) · [한국어](KO-UO-Commands-16#entry-api-uo-injournal)

<a name="entry-api-uo-injournal-uoinjournal"></a>
## UO.InJournal

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-injournal-signatures-c"></a>
### Signatures C

```csharp
int UO.InJournal(object? pattern);
int UO.InJournal(object? pattern, object? maxLinesOrIgnoreCase);
int UO.InJournal(object? pattern, object? serial, object? color);
int UO.InJournal(object? pattern, object? serial, object? color, object? startTime);
int UO.InJournal(object? pattern, object? serial, object? color, object? startTime, object? endTime);
int UO.InJournal(object? pattern, object? serial, object? color, object? startTime, object? endTime, object? newestOnly);
int UO.InJournal(object? pattern, object? serial, object? color, object? startTime, object? endTime, object? newestOnly, object? caseSensitive);
```

Recherche un message dans le journal local et enregistre l'enregistrement trouvé avec ses champs.

<a name="entry-api-uo-injournal-paramètres"></a>
### Paramètres

- `pattern` — La sous-chaîne recherchée ou plusieurs alternatives via |, par exemple success|failed. Les espaces aux bords de chaque alternative sont supprimés, les alternatives vides sont ignorées. Il s'agit d'un texte brut, pas d'une expression régulière. Utilisez un modèle non vide.
- `maxLinesOrIgnoreCase` — Uniquement sous la forme de deux arguments : -1 — l'intégralité du journal disponible, non sensible à la casse ; 0 - ne cochez aucune ligne ; nombre positif - ne vérifiez pas plus que ce nombre de dernières lignes, sensible à la casse. Les autres valeurs négatives sont limitées à 0.
- `serial` — Le troisième argument et les suivants incluent la forme étendue. Le deuxième argument de ce formulaire est le numérique serial de l'auteur du message, et non graphic/type. -1 désactive le filtre ; 0 sélectionne serial=0. Une chaîne hexadécimale contenant un nombre est également convertie en nombre ; le nom d'alias d'objet n'est pas autorisé ici.
- `color` — Le troisième argument de la forme étendue est numérique UO hue ; -1 ou 0xFFFF désactive le filtre. 0 sélectionne hue=0. Ce n'est pas RGB.
- `startTime` — Étiquette de démarrage facultative Now(), int en millisecondes. Étant donné un endTime positif, la valeur startTime=0 signifie le début de l'exécution. Si les deux marques sont manquantes/non positives, il n'y a pas de filtre temporel.
- `endTime` — Étiquette de fin facultative Now(), int en millisecondes. Absent ou 0 - heure actuelle. L’ordre des frontières positives n’est pas significatif. Le futur label est limité à l'heure actuelle.
- `newestOnly` - Facultatif bool, par défaut false. true arrête la recherche après la première correspondance ; LineCount puis 0 ou 1. false compte toutes les lignes correspondantes, en choisissant toujours la plus récente.
- `caseSensitive` — Forme étendue bool facultative, par défaut false. true est sensible à la casse. En revanche, un formulaire composé uniquement de modèles est toujours sensible à la casse.

<a name="entry-api-uo-injournal-valeur-de-retour"></a>
### Valeur de retour
int : 0 – il n'y a pas de ligne appropriée ; un nombre positif est la position de l'entrée correspondante la plus récente, en comptant à partir de la fin de l'ensemble du journal, en commençant par 1. Il ne s'agit pas du nombre de correspondances ni du numéro alternatif du modèle. Pour l'index zéro, utilisez LineIndex/GetFoundedTextIndex, pour le nombre de correspondances, utilisez LineCount, pour le numéro alternatif, utilisez GetFoundedTextID. Les nouveaux messages ultérieurs peuvent modifier l'index, mais les champs enregistrés de l'enregistrement sélectionné restent disponibles.

<a name="entry-api-uo-injournal-comportement"></a>
### Comportement

- Recherche et Journal/GetJournal/LastJournalMessage enregistrent le texte et les champs d'une seule entrée dans le script actuel. Les nouveaux messages ne remplacent pas ces champs. Si un enregistrement est expulsé d'un journal limité, les champs conservés restent, mais LineIndex/GetFoundedTextIndex renvoie -1. La recherche ou la lecture suivante sélectionne une autre entrée ; une recherche infructueuse, un index invalide et un effacement via ce script réinitialisent la sélection.
- La recherche n'attend pas de nouveau texte. Le modèle vide dans le InJournal actuel correspond à n'importe quelle chaîne, mais ne donne pas d'alternative à ID ; pour vérifier les chaînes, utilisez HighJournal/LowJournal.
- La forme à deux arguments spécifie la limite/le cas, pas serial. Pour serial il est obligatoire de transmettre également la couleur. Un SetJournalLine à un seul argument peut limiter la zone de recherche.
- https://forum.yoko.com.ua/viewtopic.php?p=27633 ;  .

Now() fournit l'hôte de l'exécution en cours : il s'agit d'un nombre entier de millisecondes de la même horloge native que celle utilisée par le journal. Ne le remplacez pas par Environment.TickCount, l'heure Unix, ou votre propre Chronomètre : l'origine sera différente. Dans un programme .cs/.csproj normal, appelez context.Now() sur les CSharpScriptGlobals passés.

<a name="entry-api-uo-injournal-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-injournal-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.InJournal("You see");
UO.Print("InJournal: " + Convert.ToString(result));
```

<a name="entry-api-uo-injournal-1-vérifier-le-message-en-respectant-la-casse---script-direct"></a>
#### 1. Vérifier le message en respectant la casse - script direct

**Paramètres et déroulement de l’exécution :**

- pattern=Vous voyez, c'est une sous-chaîne, la casse est importante. found=0 signifie absent.
- Le texte est copié à partir de l'entrée trouvée ; l'arrivée d'un nouveau message ne le remplace pas.

```csharp
var found = UO.InJournal("You see");
if (Truth(found > 0))
{
    var text = UO.GetFoundedText();
    UO.Print(text);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-injournal-2-les-sélections-multiples-ne-sont-pas-sensibles-à-la-casse---fonction-de-script"></a>
#### 2. Les sélections multiples ne sont pas sensibles à la casse - fonction de script

**Paramètres et déroulement de l’exécution :**

- Le deuxième argument -1 supprime la limite de ligne et désactive le respect de la casse.
- result=0 pour le succès, 1 pour l'échec ; c'est le numéro de l'alternative, pas le ID du locuteur.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var found = UO.InJournal("success|failed", -1);
    if (Truth(found > 0))
    {
        var outcome = UO.GetFoundedTextID();
        UO.Print("Alternative: " + Convert.ToString(outcome));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-injournal-3-vérifiez-seulement-les-vingt-dernières-lignes---classe-de-script"></a>
#### 3. Vérifiez seulement les vingt dernières lignes - classe de script

**Paramètres et déroulement de l’exécution :**

- 20 - nombre maximum de lignes à vérifier, la casse est importante. matches - le nombre de lignes correspondantes dans la zone cochée.
- trouvé contient la position plus 1, pas de correspondances. L'écriture d'un texte de diagnostic peut également être ajoutée au journal.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var found = UO.InJournal("bank", 20);
        var matches = UO.LineCount();
        UO.Print("Matches: " + Convert.ToString(matches));
        return null;
    }
}
```

<a name="entry-api-uo-injournal-4-toutes-les-options-avancées---script-direct"></a>
#### 4. Toutes les options avancées - script direct

**Paramètres et déroulement de l’exécution :**

- serial=0x00001234 — exemple de l'auteur, color=0x0044 — hue. Remplacez par de vraies valeurs. démarré/endTime — marques en millisecondes.
- true arrête la recherche à la première ligne ; false n'est pas sensible à la casse. En attendant 350 ms séparément, InJournal ne s'attend pas.

```csharp
var started = Now();
UO.Wait(350);
var found = UO.InJournal("hello", 0x00001234, 0x0044, started, Now(), true, false);
if (Truth(found > 0))
{
    UO.Print(UO.GetFoundedText());
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-injournal-5-filtrer-par-heure-uniquement---fonction-de-script"></a>
#### 5. Filtrer par heure uniquement - fonction de script

**Paramètres et déroulement de l’exécution :**

- serial=-1 et color=-1 désactivent les deux filtres. Deux marqueurs limitent le temps.
- newestOnly et caseSensitive sont omis : false et false. Sans correspondance, 0 est renvoyé.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var started = Now();
    UO.Wait(100);
    var found = UO.InJournal("notice", -1, -1, started, Now());
    if (Truth(found == 0))
    {
        UO.Print("No matching message");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-injournal-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-injournal-uoinjournalpattern--uoinjournalany"></a>
#### `UO.InJournal(pattern)` — `UO.InJournal(Any)`

**Paramètres:** `pattern` (Any/String)

**Résultat:** `int` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-6#helper-63120908418238ad).
- [`InjectionScript.Runtime.InjectionApiUO.InJournal`](FR-Runtime-Helpers-0#helper-09adaceb2be61ed2): `InJournal(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](FR-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "injournal": return new InjectionValue(InJournal(Text(0)));
```

<a name="entry-api-uo-injournal-uoinjournalpattern--uoinjournalstring"></a>
#### `UO.InJournal(pattern)` — `UO.InJournal(String)`

**Paramètres:** `pattern` (Any/String)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.InJournal`](FR-Runtime-Helpers-0#helper-09adaceb2be61ed2).
- [`InjectionScript.Runtime.InjectionApiUO.InJournalCore`](FR-Runtime-Helpers-B#helper-be348883783d5ef9): `InJournalCore(pattern, -1, ignoreCase: false)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int InJournal(string pattern)

            => InJournalCore(pattern, -1, ignoreCase: false);
```

<a name="entry-api-uo-injournal-uoinjournalpattern-maxlinesorignorecase--uoinjournalstringinteger"></a>
#### `UO.InJournal(pattern, maxLinesOrIgnoreCase)` — `UO.InJournal(String,Integer)`

**Paramètres:** `pattern` (String), `maxLinesOrIgnoreCase` (Integer)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.InJournal`](FR-Runtime-Helpers-6#helper-68c36f19cb529c1a).
- [`InjectionScript.Runtime.InjectionApiUO.InJournalCore`](FR-Runtime-Helpers-B#helper-be348883783d5ef9): `InJournalCore(pattern, maxLinesOrIgnoreCase == -1 ? -1 : Math.Max(0, maxLinesOrIgnoreCase), ignoreCase: maxLinesOrIgnoreCase == -1)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int InJournal(string pattern, int maxLinesOrIgnoreCase)

            => InJournalCore(pattern,

                maxLinesOrIgnoreCase == -1 ? -1 : Math.Max(0, maxLinesOrIgnoreCase),

                ignoreCase: maxLinesOrIgnoreCase == -1);
```

<a name="entry-api-uo-injournal-uoinjournalpattern-serial-color--uoinjournalanyanyany"></a>
#### `UO.InJournal(pattern, serial, color)` — `UO.InJournal(Any,Any,Any)`

**Paramètres:** `pattern` (Any), `serial` (Any), `color` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [InJournal]`](FR-Runtime-Helpers-C#helper-ccadf3846778b17a).
- [`InjectionScript.Runtime.InjectionApiUO.CompactInJournal`](FR-Runtime-Helpers-0#helper-0d76122aea36d629): `CompactInJournal(values)`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactInJournal(values))
```

<a name="entry-api-uo-injournal-uoinjournalpattern-serial-color-starttime--uoinjournalanyanyanyany"></a>
#### `UO.InJournal(pattern, serial, color, startTime)` — `UO.InJournal(Any,Any,Any,Any)`

**Paramètres:** `pattern` (Any), `serial` (Any), `color` (Any), `startTime` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [InJournal]`](FR-Runtime-Helpers-C#helper-ccadf3846778b17a).
- [`InjectionScript.Runtime.InjectionApiUO.CompactInJournal`](FR-Runtime-Helpers-0#helper-0d76122aea36d629): `CompactInJournal(values)`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactInJournal(values))
```

<a name="entry-api-uo-injournal-uoinjournalpattern-serial-color-starttime-endtime--uoinjournalanyanyanyanyany"></a>
#### `UO.InJournal(pattern, serial, color, startTime, endTime)` — `UO.InJournal(Any,Any,Any,Any,Any)`

**Paramètres:** `pattern` (Any), `serial` (Any), `color` (Any), `startTime` (Any), `endTime` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [InJournal]`](FR-Runtime-Helpers-C#helper-ccadf3846778b17a).
- [`InjectionScript.Runtime.InjectionApiUO.CompactInJournal`](FR-Runtime-Helpers-0#helper-0d76122aea36d629): `CompactInJournal(values)`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactInJournal(values))
```

<a name="entry-api-uo-injournal-uoinjournalpattern-serial-color-starttime-endtime-newestonly--uoinjournalanyanyanyanyanyany"></a>
#### `UO.InJournal(pattern, serial, color, startTime, endTime, newestOnly)` — `UO.InJournal(Any,Any,Any,Any,Any,Any)`

**Paramètres:** `pattern` (Any), `serial` (Any), `color` (Any), `startTime` (Any), `endTime` (Any), `newestOnly` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [InJournal]`](FR-Runtime-Helpers-C#helper-ccadf3846778b17a).
- [`InjectionScript.Runtime.InjectionApiUO.CompactInJournal`](FR-Runtime-Helpers-0#helper-0d76122aea36d629): `CompactInJournal(values)`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactInJournal(values))
```

<a name="entry-api-uo-injournal-uoinjournalpattern-serial-color-starttime-endtime-newestonly-casesensitive--uoinjournalanyanyanyanyanyanyany"></a>
#### `UO.InJournal(pattern, serial, color, startTime, endTime, newestOnly, caseSensitive)` — `UO.InJournal(Any,Any,Any,Any,Any,Any,Any)`

**Paramètres:** `pattern` (Any), `serial` (Any), `color` (Any), `startTime` (Any), `endTime` (Any), `newestOnly` (Any), `caseSensitive` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [InJournal]`](FR-Runtime-Helpers-C#helper-ccadf3846778b17a).
- [`InjectionScript.Runtime.InjectionApiUO.CompactInJournal`](FR-Runtime-Helpers-0#helper-0d76122aea36d629): `CompactInJournal(values)`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactInJournal(values))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-injournalbetweentimes"></a>

[Українська](UO-Commands-19#entry-api-uo-injournalbetweentimes) · [Русский](RU-UO-Commands-19#entry-api-uo-injournalbetweentimes) · [English](EN-UO-Commands-15#entry-api-uo-injournalbetweentimes) · [Deutsch](DE-UO-Commands-16#entry-api-uo-injournalbetweentimes) · [Français](FR-UO-Commands-16#entry-api-uo-injournalbetweentimes) · [Italiano](IT-UO-Commands-16#entry-api-uo-injournalbetweentimes) · [Español](ES-UO-Commands-16#entry-api-uo-injournalbetweentimes) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-injournalbetweentimes) · [日本語](JA-UO-Commands-17#entry-api-uo-injournalbetweentimes) · [한국어](KO-UO-Commands-16#entry-api-uo-injournalbetweentimes)

<a name="entry-api-uo-injournalbetweentimes-uoinjournalbetweentimes"></a>
## UO.InJournalBetweenTimes

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-injournalbetweentimes-signatures-c"></a>
### Signatures C

```csharp
int UO.InJournalBetweenTimes(object? pattern, object? startTime);
int UO.InJournalBetweenTimes(object? pattern, object? startTime, object? endTime);
int UO.InJournalBetweenTimes(object? pattern, object? startTime, object? endTime, object? limit);
```

Recherche une chaîne entre deux horodatages d'exécution et stocke l'entrée correspondante la plus récente.

<a name="entry-api-uo-injournalbetweentimes-paramètres"></a>
### Paramètres

- `pattern` — La sous-chaîne recherchée ou plusieurs alternatives via |, par exemple success|failed. Les espaces aux bords de chaque alternative sont supprimés, les alternatives vides sont ignorées. Il s'agit d'un texte brut, pas d'une expression régulière. Utilisez un modèle non vide.
- `startTime` — Étiquette obligatoire Now() : int millisecondes à partir du début de l'exécution. 0 - début de l'exécution. Il ne s'agit pas de l'âge du dossier ni de la date fractionnaire LineTime.
- `endTime` — Étiquette de fin facultative Now(). En cas d'omission ou de non-positif, l'heure actuelle est utilisée. Les limites positives peuvent être transmises dans l’ordre inverse ; la limite future est limitée à l'heure actuelle.
- `limit` - Quatrième argument facultatif : -1 - aucune limite et insensible à la casse ; nombre positif : nombre maximum de lignes dans l'intervalle, sensible à la casse ; 0 et valeurs négatives sauf -1 - ne vérifient pas les chaînes.

<a name="entry-api-uo-injournalbetweentimes-valeur-de-retour"></a>
### Valeur de retour
int : 0 – il n'y a pas de ligne appropriée ; un nombre positif est la position de l'entrée correspondante la plus récente, en comptant à partir de la fin de l'ensemble du journal, en commençant par 1. Il ne s'agit pas du nombre de correspondances ni du numéro alternatif du modèle. Pour l'index zéro, utilisez LineIndex/GetFoundedTextIndex, pour le nombre de correspondances, utilisez LineCount, pour le numéro alternatif, utilisez GetFoundedTextID. Les nouveaux messages ultérieurs peuvent modifier l'index, mais les champs enregistrés de l'enregistrement sélectionné restent disponibles.

<a name="entry-api-uo-injournalbetweentimes-comportement"></a>
### Comportement

- Recherche et Journal/GetJournal/LastJournalMessage enregistrent le texte et les champs d'une seule entrée dans le script actuel. Les nouveaux messages ne remplacent pas ces champs. Si un enregistrement est expulsé d'un journal limité, les champs conservés restent, mais LineIndex/GetFoundedTextIndex renvoie -1. La recherche ou la lecture suivante sélectionne une autre entrée ; une recherche infructueuse, un index invalide et un effacement via ce script réinitialisent la sélection.
- Les formulaires avec deux ou trois arguments sont sensibles à la casse. Les bordures sont incluses. Le calcul de l'intervalle ne met pas le script en pause.
- Ici, transmettez des étiquettes entières à Now(). LineTime renvoie une autre unité. Répertoire principal : .

Now() fournit l'hôte de l'exécution en cours : il s'agit d'un nombre entier de millisecondes de la même horloge native que celle utilisée par le journal. Ne le remplacez pas par Environment.TickCount, l'heure Unix, ou votre propre Chronomètre : l'origine sera différente. Dans un programme .cs/.csproj normal, appelez context.Now() sur les CSharpScriptGlobals passés.

<a name="entry-api-uo-injournalbetweentimes-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-injournalbetweentimes-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.InJournalBetweenTimes("You see", 0, Now());
UO.Print("InJournalBetweenTimes: " + Convert.ToString(result));
```

<a name="entry-api-uo-injournalbetweentimes-1-vérifier-les-messages-après-laction---script-direct"></a>
#### 1. Vérifier les messages après l'action - script direct

**Paramètres et déroulement de l’exécution :**

- démarré est enregistré jusqu'à UseSkill. endTime omis - jusqu'à l'heure actuelle ; Hidden est un exemple de texte côté serveur.
- Le cas est pris en compte. Le message ne prouve pas l'état actuel ; UO.Hidden() lit l'état du personnage.

```csharp
var started = Now();
UO.UseSkill("Hiding");
UO.Wait(500);
if (Truth(UO.InJournalBetweenTimes("hidden", started) > 0))
{
    UO.Print(UO.GetFoundedText());
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-injournalbetweentimes-2-intervalle-fixe-depuis-le-démarrage---fonction-de-script"></a>
#### 2. Intervalle fixe depuis le démarrage - fonction de script

**Paramètres et déroulement de l’exécution :**

- startTime=0 — début de l'exécution ; terminé - étiquette de fin enregistrée en millisecondes.
- Les nouveaux messages après la fin ne sont pas inclus. Les anciens enregistrements avant l'exécution sont également en dehors de l'intervalle.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var ended = Now();
    var found = UO.InJournalBetweenTimes("notice", 0, ended);
    UO.Print("Search result: " + Convert.ToString(found));
    return null;
}
```

<a name="entry-api-uo-injournalbetweentimes-3-alternatives-insensibles-aux-intervalles-et-à-la-casse---classe-de-script"></a>
#### 3. Alternatives insensibles aux intervalles et à la casse - Classe de script

**Paramètres et déroulement de l’exécution :**

- Le dernier -1 supprime la limite de ligne et désactive la casse. Le troisième argument est l'étiquette de fin, pas le délai.
- Résultat ID : 0 pour réussite, 1 pour échec. La vérification de trouvé > 0 est requise.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var started = Now();
        UO.Wait(350);
        var found = UO.InJournalBetweenTimes("success|failed", started, Now(), -1);
        if (Truth(found > 0))
        {
            UO.Print(Convert.ToString(UO.GetFoundedTextID()));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    private int Now() => global::ClassicUO.CSharp.CSharpScriptContext.Current.Now();
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-injournalbetweentimes-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-injournalbetweentimes-uoinjournalbetweentimespattern-starttime--uoinjournalbetweentimesanyany"></a>
#### `UO.InJournalBetweenTimes(pattern, startTime)` — `UO.InJournalBetweenTimes(Any,Any)`

**Paramètres:** `pattern` (Any/String), `startTime` (Any/Integer)

**Résultat:** `int` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-3#helper-3cd57e690d4f6d37).
- [`InjectionScript.Runtime.InjectionApiUO.InJournalBetweenTimes`](FR-Runtime-Helpers-D#helper-dbe2274817a55478): `InJournalBetweenTimes(Text(0), Arg(1), Arg(2), Arg(3))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](FR-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.InJournalBetweenTimes`](FR-Runtime-Helpers-B#helper-b775a713963ea1f5): `InJournalBetweenTimes(Text(0), Arg(1), Arg(2))`.
- [`InjectionScript.Runtime.InjectionApiUO.InJournalBetweenTimes`](FR-Runtime-Helpers-0#helper-0c02891ca0c0f4fa): `InJournalBetweenTimes(Text(0), Arg(1))`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "injournalbetweentimes":

                    if (arguments.Length > 3)

                        return new InjectionValue(InJournalBetweenTimes(Text(0), Arg(1), Arg(2), Arg(3)));

                    if (arguments.Length > 2)

                        return new InjectionValue(InJournalBetweenTimes(Text(0), Arg(1), Arg(2)));

                    return new InjectionValue(InJournalBetweenTimes(Text(0), Arg(1)));
```

<a name="entry-api-uo-injournalbetweentimes-uoinjournalbetweentimespattern-starttime--uoinjournalbetweentimesstringinteger"></a>
#### `UO.InJournalBetweenTimes(pattern, startTime)` — `UO.InJournalBetweenTimes(String,Integer)`

**Paramètres:** `pattern` (Any/String), `startTime` (Any/Integer)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.InJournalBetweenTimes`](FR-Runtime-Helpers-0#helper-0c02891ca0c0f4fa).
- [`InjectionScript.Runtime.InjectionApiUO.InJournalBetweenTimesCore`](FR-Runtime-Helpers-B#helper-baa8378f0b60387c): `InJournalBetweenTimesCore(pattern, startTime, CurrentJournalTime(), -1, ignoreCase: false)`.
- [`InjectionScript.Runtime.InjectionApiUO.CurrentJournalTime`](FR-Runtime-Helpers-8#helper-8d396f97bf6e0f77): `CurrentJournalTime()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int InJournalBetweenTimes(string pattern, int startTime)

            => InJournalBetweenTimesCore(pattern, startTime, CurrentJournalTime(), -1, ignoreCase: false);
```

<a name="entry-api-uo-injournalbetweentimes-uoinjournalbetweentimespattern-starttime-endtime--uoinjournalbetweentimesanyanyany"></a>
#### `UO.InJournalBetweenTimes(pattern, startTime, endTime)` — `UO.InJournalBetweenTimes(Any,Any,Any)`

**Paramètres:** `pattern` (Any/String), `startTime` (Any/Integer), `endTime` (Any/Integer)

**Résultat:** `int` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-3#helper-3cd57e690d4f6d37).
- [`InjectionScript.Runtime.InjectionApiUO.InJournalBetweenTimes`](FR-Runtime-Helpers-D#helper-dbe2274817a55478): `InJournalBetweenTimes(Text(0), Arg(1), Arg(2), Arg(3))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](FR-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.InJournalBetweenTimes`](FR-Runtime-Helpers-B#helper-b775a713963ea1f5): `InJournalBetweenTimes(Text(0), Arg(1), Arg(2))`.
- [`InjectionScript.Runtime.InjectionApiUO.InJournalBetweenTimes`](FR-Runtime-Helpers-0#helper-0c02891ca0c0f4fa): `InJournalBetweenTimes(Text(0), Arg(1))`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "injournalbetweentimes":

                    if (arguments.Length > 3)

                        return new InjectionValue(InJournalBetweenTimes(Text(0), Arg(1), Arg(2), Arg(3)));

                    if (arguments.Length > 2)

                        return new InjectionValue(InJournalBetweenTimes(Text(0), Arg(1), Arg(2)));

                    return new InjectionValue(InJournalBetweenTimes(Text(0), Arg(1)));
```

<a name="entry-api-uo-injournalbetweentimes-uoinjournalbetweentimespattern-starttime-endtime--uoinjournalbetweentimesstringintegerinteger"></a>
#### `UO.InJournalBetweenTimes(pattern, startTime, endTime)` — `UO.InJournalBetweenTimes(String,Integer,Integer)`

**Paramètres:** `pattern` (Any/String), `startTime` (Any/Integer), `endTime` (Any/Integer)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.InJournalBetweenTimes`](FR-Runtime-Helpers-B#helper-b775a713963ea1f5).
- [`InjectionScript.Runtime.InjectionApiUO.InJournalBetweenTimesCore`](FR-Runtime-Helpers-B#helper-baa8378f0b60387c): `InJournalBetweenTimesCore(pattern, startTime, endTime, -1, ignoreCase: false)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int InJournalBetweenTimes(string pattern, int startTime, int endTime)

            => InJournalBetweenTimesCore(pattern, startTime, endTime, -1, ignoreCase: false);
```

<a name="entry-api-uo-injournalbetweentimes-uoinjournalbetweentimespattern-starttime-endtime-limit--uoinjournalbetweentimesanyanyanyany"></a>
#### `UO.InJournalBetweenTimes(pattern, startTime, endTime, limit)` — `UO.InJournalBetweenTimes(Any,Any,Any,Any)`

**Paramètres:** `pattern` (Any/String), `startTime` (Any/Integer), `endTime` (Any/Integer), `limit` (Any/Integer)

**Résultat:** `int` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-3#helper-3cd57e690d4f6d37).
- [`InjectionScript.Runtime.InjectionApiUO.InJournalBetweenTimes`](FR-Runtime-Helpers-D#helper-dbe2274817a55478): `InJournalBetweenTimes(Text(0), Arg(1), Arg(2), Arg(3))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](FR-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.InJournalBetweenTimes`](FR-Runtime-Helpers-B#helper-b775a713963ea1f5): `InJournalBetweenTimes(Text(0), Arg(1), Arg(2))`.
- [`InjectionScript.Runtime.InjectionApiUO.InJournalBetweenTimes`](FR-Runtime-Helpers-0#helper-0c02891ca0c0f4fa): `InJournalBetweenTimes(Text(0), Arg(1))`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "injournalbetweentimes":

                    if (arguments.Length > 3)

                        return new InjectionValue(InJournalBetweenTimes(Text(0), Arg(1), Arg(2), Arg(3)));

                    if (arguments.Length > 2)

                        return new InjectionValue(InJournalBetweenTimes(Text(0), Arg(1), Arg(2)));

                    return new InjectionValue(InJournalBetweenTimes(Text(0), Arg(1)));
```

<a name="entry-api-uo-injournalbetweentimes-uoinjournalbetweentimespattern-starttime-endtime-limit--uoinjournalbetweentimesstringintegerintegerinteger"></a>
#### `UO.InJournalBetweenTimes(pattern, startTime, endTime, limit)` — `UO.InJournalBetweenTimes(String,Integer,Integer,Integer)`

**Paramètres:** `pattern` (Any/String), `startTime` (Any/Integer), `endTime` (Any/Integer), `limit` (Any/Integer)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.InJournalBetweenTimes`](FR-Runtime-Helpers-D#helper-dbe2274817a55478).
- [`InjectionScript.Runtime.InjectionApiUO.InJournalBetweenTimesCore`](FR-Runtime-Helpers-B#helper-baa8378f0b60387c): `InJournalBetweenTimesCore(pattern, startTime, endTime, limit == -1 ? -1 : Math.Max(0, limit), ignoreCase: limit == -1)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int InJournalBetweenTimes(string pattern, int startTime, int endTime, int limit)

            => InJournalBetweenTimesCore(pattern, startTime, endTime,

                limit == -1 ? -1 : Math.Max(0, limit), ignoreCase: limit == -1);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-inparty"></a>

[Українська](UO-Commands-19#entry-api-uo-inparty) · [Русский](RU-UO-Commands-19#entry-api-uo-inparty) · [English](EN-UO-Commands-15#entry-api-uo-inparty) · [Deutsch](DE-UO-Commands-16#entry-api-uo-inparty) · [Français](FR-UO-Commands-16#entry-api-uo-inparty) · [Italiano](IT-UO-Commands-16#entry-api-uo-inparty) · [Español](ES-UO-Commands-16#entry-api-uo-inparty) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-inparty) · [日本語](JA-UO-Commands-17#entry-api-uo-inparty) · [한국어](KO-UO-Commands-16#entry-api-uo-inparty)

<a name="entry-api-uo-inparty-uoinparty"></a>
## UO.InParty

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-inparty-signatures-c"></a>
### Signatures C

```csharp
int UO.InParty();
```

Vérifie la présence d'un groupe actuel en fonction du statut de partie du client.

<a name="entry-api-uo-inparty-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="entry-api-uo-inparty-valeur-de-retour"></a>
### Valeur de retour

int 1 — un leader serial non nul est connu dans le Parti. int 0 - il n'y a pas de leader. Il ne s'agit pas du nombre de participants ni de l'indice de votre propre personnage dans la liste.

Le résultat de la commande est un indicateur numérique : 1 signifie une condition remplie, 0 signifie une condition non remplie. Après var result = command(...) vérifiez si (result != 0) ou if (result == 0). Enregistrez le résultat d'un appel : un appel répété peut effectuer à nouveau l'action ou lire l'état qui a déjà changé.

<a name="entry-api-uo-inparty-comportement"></a>
### Comportement

- Le modèle client local est lu ; Il n'y a aucune requête au serveur, pas d'attente ni de déplacement.
- Le résultat fait référence au moment de la lecture. Après UO.Wait ou une autre action, l'objet et ses drapeaux peuvent changer.
- Ce client vérifie Party.Leader, pas seulement le nombre de lignes de liste non vides. Si l'invitation est acceptée, le statut changera après la mise à jour du serveur.

<a name="entry-api-uo-inparty-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-inparty-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.InParty();
UO.Print("InParty: " + Convert.ToString(result));
```

<a name="entry-api-uo-inparty-1-script-fork-basé-sur-la-présence-du-groupe---script-direct"></a>
#### 1. Script Fork basé sur la présence du groupe - script direct

**Paramètres et déroulement de l’exécution :**

- Il n'y a pas d'arguments. Le groupe du personnage actuel est coché.
- L'équipe ne crée pas de groupe et n'accepte pas l'invitation.

```csharp
if (Truth(UO.InParty()))
{
    UO.Print("Party is active");
}
else
{
    UO.Print("No active party");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-inparty-2-enregistrer-létat-une-fois---fonction-de-script"></a>
#### 2. Enregistrer l'état une fois - Fonction de script

**Paramètres et déroulement de l’exécution :**

- inParty est un bool numérique, pas le nombre de participants.
- La réutilisation d'une variable ne relit pas le groupe modifié.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var inParty = UO.InParty();
    UO.Print("Party 1/0: " + Convert.ToString(inParty));
    return null;
}
```

<a name="entry-api-uo-inparty-3-attendez-une-mise-à-jour-pas-plus-de-quelques-vérifications---classe-de-script"></a>
#### 3. Attendez une mise à jour pas plus de quelques vérifications - classe de script

**Paramètres et déroulement de l’exécution :**

- Pas plus de 10 pauses pendant 200 ms ; Le cycle est limité à environ deux secondes plus l'exécution de la commande.
- Attendre n’envoie pas d’invitations et ne garantit pas l’adhésion au groupe.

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
        var attempts = 0;
        while (Truth(UO.InParty() == 0) && Truth(attempts < 10))
        {
            await Delay(200);
            attempts = attempts + 1;
        }

        if (Truth(UO.InParty()))
        {
            UO.Print("Party state received");
        }
        else
        {
            UO.Print("Party still absent");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-inparty-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-inparty-uoinparty--uoinparty"></a>
#### `UO.InParty()` — `UO.InParty()`

**Paramètres:** Aucun paramètre.

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-3#helper-39f3a6828881564b).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.InParty`](FR-Runtime-Helpers-F#helper-f143eb7f3ad9292f): `bridge.InParty()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "inparty": return new InjectionValue(bridge.InParty());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-inj2euo"></a>

[Українська](UO-Commands-19#entry-api-uo-inj2euo) · [Русский](RU-UO-Commands-19#entry-api-uo-inj2euo) · [English](EN-UO-Commands-15#entry-api-uo-inj2euo) · [Deutsch](DE-UO-Commands-16#entry-api-uo-inj2euo) · [Français](FR-UO-Commands-16#entry-api-uo-inj2euo) · [Italiano](IT-UO-Commands-16#entry-api-uo-inj2euo) · [Español](ES-UO-Commands-16#entry-api-uo-inj2euo) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-inj2euo) · [日本語](JA-UO-Commands-17#entry-api-uo-inj2euo) · [한국어](KO-UO-Commands-16#entry-api-uo-inj2euo)

<a name="entry-api-uo-inj2euo-uoinj2euo"></a>
## UO.Inj2EUO

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-inj2euo-signatures-c"></a>
### Signatures C

```csharp
string UO.Inj2EUO(object? serialValue);
```

Encode le numéro de bit 32 serial avec les lettres A..Z pour EasyUO.

<a name="entry-api-uo-inj2euo-paramètres"></a>
### Paramètres

- `serialValue` — Numéro jusqu'à NumberConversions.ToInt, puis uint non signé avec les bits conservés. Pour un alias, obtenez d'abord GetSerial/Hex2Int.

<a name="entry-api-uo-inj2euo-valeur-de-retour"></a>
### Valeur de retour

string sont les chiffres de base habituels 26 avec A=0..Z=25. Zéro donne "A". Ce n'est pas un hexadécimal ou un nom d'objet.

<a name="entry-api-uo-inj2euo-comportement"></a>
### Comportement

- L'algorithme insère la lettre A + valeur % 26 à gauche et divise uint par 26 à zéro. Il s'agit de la propre conversion du projet, et non du numéro de colonne Excel A1.
- EUO2Inj effectue la conversion inverse en chaîne hexadécimale. L'encodage ne crée pas d'objet et ne le demande pas au client.

<a name="entry-api-uo-inj2euo-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-inj2euo-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.Inj2EUO(0);
UO.Print("Inj2EUO: " + Convert.ToString(result));
```

<a name="entry-api-uo-inj2euo-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Encode le numéro de bit 32 serial avec les lettres A..Z pour EasyUO.

```csharp
UO.Print(UO.Inj2EUO(0));
```

<a name="entry-api-uo-inj2euo-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- L'algorithme insère la lettre A + valeur % 26 à gauche et divise uint par 26 à zéro. Il s'agit de la propre conversion du projet, et non du numéro de colonne Excel A1.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.Inj2EUO(26));
    UO.Print(UO.Inj2EUO(25));
    return null;
}
```

<a name="entry-api-uo-inj2euo-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- EUO2Inj effectue la conversion inverse en chaîne hexadécimale. L'encodage ne crée pas d'objet et ne le demande pas au client.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var value = UO.Hex2Int("0x40001234");
        var encoded = UO.Inj2EUO(value);
        UO.Print(encoded);
        UO.Print(UO.EUO2Inj(encoded));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-inj2euo-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-inj2euo-uoinj2euoserialvalue--uoinj2euoany"></a>
#### `UO.Inj2EUO(serialValue)` — `UO.Inj2EUO(Any)`

**Paramètres:** `serialValue` (Any)

**Résultat:** `string` / `String`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Inj2EUO`](FR-Runtime-Helpers-7#helper-747d9022e3296b9e).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(serialValue)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public string Inj2EUO(InjectionValue serialValue)

        {

            uint value = unchecked((uint)NumberConversions.ToInt(serialValue));

            if (value == 0)

                return "A";

            var result = new StringBuilder();

            while (value > 0)

            {

                result.Insert(0, (char)('A' + value % 26));

                value /= 26;

            }

            return result.ToString();

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-int"></a>

[Українська](UO-Commands-19#entry-api-uo-int) · [Русский](RU-UO-Commands-19#entry-api-uo-int) · [English](EN-UO-Commands-15#entry-api-uo-int) · [Deutsch](DE-UO-Commands-16#entry-api-uo-int) · [Français](FR-UO-Commands-16#entry-api-uo-int) · [Italiano](IT-UO-Commands-16#entry-api-uo-int) · [Español](ES-UO-Commands-16#entry-api-uo-int) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-int) · [日本語](JA-UO-Commands-17#entry-api-uo-int) · [한국어](KO-UO-Commands-17#entry-api-uo-int)

<a name="entry-api-uo-int-uoint"></a>
## UO.Int

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-int-signatures-c"></a>
### Signatures C

```csharp
int UO.Int();
```

Lit l'intelligence actuelle (Intelligence, INT) du personnage.

<a name="entry-api-uo-int-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="entry-api-uo-int-valeur-de-retour"></a>
### Valeur de retour

int — points de statistiques actuels, 0..65535 dans le modèle client ; pas de pourcentage, ID, compétence, mode de verrouillage ou bool. 0 signifie également un caractère manquant/supprimé ou un objet inaccessible. Comparez avec l'exigence numérique, pas == true. Il ne s’agit pas d’un plafond statistique ou d’une valeur de base garantie sans modificateurs.

<a name="entry-api-uo-int-comportement"></a>
### Comportement

- La commande ne prend aucun argument. Utilisez les signatures exactes ci-dessus.
- Lit Player.Intelligence si le joueur existe et n'a pas été détruit ; sinon 0. Un personnage mort présent n'est pas un objet supprimé. La statistique n'est pas calculée à partir de HP, de mana ou d'endurance.
- GetStr/GetInt/GetDex acceptent ObjID. Les données PlayerMobile ne sont disponibles que pour self ; pour un autre serial - 0, même pour un mobile chargé. Les caractéristiques de quelqu'un d'autre ne sont ni substituées ni devinées.
- Invoke lit sur le flux du jeu avec la possibilité d'annuler l'attente par script. N'interroge pas l'état, n'ouvre pas la cible, n'envoie pas de paquet, ne modifie pas les caractéristiques et n'ajoute pas de délai.
- Chaque appel lit à nouveau les données locales. La variable stocke l'instantané ; les lectures individuelles peuvent recevoir différentes mises à jour du serveur. Un résultat non nul ne teste pas la connexion. Zéro peut être une valeur ou aucune donnée.
- C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool. `UO.Int()`, `UO.Intelligence()`, `UO.GetInt()`, `UO.GetIntelligence()`.

<a name="entry-api-uo-int-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-int-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.Int();
UO.Print("Int: " + Convert.ToString(result));
```

<a name="entry-api-uo-int-1-points-de-lecture-et-daffichage---script-direct"></a>
#### 1. Points de lecture et d'affichage - script direct

**Paramètres et déroulement de l’exécution :**

- value stocke le résultat numérique ; Convert.ToString le formate simplement pour le magazine. Il n'y a pas d'arguments ni d'actions de personnages.

```csharp
var value = UO.Int();
UO.Print("Intelligence: " + Convert.ToString(value));
```

<a name="entry-api-uo-int-2-comparez-deux-images---fonction-de-script"></a>
#### 2. Comparez deux images - fonction de script

**Paramètres et déroulement de l’exécution :**

- avant et après 1000 ms séparés ; UO.Wait ajouté à l'exemple. change=after-before peut être positif, nul ou négatif. En soi, il ne fait pas la distinction entre toutes les mises à jour intermédiaires et la sortie du monde.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.Int();
    await Delay(1000);
    var after = UO.Int();
    var change = after - before;
    UO.Print("Change: " + Convert.ToString(change));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-int-3-fonction-de-validation-complète-des-exigences---classe-de-script"></a>
#### 3. Fonction de validation complète des exigences - Classe de script

**Paramètres et déroulement de l’exécution :**

- minimum=80 est un exemple d'exigence, pas de limite client. AttributeAtLeast(minimum) rejette le caractère manquant, lit une fois la caractéristique et renvoie bool : true ou false si >= minimum. La signification logique est donnée par la comparaison et non par la caractéristique elle-même.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        if (Truth(Truth(AttributeAtLeast(80)) == true))
        {
            UO.Print("Requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic AttributeAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.Int();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-int-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-int-uoint--uoint"></a>
#### `UO.Int()` — `UO.Int()`

**Paramètres:** Aucun paramètre.

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-E#helper-ea8e5b28b58951f3).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Intelligence`](FR-Runtime-Helpers-0#helper-0a24187e0c144474): `bridge.Intelligence`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "int": return new InjectionValue(bridge.Intelligence);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


