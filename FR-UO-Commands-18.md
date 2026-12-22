# Commandes UO 18

<a name="entry-api-uo-iswaittargetactive"></a>

[Українська](UO-Commands-20#entry-api-uo-iswaittargetactive) · [Русский](RU-UO-Commands-21#entry-api-uo-iswaittargetactive) · [English](EN-UO-Commands-16#entry-api-uo-iswaittargetactive) · [Deutsch](DE-UO-Commands-17#entry-api-uo-iswaittargetactive) · [Français](FR-UO-Commands-18#entry-api-uo-iswaittargetactive) · [Italiano](IT-UO-Commands-17#entry-api-uo-iswaittargetactive) · [Español](ES-UO-Commands-17#entry-api-uo-iswaittargetactive) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-iswaittargetactive) · [日本語](JA-UO-Commands-19#entry-api-uo-iswaittargetactive) · [한국어](KO-UO-Commands-18#entry-api-uo-iswaittargetactive)

<a name="entry-api-uo-iswaittargetactive-uoiswaittargetactive"></a>
## UO.IsWaitTargetActive

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-iswaittargetactive-signatures-c"></a>
### Signatures C

```csharp
dynamic UO.IsWaitTargetActive();
```

Vérifie si les réponses préparées restent dans la file d'attente cible.

<a name="entry-api-uo-iswaittargetactive-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="entry-api-uo-iswaittargetactive-valeur-de-retour"></a>
### Valeur de retour

int 1 - il y a une cible différée non annulée d'un objet, d'une tuile ou une annulation de la prochaine vue ; 0 - la file d'attente est vide. Il ne s'agit pas d'avoir un curseur ouvert ; pour le curseur, utilisez TargetPresent/Targeting.

Le résultat de la commande est un indicateur numérique : 1 signifie une condition remplie, 0 signifie une condition non remplie. Après var result = command(...) vérifiez si (result != 0) ou if (result == 0). Enregistrez le résultat d'un appel : un appel répété peut effectuer à nouveau l'action ou lire l'état qui a déjà changé.

<a name="entry-api-uo-iswaittargetactive-comportement"></a>
### Comportement

- La file d'attente entière du client est lue. Si plusieurs procédures s'exécutent simultanément, les réponses de chacune d'elles sont prises en compte.
- Zéro signifie simplement qu’aucune réponse n’est en attente. Il ne confirme pas l'utilisation réussie d'une compétence ou d'un sort sur le serveur.

<a name="entry-api-uo-iswaittargetactive-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-iswaittargetactive-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.IsWaitTargetActive();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-iswaittargetactive-1-préparation-du-chèque---script-direct"></a>
#### 1. Préparation du chèque - script direct

**Paramètres et déroulement de l’exécution :**

- Après WaitTargetSelf et avant la cible du serveur 1 est attendue.
- CancelWaitTarget efface la file d'attente ; le test suivant donne 0.

```csharp
UO.WaitTargetSelf();
UO.Print(Convert.ToString(UO.IsWaitTargetActive()));
UO.CancelWaitTarget();
```

<a name="entry-api-uo-iswaittargetactive-2-attendre-sans-relâche-que-la-réponse-soit-dépensée---fonction-de-script"></a>
#### 2. Attendre sans relâche que la réponse soit dépensée - fonction de script

**Paramètres et déroulement de l’exécution :**

- Le contrôle n'a aucun paramètre. UO.Wait=50 ms, attentes maximales de 20.
- Si la réponse demeure, elle est annulée. Ajoutez une vérification du résultat de l'action du serveur séparément.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var attempts = 0;
    while (Truth(UO.IsWaitTargetActive()) && Truth(attempts < 20))
    {
        await Delay(50);
        attempts = attempts + 1;
    }

    if (Truth(UO.IsWaitTargetActive()))
    {
        UO.CancelWaitTarget();
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-iswaittargetactive-3-afficher-la-différence-entre-la-file-dattente-et-la-vue---classe-de-script"></a>
#### 3. Afficher la différence entre la file d'attente et la vue - classe de script

**Paramètres et déroulement de l’exécution :**

- La première ligne montre les réponses différées, la seconde l'état de la vue.
- Une file d'attente sans curseur et un curseur sans file d'attente sont possibles ; ces valeurs ne sont pas interchangeables.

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
        UO.Print("Queued: " + Convert.ToString(UO.IsWaitTargetActive()));
        UO.Print("Cursor: " + Convert.ToString(UO.TargetPresent()));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-iswaittargetactive-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-iswaittargetactive-uoiswaittargetactive--uoiswaittargetactive"></a>
#### `UO.IsWaitTargetActive()` — `UO.IsWaitTargetActive()`

**Paramètres:** Aucun paramètre.

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-7#helper-78ff6b4281589647).
- [`InjectionScript.Runtime.InjectionApiUO.Waiting`](FR-Runtime-Helpers-E#helper-e1bada92fcb5c152): `Waiting()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "iswaittargetactive": return new InjectionValue(Waiting());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-iswarmode"></a>

[Українська](UO-Commands-21#entry-api-uo-iswarmode) · [Русский](RU-UO-Commands-21#entry-api-uo-iswarmode) · [English](EN-UO-Commands-16#entry-api-uo-iswarmode) · [Deutsch](DE-UO-Commands-17#entry-api-uo-iswarmode) · [Français](FR-UO-Commands-18#entry-api-uo-iswarmode) · [Italiano](IT-UO-Commands-17#entry-api-uo-iswarmode) · [Español](ES-UO-Commands-17#entry-api-uo-iswarmode) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-iswarmode) · [日本語](JA-UO-Commands-19#entry-api-uo-iswarmode) · [한국어](KO-UO-Commands-18#entry-api-uo-iswarmode)

<a name="entry-api-uo-iswarmode-uoiswarmode"></a>
## UO.IsWarMode

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-iswarmode-signatures-c"></a>
### Signatures C

```csharp
int UO.IsWarMode(object? objID);
```

Vérifie la position de combat du mobile.

<a name="entry-api-uo-iswarmode-paramètres"></a>
### Paramètres

- `objID` — Obligatoire serial/ID d'un objet spécifique : int, chaîne hexadécimale ou alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse ou nom AddObject. Ce n'est pas graphic/type. Le nom non spécifié se résout en 0 ; la commande n'ouvre aucune nouvelle cible. L'argument est requis; pour vous-même, passez self.

<a name="entry-api-uo-iswarmode-valeur-de-retour"></a>
### Valeur de retour

int 1 — le mobile chargé a l'attribut InWarMode. int 0 - l'attribut est manquant, l'objet n'est pas mobile, inconnu ou supprimé. Ne vous dit pas qui le personnage attaque et n'active pas le mode combat. La lecture du mode étranger est limitée aux données reçues du serveur.

Le résultat de la commande est un indicateur numérique : 1 signifie une condition remplie, 0 signifie une condition non remplie. Après var result = command(...) vérifiez si (result != 0) ou if (result == 0). Enregistrez le résultat d'un appel : un appel répété peut effectuer à nouveau l'action ou lire l'état qui a déjà changé.

<a name="entry-api-uo-iswarmode-comportement"></a>
### Comportement

- Le modèle client local est lu ; Il n'y a aucune requête au serveur, pas d'attente ni de déplacement.
- Le résultat fait référence au moment de la lecture. Après UO.Wait ou une autre action, l'objet et ses drapeaux peuvent changer.
- Ne vous dit pas qui le personnage attaque et n'active pas le mode combat. La lecture du mode étranger est limitée aux données reçues du serveur.

<a name="entry-api-uo-iswarmode-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-iswarmode-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.IsWarMode("self");
UO.Print("IsWarMode: " + Convert.ToString(result));
```

<a name="entry-api-uo-iswarmode-1-vérifiez-votre-propre-état---script-direct"></a>
#### 1. Vérifiez votre propre état - script direct

**Paramètres et déroulement de l’exécution :**

- L'argument self sélectionne explicitement son caractère. état - 1/0 uniquement.
- Ne vous dit pas qui le personnage attaque et n'active pas le mode combat. La lecture du mode étranger est limitée aux données reçues du serveur.

```csharp
var state = UO.IsWarMode("self");
if (Truth(state))
{
    UO.Print("Combat stance is active");
}
else
{
    UO.Print("Combat stance is inactive");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-iswarmode-2-vérifier-le-mobile-sélectionné---fonction-de-script"></a>
#### 2. Vérifier le mobile sélectionné - fonction de script

**Paramètres et déroulement de l’exécution :**

- IsNpc exclut le sujet et l'objet inconnu. target stocke un seul serial plutôt qu'une référence en direct à un lasttarget changeant.
- Le résultat fait référence au champ InWarMode. Les données ne sont mises à jour qu'une fois que le client a reçu l'état approprié.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.IsWarMode(target);
        UO.Print("Selected mobile state 1/0: " + Convert.ToString(state));
    }
    else
    {
        UO.Print("No loaded mobile selected");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-iswarmode-3-comparez-létat-avant-et-après-la-pause---classe-de-script"></a>
#### 3. Comparez l'état avant et après la pause - classe de script

**Paramètres et déroulement de l’exécution :**

- UO.Wait(500) — pause en millisecondes. Après cela, il est vérifié séparément que mobile existe toujours.
- Deux photographies sont comparées. Des modifications intermédiaires peuvent être manquées, et il ne s'agit pas d'un abonnement continu aux événements du serveur.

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
        var target = UO.GetSerial("lasttarget");
        if (Truth(UO.IsNPC(target)))
        {
            var before = UO.IsWarMode(target);
            await Delay(500);
            if (Truth(UO.IsNPC(target)))
            {
                var after = UO.IsWarMode(target);
                if (Truth(before != after))
                {
                    UO.Print("Flag changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
                }
            }
            else
            {
                UO.Print("Mobile left the local world");
            }
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-iswarmode-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-iswarmode-uoiswarmodeobjid--uoiswarmodeany"></a>
#### `UO.IsWarMode(objID)` — `UO.IsWarMode(Any)`

**Paramètres:** `objID` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-9#helper-9a336a317d3ff622).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsWarMode`](FR-Runtime-Helpers-8#helper-873267b0dfd86703): `bridge.IsWarMode(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.WarMode`](FR-Runtime-Helpers-2#helper-2663962ee080d5f2): `WarMode()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "iswarmode": return new InjectionValue(arguments.Length > 0 ? bridge.IsWarMode(Arg(0)) : WarMode());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-iswatertile"></a>

[Українська](UO-Commands-21#entry-api-uo-iswatertile) · [Русский](RU-UO-Commands-21#entry-api-uo-iswatertile) · [English](EN-UO-Commands-16#entry-api-uo-iswatertile) · [Deutsch](DE-UO-Commands-17#entry-api-uo-iswatertile) · [Français](FR-UO-Commands-18#entry-api-uo-iswatertile) · [Italiano](IT-UO-Commands-17#entry-api-uo-iswatertile) · [Español](ES-UO-Commands-17#entry-api-uo-iswatertile) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-iswatertile) · [日本語](JA-UO-Commands-19#entry-api-uo-iswatertile) · [한국어](KO-UO-Commands-18#entry-api-uo-iswatertile)

<a name="entry-api-uo-iswatertile-uoiswatertile"></a>
## UO.IsWaterTile

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-iswatertile-signatures-c"></a>
### Signatures C

```csharp
int UO.IsWaterTile(object? x, object? y);
```

Vérifie les caractéristiques d'une cellule par rapport aux données cartographiques locales.

<a name="entry-api-uo-iswatertile-paramètres"></a>
### Paramètres

- `x` — int X cellules de la carte actuelle ; coordonnée mondiale, pas un pixel de l'écran.
- `y` — int Y cellules de la carte actuelle ; coordonnée mondiale, pas un pixel de l'écran.

<a name="entry-api-uo-iswatertile-valeur-de-retour"></a>
### Valeur de retour

Indicateur numérique int : 1 — un objet correspondant à la condition a été trouvé ; 0 - il n'y a pas d'objet de ce type ou la cellule/carte est inaccessible.

<a name="entry-api-uo-iswatertile-comportement"></a>
### Comportement

- AnyTileAt contourne la chaîne TNext de la cellule chargée. Condition IsWaterTile : Atterrir avec TileData.IsWet ou un objet avec un statique valide graphic et un drapeau IsWet.
- La vérification décrit les données/filtres de tuiles locales. Il ne promet pas la disponibilité d'une ressource extraite, la capacité à traverser le pays, la portée ou l'autorisation du serveur pour l'exploitation minière.

<a name="entry-api-uo-iswatertile-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-iswatertile-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.IsWaterTile(UO.GetX(), UO.GetY());
UO.Print("IsWaterTile: " + Convert.ToString(result));
```

<a name="entry-api-uo-iswatertile-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Vérifie les caractéristiques d'une cellule par rapport aux données cartographiques locales.

```csharp
UO.Print(UO.IsWaterTile(UO.GetX(), UO.GetY()));
```

<a name="entry-api-uo-iswatertile-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- AnyTileAt contourne la chaîne TNext de la cellule chargée. Condition IsWaterTile : Atterrir avec TileData.IsWet ou un objet avec un statique valide graphic et un drapeau IsWet.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = UO.GetX() + 1;
    var y = UO.GetY();
    if (Truth(UO.IsWaterTile(x, y)))
    {
        UO.Print("Local tile predicate matched");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-iswatertile-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- La vérification décrit les données/filtres de tuiles locales. Il ne promet pas la disponibilité d'une ressource extraite, la capacité à traverser le pays, la portée ou l'autorisation du serveur pour l'exploitation minière.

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
        var x = UO.GetX();
        var y = UO.GetY();
        var before = UO.IsWaterTile(x, y);
        UO.Wait(500);
        UO.Print(before = UO.IsWaterTile(x, y));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-iswatertile-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-iswatertile-uoiswatertilex-y--uoiswatertileanyany"></a>
#### `UO.IsWaterTile(x, y)` — `UO.IsWaterTile(Any,Any)`

**Paramètres:** `x` (Any), `y` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.IsWaterTile`](FR-Runtime-Helpers-1#helper-174e3f1711c255a3).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsWaterTile`](FR-Runtime-Helpers-7#helper-7c40fe2ad071ff48): `bridge.IsWaterTile(NumberConversions.ToInt(x), NumberConversions.ToInt(y))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(x)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int IsWaterTile(InjectionValue x, InjectionValue y) => bridge.IsWaterTile(NumberConversions.ToInt(x), NumberConversions.ToInt(y));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-isworldcellpassable"></a>

[Українська](UO-Commands-21#entry-api-uo-isworldcellpassable) · [Русский](RU-UO-Commands-21#entry-api-uo-isworldcellpassable) · [English](EN-UO-Commands-16#entry-api-uo-isworldcellpassable) · [Deutsch](DE-UO-Commands-17#entry-api-uo-isworldcellpassable) · [Français](FR-UO-Commands-18#entry-api-uo-isworldcellpassable) · [Italiano](IT-UO-Commands-17#entry-api-uo-isworldcellpassable) · [Español](ES-UO-Commands-17#entry-api-uo-isworldcellpassable) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-isworldcellpassable) · [日本語](JA-UO-Commands-19#entry-api-uo-isworldcellpassable) · [한국어](KO-UO-Commands-18#entry-api-uo-isworldcellpassable)

<a name="entry-api-uo-isworldcellpassable-uoisworldcellpassable"></a>
## UO.IsWorldCellPassable

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-isworldcellpassable-signatures-c"></a>
### Signatures C

```csharp
dynamic UO.IsWorldCellPassable(object? currX, object? currY, object? currZ, object? destX, object? destY, object? destZ, object? worldNum);
```

Vérifie une transition vers une cellule mondiale adjacente et renvoie le drapeau praticable ainsi que la hauteur.

<a name="entry-api-uo-isworldcellpassable-paramètres"></a>
### Paramètres

- `currX` — Coordonnée mondiale X obligatoire de la cellule source. Entier 0..65535 dans la carte chargée ; ce n'est pas une coordonnée gump.
- `currY` — Coordonnée mondiale Y obligatoire de la cellule source. Entier 0..65535 dans la carte chargée ; ce n'est pas une coordonnée gump.
- `currZ` — Hauteur initiale obligatoire −128..127. C'est la hauteur du monde, pas le numéro de l'étage. La hauteur non valide est rejetée et non tronquée.
- `destX` — Coordonnée mondiale X obligatoire de la cellule cible. Entier 0..65535 dans la carte chargée ; ce n'est pas une coordonnée gump.
- `destY` — Coordonnée mondiale Y obligatoire de la cellule cible. Entier 0..65535 dans la carte chargée ; ce n'est pas une coordonnée gump.
- `destZ` — Entrée obligatoire Z de rechange, généralement CurrZ. Ce n'est pas une var : la variable ne change pas et ne fixe pas le plancher requis. Lisez la hauteur calculée à partir du résultat [1]. Ce pont rend toujours sa hauteur ; l'argument est nécessaire pour la compatibilité avec la forme Pascal.
- `worldNum` — Numéro de carte obligatoire : UO.WorldNum(). Seule la carte actuelle aux dimensions connues est vérifiée ; L'autre carte ne se chargera pas.

<a name="entry-api-uo-isworldcellpassable-valeur-de-retour"></a>
### Valeur de retour

Tableau de deux int : [0] - passabilité, 1 (condition remplie), 0 (condition non remplie) ; [1] - calculé Z. Seul le premier élément est logique. Le tableau lui-même ne peut pas être comparé à true. La taille 0/négatif est acceptable ; pour [0]=0 la hauteur ne prouve pas l'accessibilité. Le rejet des arguments renvoie [0, CurrZ].

<a name="entry-api-uo-isworldcellpassable-comportement"></a>
### Comportement

- Aucun mouvement, ouverture de porte, réticule ou paquets réseau. La géométrie locale existante est lue ; le serveur peut ultérieurement rejeter l'étape. Deux requêtes peuvent voir des états différents.
- La cellule adjacente est acceptée (la différence X/Y n'est pas supérieure à 1). Une cible plus éloignée, dépassant la carte, absence de personnage/carte et IsDestroyed donnent un refus avant calcul. Pour un itinéraire complet, utilisez GetPathArray.
- Le même X/Y valide donne [1, CurrZ] sans vérification de collision : aucune étape nécessaire. Il ne s’agit pas d’un test de capacité à s’échapper de la cage. L'état du personnage et les règles actuelles de Pathfinder affectent l'étape adjacente ; sans géométrie chargée, il peut être rejeté.

<a name="entry-api-uo-isworldcellpassable-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-isworldcellpassable-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.IsWorldCellPassable(UO.GetX(), UO.GetY(), UO.GetZ(), UO.GetX() + 1, UO.GetY(), UO.GetZ(), UO.WorldNum());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-isworldcellpassable-1-vérifiez-la-cellule-à-lest---script-direct"></a>
#### 1. Vérifiez la cellule à l'est - script direct

**Paramètres et déroulement de l’exécution :**

- x/y/z est la position de départ, x+1/y est la cellule adjacente, le sixième paramètre z est le Z de rechange, le dernier est la carte actuelle. result[0] est vérifié avant d'utiliser result[1].

```csharp
var x = UO.GetX();
var y = UO.GetY();
var z = UO.GetZ();
var result = UO.IsWorldCellPassable(x,y,z,x+1,y,z,UO.WorldNum());
if (Truth(Truth(result[0]) == true))
{
    UO.Print("Passable, Z=" + Convert.ToString(result[1]));
}
else
{
    UO.Print("Blocked");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-isworldcellpassable-2-lire-z-sans-changer-largument-dentrée---fonction-de-script"></a>
#### 2. Lire Z sans changer l'argument d'entrée - fonction de script

**Paramètres et déroulement de l’exécution :**

- proposedZ reste 0 après l'appel. targetZ est extrait du résultat[1], pas de l'argument. En cas d'échec, l'exemple ne fait aucune déduction sur la hauteur.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = UO.GetX();
    var y = UO.GetY();
    var z = UO.GetZ();
    var proposedZ = 0;
    var result = UO.IsWorldCellPassable(x, y, z, x, y + 1, proposedZ, UO.WorldNum());
    if (Truth(result[0] == 1))
    {
        var targetZ = result[1];
        UO.Print("Input=" + Convert.ToString(proposedZ) + "; result=" + Convert.ToString(targetZ));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-isworldcellpassable-3-fonction-complète-iscellopen---classe-de-script"></a>
#### 3. Fonction complète IsCellOpen - classe de script

**Paramètres et déroulement de l’exécution :**

- L'assistant complet ci-dessous Main accepte la source X/Y/Z, la cible X/Y et la carte. Il ajoute le sixième argument requis et renvoie uniquement int 1/0, pas un tableau. Par conséquent, le résultat de IsCellOpen peut être comparé à true. Le code ne déplace pas le caractère.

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
        var x = UO.GetX();
        var y = UO.GetY();
        var openCell = IsCellOpen(x, y, UO.GetZ(), x + 1, y + 1, UO.WorldNum());
        if (Truth(Truth(openCell) == true))
        {
            UO.Print("Diagonal cell is locally passable");
        }

        return null;
    }

    dynamic IsCellOpen(dynamic x, dynamic y, dynamic z, dynamic toX, dynamic toY, dynamic map)
    {
        var cellResult = UO.IsWorldCellPassable(x, y, z, toX, toY, z, map);
        if (Truth(ArrayLength(cellResult) != 2))
        {
            return 0;
        }

        return cellResult[0];
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-isworldcellpassable-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-isworldcellpassable-uoisworldcellpassablecurrx-curry-currz-destx-desty-destz-worldnum--uoisworldcellpassableanyanyanyanyanyanyany"></a>
#### `UO.IsWorldCellPassable(currX, currY, currZ, destX, destY, destZ, worldNum)` — `UO.IsWorldCellPassable(Any,Any,Any,Any,Any,Any,Any)`

**Paramètres:** `currX` (Any), `currY` (Any), `currZ` (Any), `destX` (Any), `destY` (Any), `destZ` (Any), `worldNum` (Any)

**Résultat:** `dynamic` / `Array`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-A#helper-a658a6365e8b74ee).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(5)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CheckWorldStep`](FR-Runtime-Helpers-3#helper-3c55a22e7586f433): `bridge.CheckWorldStep(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), Arg(6))`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "isworldcellpassable":

                {

                    int destinationZFallback = Arg(5);

                    int[] step = bridge.CheckWorldStep(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), Arg(6));

                    int passable = step.Length > 0 ? step[0] : 0;

                    int destinationZ = step.Length > 1 ? step[1] : destinationZFallback;

                    return new InjectionValue(new[] { new InjectionValue(passable), new InjectionValue(destinationZ) });

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-isyellowhits"></a>

[Українська](UO-Commands-21#entry-api-uo-isyellowhits) · [Русский](RU-UO-Commands-21#entry-api-uo-isyellowhits) · [English](EN-UO-Commands-16#entry-api-uo-isyellowhits) · [Deutsch](DE-UO-Commands-17#entry-api-uo-isyellowhits) · [Français](FR-UO-Commands-18#entry-api-uo-isyellowhits) · [Italiano](IT-UO-Commands-17#entry-api-uo-isyellowhits) · [Español](ES-UO-Commands-17#entry-api-uo-isyellowhits) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-isyellowhits) · [日本語](JA-UO-Commands-19#entry-api-uo-isyellowhits) · [한국어](KO-UO-Commands-18#entry-api-uo-isyellowhits)

<a name="entry-api-uo-isyellowhits-uoisyellowhits"></a>
## UO.IsYellowHits

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-isyellowhits-signatures-c"></a>
### Signatures C

```csharp
int UO.IsYellowHits(object? objID);
```

Vérifie le mobile du drapeau de la barre de santé jaune.

<a name="entry-api-uo-isyellowhits-paramètres"></a>
### Paramètres

- `objID` — Obligatoire serial/ID d'un objet spécifique : int, chaîne hexadécimale ou alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse ou nom AddObject. Ce n'est pas graphic/type. Le nom non spécifié se résout en 0 ; la commande n'ouvre aucune nouvelle cible. L'argument est requis; pour vous-même, passez self.

<a name="entry-api-uo-isyellowhits-valeur-de-retour"></a>
### Valeur de retour

int 1 — le mobile chargé a l'attribut IsYellowHits. int 0 - l'attribut est manquant, l'objet n'est pas mobile, inconnu ou supprimé. Il s'agit d'un indicateur serveur/compatible, pas d'une couleur de thème IDE ou d'une quantité HP. L'absence de flag ne prouve pas une vulnérabilité : le serveur peut indiquer la protection différemment.

Le résultat de la commande est un indicateur numérique : 1 signifie une condition remplie, 0 signifie une condition non remplie. Après var result = command(...) vérifiez si (result != 0) ou if (result == 0). Enregistrez le résultat d'un appel : un appel répété peut effectuer à nouveau l'action ou lire l'état qui a déjà changé.

<a name="entry-api-uo-isyellowhits-comportement"></a>
### Comportement

- Le modèle client local est lu ; Il n'y a aucune requête au serveur, pas d'attente ni de déplacement.
- Le résultat fait référence au moment de la lecture. Après UO.Wait ou une autre action, l'objet et ses drapeaux peuvent changer.
- Il s'agit d'un indicateur serveur/compatible, pas de la couleur du thème IDE ou de la quantité HP. L'absence de flag ne prouve pas une vulnérabilité : le serveur peut indiquer la protection différemment.

<a name="entry-api-uo-isyellowhits-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-isyellowhits-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.IsYellowHits("self");
UO.Print("IsYellowHits: " + Convert.ToString(result));
```

<a name="entry-api-uo-isyellowhits-1-vérifiez-votre-propre-état---script-direct"></a>
#### 1. Vérifiez votre propre état - script direct

**Paramètres et déroulement de l’exécution :**

- L'argument self sélectionne explicitement son caractère. état - 1/0 uniquement.
- Il s'agit d'un indicateur serveur/compatible, pas de la couleur du thème IDE ou de la quantité HP. L'absence de flag ne prouve pas une vulnérabilité : le serveur peut indiquer la protection différemment.

```csharp
var state = UO.IsYellowHits("self");
var hp = UO.GetHP("self");
UO.Print("Yellow flag: " + Convert.ToString(state));
UO.Print("Known HP: " + Convert.ToString(hp));
```

<a name="entry-api-uo-isyellowhits-2-vérifier-le-mobile-sélectionné---fonction-de-script"></a>
#### 2. Vérifier le mobile sélectionné - fonction de script

**Paramètres et déroulement de l’exécution :**

- IsNpc exclut le sujet et l'objet inconnu. target stocke un seul serial plutôt qu'une référence en direct à un lasttarget changeant.
- Le résultat fait référence au champ IsYellowHits. Les données ne sont mises à jour qu'une fois que le client a reçu l'état approprié.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.IsYellowHits(target);
        UO.Print("Selected mobile state 1/0: " + Convert.ToString(state));
    }
    else
    {
        UO.Print("No loaded mobile selected");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-isyellowhits-3-comparez-létat-avant-et-après-la-pause---classe-de-script"></a>
#### 3. Comparez l'état avant et après la pause - classe de script

**Paramètres et déroulement de l’exécution :**

- UO.Wait(500) — pause en millisecondes. Après cela, il est vérifié séparément que mobile existe toujours.
- Deux photographies sont comparées. Des modifications intermédiaires peuvent être manquées, et il ne s'agit pas d'un abonnement continu aux événements du serveur.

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
        var target = UO.GetSerial("lasttarget");
        if (Truth(UO.IsNPC(target)))
        {
            var before = UO.IsYellowHits(target);
            await Delay(500);
            if (Truth(UO.IsNPC(target)))
            {
                var after = UO.IsYellowHits(target);
                if (Truth(before != after))
                {
                    UO.Print("Flag changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
                }
            }
            else
            {
                UO.Print("Mobile left the local world");
            }
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-isyellowhits-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-isyellowhits-uoisyellowhitsobjid--uoisyellowhitsany"></a>
#### `UO.IsYellowHits(objID)` — `UO.IsYellowHits(Any)`

**Paramètres:** `objID` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-9#helper-91ca3b3a37424af8).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetYellowBar`](FR-Runtime-Helpers-4#helper-4df1b57a54e32332): `bridge.GetYellowBar(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](FR-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "isyellowhits": return new InjectionValue(bridge.GetYellowBar(Arg(0, bridge.Self)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-journal"></a>

[Українська](UO-Commands-21#entry-api-uo-journal) · [Русский](RU-UO-Commands-21#entry-api-uo-journal) · [English](EN-UO-Commands-16#entry-api-uo-journal) · [Deutsch](DE-UO-Commands-17#entry-api-uo-journal) · [Français](FR-UO-Commands-18#entry-api-uo-journal) · [Italiano](IT-UO-Commands-17#entry-api-uo-journal) · [Español](ES-UO-Commands-17#entry-api-uo-journal) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-journal) · [日本語](JA-UO-Commands-19#entry-api-uo-journal) · [한국어](KO-UO-Commands-18#entry-api-uo-journal)

<a name="entry-api-uo-journal-uojournal"></a>
## UO.Journal

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-journal-signatures-c"></a>
### Signatures C

```csharp
string UO.Journal(object? index);
```

Lit le texte d'une ligne à l'index actuel et sélectionne cette entrée pour GetFoundedText/Line*.

<a name="entry-api-uo-journal-paramètres"></a>
### Paramètres

- `index` - Obligatoire int - index actuel : 0 signifie la ligne la plus récente, 1 - la précédente. Les index sont décalés lorsque les messages arrivent. Ce n'est pas une variante serial, ni une variante ID du modèle, ni un résultat positif de InJournal.

<a name="entry-api-uo-journal-valeur-de-retour"></a>
### Valeur de retour

string — texte de la chaîne, ou une chaîne vide si l'index est incorrect/le journal est vide. Une ligne existante peut également avoir du texte vide : après lecture, LineIndex >= 0 confirme que l'entrée a été sélectionnée. Ce n'est pas le nombre de lignes.

<a name="entry-api-uo-journal-comportement"></a>
### Comportement

- Recherche et Journal/GetJournal/LastJournalMessage enregistrent le texte et les champs d'une seule entrée dans le script actuel. Les nouveaux messages ne remplacent pas ces champs. Si un enregistrement est expulsé d'un journal limité, les champs conservés restent, mais LineIndex/GetFoundedTextIndex renvoie -1. La recherche ou la lecture suivante sélectionne une autre entrée ; une recherche infructueuse, un index invalide et un effacement via ce script réinitialisent la sélection.
- La lecture directe réinitialise les alternatives ID ; GetFoundedTextID/FoundedParamId est suivi de 0. Journal lui-même ne recalcule pas LineCount.
- https://forum.yoko.com.ua/viewtopic.php?p=27633 ;  .

<a name="entry-api-uo-journal-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-journal-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.Journal(0);
UO.Print("Journal: " + Convert.ToString(result));
```

<a name="entry-api-uo-journal-1-la-dernière-ligne-et-son-auteur-sont-un-script-direct"></a>
#### 1. La dernière ligne et son auteur sont un script direct

**Paramètres et déroulement de l’exécution :**

- 0 est la ligne la plus récente. Tout d'abord, le texte et l'auteur sont lus, puis le résultat est affiché.
- Print peut ajouter un message ; le texte/auteur enregistré fait référence à l'entrée sélectionnée précédemment.

```csharp
var text = UO.Journal(0);
var author = UO.LineName();
UO.Print(author + ": " + text);
```

<a name="entry-api-uo-journal-2-la-ligne-précédente-si-elle-existe-est-une-fonction-script"></a>
#### 2. La ligne précédente, si elle existe, est une fonction script

**Paramètres et déroulement de l’exécution :**

- 1 est l'entrée précédente, HighJournal est l'index maximum disponible.
- Le journal peut changer entre les appels. Pour les données d'une ligne déjà trouvée, utilisez GetFoundedText.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.HighJournal() >= 1))
    {
        var text = UO.Journal(1);
        UO.Print(text);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-journal-3-distinguer-le-texte-vide-de-labsence-de-chaîne---classe-de-script"></a>
#### 3. Distinguer le texte vide de l'absence de chaîne - classe de script

**Paramètres et déroulement de l’exécution :**

- LineIndex=-1 signifie que l'entrée sélectionnée est manquante/supprimée. Len(text)=0 en soi ne signifie pas cela.
- Conservez le résultat du test jusqu'à ce que la sortie de diagnostic soit ajoutée au journal.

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
        var text = UO.Journal(0);
        var index = UO.LineIndex();
        if (Truth(index < 0))
        {
            UO.Print("No record");
        }
        else
        {
            UO.Print("Text length: " + Convert.ToString(Len(text)));
        }

        return null;
    }

    int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-journal-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-journal-uojournalindex--uojournalany"></a>
#### `UO.Journal(index)` — `UO.Journal(Any)`

**Paramètres:** `index` (Any/Integer)

**Résultat:** `string` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-3#helper-3168d49df456227a).
- [`InjectionScript.Runtime.InjectionApiUO.GetJournalText`](FR-Runtime-Helpers-0#helper-06acf6150c9a526d): `GetJournalText(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "journal": return new InjectionValue(GetJournalText(Arg(0)));
```

<a name="entry-api-uo-journal-uojournalindex--uojournalinteger"></a>
#### `UO.Journal(index)` — `UO.Journal(Integer)`

**Paramètres:** `index` (Any/Integer)

**Résultat:** `string` / `String`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.GetJournalText`](FR-Runtime-Helpers-0#helper-06acf6150c9a526d).
- [`InjectionScript.Runtime.InjectionApiUO.SelectJournalEntry`](FR-Runtime-Helpers-F#helper-f235666fb4823fd4): `SelectJournalEntry(ReadJournalSnapshot(index))`.
- [`InjectionScript.Runtime.InjectionApiUO.ReadJournalSnapshot`](FR-Runtime-Helpers-F#helper-f57873b3e2886c31): `ReadJournalSnapshot(index)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public string GetJournalText(int index)

        {

            SelectJournalEntry(ReadJournalSnapshot(index));

            return selectedJournalEntry?.Text ?? string.Empty;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-journalcolor"></a>

[Українська](UO-Commands-21#entry-api-uo-journalcolor) · [Русский](RU-UO-Commands-21#entry-api-uo-journalcolor) · [English](EN-UO-Commands-16#entry-api-uo-journalcolor) · [Deutsch](DE-UO-Commands-17#entry-api-uo-journalcolor) · [Français](FR-UO-Commands-18#entry-api-uo-journalcolor) · [Italiano](IT-UO-Commands-17#entry-api-uo-journalcolor) · [Español](ES-UO-Commands-17#entry-api-uo-journalcolor) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-journalcolor) · [日本語](JA-UO-Commands-19#entry-api-uo-journalcolor) · [한국어](KO-UO-Commands-18#entry-api-uo-journalcolor)

<a name="entry-api-uo-journalcolor-uojournalcolor"></a>
## UO.JournalColor

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-journalcolor-signatures-c"></a>
### Signatures C

```csharp
string UO.JournalColor(object? index);
```

Lit le champ hue de la ligne à l'index actuel sans modifier l'entrée sélectionnée.

<a name="entry-api-uo-journalcolor-paramètres"></a>
### Paramètres

- `index` - Obligatoire int - index actuel : 0 signifie la ligne la plus récente, 1 - la précédente. Les index sont décalés lorsque les messages arrivent. Ce n'est pas une variante serial, ni une variante ID du modèle, ni un résultat positif de InJournal.

<a name="entry-api-uo-journalcolor-valeur-de-retour"></a>
### Valeur de retour

string - UO hue comme 0x0044 ; si l'index 0x0000 est incorrect. Ce n'est pas RGB.

<a name="entry-api-uo-journalcolor-comportement"></a>
### Comportement

- Chaque appel lit la position actuelle. Pour un texte et des champs cohérents du même enregistrement, d'abord Journal(index), puis GetFoundedText/Line*. Les valeurs nulles peuvent être des données réelles.

<a name="entry-api-uo-journalcolor-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-journalcolor-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.JournalColor(0);
UO.Print("JournalColor: " + Convert.ToString(result));
```

<a name="entry-api-uo-journalcolor-1-nouveau-champ-denregistrement---script-direct"></a>
#### 1. Nouveau champ d'enregistrement - script direct

**Paramètres et déroulement de l’exécution :**

- 0 est l'index de la nouvelle ligne. La présence d'un tampon est vérifiée.
- string - UO hue comme 0x0044 ; si l'index 0x0000 est incorrect. Ce n'est pas RGB.

```csharp
if (Truth(UO.HighJournal() >= 0))
{
    var value = UO.JournalColor(0);
    UO.Print(Convert.ToString(value));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-journalcolor-2-champ-denregistrement-précédent---fonction-de-script"></a>
#### 2. Champ d'enregistrement précédent - Fonction de script

**Paramètres et déroulement de l’exécution :**

- 1 est la ligne précédente, pas serial=1.
- L'entrée GetFoundedText/Ligne* sélectionnée par la recherche n'est pas modifiée.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.HighJournal() >= 1))
    {
        var value = UO.JournalColor(1);
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-journalcolor-3-enregistrer-la-valeur-avant-la-prochaine-action---classe-de-script"></a>
#### 3. Enregistrer la valeur avant la prochaine action - Classe de script

**Paramètres et déroulement de l’exécution :**

- value copie le champ au moment de l'appel. Attendre ne met pas à jour la variable.
- Pour relire la ligne actuelle 0, appelez à nouveau la commande ; il s'agit peut-être déjà d'une autre entrée.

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
        var value = UO.JournalColor(0);
        UO.Wait(100);
        UO.Print("Saved value: " + Convert.ToString(value));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-journalcolor-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-journalcolor-uojournalcolorindex--uojournalcolorinteger"></a>
#### `UO.JournalColor(index)` — `UO.JournalColor(Integer)`

**Paramètres:** `index` (Integer)

**Résultat:** `string` / `String`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.JournalColor`](FR-Runtime-Helpers-8#helper-83a282b59164d61f).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalColor`](FR-Runtime-Helpers-D#helper-d9a8be7a6f1f9354): `bridge.JournalColor(index)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public string JournalColor(int index) => bridge.JournalColor(index);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-journalserial"></a>

[Українська](UO-Commands-21#entry-api-uo-journalserial) · [Русский](RU-UO-Commands-21#entry-api-uo-journalserial) · [English](EN-UO-Commands-16#entry-api-uo-journalserial) · [Deutsch](DE-UO-Commands-17#entry-api-uo-journalserial) · [Français](FR-UO-Commands-18#entry-api-uo-journalserial) · [Italiano](IT-UO-Commands-17#entry-api-uo-journalserial) · [Español](ES-UO-Commands-17#entry-api-uo-journalserial) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-journalserial) · [日本語](JA-UO-Commands-19#entry-api-uo-journalserial) · [한국어](KO-UO-Commands-18#entry-api-uo-journalserial)

<a name="entry-api-uo-journalserial-uojournalserial"></a>
## UO.JournalSerial

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-journalserial-signatures-c"></a>
### Signatures C

```csharp
string UO.JournalSerial(object? index);
```

Lit le champ serial de la ligne à l'index actuel sans modifier l'entrée sélectionnée.

<a name="entry-api-uo-journalserial-paramètres"></a>
### Paramètres

- `index` - Obligatoire int - index actuel : 0 signifie la ligne la plus récente, 1 - la précédente. Les index sont décalés lorsque les messages arrivent. Ce n'est pas une variante serial, ni une variante ID du modèle, ni un résultat positif de InJournal.

<a name="entry-api-uo-journalserial-valeur-de-retour"></a>
### Valeur de retour

string - serial de l'auteur comme 0x00001234 ; si l'index 0x00000000 est incorrect.

<a name="entry-api-uo-journalserial-comportement"></a>
### Comportement

- Chaque appel lit la position actuelle. Pour un texte et des champs cohérents du même enregistrement, d'abord Journal(index), puis GetFoundedText/Line*. Les valeurs nulles peuvent être des données réelles.

<a name="entry-api-uo-journalserial-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-journalserial-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.JournalSerial(0);
UO.Print("JournalSerial: " + Convert.ToString(result));
```

<a name="entry-api-uo-journalserial-1-nouveau-champ-denregistrement---script-direct"></a>
#### 1. Nouveau champ d'enregistrement - script direct

**Paramètres et déroulement de l’exécution :**

- 0 est l'index de la nouvelle ligne. La présence d'un tampon est vérifiée.
- string - serial de l'auteur comme 0x00001234 ; si l'index 0x00000000 est incorrect.

```csharp
if (Truth(UO.HighJournal() >= 0))
{
    var value = UO.JournalSerial(0);
    UO.Print(Convert.ToString(value));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-journalserial-2-champ-denregistrement-précédent---fonction-de-script"></a>
#### 2. Champ d'enregistrement précédent - Fonction de script

**Paramètres et déroulement de l’exécution :**

- 1 est la ligne précédente, pas serial=1.
- L'entrée GetFoundedText/Ligne* sélectionnée par la recherche n'est pas modifiée.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.HighJournal() >= 1))
    {
        var value = UO.JournalSerial(1);
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-journalserial-3-enregistrer-la-valeur-avant-la-prochaine-action---classe-de-script"></a>
#### 3. Enregistrer la valeur avant la prochaine action - Classe de script

**Paramètres et déroulement de l’exécution :**

- value copie le champ au moment de l'appel. Attendre ne met pas à jour la variable.
- Pour relire la ligne actuelle 0, appelez à nouveau la commande ; il s'agit peut-être déjà d'une autre entrée.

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
        var value = UO.JournalSerial(0);
        UO.Wait(100);
        UO.Print("Saved value: " + Convert.ToString(value));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-journalserial-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-journalserial-uojournalserialindex--uojournalserialinteger"></a>
#### `UO.JournalSerial(index)` — `UO.JournalSerial(Integer)`

**Paramètres:** `index` (Integer)

**Résultat:** `string` / `String`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.JournalSerial`](FR-Runtime-Helpers-1#helper-14f838d465e5408e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalSerial`](FR-Runtime-Helpers-D#helper-d1c5e4d2e9f5248f): `bridge.JournalSerial(index)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public string JournalSerial(int index) => bridge.JournalSerial(index);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-journaltimer"></a>

[Українська](UO-Commands-21#entry-api-uo-journaltimer) · [Русский](RU-UO-Commands-21#entry-api-uo-journaltimer) · [English](EN-UO-Commands-16#entry-api-uo-journaltimer) · [Deutsch](DE-UO-Commands-17#entry-api-uo-journaltimer) · [Français](FR-UO-Commands-18#entry-api-uo-journaltimer) · [Italiano](IT-UO-Commands-17#entry-api-uo-journaltimer) · [Español](ES-UO-Commands-17#entry-api-uo-journaltimer) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-journaltimer) · [日本語](JA-UO-Commands-19#entry-api-uo-journaltimer) · [한국어](KO-UO-Commands-18#entry-api-uo-journaltimer)

<a name="entry-api-uo-journaltimer-uojournaltimer"></a>
## UO.JournalTimer

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-journaltimer-signatures-c"></a>
### Signatures C

```csharp
int UO.JournalTimer(object? index);
```

Lit le champ d'horodatage d'une ligne à l'index actuel sans modifier l'entrée sélectionnée.

<a name="entry-api-uo-journaltimer-paramètres"></a>
### Paramètres

- `index` - Obligatoire int - index actuel : 0 signifie la ligne la plus récente, 1 - la précédente. Les index sont décalés lorsque les messages arrivent. Ce n'est pas une variante serial, ni une variante ID du modèle, ni un résultat positif de InJournal.

<a name="entry-api-uo-journaltimer-valeur-de-retour"></a>
### Valeur de retour

int — étiquette d'enregistrement en millisecondes à partir du début de l'exécution, compatible avec Now(). 0 pour l'enregistrement avant l'exécution ; -1 pour un index/heure invalide. Ce n'est pas l'âge du record ni les dixièmes de seconde UO.Timer().

<a name="entry-api-uo-journaltimer-comportement"></a>
### Comportement

- Chaque appel lit la position actuelle. Pour un texte et des champs cohérents du même enregistrement, d'abord Journal(index), puis GetFoundedText/Line*. Les valeurs nulles peuvent être des données réelles.

<a name="entry-api-uo-journaltimer-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-journaltimer-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.JournalTimer(0);
UO.Print("JournalTimer: " + Convert.ToString(result));
```

<a name="entry-api-uo-journaltimer-1-nouveau-champ-denregistrement---script-direct"></a>
#### 1. Nouveau champ d'enregistrement - script direct

**Paramètres et déroulement de l’exécution :**

- 0 est l'index de la nouvelle ligne. La présence d'un tampon est vérifiée.
- int — étiquette d'enregistrement en millisecondes à partir du début de l'exécution, compatible avec Now(). 0 pour l'enregistrement avant l'exécution ; -1 pour un index/heure invalide. Ce n'est pas l'âge du record ni les dixièmes de seconde UO.Timer().

```csharp
if (Truth(UO.HighJournal() >= 0))
{
    var value = UO.JournalTimer(0);
    UO.Print(Convert.ToString(value));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-journaltimer-2-champ-denregistrement-précédent---fonction-de-script"></a>
#### 2. Champ d'enregistrement précédent - Fonction de script

**Paramètres et déroulement de l’exécution :**

- 1 est la ligne précédente, pas serial=1.
- L'entrée GetFoundedText/Ligne* sélectionnée par la recherche n'est pas modifiée.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.HighJournal() >= 1))
    {
        var value = UO.JournalTimer(1);
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-journaltimer-3-enregistrer-la-valeur-avant-la-prochaine-action---classe-de-script"></a>
#### 3. Enregistrer la valeur avant la prochaine action - Classe de script

**Paramètres et déroulement de l’exécution :**

- value copie le champ au moment de l'appel. Attendre ne met pas à jour la variable.
- Pour relire la ligne actuelle 0, appelez à nouveau la commande ; il s'agit peut-être déjà d'une autre entrée.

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
        var value = UO.JournalTimer(0);
        UO.Wait(100);
        UO.Print("Saved value: " + Convert.ToString(value));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-journaltimer-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-journaltimer-uojournaltimerindex--uojournaltimerinteger"></a>
#### `UO.JournalTimer(index)` — `UO.JournalTimer(Integer)`

**Paramètres:** `index` (Integer)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.JournalTimer`](FR-Runtime-Helpers-0#helper-0c35a47d75a68f4f).
- [`InjectionScript.Runtime.InjectionApiUO.JournalEntryTime`](FR-Runtime-Helpers-6#helper-6f9bab2b0df7c587): `JournalEntryTime(index)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int JournalTimer(int index) => JournalEntryTime(index);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-keepgumpopen"></a>

<a name="entry-api-uo-keepgumpopen-uo-keepgumpopen"></a>
<a name="entry-api-uo-keepgumpopen-uokeepgumpopen"></a>
## UO.KeepGumpOpen

[Implémentation du point d’entrée](FR-Runtime-Entry-Points#entry-uo-keepgumpopen)

[Українська](UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) · [English](EN-UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) · [Русский](RU-UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) · [Français](FR-UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) · [Italiano](IT-UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) · [Español](ES-UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) · [日本語](JA-UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) · [한국어](KO-UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen)

<a name="entry-api-uo-keepgumpopen-uo-keepgumpopen-signatures"></a>
<a name="entry-api-uo-keepgumpopen-signatures-c"></a>
### Signatures C

```csharp
void UO.KeepGumpOpen();
void UO.KeepGumpOpen(object selector);
void UO.KeepGumpOpen(object selector, bool enabled);
```

<a name="entry-api-uo-keepgumpopen-uo-keepgumpopen-purpose"></a>
<a name="entry-api-uo-keepgumpopen-rôle"></a>
### Rôle

maintien d’une fenêtre de jeu ouverte.

<a name="entry-api-uo-keepgumpopen-uo-keepgumpopen-parameters"></a>
<a name="entry-api-uo-keepgumpopen-paramètres"></a>
### Paramètres

| Paramètre | Type | Signification |
| --- | --- | --- |
| `selector` | `object` | `"last"` vise le dernier gump serveur ou, à défaut, le dernier conteneur logique. `"all"` couvre toutes les fenêtres concernées ; un nombre non nul indique un ID de gump ou un serial de conteneur. Une fenêtre inconnue provoque une erreur. |
| `enabled` | `bool` | `true` bloque uniquement la fermeture automatique locale liée à la distance ; `false` la rétablit. L’argument omis vaut `true`. |

`KeepGumpOpen()` = `KeepGumpOpen("last", true)`.

<a name="entry-api-uo-keepgumpopen-uo-keepgumpopen-returns"></a>
<a name="entry-api-uo-keepgumpopen-valeur-renvoyée"></a>
### Valeur renvoyée

`void`.

<a name="entry-api-uo-keepgumpopen-uo-keepgumpopen-ownership"></a>
<a name="entry-api-uo-keepgumpopen-portée"></a>
### Portée

Cette politique appartient à la session et à des fenêtres serveur concrètes, pas au Profile graphique. Elle survit à la fin du script et au détachement de l’interface ; la commande correspondante, la fermeture de la fenêtre ou la réinitialisation du monde la supprime.

Voir [état d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings).

<a name="entry-api-uo-keepgumpopen-uo-keepgumpopen-behavior"></a>
<a name="entry-api-uo-keepgumpopen-comportement-réel"></a>
### Comportement réel

La politique logique des fenêtres de session pilote les véritables vérifications locales de distance. `all` couvre aussi les futures fenêtres correspondantes ; false pour une fenêtre peut constituer une exception à all.

`GumpRetentionPolicy → PlayerMobile.CloseRangedGumps / SessionContainers / SessionServerGumps`.

Les fermetures du serveur, suppressions d’objets et fermetures explicites par l’utilisateur restent valables. Une fenêtre conservée ne donne pas accès à des actions ou à du contenu récent interdits par le serveur.

<a name="entry-api-uo-keepgumpopen-uo-keepgumpopen-examples"></a>
<a name="entry-api-uo-keepgumpopen-exemples-autonomes"></a>
### Exemples autonomes

Remplacez les identifiants et noms de démonstration avant l’exécution. Chaque bloc est un fichier `.csx` autonome complet, sans enveloppe cachée.

```csharp
UO.KeepGumpOpen("last", true);
UO.Print("The last server window is protected from local distance auto-close.");
```

```csharp
UO.KeepGumpOpen("all", true);
UO.Wait(2000);
UO.KeepGumpOpen("all", false);
UO.Print("Normal local distance auto-close is restored.");
```

<a name="entry-api-uo-keepgumpopen-uo-keepgumpopen-chat"></a>
<a name="entry-api-uo-keepgumpopen-dans-le-chat"></a>
### Dans le chat

Utilisez le préfixe actuel du chat, initialement `,`. Séparez les arguments par des espaces. Une lecture affiche la valeur ; une écriture ne renvoie pas de texte. Bool accepte `true`/`false` ou `1`/`0`. Mettez entre guillemets les chaînes contenant des espaces et l’argument JSON entier. C# et le chat utilisent le même registre natif.

```text
,KeepGumpOpen last true
,KeepGumpOpen all false
,KeepGumpOpen 0x40001234 true
```

<a name="entry-api-uo-keepgumpopen-uo-keepgumpopen-related"></a>
<a name="entry-api-uo-keepgumpopen-commandes-associées"></a>
### Commandes associées

[État d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings)


<a name="entry-api-uo-keypress"></a>

[Українська](UO-Commands-21#entry-api-uo-keypress) · [Русский](RU-UO-Commands-21#entry-api-uo-keypress) · [English](EN-UO-Commands-16#entry-api-uo-keypress) · [Deutsch](DE-UO-Commands-17#entry-api-uo-keypress) · [Français](FR-UO-Commands-18#entry-api-uo-keypress) · [Italiano](IT-UO-Commands-17#entry-api-uo-keypress) · [Español](ES-UO-Commands-17#entry-api-uo-keypress) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-keypress) · [日本語](JA-UO-Commands-19#entry-api-uo-keypress) · [한국어](KO-UO-Commands-18#entry-api-uo-keypress)

<a name="entry-api-uo-keypress-uokeypress"></a>
## UO.KeyPress

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-keypress-signatures-c"></a>
### Signatures C

```csharp
void UO.KeyPress(object? key);
void UO.KeyPress(object? key, object? count);
void UO.KeyPress(object? key, object? count, object? delay);
```

Synthétise une ou plusieurs pressions de touches virtuelles.

<a name="entry-api-uo-keypress-paramètres"></a>
### Paramètres

- `key` - int clé virtuelle Windows, réduite à byte. Ce n'est pas une chaîne de caractères, ni une cible ID.
- `count` — Nombre facultatif de répétitions, par défaut 1. 0/négatif - pas de pression ni d'attente.
- `delay` - Pause facultative de millisecondes après chaque pression, y compris la dernière ; la valeur par défaut est 105. Transmis par pont.Wait sans autre restriction par cette fonction.

<a name="entry-api-uo-keypress-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

<a name="entry-api-uo-keypress-comportement"></a>
### Comportement

- Press transmet tous les formulaires à KeyPress. KeyPress exécute un nombre de boucles>0 : bridge.KeyPress(key), bridge.Wait(delay), count--. Bridge envoie user32 keybd_event vers le bas/vers le haut.
- Nécessite un Graphics ClassicUO ouvert avec le focus d'entrée ; sinon RequireGameInput renvoie une erreur. Le clic traite l'interface/macro actuelle, le résultat de la commande serveur n'est pas renvoyé.

<a name="entry-api-uo-keypress-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-keypress-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.KeyPress");
UO.KeyPress(0x70);
```

<a name="entry-api-uo-keypress-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Synthétise une ou plusieurs pressions de touches virtuelles.

```csharp
UO.KeyPress(0x70);
```

<a name="entry-api-uo-keypress-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- Press transmet tous les formulaires à KeyPress. KeyPress exécute un nombre de boucles>0 : bridge.KeyPress(key), bridge.Wait(delay), count--. Bridge envoie user32 keybd_event vers le bas/vers le haut.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.KeyPress(0x70, 2, 250);
    return null;
}
```

<a name="entry-api-uo-keypress-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Nécessite un Graphics ClassicUO ouvert avec le focus d'entrée ; sinon RequireGameInput renvoie une erreur. Le clic traite l'interface/macro actuelle, le résultat de la commande serveur n'est pas renvoyé.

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
        UO.KeyPress(0x70, 0);
        UO.Print("Zero count sends no key");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-keypress-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-keypress-uokeypresskey--uokeypressinteger"></a>
#### `UO.KeyPress(key)` — `UO.KeyPress(Integer)`

**Paramètres:** `key` (Integer)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.KeyPress`](FR-Runtime-Helpers-B#helper-bf13ca12b8aed727).
- [`InjectionScript.Runtime.InjectionApiUO.KeyPress`](FR-Runtime-Helpers-E#helper-e08ad21e0d20a63d): `KeyPress(key, 1)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void KeyPress(int key) => KeyPress(key, 1);
```

<a name="entry-api-uo-keypress-uokeypresskey-count--uokeypressintegerinteger"></a>
#### `UO.KeyPress(key, count)` — `UO.KeyPress(Integer,Integer)`

**Paramètres:** `key` (Integer), `count` (Integer)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.KeyPress`](FR-Runtime-Helpers-E#helper-e08ad21e0d20a63d).
- [`InjectionScript.Runtime.InjectionApiUO.KeyPress`](FR-Runtime-Helpers-4#helper-40017d6d528c3ba6): `KeyPress(key, count, 105)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void KeyPress(int key, int count) => KeyPress(key, count, 105);
```

<a name="entry-api-uo-keypress-uokeypresskey-count-delay--uokeypressintegerintegerinteger"></a>
#### `UO.KeyPress(key, count, delay)` — `UO.KeyPress(Integer,Integer,Integer)`

**Paramètres:** `key` (Integer), `count` (Integer), `delay` (Integer)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.KeyPress`](FR-Runtime-Helpers-4#helper-40017d6d528c3ba6).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.KeyPress`](FR-Runtime-Helpers-F#helper-f2bbd82ff5829c85): `bridge.KeyPress(key)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Wait`](FR-Runtime-Helpers-1#helper-1cb3a0d87fe32793): `bridge.Wait(delay)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void KeyPress(int key, int count, int delay)

        {

            while (count > 0)

            {

                bridge.KeyPress(key);

                bridge.Wait(delay);

                count--;

            }

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-lclick"></a>

[Українська](UO-Commands-21#entry-api-uo-lclick) · [Русский](RU-UO-Commands-21#entry-api-uo-lclick) · [English](EN-UO-Commands-16#entry-api-uo-lclick) · [Deutsch](DE-UO-Commands-17#entry-api-uo-lclick) · [Français](FR-UO-Commands-18#entry-api-uo-lclick) · [Italiano](IT-UO-Commands-17#entry-api-uo-lclick) · [Español](ES-UO-Commands-17#entry-api-uo-lclick) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-lclick) · [日本語](JA-UO-Commands-19#entry-api-uo-lclick) · [한국어](KO-UO-Commands-18#entry-api-uo-lclick)

<a name="entry-api-uo-lclick-uolclick"></a>
## UO.LClick

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-lclick-signatures-c"></a>
### Signatures C

```csharp
void UO.LClick(object? x, object? y);
```

Synthétise un simple clic de souris : bouton gauche.

<a name="entry-api-uo-lclick-paramètres"></a>
### Paramètres

- `x` — int X dans les pixels de la fenêtre ClassicUO, pas les coordonnées mondiales.
- `y` — int Y dans les pixels de la fenêtre ClassicUO, pas les coordonnées mondiales.

<a name="entry-api-uo-lclick-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

<a name="entry-api-uo-lclick-comportement"></a>
### Comportement

- Bridge appelle WarpMouse(x,y), met à jour Mouse.Position et SDL_WarpMouseInWindow, puis MouseButton vers le bas/vers le haut une fois. Il n'y a pas de pause entre les doubles clics.
- Nécessite une fenêtre graphique ClassicUO ouverte avec le focus d'entrée ; sinon RequireGameInput lance InvalidOperationException. user32 mouse_event est disponible sous Windows. Le bouton/objet sous le point dépend de l'interface actuelle.

<a name="entry-api-uo-lclick-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-lclick-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.LClick");
UO.LClick(100, 100);
```

<a name="entry-api-uo-lclick-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Synthétise un simple clic de souris : bouton gauche.

```csharp
UO.LClick(100, 100);
```

<a name="entry-api-uo-lclick-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- Bridge appelle WarpMouse(x,y), met à jour Mouse.Position et SDL_WarpMouseInWindow, puis MouseButton vers le bas/vers le haut une fois. Il n'y a pas de pause entre les doubles clics.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = 120;
    var y = 140;
    UO.LClick(x, y);
    return null;
}
```

<a name="entry-api-uo-lclick-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Nécessite une fenêtre graphique ClassicUO ouverte avec le focus d'entrée ; sinon RequireGameInput lance InvalidOperationException. user32 mouse_event est disponible sous Windows. Le bouton/objet sous le point dépend de l'interface actuelle.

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
        ClickAt(100, 100);
        return null;
    }

    void ClickAt(dynamic x, dynamic y)
    {
        UO.LClick(x, y);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-lclick-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-lclick-uolclickx-y--uolclickintegerinteger"></a>
#### `UO.LClick(x, y)` — `UO.LClick(Integer,Integer)`

**Paramètres:** `x` (Integer), `y` (Integer)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.LClick`](FR-Runtime-Helpers-B#helper-b2a0be5ea5699171).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LClick`](FR-Runtime-Helpers-E#helper-ee3bc2e231659a50): `bridge.LClick(x, y)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void LClick(int x, int y) => bridge.LClick(x, y);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-ldblclick"></a>

[Українська](UO-Commands-21#entry-api-uo-ldblclick) · [Русский](RU-UO-Commands-21#entry-api-uo-ldblclick) · [English](EN-UO-Commands-16#entry-api-uo-ldblclick) · [Deutsch](DE-UO-Commands-17#entry-api-uo-ldblclick) · [Français](FR-UO-Commands-18#entry-api-uo-ldblclick) · [Italiano](IT-UO-Commands-17#entry-api-uo-ldblclick) · [Español](ES-UO-Commands-17#entry-api-uo-ldblclick) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-ldblclick) · [日本語](JA-UO-Commands-19#entry-api-uo-ldblclick) · [한국어](KO-UO-Commands-18#entry-api-uo-ldblclick)

<a name="entry-api-uo-ldblclick-uoldblclick"></a>
## UO.LDblClick

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-ldblclick-signatures-c"></a>
### Signatures C

```csharp
void UO.LDblClick(object? x, object? y);
```

Synthétise un double clic de souris : bouton gauche.

<a name="entry-api-uo-ldblclick-paramètres"></a>
### Paramètres

- `x` — int X dans les pixels de la fenêtre ClassicUO, pas les coordonnées mondiales.
- `y` — int Y dans les pixels de la fenêtre ClassicUO, pas les coordonnées mondiales.

<a name="entry-api-uo-ldblclick-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

<a name="entry-api-uo-ldblclick-comportement"></a>
### Comportement

- Bridge appelle WarpMouse(x,y), met à jour Mouse.Position et SDL_WarpMouseInWindow, puis MouseButton vers le bas/vers le haut deux fois. Il n'y a pas de pause entre les doubles clics.
- Nécessite une fenêtre graphique ClassicUO ouverte avec le focus d'entrée ; sinon RequireGameInput lance InvalidOperationException. user32 mouse_event est disponible sous Windows. Le bouton/objet sous le point dépend de l'interface actuelle.

<a name="entry-api-uo-ldblclick-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-ldblclick-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.LDblClick");
UO.LDblClick(100, 100);
```

<a name="entry-api-uo-ldblclick-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Synthétise un double clic de souris : bouton gauche.

```csharp
UO.LDblClick(100, 100);
```

<a name="entry-api-uo-ldblclick-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- Bridge appelle WarpMouse(x,y), met à jour Mouse.Position et SDL_WarpMouseInWindow, puis MouseButton vers le bas/vers le haut deux fois. Il n'y a pas de pause entre les doubles clics.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = 120;
    var y = 140;
    UO.LDblClick(x, y);
    return null;
}
```

<a name="entry-api-uo-ldblclick-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Nécessite une fenêtre graphique ClassicUO ouverte avec le focus d'entrée ; sinon RequireGameInput lance InvalidOperationException. user32 mouse_event est disponible sous Windows. Le bouton/objet sous le point dépend de l'interface actuelle.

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
        ClickAt(100, 100);
        return null;
    }

    void ClickAt(dynamic x, dynamic y)
    {
        UO.LDblClick(x, y);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-ldblclick-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-ldblclick-uoldblclickx-y--uoldblclickintegerinteger"></a>
#### `UO.LDblClick(x, y)` — `UO.LDblClick(Integer,Integer)`

**Paramètres:** `x` (Integer), `y` (Integer)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.LDblClick`](FR-Runtime-Helpers-B#helper-bf2a627e05e1d679).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LDblClick`](FR-Runtime-Helpers-5#helper-5e8a900043d0a164): `bridge.LDblClick(x, y)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void LDblClick(int x, int y) => bridge.LDblClick(x, y);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-losoptions"></a>

[Українська](UO-Commands-21#entry-api-uo-losoptions) · [Русский](RU-UO-Commands-21#entry-api-uo-losoptions) · [English](EN-UO-Commands-16#entry-api-uo-losoptions) · [Deutsch](DE-UO-Commands-17#entry-api-uo-losoptions) · [Français](FR-UO-Commands-18#entry-api-uo-losoptions) · [Italiano](IT-UO-Commands-17#entry-api-uo-losoptions) · [Español](ES-UO-Commands-17#entry-api-uo-losoptions) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-losoptions) · [日本語](JA-UO-Commands-19#entry-api-uo-losoptions) · [한국어](KO-UO-Commands-18#entry-api-uo-losoptions)

<a name="entry-api-uo-losoptions-uolosoptions"></a>
## UO.LOSOptions

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-losoptions-signatures-c"></a>
### Signatures C

```csharp
dynamic UO.LOSOptions();
dynamic UO.LOSOptions(object? value);
```

Lit ou enregistre le runtime du masque de paramètres local LOS.

<a name="entry-api-uo-losoptions-paramètres"></a>
### Paramètres

- `value` - Facultatif int ; aucun argument en lecture seule. Dans ce fil, la plage et les bits individuels ne sont pas vérifiés. Le mineur byte (valeur & 0xFF) sélectionne l'algorithme 1..4 ; les autres valeurs du mineur byte dans CheckLosCell utilisent l'algorithme 3. Les algorithmes 1/2 bloquent les murs et les impraticables, 3 bloquent en plus NoShoot et 4 activent NoShoot uniquement avec 0x200 et autorisent les obstacles de fenêtre uniquement avec 0x400. Le bit 0x100 vérifie en outre les deux cellules latérales de chaque pas de faisceau diagonal pour tout algorithme sélectionné. value=0 désactive les vérifications supplémentaires CheckLosCell/diagonale, mais BadLocations et CheckWorldStep restent. Par exemple 4+0x100+0x200+0x400 sélectionne personnalisé avec trois indicateurs ; setter préserve l'algorithme int original et non normalisé.

<a name="entry-api-uo-losoptions-valeur-de-retour"></a>
### Valeur de retour

int - état.LosOptions après un éventuel enregistrement. Il s'agit d'un code/masque de paramètre, pas de bool et non du résultat d'un contrôle de visibilité.

<a name="entry-api-uo-losoptions-comportement"></a>
### Comportement

- ExecuteClientApiCompatibility attribue un état. LosOptions reçoit un argument et renvoie le même champ. L'appel n'exécute pas CheckLOS et ne vérifie pas les murs.
- Le paramètre appartient au runtime. Cela ne garantit pas la visibilité du serveur et ne constitue pas un moyen de franchir les obstacles.
- Ce paramètre appartient à l’exécution actuelle du script. Un nouveau lancement copie une fois les valeurs indépendantes du moteur/chat, jamais le Profile graphique. Le setter d’un script ne modifie ni l’interface ni les autres scripts en cours. Les objets nommés, types, ensembles d’équipement, listes Ignore et valeurs globales gardent volontairement leur portée partagée documentée. Une commande isolée du chat modifie le contexte durable du moteur. Les commandes suivantes lisent cette valeur et les nouveaux lancements la copient ; les scripts déjà actifs conservent leurs valeurs. L’automatisation du chat possède son propre contrôleur, actif après le retour de la commande. L’automatisation graphique a des paramètres distincts.
- Le mineur byte (valeur & 0xFF) sélectionne l'algorithme 1..4 ; les autres valeurs du mineur byte dans CheckLosCell utilisent l'algorithme 3. Les algorithmes 1/2 bloquent les murs et les impraticables, 3 en plus NoShoot et 4 activent NoShoot uniquement avec 0x200 et autorisent les obstacles de fenêtre uniquement avec 0x400. Le bit 0x100 vérifie en outre les deux cellules latérales de chaque pas de faisceau diagonal pour tout algorithme sélectionné. value=0 désactive les vérifications supplémentaires CheckLosCell/diagonale, mais BadLocations et CheckWorldStep restent. Par exemple 4+0x100+0x200+0x400 sélectionne personnalisé avec trois indicateurs ; setter préserve l'algorithme int original et non normalisé.
- Un faisceau de longueur non nulle lit uniquement le _world.Map/World.Map actuellement chargé : via CheckWorldStep vous avez besoin de WorldNum == _world.MapIndex et d'un Player.Pathfinder en direct. Une autre facette n'est pas chargée ou demandée ; il n'y a pas de carte/personnage/pathfinder ou l'étape n'est pas disponible - 0. L'exclusion de X/Y identiques ignore tout le cycle de cellules : avec X/Y dans 0..65535, WorldNum dans 0..255 et abs(Zfrom-Zto)<=20 renvoie 1 même sans carte chargée ou avec un numéro de carte différent. Ceci n’est pas une preuve de géométrie ou d’accessibilité. Le résultat est local, pas une solution serveur LOS.
- CheckLosCell contourne le Land/Static/Multi/Item chargé d'une cellule. Blocs de terrain infranchissables avec abs(rayZ-land.Z)<=20. Les drapeaux Statique/Multi/Item ne sont valables que dans la plage tuile.Z-2 .. tuile.Z+max(1,Hauteur)+2; La fenêtre personnalisée autorisée est ignorée jusqu'à ce que Wall/Impassable/NoShoot soit coché. Le faisceau X/Y utilise Bresenham, pas maximum de 4096 ; Z est pris à partir des surfaces CheckWorldStep, non interpolé à Zto, la tolérance de hauteur finale est 20.

<a name="entry-api-uo-losoptions-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-losoptions-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.LOSOptions();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-losoptions-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Lit ou enregistre le runtime du masque de paramètres local LOS.

```csharp
UO.Print(UO.LOSOptions());
```

<a name="entry-api-uo-losoptions-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- ExecuteClientApiCompatibility attribue un état. LosOptions reçoit un argument et renvoie le même champ. L'appel n'exécute pas CheckLOS et ne vérifie pas les murs.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var before = UO.LOSOptions();
    UO.Print(UO.LOSOptions(0));
    UO.LOSOptions(before);
    return null;
}
```

<a name="entry-api-uo-losoptions-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Le paramètre appartient au runtime. Cela ne garantit pas la visibilité du serveur et ne constitue pas un moyen de franchir les obstacles.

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
        var original = UO.LOSOptions();
        UO.LOSOptions(original);
        UO.Print(Convert.ToString(UO.LOSOptions() == original));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-losoptions-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-losoptions-uolosoptions--uolosoptions"></a>
#### `UO.LOSOptions()` — `UO.LOSOptions()`

**Paramètres:** Aucun paramètre.

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-E#helper-e5ca073e2ccb7f25).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "losoptions": if (arguments.Length > 0) state.LosOptions = Arg(0); return new InjectionValue(state.LosOptions);
```

<a name="entry-api-uo-losoptions-uolosoptionsvalue--uolosoptionsany"></a>
#### `UO.LOSOptions(value)` — `UO.LOSOptions(Any)`

**Paramètres:** `value` (Any)

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-E#helper-e5ca073e2ccb7f25).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "losoptions": if (arguments.Length > 0) state.LosOptions = Arg(0); return new InjectionValue(state.LosOptions);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-lastgump"></a>

[Українська](UO-Commands-21#entry-api-uo-lastgump) · [Русский](RU-UO-Commands-21#entry-api-uo-lastgump) · [English](EN-UO-Commands-16#entry-api-uo-lastgump) · [Deutsch](DE-UO-Commands-17#entry-api-uo-lastgump) · [Français](FR-UO-Commands-18#entry-api-uo-lastgump) · [Italiano](IT-UO-Commands-17#entry-api-uo-lastgump) · [Español](ES-UO-Commands-17#entry-api-uo-lastgump) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-lastgump) · [日本語](JA-UO-Commands-19#entry-api-uo-lastgump) · [한국어](KO-UO-Commands-18#entry-api-uo-lastgump)

<a name="entry-api-uo-lastgump-uolastgump"></a>
## UO.LastGump

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-lastgump-signatures-c"></a>
### Signatures C

```csharp
dynamic UO.LastGump(object? identifier);
dynamic UO.LastGump(object? identifier, object? key);
```

Lit un champ du serveur Gump sélectionné. Utilise la fenêtre sélectionnée par ce script ou le dernier élément de la liste courante.

<a name="entry-api-uo-lastgump-paramètres"></a>
### Paramètres

- `identifier` - string insensible à la casse. Toutes les valeurs et types de résultats pris en charge sont répertoriés dans la section Retours. Le nom inconnu renvoie une chaîne vide.
- `key` - Facultatif int, par défaut - 1. Indexez avec 0 pour bouton/texte/object/commande ; ce n'est pas un contrôle ID. Un index négatif et hors limites entraîne 0 pour le bouton ou une chaîne vide pour les champs de texte. Les autres identifiants n'utilisent pas de clé.

<a name="entry-api-uo-lastgump-valeur-de-retour"></a>
### Valeur de retour

Le type du résultat dépend de l'identifiant. int : bouton – nombre de boutons réguliers ; bouton — ButtonID par clé d'index ; textlen — nombre d'éléments de texte disponibles ; injid — index de la fenêtre actuelle ; répondu — 0 (l'historique des réponses n'est pas stocké) ; inclient — 1 pour une fenêtre active trouvée, 0 si absente ; objectcount — nombre de contrôles en direct, y compris ceux imbriqués. string : serial et gumpid - chaînes hexadécimales 0xXXXXXXXX ; text — texte de l'élément à la clé d'index ; object — nom du type de contrôle ; command — description du contrôle (type, page, ID, coordonnées, dimensions et champs pris en charge). S'il n'y a pas de fenêtre, les identifiants numériques donnent 0, les identifiants de chaîne donnent une chaîne vide. injid=0 est également un premier indice valide : 0 à lui seul ne prouve pas l'absence de fenêtre. Ce n'est pas Array ou Pascal TGumpInfo.

<a name="entry-api-uo-lastgump-comportement"></a>
### Comportement

- Fonctionne avec les Gumps de serveur actifs. Le sac à dos, la carte, les paramètres et autres fenêtres locales ne sont pas inclus dans cette liste. Un appel lit les données dans le fil de jeu ; différents appels peuvent voir différents états de la liste.
- SelectGump/InfoGump spécifie la fenêtre sélectionnée uniquement dans le runtime actuel. Si la fenêtre sélectionnée est fermée, le dernier élément de la liste actuelle est utilisé, qui n'est pas nécessairement l'élément le plus récent dans le temps.
- textlen/text fait référence aux contrôles de texte disponibles, et non au pool de chaînes d'origine du package serveur. object/command fait référence à l'ensemble de l'arborescence des contrôles en direct. Les index de différentes listes ne peuvent pas être mélangés.
- Chaque appel lit l'état actuel séparément. Pour les serial, GumpID et listes correspondants, utilisez GetGumpInfo.

<a name="entry-api-uo-lastgump-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-lastgump-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.LastGump("gumpid");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-lastgump-1-lire-id-de-la-fenêtre-sélectionnée---script-direct"></a>
#### 1. Lire ID de la fenêtre sélectionnée - script direct

**Paramètres et déroulement de l’exécution :**

- gumpid et serial renvoient des chaînes déjà formatées en hexadécimal ; aucun Hex supplémentaire n’est nécessaire. Les lignes vides signifient qu'il n'y a pas de fenêtre lors de la lecture.

```csharp
var id = UO.LastGump("gumpid");
var serial = UO.LastGump("serial");
UO.Print(id + " / " + serial);
```

<a name="entry-api-uo-lastgump-2-énumérer-buttonid---fonction-de-script"></a>
#### 2. Énumérer ButtonID - Fonction de script

**Paramètres et déroulement de l’exécution :**

- Buttonlen — nombre de boutons ; i est l'index de la ligne de 0 à count-1. bouton - ID pour la réponse, pas pour les graphiques ou l'index. Lorsque vous changez de fenêtre, relisez la liste.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var count = UO.LastGump("buttonlen");
    var i = 0;
    while (Truth(i < count))
    {
        var button = UO.LastGump("button", i);
        UO.Print(Convert.ToString(button));
        i = i + 1;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-lastgump-3-lire-le-texte-après-sélection---classe-de-script"></a>
#### 3. Lire le texte après sélection - classe de script

**Paramètres et déroulement de l’exécution :**

- 0x12345678 est un exemple de GumpID/serial, remplacez ID par le formulaire souhaité. text with key=0 lit le premier contrôle de texte disponible ; c'est une liste différente du bouton.
- SelectGump signale l'absence de la fenêtre spécifiée, mais ne bloque pas la lecture ultérieure : vérifiez séparément le gumpid renvoyé si nécessaire.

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
        UO.SelectGump(0x12345678);
        if (Truth(UO.LastGump("inclient")))
        {
            var count = UO.LastGump("textlen");
            if (Truth(count > 0))
            {
                UO.Print(UO.LastGump("text", 0));
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-lastgump-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-lastgump-uolastgumpidentifier--uolastgumpstring"></a>
#### `UO.LastGump(identifier)` — `UO.LastGump(String)`

**Paramètres:** `identifier` (String)

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.LastGump`](FR-Runtime-Helpers-4#helper-401e20bd202fb9a7).
- [`InjectionScript.Runtime.InjectionApiUO.LastGump`](FR-Runtime-Helpers-7#helper-7961ca739090ec56): `LastGump(identifier, -1)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public InjectionValue LastGump(string identifier) => LastGump(identifier, -1);
```

<a name="entry-api-uo-lastgump-uolastgumpidentifier-key--uolastgumpstringinteger"></a>
#### `UO.LastGump(identifier, key)` — `UO.LastGump(String,Integer)`

**Paramètres:** `identifier` (String), `key` (Integer)

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.LastGump`](FR-Runtime-Helpers-7#helper-7961ca739090ec56).
- [`InjectionScript.Runtime.InjectionApiUO.ConvertGumpValue`](FR-Runtime-Helpers-B#helper-b45c2c620d345f06): `ConvertGumpValue(identifier, bridge.GetGumpValue(-1, identifier, key))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpValue`](FR-Runtime-Helpers-1#helper-194482a749b7eca4): `bridge.GetGumpValue(-1, identifier, key)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public InjectionValue LastGump(string identifier, int key) => ConvertGumpValue(identifier, bridge.GetGumpValue(-1, identifier, key));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-lastjournalmessage"></a>

[Українська](UO-Commands-21#entry-api-uo-lastjournalmessage) · [Русский](RU-UO-Commands-21#entry-api-uo-lastjournalmessage) · [English](EN-UO-Commands-16#entry-api-uo-lastjournalmessage) · [Deutsch](DE-UO-Commands-17#entry-api-uo-lastjournalmessage) · [Français](FR-UO-Commands-18#entry-api-uo-lastjournalmessage) · [Italiano](IT-UO-Commands-17#entry-api-uo-lastjournalmessage) · [Español](ES-UO-Commands-17#entry-api-uo-lastjournalmessage) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-lastjournalmessage) · [日本語](JA-UO-Commands-19#entry-api-uo-lastjournalmessage) · [한국어](KO-UO-Commands-18#entry-api-uo-lastjournalmessage)

<a name="entry-api-uo-lastjournalmessage-uolastjournalmessage"></a>
## UO.LastJournalMessage

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-lastjournalmessage-signatures-c"></a>
### Signatures C

```csharp
dynamic UO.LastJournalMessage();
```

Lit le texte de la dernière entrée du journal local.

<a name="entry-api-uo-lastjournalmessage-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="entry-api-uo-lastjournalmessage-valeur-de-retour"></a>
### Valeur de retour

string — texte de la nouvelle entrée ; chaîne vide s'il n'y a pas de journal ou si l'entrée elle-même contient du texte vide.

<a name="entry-api-uo-lastjournalmessage-comportement"></a>
### Comportement

- Recherche et Journal/GetJournal/LastJournalMessage enregistrent le texte et les champs d'une seule entrée dans le script actuel. Les nouveaux messages ne remplacent pas ces champs. Si un enregistrement est expulsé d'un journal limité, les champs conservés restent, mais LineIndex/GetFoundedTextIndex renvoie -1. La recherche ou la lecture suivante sélectionne une autre entrée ; une recherche infructueuse, un index invalide et un effacement via ce script réinitialisent la sélection.
- Met à jour la sélection et les champs Ligne* de la même manière que Journal(0).

<a name="entry-api-uo-lastjournalmessage-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-lastjournalmessage-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.LastJournalMessage();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-lastjournalmessage-1-lire-et-enregistrer-du-texte---script-direct"></a>
#### 1. Lire et enregistrer du texte - script direct

**Paramètres et déroulement de l’exécution :**

- Il n’y a pas d’arguments ; text copie la dernière ligne actuelle.
- L'impression après lecture peut elle-même devenir le dernier message.

```csharp
var text = UO.LastJournalMessage();
UO.Print(text);
```

<a name="entry-api-uo-lastjournalmessage-2-vérifier-la-sous-chaîne---fonction-de-script"></a>
#### 2. Vérifier la sous-chaîne - fonction de script

**Paramètres et déroulement de l’exécution :**

- FindText renvoie la position de 1 ou 0. Seule la dernière ligne est vérifiée.
- Pour rechercher dans l'intégralité du journal, utilisez InJournal.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var text = UO.LastJournalMessage();
    if (Truth(FindText(text, "bank") > 0))
    {
        UO.Print("Text contains bank");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
int FindText(object? text, object? value) => (Convert.ToString(text) ?? "").IndexOf(Convert.ToString(value) ?? "", StringComparison.Ordinal) + 1;
int FindText(int start, object? text, object? value)
{
    string input = Convert.ToString(text) ?? "";
    return input.IndexOf(Convert.ToString(value) ?? "", Math.Clamp(start - 1, 0, input.Length), StringComparison.Ordinal) + 1;
}
```

<a name="entry-api-uo-lastjournalmessage-3-comparer-avec-le-résultat-de-la-recherche---classe-de-script"></a>
#### 3. Comparer avec le résultat de la recherche - classe de script

**Paramètres et déroulement de l’exécution :**

- correspondant est enregistré jusqu'à ce que le dernier soit lu, il ne change donc pas avec une nouvelle sélection.
- Le dernier message peut être différent de celui trouvé ; trouvé > 0 signifie une recherche réussie.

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
        var found = UO.InJournal("needle");
        var matched = UO.GetFoundedText();
        var latest = UO.LastJournalMessage();
        UO.Print("Found: " + matched);
        UO.Print("Latest: " + latest);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-lastjournalmessage-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-lastjournalmessage-uolastjournalmessage--uolastjournalmessage"></a>
#### `UO.LastJournalMessage()` — `UO.LastJournalMessage()`

**Paramètres:** Aucun paramètre.

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-9#helper-9262b63927d260f2).
- [`InjectionScript.Runtime.InjectionApiUO.GetJournalText`](FR-Runtime-Helpers-0#helper-06acf6150c9a526d): `GetJournalText(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "lastjournalmessage": return new InjectionValue(GetJournalText(0));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-lastmessage"></a>

[Українська](UO-Commands-21#entry-api-uo-lastmessage) · [Русский](RU-UO-Commands-21#entry-api-uo-lastmessage) · [English](EN-UO-Commands-16#entry-api-uo-lastmessage) · [Deutsch](DE-UO-Commands-18#entry-api-uo-lastmessage) · [Français](FR-UO-Commands-18#entry-api-uo-lastmessage) · [Italiano](IT-UO-Commands-17#entry-api-uo-lastmessage) · [Español](ES-UO-Commands-17#entry-api-uo-lastmessage) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-lastmessage) · [日本語](JA-UO-Commands-19#entry-api-uo-lastmessage) · [한국어](KO-UO-Commands-18#entry-api-uo-lastmessage)

<a name="entry-api-uo-lastmessage-uolastmessage"></a>
## UO.LastMessage

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-lastmessage-signatures-c"></a>
### Signatures C

```csharp
string UO.LastMessage();
```

Lit le texte de la dernière entrée du journal local.

<a name="entry-api-uo-lastmessage-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="entry-api-uo-lastmessage-valeur-de-retour"></a>
### Valeur de retour

string — texte de la nouvelle entrée ; chaîne vide s'il n'y a pas de journal ou si l'entrée elle-même contient du texte vide.

<a name="entry-api-uo-lastmessage-comportement"></a>
### Comportement

- Ce getter lit la nouvelle entrée mais conserve l'ancienne sélection GetFoundedText/Line*. Pour sélectionner la dernière entrée, utilisez LastJournalMessage ou Journal(0).
- Répertoire principal : https://forum.yoko.com.ua/viewtopic.php?p=27633.

<a name="entry-api-uo-lastmessage-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-lastmessage-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.LastMessage();
UO.Print("LastMessage: " + Convert.ToString(result));
```

<a name="entry-api-uo-lastmessage-1-lire-et-enregistrer-du-texte---script-direct"></a>
#### 1. Lire et enregistrer du texte - script direct

**Paramètres et déroulement de l’exécution :**

- Il n’y a pas d’arguments ; text copie la dernière ligne actuelle.
- L'impression après lecture peut elle-même devenir le dernier message.

```csharp
var text = UO.LastMessage();
UO.Print(text);
```

<a name="entry-api-uo-lastmessage-2-vérifier-la-sous-chaîne---fonction-de-script"></a>
#### 2. Vérifier la sous-chaîne - fonction de script

**Paramètres et déroulement de l’exécution :**

- FindText renvoie la position de 1 ou 0. Seule la dernière ligne est vérifiée.
- Pour rechercher dans l'intégralité du journal, utilisez InJournal.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var text = UO.LastMessage();
    if (Truth(FindText(text, "bank") > 0))
    {
        UO.Print("Text contains bank");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
int FindText(object? text, object? value) => (Convert.ToString(text) ?? "").IndexOf(Convert.ToString(value) ?? "", StringComparison.Ordinal) + 1;
int FindText(int start, object? text, object? value)
{
    string input = Convert.ToString(text) ?? "";
    return input.IndexOf(Convert.ToString(value) ?? "", Math.Clamp(start - 1, 0, input.Length), StringComparison.Ordinal) + 1;
}
```

<a name="entry-api-uo-lastmessage-3-comparer-avec-le-résultat-de-la-recherche---classe-de-script"></a>
#### 3. Comparer avec le résultat de la recherche - classe de script

**Paramètres et déroulement de l’exécution :**

- correspondant est enregistré jusqu'à ce que le dernier soit lu, il ne change donc pas avec une nouvelle sélection.
- Le dernier message peut être différent de celui trouvé ; trouvé > 0 signifie une recherche réussie.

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
        var found = UO.InJournal("needle");
        var matched = UO.GetFoundedText();
        var latest = UO.LastMessage();
        UO.Print("Found: " + matched);
        UO.Print("Latest: " + latest);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-lastmessage-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-lastmessage-uolastmessage--uolastmessage"></a>
#### `UO.LastMessage()` — `UO.LastMessage()`

**Paramètres:** Aucun paramètre.

**Résultat:** `string` / `String`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.LastMessage`](FR-Runtime-Helpers-F#helper-fee22eee2bf104fb).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastMessage`](FR-Runtime-Helpers-1#helper-11649e9542d02552): `bridge.LastMessage()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public string LastMessage() => bridge.LastMessage();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-laststatus"></a>

[Українська](UO-Commands-21#entry-api-uo-laststatus) · [Русский](RU-UO-Commands-21#entry-api-uo-laststatus) · [English](EN-UO-Commands-16#entry-api-uo-laststatus) · [Deutsch](DE-UO-Commands-18#entry-api-uo-laststatus) · [Français](FR-UO-Commands-18#entry-api-uo-laststatus) · [Italiano](IT-UO-Commands-17#entry-api-uo-laststatus) · [Español](ES-UO-Commands-17#entry-api-uo-laststatus) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-laststatus) · [日本語](JA-UO-Commands-19#entry-api-uo-laststatus) · [한국어](KO-UO-Commands-18#entry-api-uo-laststatus)

<a name="entry-api-uo-laststatus-uolaststatus"></a>
## UO.LastStatus

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-laststatus-signatures-c"></a>
### Signatures C

```csharp
int UO.LastStatus();
```

Renvoie serial du dernier objet pour lequel le client a accepté le statut.

<a name="entry-api-uo-laststatus-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="entry-api-uo-laststatus-valeur-de-retour"></a>
### Valeur de retour

int est 32 bit serial, pas type et pas le résultat logique. 0 : aucun statut accepté pour l'instant ou le monde a été effacé. Le bit de poids fort est conservé ; un nombre négatif peut également représenter serial. Vérifiez != 0, pas > 0 et non == true.

<a name="entry-api-uo-laststatus-comportement"></a>
### Comportement

- Aucun paramètre. La lecture n'envoie pas de paquets, n'ouvre pas de fenêtre et n'attend pas de réponse. UO.GetStatus(id), RequestStats et UpdateObject demandent uniquement des données : l'envoi ne change pas LastStatus.
- Le package reçu 0x11 stocke serial et X/Y connus du client ensemble dans World pour tous les scripts. Un objet inconnu/détruit et un package de base incomplet ne remplacent pas l'entrée. Des packages ultérieurs d'autres objets peuvent le remplacer.
- X/Y est un instantané de l'entité au moment de la réception, pas la position actuelle. Pour mobile, ce sont des cellules mondiales ; pour un élément à l'intérieur d'un conteneur, il peut s'agir des coordonnées du contenu. Le package de statut lui-même ne transmet pas X/Y. Déplacer/retirer un objet après réception ne modifie pas l'image ; World.Clear le réinitialise. Pour les coordonnées actuelles d'une entité existante, utilisez GetX/GetY.
- Les appels individuels ne forment pas un instantané atomique ; le serveur peut mettre à jour l'enregistrement entre eux. L'égalité serial ne prouve pas une nouvelle réponse spécifiquement à votre requête. laststatus sans parenthèses est une valeur intégrée en direct si le script ne l'a pas remplacé par une variable ; UO.LastStatus() est une fonction enregistrée.

<a name="entry-api-uo-laststatus-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-laststatus-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.LastStatus();
UO.Print("LastStatus: " + Convert.ToString(result));
```

<a name="entry-api-uo-laststatus-1-lire-la-dernière-valeur---script-direct"></a>
#### 1. Lire la dernière valeur - script direct

**Paramètres et déroulement de l’exécution :**

- La valeur est lue une fois. Pour serial, HEX préserve une notation hexadécimale pratique ; pour la coordonnée Convert.ToString imprime le nombre. L'appel ne sélectionne pas d'objet.

```csharp
var value = UO.LastStatus();
UO.Print("Saved value: " + Hex(value));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="entry-api-uo-laststatus-2-statut-de-requête-et-lecture-des-données-connues---fonction-de-script"></a>
#### 2. Statut de requête et lecture des données connues - fonction de script

**Paramètres et déroulement de l’exécution :**

- sujet — serial self. 500 est une pause en millisecondes, choisie par exemple uniquement. Cela ne garantit pas une réponse : l'enregistrement en cours est affiché, qui pourrait rester ancien ou appartenir à un autre objet.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var subject = UO.Self();
    if (Truth(subject != 0))
    {
        UO.GetStatus(subject);
        await Delay(500);
        var value = UO.LastStatus();
        UO.Print("Known value: " + Hex(value));
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-laststatus-3-assistant-complet-readsavedstatus---classe-de-script"></a>
#### 3. Assistant complet ReadSavedStatus - Classe de script

**Paramètres et déroulement de l’exécution :**

- expectedId - serial, enregistré dans Main. L'assistant est entièrement défini ci-dessous ; -1 signifie que l'entrée sélectionnée n'existe plus et n'est pas le résultat de la commande elle-même. La vérification avant/après réduit le risque de mélange d'objets, mais ne garantit pas l'atomicité lors de la mise à jour du même serial.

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
        var expectedId = UO.LastStatus();
        if (Truth(expectedId != 0))
        {
            var value = ReadSavedStatus(expectedId);
            UO.Print("Checked value: " + Convert.ToString(value));
        }

        return null;
    }

    dynamic ReadSavedStatus(dynamic expectedId)
    {
        if (Truth(expectedId == 0) || Truth(UO.LastStatus() != expectedId))
        {
            return -1;
        }

        var value = UO.LastStatus();
        if (Truth(UO.LastStatus() != expectedId))
        {
            return -1;
        }

        return value;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-laststatus-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-laststatus-uolaststatus--uolaststatus"></a>
#### `UO.LastStatus()` — `UO.LastStatus()`

**Paramètres:** Aucun paramètre.

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-4#helper-4229dc78479af25d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastStatus`](FR-Runtime-Helpers-3#helper-39519c232bd67abc): `bridge.LastStatus`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "laststatus": return new InjectionValue(bridge.LastStatus);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-laststatusx"></a>

[Українська](UO-Commands-21#entry-api-uo-laststatusx) · [Русский](RU-UO-Commands-21#entry-api-uo-laststatusx) · [English](EN-UO-Commands-17#entry-api-uo-laststatusx) · [Deutsch](DE-UO-Commands-18#entry-api-uo-laststatusx) · [Français](FR-UO-Commands-18#entry-api-uo-laststatusx) · [Italiano](IT-UO-Commands-17#entry-api-uo-laststatusx) · [Español](ES-UO-Commands-18#entry-api-uo-laststatusx) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-laststatusx) · [日本語](JA-UO-Commands-19#entry-api-uo-laststatusx) · [한국어](KO-UO-Commands-18#entry-api-uo-laststatusx)

<a name="entry-api-uo-laststatusx-uolaststatusx"></a>
## UO.LastStatusX

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-laststatusx-signatures-c"></a>
### Signatures C

```csharp
int UO.LastStatusX();
```

Renvoie la coordonnée X stockée du dernier objet d'état accepté.

<a name="entry-api-uo-laststatusx-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="entry-api-uo-laststatusx-valeur-de-retour"></a>
### Valeur de retour

int est la coordonnée enregistrée de X, pas un pixel de la fenêtre d'état et non bool. Avant le premier statut ou après avoir nettoyé le monde - 0 ; la coordonnée 0 elle-même est également acceptable. Cochez UO.LastStatus() pour faire la distinction entre les entrées manquantes.

<a name="entry-api-uo-laststatusx-comportement"></a>
### Comportement

- Aucun paramètre. La lecture n'envoie pas de paquets, n'ouvre pas de fenêtre et n'attend pas de réponse. UO.GetStatus(id), RequestStats et UpdateObject demandent uniquement des données : l'envoi ne change pas LastStatus.
- Le package reçu 0x11 stocke serial et X/Y connus du client ensemble dans World pour tous les scripts. Un objet inconnu/détruit et un package de base incomplet ne remplacent pas l'entrée. Des packages ultérieurs d'autres objets peuvent le remplacer.
- X/Y est un instantané de l'entité au moment de la réception, pas la position actuelle. Pour mobile, ce sont des cellules mondiales ; pour un élément à l'intérieur d'un conteneur, il peut s'agir des coordonnées du contenu. Le package de statut lui-même ne transmet pas X/Y. Déplacer/retirer un objet après réception ne modifie pas l'image ; World.Clear le réinitialise. Pour les coordonnées actuelles d'une entité existante, utilisez GetX/GetY.
- Les appels individuels ne forment pas un instantané atomique ; le serveur peut mettre à jour l'enregistrement entre eux. L'égalité serial ne prouve pas une nouvelle réponse spécifiquement à votre requête. laststatus sans parenthèses est une valeur intégrée en direct si le script ne l'a pas remplacé par une variable ; UO.LastStatus() est une fonction enregistrée.

<a name="entry-api-uo-laststatusx-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-laststatusx-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.LastStatusX();
UO.Print("LastStatusX: " + Convert.ToString(result));
```

<a name="entry-api-uo-laststatusx-1-lire-la-dernière-valeur---script-direct"></a>
#### 1. Lire la dernière valeur - script direct

**Paramètres et déroulement de l’exécution :**

- La valeur est lue une fois. Pour serial, HEX préserve une notation hexadécimale pratique ; pour la coordonnée Convert.ToString imprime le nombre. L'appel ne sélectionne pas d'objet.

```csharp
var value = UO.LastStatusX();
UO.Print("Saved value: " + Convert.ToString(value));
```

<a name="entry-api-uo-laststatusx-2-statut-de-requête-et-lecture-des-données-connues---fonction-de-script"></a>
#### 2. Statut de requête et lecture des données connues - fonction de script

**Paramètres et déroulement de l’exécution :**

- sujet — serial self. 500 est une pause en millisecondes, choisie par exemple uniquement. Cela ne garantit pas une réponse : l'enregistrement en cours est affiché, qui pourrait rester ancien ou appartenir à un autre objet.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var subject = UO.Self();
    if (Truth(subject != 0))
    {
        UO.GetStatus(subject);
        await Delay(500);
        var value = UO.LastStatusX();
        UO.Print("Known value: " + Convert.ToString(value));
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-laststatusx-3-assistant-complet-readsavedstatus---classe-de-script"></a>
#### 3. Assistant complet ReadSavedStatus - Classe de script

**Paramètres et déroulement de l’exécution :**

- expectedId - serial, enregistré dans Main. L'assistant est entièrement défini ci-dessous ; -1 signifie que l'entrée sélectionnée n'existe plus et n'est pas le résultat de la commande elle-même. La vérification avant/après réduit le risque de mélange d'objets, mais ne garantit pas l'atomicité lors de la mise à jour du même serial.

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
        var expectedId = UO.LastStatus();
        if (Truth(expectedId != 0))
        {
            var value = ReadSavedStatus(expectedId);
            UO.Print("Checked value: " + Convert.ToString(value));
        }

        return null;
    }

    dynamic ReadSavedStatus(dynamic expectedId)
    {
        if (Truth(expectedId == 0) || Truth(UO.LastStatus() != expectedId))
        {
            return -1;
        }

        var value = UO.LastStatusX();
        if (Truth(UO.LastStatus() != expectedId))
        {
            return -1;
        }

        return value;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-laststatusx-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-laststatusx-uolaststatusx--uolaststatusx"></a>
#### `UO.LastStatusX()` — `UO.LastStatusX()`

**Paramètres:** Aucun paramètre.

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.LastStatusX`](FR-Runtime-Helpers-5#helper-5a7c58019c9a3e56).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](FR-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(bridge.LastStatus)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastStatus`](FR-Runtime-Helpers-3#helper-39519c232bd67abc): `bridge.LastStatus`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int LastStatusX() => bridge is IStatusSnapshotBridge snapshot ? snapshot.LastStatusX : bridge.GetX(bridge.LastStatus);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-laststatusy"></a>

[Українська](UO-Commands-21#entry-api-uo-laststatusy) · [Русский](RU-UO-Commands-21#entry-api-uo-laststatusy) · [English](EN-UO-Commands-17#entry-api-uo-laststatusy) · [Deutsch](DE-UO-Commands-18#entry-api-uo-laststatusy) · [Français](FR-UO-Commands-18#entry-api-uo-laststatusy) · [Italiano](IT-UO-Commands-17#entry-api-uo-laststatusy) · [Español](ES-UO-Commands-18#entry-api-uo-laststatusy) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-laststatusy) · [日本語](JA-UO-Commands-19#entry-api-uo-laststatusy) · [한국어](KO-UO-Commands-18#entry-api-uo-laststatusy)

<a name="entry-api-uo-laststatusy-uolaststatusy"></a>
## UO.LastStatusY

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-laststatusy-signatures-c"></a>
### Signatures C

```csharp
int UO.LastStatusY();
```

Renvoie la coordonnée Y stockée du dernier objet d'état accepté.

<a name="entry-api-uo-laststatusy-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="entry-api-uo-laststatusy-valeur-de-retour"></a>
### Valeur de retour

int est la coordonnée enregistrée de Y, pas un pixel de la fenêtre d'état et non bool. Avant le premier statut ou après avoir nettoyé le monde - 0 ; la coordonnée 0 elle-même est également acceptable. Cochez UO.LastStatus() pour faire la distinction entre les entrées manquantes.

<a name="entry-api-uo-laststatusy-comportement"></a>
### Comportement

- Aucun paramètre. La lecture n'envoie pas de paquets, n'ouvre pas de fenêtre et n'attend pas de réponse. UO.GetStatus(id), RequestStats et UpdateObject demandent uniquement des données : l'envoi ne change pas LastStatus.
- Le package reçu 0x11 stocke serial et X/Y connus du client ensemble dans World pour tous les scripts. Un objet inconnu/détruit et un package de base incomplet ne remplacent pas l'entrée. Des packages ultérieurs d'autres objets peuvent le remplacer.
- X/Y est un instantané de l'entité au moment de la réception, pas la position actuelle. Pour mobile, ce sont des cellules mondiales ; pour un élément à l'intérieur d'un conteneur, il peut s'agir des coordonnées du contenu. Le package de statut lui-même ne transmet pas X/Y. Déplacer/retirer un objet après réception ne modifie pas l'image ; World.Clear le réinitialise. Pour les coordonnées actuelles d'une entité existante, utilisez GetX/GetY.
- Les appels individuels ne forment pas un instantané atomique ; le serveur peut mettre à jour l'enregistrement entre eux. L'égalité serial ne prouve pas une nouvelle réponse spécifiquement à votre requête. laststatus sans parenthèses est une valeur intégrée en direct si le script ne l'a pas remplacé par une variable ; UO.LastStatus() est une fonction enregistrée.

<a name="entry-api-uo-laststatusy-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-laststatusy-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.LastStatusY();
UO.Print("LastStatusY: " + Convert.ToString(result));
```

<a name="entry-api-uo-laststatusy-1-lire-la-dernière-valeur---script-direct"></a>
#### 1. Lire la dernière valeur - script direct

**Paramètres et déroulement de l’exécution :**

- La valeur est lue une fois. Pour serial, HEX préserve une notation hexadécimale pratique ; pour la coordonnée Convert.ToString imprime le nombre. L'appel ne sélectionne pas d'objet.

```csharp
var value = UO.LastStatusY();
UO.Print("Saved value: " + Convert.ToString(value));
```

<a name="entry-api-uo-laststatusy-2-statut-de-requête-et-lecture-des-données-connues---fonction-de-script"></a>
#### 2. Statut de requête et lecture des données connues - fonction de script

**Paramètres et déroulement de l’exécution :**

- sujet — serial self. 500 est une pause en millisecondes, choisie par exemple uniquement. Cela ne garantit pas une réponse : l'enregistrement en cours est affiché, qui pourrait rester ancien ou appartenir à un autre objet.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var subject = UO.Self();
    if (Truth(subject != 0))
    {
        UO.GetStatus(subject);
        await Delay(500);
        var value = UO.LastStatusY();
        UO.Print("Known value: " + Convert.ToString(value));
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-laststatusy-3-assistant-complet-readsavedstatus---classe-de-script"></a>
#### 3. Assistant complet ReadSavedStatus - Classe de script

**Paramètres et déroulement de l’exécution :**

- expectedId - serial, enregistré dans Main. L'assistant est entièrement défini ci-dessous ; -1 signifie que l'entrée sélectionnée n'existe plus et n'est pas le résultat de la commande elle-même. La vérification avant/après réduit le risque de mélange d'objets, mais ne garantit pas l'atomicité lors de la mise à jour du même serial.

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
        var expectedId = UO.LastStatus();
        if (Truth(expectedId != 0))
        {
            var value = ReadSavedStatus(expectedId);
            UO.Print("Checked value: " + Convert.ToString(value));
        }

        return null;
    }

    dynamic ReadSavedStatus(dynamic expectedId)
    {
        if (Truth(expectedId == 0) || Truth(UO.LastStatus() != expectedId))
        {
            return -1;
        }

        var value = UO.LastStatusY();
        if (Truth(UO.LastStatus() != expectedId))
        {
            return -1;
        }

        return value;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-laststatusy-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-laststatusy-uolaststatusy--uolaststatusy"></a>
#### `UO.LastStatusY()` — `UO.LastStatusY()`

**Paramètres:** Aucun paramètre.

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.LastStatusY`](FR-Runtime-Helpers-B#helper-b61438d97552e9e3).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](FR-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(bridge.LastStatus)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastStatus`](FR-Runtime-Helpers-3#helper-39519c232bd67abc): `bridge.LastStatus`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int LastStatusY() => bridge is IStatusSnapshotBridge snapshot ? snapshot.LastStatusY : bridge.GetY(bridge.LastStatus);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-laststepquseddoor"></a>

<a name="entry-api-uo-laststepquseddoor-uolaststepquseddoor"></a>
## UO.LastStepQUsedDoor

[Українська](UO-Topic-movement#uo-laststepquseddoor) · [Русский](RU-UO-Topic-movement#uo-laststepquseddoor) · [English](EN-UO-Topic-movement#uo-laststepquseddoor) · [Deutsch](DE-UO-Topic-movement#uo-laststepquseddoor) · [Français](FR-UO-Topic-movement#uo-laststepquseddoor) · [Italiano](IT-UO-Topic-movement#uo-laststepquseddoor) · [Español](ES-UO-Topic-movement#uo-laststepquseddoor) · [繁體中文](ZH-TW-UO-Topic-movement#uo-laststepquseddoor) · [日本語](JA-UO-Topic-movement#uo-laststepquseddoor) · [한국어](KO-UO-Topic-movement#uo-laststepquseddoor)

<a name="entry-api-uo-laststepquseddoor-uo-laststepquseddoor-signatures-c"></a>
<a name="entry-api-uo-laststepquseddoor-signatures-c"></a>
### Signatures C

```csharp
dynamic UO.LastStepQUsedDoor();
dynamic UO.LastStepQUsedDoor(object? value);
```

Lit ou modifie manuellement l'indicateur de tentative d'ouverture de porte de la dernière commande StepQ.

<a name="entry-api-uo-laststepquseddoor-uo-laststepquseddoor-paramètres"></a>
<a name="entry-api-uo-laststepquseddoor-paramètres"></a>
### Paramètres

- `value` — Entier facultatif. Exactement ce numéro est stocké avec l'argument ; sans argument, la lecture est effectuée.

<a name="entry-api-uo-laststepquseddoor-uo-laststepquseddoor-valeur-de-retour"></a>
<a name="entry-api-uo-laststepquseddoor-valeur-de-retour"></a>
### Valeur de retour

int — marque enregistrée. L'habituel StepQ le réinitialise à 0 et, lorsque moveOpenDoor est activé, enregistre le résultat de TryOpenDoorForStep : 1 si une tentative est détectée, 0 sinon. Le formulaire manuel autorise d'autres numéros. Il ne s'agit pas d'une porte serial ni d'une confirmation de son ouverture.

<a name="entry-api-uo-laststepquseddoor-uo-laststepquseddoor-comportement"></a>
<a name="entry-api-uo-laststepquseddoor-comportement"></a>
### Comportement

- Le contrôle ne lit pas l'état de la porte sur le serveur. L'appel de secours OpenDoor ne modifie pas le top zéro.
- Si StepQ échoue prématurément en raison de la connexion/endurance, la réinitialisation n'est pas encore effectuée, donc la valeur précédente peut rester.
- Ce paramètre appartient à l’exécution actuelle du script. Un nouveau lancement copie une fois les valeurs indépendantes du moteur/chat, jamais le Profile graphique. Le setter d’un script ne modifie ni l’interface ni les autres scripts en cours. Les objets nommés, types, ensembles d’équipement, listes Ignore et valeurs globales gardent volontairement leur portée partagée documentée. Une commande isolée du chat modifie le contexte durable du moteur. Les commandes suivantes lisent cette valeur et les nouveaux lancements la copient ; les scripts déjà actifs conservent leurs valeurs. L’automatisation du chat possède son propre contrôleur, actif après le retour de la commande. L’automatisation graphique a des paramètres distincts.

<a name="entry-api-uo-laststepquseddoor-uo-laststepquseddoor-scripts-c-autonomes"></a>
<a name="entry-api-uo-laststepquseddoor-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-laststepquseddoor-uo-laststepquseddoor-exemple-simple"></a>
<a name="entry-api-uo-laststepquseddoor-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.LastStepQUsedDoor();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-laststepquseddoor-uo-laststepquseddoor-1-marque-de-lecture---script-direct"></a>
<a name="entry-api-uo-laststepquseddoor-1-marque-de-lecture---script-direct"></a>
#### 1. Marque de lecture - script direct

**Paramètres et déroulement de l’exécution :**

- Sans arguments, le numéro stocké est lu.
- Ne l'utilisez pas comme ID pour UseObject.

```csharp
UO.Print(Convert.ToString(UO.LastStepQUsedDoor()));
```

<a name="entry-api-uo-laststepquseddoor-uo-laststepquseddoor-2-réinitialiser-avant-de-tenter-une-fonction-étape-script"></a>
<a name="entry-api-uo-laststepquseddoor-2-réinitialiser-avant-de-tenter-une-fonction-étape-script"></a>
#### 2. Réinitialiser avant de tenter une fonction étape-script

**Paramètres et déroulement de l’exécution :**

- value=0 efface la marque précédente. direction=2 — E; run=false.
- Le résultat StepQ et la marque de porte ont des significations différentes.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.LastStepQUsedDoor(0);
    var status = UO.StepQ(2, false);
    UO.Print(Convert.ToString(UO.LastStepQUsedDoor()));
    return null;
}
```

<a name="entry-api-uo-laststepquseddoor-uo-laststepquseddoor-3-enregistrer-et-restaurer-la-marque---classe-de-script"></a>
<a name="entry-api-uo-laststepquseddoor-3-enregistrer-et-restaurer-la-marque---classe-de-script"></a>
#### 3. Enregistrer et restaurer la marque - Classe de script

**Paramètres et déroulement de l’exécution :**

- précédent : valeur enregistrée.
- La récupération manuelle n'effectue aucune action sur la porte.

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
        var previous = UO.LastStepQUsedDoor();
        UO.LastStepQUsedDoor(0);
        UO.Print(Convert.ToString(UO.LastStepQUsedDoor()));
        UO.LastStepQUsedDoor(previous);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-laststepquseddoor-uo-laststepquseddoor-implémentation-de-la-commande"></a>
<a name="entry-api-uo-laststepquseddoor-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-laststepquseddoor-uo-laststepquseddoor-uolaststepquseddoor--uolaststepquseddoor"></a>
<a name="entry-api-uo-laststepquseddoor-uolaststepquseddoor--uolaststepquseddoor"></a>
#### `UO.LastStepQUsedDoor()` — `UO.LastStepQUsedDoor()`

**Paramètres:** Aucun paramètre.

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-F#helper-f6f5f16c273c671c).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "laststepquseddoor":

                    if (arguments.Length > 0) state.LastStepUsedDoor = Arg(0);

                    return new InjectionValue(state.LastStepUsedDoor);
```

<a name="entry-api-uo-laststepquseddoor-uo-laststepquseddoor-uolaststepquseddoorvalue--uolaststepquseddoorany"></a>
<a name="entry-api-uo-laststepquseddoor-uolaststepquseddoorvalue--uolaststepquseddoorany"></a>
#### `UO.LastStepQUsedDoor(value)` — `UO.LastStepQUsedDoor(Any)`

**Paramètres:** `value` (Any)

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-F#helper-f6f5f16c273c671c).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "laststepquseddoor":

                    if (arguments.Length > 0) state.LastStepUsedDoor = Arg(0);

                    return new InjectionValue(state.LastStepUsedDoor);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-laststepquseddoor-uo-move"></a>


<a name="entry-api-uo-lasttarget"></a>

[Українська](UO-Commands-21#entry-api-uo-lasttarget) · [Русский](RU-UO-Commands-21#entry-api-uo-lasttarget) · [English](EN-UO-Commands-17#entry-api-uo-lasttarget) · [Deutsch](DE-UO-Commands-18#entry-api-uo-lasttarget) · [Français](FR-UO-Commands-18#entry-api-uo-lasttarget) · [Italiano](IT-UO-Commands-18#entry-api-uo-lasttarget) · [Español](ES-UO-Commands-18#entry-api-uo-lasttarget) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-lasttarget) · [日本語](JA-UO-Commands-19#entry-api-uo-lasttarget) · [한국어](KO-UO-Commands-18#entry-api-uo-lasttarget)

<a name="entry-api-uo-lasttarget-uolasttarget"></a>
## UO.LastTarget

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-lasttarget-signatures-c"></a>
### Signatures C

```csharp
int UO.LastTarget();
```

Lit serial du dernier objet cible enregistré.

<a name="entry-api-uo-lasttarget-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="entry-api-uo-lasttarget-valeur-de-retour"></a>
### Valeur de retour

int - serial/ID, pas type et non bool. 0 signifie l'absence d'un but-objet ; le sol et le statique ont également serial 0, bien que les coordonnées puissent être stockées. Tous les bits 32 sont conservés. Pour rechercher un ID non nul, utilisez != 0, pas > 0, ou == true.

<a name="entry-api-uo-lasttarget-comportement"></a>
### Comportement

- Aucun paramètre. N'allume pas le viseur, ne sélectionne pas de nouvelle cible, n'attaque pas et n'envoie pas de paquets. LastTarget est différent de LastAttack et LastStatus. Le choix normal self ne remplace pas la dernière cible ; un ClientMarkChar explicite peut le changer.
- À SetEntity l'Entity.X/Y connue est préservée ; pour un élément dans un conteneur, il peut s'agir des coordonnées du contenu. SetLand/SetStatic sauvegarde le monde X/Y du point sélectionné. Le mouvement/suppression ultérieur de l'objet ne modifie pas les coordonnées enregistrées. Pour la position actuelle, utilisez GetX/GetY(serial).
- Clear and World.Clear enregistrement clair, y compris lorsque les scripts sont enregistrés. Les serial inconnus dans un cadre explicite n'héritent pas des X/Y précédents : ils deviennent 0. Cela ne garantit pas que la cible existe sur le serveur.
- La lecture de serial et X/Y par des commandes distinctes n'est pas atomique. Pour l'objet cible LastTile stocke le réseau X/Y=65535 ; il ne s'agit pas d'une position d'objet enregistrée. Pour la terre/statique LastTile(1)/(2), lisez X/Y sélectionné. lasttarget sans parenthèses est une valeur active intégrée à moins qu'elle ne soit remplacée par une variable.
- World.Clear appelle ClearWorldState : réinitialise le rappel actif, la cible enregistrée et le paquet de relecture. Une réinitialisation normale enregistre l'historique. Le TargetLast interne envoie le paquet stocké uniquement à la cible du serveur actif ; sans historique ou pour un rappel local, il n'envoie rien et enregistre la cible. Un rappel client actif reçoit null une fois en guise d'annulation : ClientTargetResponsePresent devient 1 lorsque la réponse est vide. Une sélection terminée n'est plus notifiée.

<a name="entry-api-uo-lasttarget-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-lasttarget-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.LastTarget();
UO.Print("LastTarget: " + Convert.ToString(result));
```

<a name="entry-api-uo-lasttarget-1-lire-la-valeur-stockée---script-direct"></a>
#### 1. Lire la valeur stockée - script direct

**Paramètres et déroulement de l’exécution :**

- la valeur est le seul résultat de la commande ; HEX affiche ID, Convert.ToString est la coordonnée. L'appel ne sélectionne rien.

```csharp
var value = UO.LastTarget();
UO.Print("Saved value: " + Hex(value));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="entry-api-uo-lasttarget-2-comparez-la-position-enregistrée-et-actuelle---fonction-de-script"></a>
#### 2. Comparez la position enregistrée et actuelle - fonction de script

**Paramètres et déroulement de l’exécution :**

- id - enregistré serial. Exists vérifie la présence d'un objet avant GetX/GetY. Les coordonnées enregistrées et celles actuelles peuvent différer. Avec serial=0 l'exemple imprime le point sélectionné, mais 0 lui-même ne prouve pas que le point a été sélectionné.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.LastTarget();
    var x = UO.LastTargetX();
    var y = UO.LastTargetY();
    UO.Print("Saved XY: " + Convert.ToString(x) + "," + Convert.ToString(y));
    if (Truth(id != 0) && Truth(UO.Exists(id)))
    {
        UO.Print("Live XY: " + Convert.ToString(UO.GetX(id)) + "," + Convert.ToString(UO.GetY(id)));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-lasttarget-3-assistant-complet-readtargetvalue---classe-de-script"></a>
#### 3. Assistant complet ReadTargetValue - Classe de script

**Paramètres et déroulement de l’exécution :**

- minimum/maximum spécifie la plage acceptable du résultat de l'assistant, pas les paramètres API. L'assistant est complètement défini ; -1 est son propre signe de sortie de portée. Pour ID, la vérification stocke tout serial non nul, y compris le bit le plus significatif, au lieu de la plage.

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
        var value = ReadTargetValue();
        UO.Print("Checked value: " + Convert.ToString(value));
        return null;
    }

    dynamic ReadTargetValue()
    {
        var value = UO.LastTarget();
        if (Truth(value == 0))
        {
            return -1;
        }

        return value;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-lasttarget-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-lasttarget-uolasttarget--uolasttarget"></a>
#### `UO.LastTarget()` — `UO.LastTarget()`

**Paramètres:** Aucun paramètre.

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-9#helper-943919f6cf2f615d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](FR-Runtime-Helpers-6#helper-66c382322d6c1cea): `bridge.LastTarget`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "lasttarget": return new InjectionValue(bridge.LastTarget);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-lasttargetx"></a>

[Українська](UO-Commands-21#entry-api-uo-lasttargetx) · [Русский](RU-UO-Commands-22#entry-api-uo-lasttargetx) · [English](EN-UO-Commands-17#entry-api-uo-lasttargetx) · [Deutsch](DE-UO-Commands-18#entry-api-uo-lasttargetx) · [Français](FR-UO-Commands-18#entry-api-uo-lasttargetx) · [Italiano](IT-UO-Commands-18#entry-api-uo-lasttargetx) · [Español](ES-UO-Commands-18#entry-api-uo-lasttargetx) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-lasttargetx) · [日本語](JA-UO-Commands-19#entry-api-uo-lasttargetx) · [한국어](KO-UO-Commands-18#entry-api-uo-lasttargetx)

<a name="entry-api-uo-lasttargetx-uolasttargetx"></a>
## UO.LastTargetX

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-lasttargetx-signatures-c"></a>
### Signatures C

```csharp
int UO.LastTargetX();
```

Lit la coordonnée X enregistrée lorsque la dernière cible a été sélectionnée.

<a name="entry-api-uo-lasttargetx-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="entry-api-uo-lasttargetx-valeur-de-retour"></a>
### Valeur de retour

int est la coordonnée enregistrée de X, pas un pixel de l'écran. Avant/après Effacer ou pour un objet inconnu - 0 ; la coordonnée réelle 0 est également acceptable. Ce n'est pas bool. Pour le sol/statique, cela fonctionne également avec LastTarget()=0.

<a name="entry-api-uo-lasttargetx-comportement"></a>
### Comportement

- Aucun paramètre. N'allume pas le viseur, ne sélectionne pas de nouvelle cible, n'attaque pas et n'envoie pas de paquets. LastTarget est différent de LastAttack et LastStatus. Le choix normal self ne remplace pas la dernière cible ; un ClientMarkChar explicite peut le changer.
- À SetEntity l'Entity.X/Y connue est préservée ; pour un élément dans un conteneur, il peut s'agir des coordonnées du contenu. SetLand/SetStatic sauvegarde le monde X/Y du point sélectionné. Le mouvement/suppression ultérieur de l'objet ne modifie pas les coordonnées enregistrées. Pour la position actuelle, utilisez GetX/GetY(serial).
- Clear and World.Clear enregistrement clair, y compris lorsque les scripts sont enregistrés. Les serial inconnus dans un cadre explicite n'héritent pas des X/Y précédents : ils deviennent 0. Cela ne garantit pas que la cible existe sur le serveur.
- La lecture de serial et X/Y par des commandes distinctes n'est pas atomique. Pour l'objet cible LastTile stocke le réseau X/Y=65535 ; il ne s'agit pas d'une position d'objet enregistrée. Pour la terre/statique LastTile(1)/(2), lisez X/Y sélectionné. lasttarget sans parenthèses est une valeur active intégrée à moins qu'elle ne soit remplacée par une variable.
- World.Clear appelle ClearWorldState : réinitialise le rappel actif, la cible enregistrée et le paquet de relecture. Une réinitialisation normale enregistre l'historique. Le TargetLast interne envoie le paquet stocké uniquement à la cible du serveur actif ; sans historique ou pour un rappel local, il n'envoie rien et enregistre la cible. Un rappel client actif reçoit null une fois en guise d'annulation : ClientTargetResponsePresent devient 1 lorsque la réponse est vide. Une sélection terminée n'est plus notifiée.

<a name="entry-api-uo-lasttargetx-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-lasttargetx-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.LastTargetX();
UO.Print("LastTargetX: " + Convert.ToString(result));
```

<a name="entry-api-uo-lasttargetx-1-lire-la-valeur-stockée---script-direct"></a>
#### 1. Lire la valeur stockée - script direct

**Paramètres et déroulement de l’exécution :**

- la valeur est le seul résultat de la commande ; HEX affiche ID, Convert.ToString est la coordonnée. L'appel ne sélectionne rien.

```csharp
var value = UO.LastTargetX();
UO.Print("Saved value: " + Convert.ToString(value));
```

<a name="entry-api-uo-lasttargetx-2-comparez-la-position-enregistrée-et-actuelle---fonction-de-script"></a>
#### 2. Comparez la position enregistrée et actuelle - fonction de script

**Paramètres et déroulement de l’exécution :**

- id - enregistré serial. Exists vérifie la présence d'un objet avant GetX/GetY. Les coordonnées enregistrées et celles actuelles peuvent différer. Avec serial=0 l'exemple imprime le point sélectionné, mais 0 lui-même ne prouve pas que le point a été sélectionné.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.LastTarget();
    var x = UO.LastTargetX();
    var y = UO.LastTargetY();
    UO.Print("Saved XY: " + Convert.ToString(x) + "," + Convert.ToString(y));
    if (Truth(id != 0) && Truth(UO.Exists(id)))
    {
        UO.Print("Live XY: " + Convert.ToString(UO.GetX(id)) + "," + Convert.ToString(UO.GetY(id)));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-lasttargetx-3-assistant-complet-readtargetvalue---classe-de-script"></a>
#### 3. Assistant complet ReadTargetValue - Classe de script

**Paramètres et déroulement de l’exécution :**

- minimum/maximum spécifie la plage acceptable du résultat de l'assistant, pas les paramètres API. L'assistant est complètement défini ; -1 est son propre signe de sortie de portée. Pour ID, la vérification stocke tout serial non nul, y compris le bit le plus significatif, au lieu de la plage.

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
        var value = ReadTargetValue(0, 65535);
        UO.Print("Checked value: " + Convert.ToString(value));
        return null;
    }

    dynamic ReadTargetValue(dynamic minimum, dynamic maximum)
    {
        var value = UO.LastTargetX();
        if (Truth(value < minimum) || Truth(value > maximum))
        {
            return -1;
        }

        return value;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-lasttargetx-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-lasttargetx-uolasttargetx--uolasttargetx"></a>
#### `UO.LastTargetX()` — `UO.LastTargetX()`

**Paramètres:** Aucun paramètre.

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.LastTargetX`](FR-Runtime-Helpers-A#helper-a7aa0244cda16d72).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](FR-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(bridge.LastTarget)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](FR-Runtime-Helpers-6#helper-66c382322d6c1cea): `bridge.LastTarget`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int LastTargetX() => bridge is ITargetSnapshotBridge snapshot ? snapshot.LastTargetX : bridge.GetX(bridge.LastTarget);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-lasttargety"></a>

[Українська](UO-Commands-21#entry-api-uo-lasttargety) · [Русский](RU-UO-Commands-22#entry-api-uo-lasttargety) · [English](EN-UO-Commands-17#entry-api-uo-lasttargety) · [Deutsch](DE-UO-Commands-18#entry-api-uo-lasttargety) · [Français](FR-UO-Commands-18#entry-api-uo-lasttargety) · [Italiano](IT-UO-Commands-18#entry-api-uo-lasttargety) · [Español](ES-UO-Commands-18#entry-api-uo-lasttargety) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-lasttargety) · [日本語](JA-UO-Commands-19#entry-api-uo-lasttargety) · [한국어](KO-UO-Commands-18#entry-api-uo-lasttargety)

<a name="entry-api-uo-lasttargety-uolasttargety"></a>
## UO.LastTargetY

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-lasttargety-signatures-c"></a>
### Signatures C

```csharp
int UO.LastTargetY();
```

Lit la coordonnée Y enregistrée lorsque la dernière cible a été sélectionnée.

<a name="entry-api-uo-lasttargety-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="entry-api-uo-lasttargety-valeur-de-retour"></a>
### Valeur de retour

int est la coordonnée enregistrée de Y, pas un pixel de l'écran. Avant/après Effacer ou pour un objet inconnu - 0 ; la coordonnée réelle 0 est également acceptable. Ce n'est pas bool. Pour le sol/statique, cela fonctionne également avec LastTarget()=0.

<a name="entry-api-uo-lasttargety-comportement"></a>
### Comportement

- Aucun paramètre. N'allume pas le viseur, ne sélectionne pas de nouvelle cible, n'attaque pas et n'envoie pas de paquets. LastTarget est différent de LastAttack et LastStatus. Le choix normal self ne remplace pas la dernière cible ; un ClientMarkChar explicite peut le changer.
- À SetEntity l'Entity.X/Y connue est préservée ; pour un élément dans un conteneur, il peut s'agir des coordonnées du contenu. SetLand/SetStatic sauvegarde le monde X/Y du point sélectionné. Le mouvement/suppression ultérieur de l'objet ne modifie pas les coordonnées enregistrées. Pour la position actuelle, utilisez GetX/GetY(serial).
- Clear and World.Clear enregistrement clair, y compris lorsque les scripts sont enregistrés. Les serial inconnus dans un cadre explicite n'héritent pas des X/Y précédents : ils deviennent 0. Cela ne garantit pas que la cible existe sur le serveur.
- La lecture de serial et X/Y par des commandes distinctes n'est pas atomique. Pour l'objet cible LastTile stocke le réseau X/Y=65535 ; il ne s'agit pas d'une position d'objet enregistrée. Pour la terre/statique LastTile(1)/(2), lisez X/Y sélectionné. lasttarget sans parenthèses est une valeur active intégrée à moins qu'elle ne soit remplacée par une variable.
- World.Clear appelle ClearWorldState : réinitialise le rappel actif, la cible enregistrée et le paquet de relecture. Une réinitialisation normale enregistre l'historique. Le TargetLast interne envoie le paquet stocké uniquement à la cible du serveur actif ; sans historique ou pour un rappel local, il n'envoie rien et enregistre la cible. Un rappel client actif reçoit null une fois en guise d'annulation : ClientTargetResponsePresent devient 1 lorsque la réponse est vide. Une sélection terminée n'est plus notifiée.

<a name="entry-api-uo-lasttargety-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-lasttargety-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.LastTargetY();
UO.Print("LastTargetY: " + Convert.ToString(result));
```

<a name="entry-api-uo-lasttargety-1-lire-la-valeur-stockée---script-direct"></a>
#### 1. Lire la valeur stockée - script direct

**Paramètres et déroulement de l’exécution :**

- la valeur est le seul résultat de la commande ; HEX affiche ID, Convert.ToString est la coordonnée. L'appel ne sélectionne rien.

```csharp
var value = UO.LastTargetY();
UO.Print("Saved value: " + Convert.ToString(value));
```

<a name="entry-api-uo-lasttargety-2-comparez-la-position-enregistrée-et-actuelle---fonction-de-script"></a>
#### 2. Comparez la position enregistrée et actuelle - fonction de script

**Paramètres et déroulement de l’exécution :**

- id - enregistré serial. Exists vérifie la présence d'un objet avant GetX/GetY. Les coordonnées enregistrées et celles actuelles peuvent différer. Avec serial=0 l'exemple imprime le point sélectionné, mais 0 lui-même ne prouve pas que le point a été sélectionné.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.LastTarget();
    var x = UO.LastTargetX();
    var y = UO.LastTargetY();
    UO.Print("Saved XY: " + Convert.ToString(x) + "," + Convert.ToString(y));
    if (Truth(id != 0) && Truth(UO.Exists(id)))
    {
        UO.Print("Live XY: " + Convert.ToString(UO.GetX(id)) + "," + Convert.ToString(UO.GetY(id)));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-lasttargety-3-assistant-complet-readtargetvalue---classe-de-script"></a>
#### 3. Assistant complet ReadTargetValue - Classe de script

**Paramètres et déroulement de l’exécution :**

- minimum/maximum spécifie la plage acceptable du résultat de l'assistant, pas les paramètres API. L'assistant est complètement défini ; -1 est son propre signe de sortie de portée. Pour ID, la vérification stocke tout serial non nul, y compris le bit le plus significatif, au lieu de la plage.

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
        var value = ReadTargetValue(0, 65535);
        UO.Print("Checked value: " + Convert.ToString(value));
        return null;
    }

    dynamic ReadTargetValue(dynamic minimum, dynamic maximum)
    {
        var value = UO.LastTargetY();
        if (Truth(value < minimum) || Truth(value > maximum))
        {
            return -1;
        }

        return value;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-lasttargety-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-lasttargety-uolasttargety--uolasttargety"></a>
#### `UO.LastTargetY()` — `UO.LastTargetY()`

**Paramètres:** Aucun paramètre.

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.LastTargetY`](FR-Runtime-Helpers-1#helper-15518b60f8a79430).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](FR-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(bridge.LastTarget)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](FR-Runtime-Helpers-6#helper-66c382322d6c1cea): `bridge.LastTarget`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int LastTargetY() => bridge is ITargetSnapshotBridge snapshot ? snapshot.LastTargetY : bridge.GetY(bridge.LastTarget);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-lasttile"></a>

[Українська](UO-Commands-21#entry-api-uo-lasttile) · [Русский](RU-UO-Commands-22#entry-api-uo-lasttile) · [English](EN-UO-Commands-17#entry-api-uo-lasttile) · [Deutsch](DE-UO-Commands-18#entry-api-uo-lasttile) · [Français](FR-UO-Commands-18#entry-api-uo-lasttile) · [Italiano](IT-UO-Commands-18#entry-api-uo-lasttile) · [Español](ES-UO-Commands-18#entry-api-uo-lasttile) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-lasttile) · [日本語](JA-UO-Commands-19#entry-api-uo-lasttile) · [한국어](KO-UO-Commands-18#entry-api-uo-lasttile)

<a name="entry-api-uo-lasttile-uolasttile"></a>
## UO.LastTile

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-lasttile-signatures-c"></a>
### Signatures C

```csharp
string UO.LastTile();
int UO.LastTile(object? index);
```

Lit la dernière cible de tuile enregistrée.

<a name="entry-api-uo-lasttile-paramètres"></a>
### Paramètres

- `index` - Facultatif int 0..3 : 0=graphic, 1=X, 2=Y, 3=Z. Hors de portée - 0. Sans index, la ligne de l'enregistrement entier est renvoyée.

<a name="entry-api-uo-lasttile-valeur-de-retour"></a>
### Valeur de retour

Sans arguments string "graphic X Y Z" avec champs décimaux ; avec index - int d'un champ. L'entrée manquante/courte est complétée par des zéros.

<a name="entry-api-uo-lasttile-comportement"></a>
### Comportement

- NormalizeLastTile complète les champs manquants à quatre. La ligne ne contient pas map/hue/serial. La valeur 0 peut signifier un vrai graphic/coordonnée ou aucun champ.
- La commande lit uniquement la cible de tuile enregistrée ; ne crée pas de cible et ne sélectionne pas de nouvelle cellule. WaitTargetTile("lasttile") utilise une vérification de présence d'enregistrement distincte.

<a name="entry-api-uo-lasttile-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-lasttile-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.LastTile();
UO.Print("LastTile: " + Convert.ToString(result));
```

<a name="entry-api-uo-lasttile-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Lit la dernière cible de tuile enregistrée.

```csharp
UO.Print(UO.LastTile());
```

<a name="entry-api-uo-lasttile-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- NormalizeLastTile complète les champs manquants à quatre. La ligne ne contient pas map/hue/serial. La valeur 0 peut signifier un vrai graphic/coordonnée ou aucun champ.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.LastTile(1));
    UO.Print(UO.LastTile(2));
    UO.Print(UO.LastTile(3));
    return null;
}
```

<a name="entry-api-uo-lasttile-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- La commande lit uniquement la cible de tuile enregistrée ; ne crée pas de cible et ne sélectionne pas de nouvelle cellule. WaitTargetTile("lasttile") utilise une vérification de présence d'enregistrement distincte.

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
        var graphic = UO.LastTile(0);
        var x = UO.LastTile(1);
        var y = UO.LastTile(2);
        var z = UO.LastTile(3);
        UO.Print(Convert.ToString(graphic) + " " + Convert.ToString(x) + " " + Convert.ToString(y) + " " + Convert.ToString(z));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-lasttile-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-lasttile-uolasttile--uolasttile"></a>
#### `UO.LastTile()` — `UO.LastTile()`

**Paramètres:** Aucun paramètre.

**Résultat:** `string` / `String`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.LastTile`](FR-Runtime-Helpers-E#helper-ef038c5ed03de882).
- [`InjectionScript.Runtime.InjectionApiUO.NormalizeLastTile`](FR-Runtime-Helpers-9#helper-9d362ea67928a55f): `NormalizeLastTile(bridge.LastTile())`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTile`](FR-Runtime-Helpers-6#helper-6b1024548571bd2e): `bridge.LastTile()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public string LastTile()

        {

            int[] tileInfo = NormalizeLastTile(bridge.LastTile());



            return $"{tileInfo[0]} {tileInfo[1]} {tileInfo[2]} {tileInfo[3]}";

        }
```

<a name="entry-api-uo-lasttile-uolasttileindex--uolasttileany"></a>
#### `UO.LastTile(index)` — `UO.LastTile(Any)`

**Paramètres:** `index` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.LastTile`](FR-Runtime-Helpers-A#helper-a1e741a1e7ef9294).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(index)`.
- [`InjectionScript.Runtime.InjectionApiUO.NormalizeLastTile`](FR-Runtime-Helpers-9#helper-9d362ea67928a55f): `NormalizeLastTile(bridge?.LastTile())`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int LastTile(InjectionValue index)

        {

            var i = NumberConversions.ToInt(index);

            if (i < 0 || i > 3)

                return 0;



            return NormalizeLastTile(bridge?.LastTile())[i];



        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-launch"></a>

[Українська](UO-Commands-22#entry-api-uo-launch) · [Русский](RU-UO-Commands-22#entry-api-uo-launch) · [English](EN-UO-Commands-17#entry-api-uo-launch) · [Deutsch](DE-UO-Commands-18#entry-api-uo-launch) · [Français](FR-UO-Commands-18#entry-api-uo-launch) · [Italiano](IT-UO-Commands-18#entry-api-uo-launch) · [Español](ES-UO-Commands-18#entry-api-uo-launch) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-launch) · [日本語](JA-UO-Commands-20#entry-api-uo-launch) · [한국어](KO-UO-Commands-18#entry-api-uo-launch)

<a name="entry-api-uo-launch-uolaunch"></a>
## UO.Launch

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-launch-signatures-c"></a>
### Signatures C

```csharp
int UO.Launch(object? file);
int UO.Launch(object? file, object? parameters);
int UO.Launch(object? file, object? parameters, object? workingDirectory);
int UO.Launch(object? file, object? parameters, object? workingDirectory, object? hidden);
```

<a name="entry-api-uo-launch-paramètres"></a>
### Paramètres

- `file` — Chemin/nom obligatoire du programme ou du document ; converti en texte, les espaces extérieurs sont supprimés. Une valeur vide donne 0 et un message d'erreur. Pour sélectionner le programme exact, utilisez le chemin complet ; Il n'est pas nécessaire d'ajouter des guillemets externes au fichier lui-même.
- `workingDirectory` — Dossier de travail facultatif du processus. S'il y a une omission ou une ligne vide, le dossier du script en cours est pris. Si le runtime ne dispose pas d'un tel dossier, Bridge utilise le dossier de travail actuel du client. Il ne s'agit pas toujours du dossier du jeu ou du dossier client EXE.
- `hidden` — Valeur booléenne facultative, par défaut false. true désactive l'ouverture via le shell du système d'exploitation et demande le lancement sans fenêtre de console ; vous avez besoin d'un fichier exécutable. false permet les associations de documents. Le programme GUI lui-même peut toujours afficher sa fenêtre.

<a name="entry-api-uo-launch-valeur-de-retour"></a>
### Valeur de retour

int : 1 (true) si Process.Start a renvoyé un objet processus ; sinon 0 (false). Dans C# vérifiez result == 1 ou result != 0; int ne peut pas être directement comparé à true. Il ne s'agit pas d'un PID, d'un code de sortie ou d'une confirmation de l'achèvement des travaux. Si une exception se produit, une erreur est générée et 0 est renvoyé. Lors de l'ouverture d'un document via un programme déjà en cours d'exécution, le système d'exploitation ne renvoie parfois pas de nouveau processus : 0 dans ce cas ne prouve pas que le document n'a pas été ouvert.

<a name="entry-api-uo-launch-comportement"></a>
### Comportement

- Seules les surcharges de un à quatre arguments sont autorisées, dans l'ordre spécifié. Pour spécifier masqué et conserver le dossier de travail par défaut, transmettez une chaîne vide comme troisième argument. Les conversions de fichier/paramètres/workingDirectory en texte ne vérifient pas l'existence du fichier à l'avance.
- Le dossier par défaut est déterminé par le script en cours d'exécution. Avec Hidden=true, le chemin relatif du programme est d'abord vérifié par rapport à workingDirectory. La recherche partielle du nom du système d'exploitation et les associations sont spécifiques au système ; le chemin complet élimine toute ambiguïté. Si le dossier ou le programme de travail n'est pas disponible, le démarrage peut échouer.
- Le processus externe s'exécute de manière indépendante. Launch n'attend pas qu'il se termine, ne lit pas stdout/stderr et ne le termine pas lorsque le script est arrêté. true pour caché est une demande de méthode de lancement, et non une garantie de l'invisibilité des fenêtres. L'objet Process est libéré après la demande ; le programme en cours lui-même continue de s'exécuter.

<a name="entry-api-uo-launch-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-launch-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.Launch("loot-report.txt");
UO.Print("Launch: " + Convert.ToString(result));
```

<a name="entry-api-uo-launch-1-ouvrir-un-rapport-dexploration-de-données-prêt-à-lemploi---script-direct"></a>
#### 1. Ouvrir un rapport d'exploration de données prêt à l'emploi - script direct

**Paramètres et déroulement de l’exécution :**

- Placez le loot-report.txt existant à côté du script. Le système d'exploitation l'ouvre avec l'application attribuée au .txt. Main renvoie le résultat de la requête Launch, pas le contenu du rapport ni la confirmation qu'il a été lu.

```csharp
var started = UO.Launch("loot-report.txt");
return started;
```

<a name="entry-api-uo-launch-2-passer-le-chemin-avec-des-espaces-à-léditeur---fonction-de-script"></a>
#### 2. Passer le chemin avec des espaces à l'éditeur - fonction de script

**Paramètres et déroulement de l’exécution :**

- Le dossier et le rapport doivent exister ; remplacez-les par les vôtres. Chr(34) entoure le chemin complet du rapport entre guillemets doubles à l'intérieur des arguments. notepad.exe doit être accessible au système. false active la fenêtre normale de l'éditeur.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var report = "C:\\UO Scripts\\loot report.txt";
    var arguments = Chr(34) + report + Chr(34);
    return UO.Launch("notepad.exe", arguments, "C:\\UO Scripts", false);
    return null;
}

string Chr(object? value) => ((char)Convert.ToInt32(value)).ToString();
```

<a name="entry-api-uo-launch-3-préparez-une-liste-de-journaux-locaux-sans-fenêtre-de-console---classe-de-script"></a>
#### 3. Préparez une liste de journaux locaux sans fenêtre de console - classe de script

**Paramètres et déroulement de l’exécution :**

- L'exemple Windows exécute le cmd.exe intégré. Dans le dossier de script, log-files.txt avec une liste de *.logs est créé ou écrasé. Un troisième argument vide enregistre le dossier de script, true masque la console. true depuis Main signifie uniquement lancement : le fichier n'est peut-être pas encore prêt, et l'absence de *.log ou d'erreur d'utilitaire ne change pas le résultat Launch déjà obtenu.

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
        var started = UO.Launch("cmd.exe", "/d /c dir /b *.log > log-files.txt", "", true);
        if (Truth(started == 0))
        {
            return false;
        }

        return true;
        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-launch-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-launch-uolaunchfile--uolaunchany"></a>
#### `UO.Launch(file)` — `UO.Launch(Any)`

**Paramètres:** `file` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Launch]`](FR-Runtime-Helpers-E#helper-e1a8f663e10dc80e).
- [`InjectionScript.Runtime.InjectionApiUO.CompactLaunch`](FR-Runtime-Helpers-5#helper-53221c21b967e319): `CompactLaunch(values)`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactLaunch(values))
```

<a name="entry-api-uo-launch-uolaunchfile-parameters--uolaunchanyany"></a>
#### `UO.Launch(file, parameters)` — `UO.Launch(Any,Any)`

**Paramètres:** `file` (Any), `parameters` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Launch]`](FR-Runtime-Helpers-E#helper-e1a8f663e10dc80e).
- [`InjectionScript.Runtime.InjectionApiUO.CompactLaunch`](FR-Runtime-Helpers-5#helper-53221c21b967e319): `CompactLaunch(values)`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactLaunch(values))
```

<a name="entry-api-uo-launch-uolaunchfile-parameters-workingdirectory--uolaunchanyanyany"></a>
#### `UO.Launch(file, parameters, workingDirectory)` — `UO.Launch(Any,Any,Any)`

**Paramètres:** `file` (Any), `parameters` (Any), `workingDirectory` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Launch]`](FR-Runtime-Helpers-E#helper-e1a8f663e10dc80e).
- [`InjectionScript.Runtime.InjectionApiUO.CompactLaunch`](FR-Runtime-Helpers-5#helper-53221c21b967e319): `CompactLaunch(values)`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactLaunch(values))
```

<a name="entry-api-uo-launch-uolaunchfile-parameters-workingdirectory-hidden--uolaunchanyanyanyany"></a>
#### `UO.Launch(file, parameters, workingDirectory, hidden)` — `UO.Launch(Any,Any,Any,Any)`

**Paramètres:** `file` (Any), `parameters` (Any), `workingDirectory` (Any), `hidden` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Launch]`](FR-Runtime-Helpers-E#helper-e1a8f663e10dc80e).
- [`InjectionScript.Runtime.InjectionApiUO.CompactLaunch`](FR-Runtime-Helpers-5#helper-53221c21b967e319): `CompactLaunch(values)`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactLaunch(values))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-life"></a>

[Українська](UO-Commands-22#entry-api-uo-life) · [Русский](RU-UO-Commands-22#entry-api-uo-life) · [English](EN-UO-Commands-17#entry-api-uo-life) · [Deutsch](DE-UO-Commands-18#entry-api-uo-life) · [Français](FR-UO-Commands-18#entry-api-uo-life) · [Italiano](IT-UO-Commands-18#entry-api-uo-life) · [Español](ES-UO-Commands-18#entry-api-uo-life) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-life) · [日本語](JA-UO-Commands-20#entry-api-uo-life) · [한국어](KO-UO-Commands-18#entry-api-uo-life)

<a name="entry-api-uo-life-uolife"></a>
## UO.Life

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-life-signatures-c"></a>
### Signatures C

```csharp
dynamic UO.Life();
```

Lit l’état de santé actuel à partir du modèle local.

<a name="entry-api-uo-life-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="entry-api-uo-life-valeur-de-retour"></a>
### Valeur de retour

int est la valeur du champ Hits, pas le pourcentage et non bool. 0 peut être une valeur réelle ou une indication de données manquantes. Le maximum zéro ne peut pas être utilisé comme diviseur. Pour le mobile de quelqu'un d'autre, les significations peuvent être inconnues. HP/HitsMax peut contenir une échelle relative du serveur au lieu de points exacts. HP=0 ne prouve pas la mort ; il y a Dead/IsDead pour ça.

<a name="entry-api-uo-life-comportement"></a>
### Comportement

- La commande n'ouvre pas le statut et ne demande pas de mise à jour du serveur. Le client lit uniquement les données déjà chargées. Ne change pas les caractéristiques et n'envoie pas de paquets.
- Le résultat est une lecture séparée. Le monde peut changer entre Exists et le prochain défi ; plusieurs requêtes ne forment pas un instantané atomique.
- Lors de la lecture d'un objet, World.Get rejette le ou IsDestroyed manquant et aboutit à 0. HP/HitsMax sont lus à partir de l'Entité, y compris les éléments avec ces champs ; Mana/Stamina - uniquement pour mobile. Sans argument, lisez self. La variante du même nom sans paramètres n'a pas forcément de variante avec ID : voir signatures.
- La lecture sans arguments renvoie également 0 pour un joueur manquant ou détruit. Cela s'applique aux directs Mana/Stamina et à leurs maxima, pas seulement aux formulaires via World.Get. Un personnage mort présent peut conserver des valeurs.

<a name="entry-api-uo-life-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-life-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.Life();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-life-1-imprimez-la-valeur-de-votre-personnage---script-direct"></a>
#### 1. Imprimez la valeur de votre personnage - script direct

**Paramètres et déroulement de l’exécution :**

- L'appel sans arguments se lit self. value stocke un nombre, Convert.ToString le convertit uniquement pour le message.

```csharp
var value = UO.Life();
UO.Print("Life: " + Convert.ToString(value));
```

<a name="entry-api-uo-life-2-appliquer-la-valeur-lors-du-contrôle-ou-du-calcul---fonction-de-script"></a>
#### 2. Appliquer la valeur lors du contrôle ou du calcul - fonction de script

**Paramètres et déroulement de l’exécution :**

- Le seuil ou le calcul appliqué pour ce champ est affiché. Les nombres dans la condition sont des exemples de paramètres et non des limites du serveur. Avant de diviser par le maximum, sa positivité est vérifiée.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.Life();
    var maximum = UO.GetMaxHP();
    if (Truth(maximum > 0) && Truth(value * 100 / maximum < 50))
    {
        UO.Print("Health below half of the known maximum");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-life-3-fonction-dassistance-complète-readvalue---classe-de-script"></a>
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
        return UO.Life();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-life-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-life-uolife--uolife"></a>
#### `UO.Life()` — `UO.Life()`

**Paramètres:** Aucun paramètre.

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-A#helper-a186b54dc25a72ca).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetHP`](FR-Runtime-Helpers-7#helper-7b13f416bc6d88d7): `bridge.GetHP(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](FR-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "life": return new InjectionValue(bridge.GetHP(bridge.Self));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-light"></a>

[Українська](UO-Commands-22#entry-api-uo-light) · [Русский](RU-UO-Commands-22#entry-api-uo-light) · [English](EN-UO-Commands-17#entry-api-uo-light) · [Deutsch](DE-UO-Commands-18#entry-api-uo-light) · [Français](FR-UO-Commands-18#entry-api-uo-light) · [Italiano](IT-UO-Commands-18#entry-api-uo-light) · [Español](ES-UO-Commands-18#entry-api-uo-light) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-light) · [日本語](JA-UO-Commands-20#entry-api-uo-light) · [한국어](KO-UO-Commands-18#entry-api-uo-light)

<a name="entry-api-uo-light-uolight"></a>
## UO.Light

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-light-signatures-c"></a>
### Signatures C

```csharp
void UO.Light();
void UO.Light(object? value);
```

Définit localement l’éclairage global du client.

<a name="entry-api-uo-light-paramètres"></a>
### Paramètres

- `value` — Entier facultatif : 0..30, limité à cette plage. La forme sans argument utilise 0 ; Il s'agit d'une écriture, pas d'une lecture.

<a name="entry-api-uo-light-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

<a name="entry-api-uo-light-comportement"></a>
### Comportement

- ExecuteLegacyManualAlias passe Arg(0), où l'argument manquant est 0. SetLight attribue à Light.Overall et Light.RealOverall la valeur limitée de byte.
- Ne modifie pas l'éclairage des autres joueurs et ne le demande pas au serveur. Le package de serveur d’éclairage suivant peut remplacer la valeur.

<a name="entry-api-uo-light-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-light-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.Light");
UO.Light();
```

<a name="entry-api-uo-light-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Définit localement l’éclairage global du client.

```csharp
UO.Light();
```

<a name="entry-api-uo-light-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- ExecuteLegacyManualAlias passe Arg(0), où l'argument manquant est 0. SetLight attribue à Light.Overall et Light.RealOverall la valeur limitée de byte.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Light(15);
    return null;
}
```

<a name="entry-api-uo-light-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Ne modifie pas l'éclairage des autres joueurs et ne le demande pas au serveur. Le package de serveur d’éclairage suivant peut remplacer la valeur.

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
        UO.Light(99);
        UO.Print("Light clamped to 30");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-light-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-light-uolight--uolight"></a>
#### `UO.Light()` — `UO.Light()`

**Paramètres:** Aucun paramètre.

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](FR-Runtime-Helpers-F#helper-f39840976ee8ced2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetLight`](FR-Runtime-Helpers-1#helper-152c5cffc72a9404): `bridge.SetLight(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](FR-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "light": bridge.SetLight(Arg(0)); break;
```

<a name="entry-api-uo-light-uolightvalue--uolightany"></a>
#### `UO.Light(value)` — `UO.Light(Any)`

**Paramètres:** `value` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](FR-Runtime-Helpers-F#helper-f39840976ee8ced2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetLight`](FR-Runtime-Helpers-1#helper-152c5cffc72a9404): `bridge.SetLight(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](FR-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "light": bridge.SetLight(Arg(0)); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-linecount"></a>

[Українська](UO-Commands-22#entry-api-uo-linecount) · [Русский](RU-UO-Commands-22#entry-api-uo-linecount) · [English](EN-UO-Commands-17#entry-api-uo-linecount) · [Deutsch](DE-UO-Commands-18#entry-api-uo-linecount) · [Français](FR-UO-Commands-18#entry-api-uo-linecount) · [Italiano](IT-UO-Commands-18#entry-api-uo-linecount) · [Español](ES-UO-Commands-18#entry-api-uo-linecount) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-linecount) · [日本語](JA-UO-Commands-20#entry-api-uo-linecount) · [한국어](KO-UO-Commands-19#entry-api-uo-linecount)

<a name="entry-api-uo-linecount-uolinecount"></a>
## UO.LineCount

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-linecount-signatures-c"></a>
### Signatures C

```csharp
dynamic UO.LineCount();
```

Lit le nombre de lignes correspondantes de la dernière recherche.

<a name="entry-api-uo-linecount-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="entry-api-uo-linecount-valeur-de-retour"></a>
### Valeur de retour

int est le nombre d'enregistrements correspondants dans la dernière zone cochée. 0 s'il n'y a pas de correspondance ; pour newestOnly=true pas plus de 1. Il ne s'agit pas du nombre de lignes dans l'ensemble du journal, ni du nombre d'occurrences d'une sous-chaîne dans un message, ni de la position du texte trouvé.

<a name="entry-api-uo-linecount-comportement"></a>
### Comportement

- La recherche prend en compte la limite, le temps, serial, hue et un seul argument SetJournalLine. Direct Journal/GetJournal ne recalcule pas le compteur. Le nettoyage le réinitialise. Le compteur appartient au pont du script courant.

<a name="entry-api-uo-linecount-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-linecount-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.LineCount();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-linecount-1-toutes-les-correspondances-sont-des-scripts-directs"></a>
#### 1. Toutes les correspondances sont des scripts directs

**Paramètres et déroulement de l’exécution :**

- Recherchez sans limite et inscrivez-vous. Les lignes sont comptées et non le nombre de minerais à l'intérieur de la ligne.
- résultat — position plus 1 ; allumettes - une quantité distincte.

```csharp
var result = UO.InJournal("ore", -1);
var matches = UO.LineCount();
UO.Print(Convert.ToString(matches));
```

<a name="entry-api-uo-linecount-2-les-correspondances-parmi-les-dix-dernières-lignes-sont-fonction-du-script"></a>
#### 2. Les correspondances parmi les dix dernières lignes sont fonction du script

**Paramètres et déroulement de l’exécution :**

- 10 — nombre maximum de lignes à vérifier ; le cas est pris en compte.
- Le décompte peut aller de 0 à 10, même s'il existe de nombreuses correspondances plus anciennes.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var result = UO.InJournal("ore", 10);
    UO.Print(Convert.ToString(UO.LineCount()));
    return null;
}
```

<a name="entry-api-uo-linecount-3-recherche-de-fin-anticipée--classe-de-script"></a>
#### 3. Recherche de fin anticipée – Classe de script

**Paramètres et déroulement de l’exécution :**

- serial/color=-1, time=0/0 — les filtres sont désactivés. true arrête la recherche à la première ligne correspondante.
- checkedMatches est égal à 0 ou 1 et n'indique pas le nombre total de correspondances dans l'ensemble du journal.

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
        var result = UO.InJournal("ore", -1, -1, 0, 0, true, false);
        var checkedMatches = UO.LineCount();
        UO.Print(Convert.ToString(checkedMatches));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-linecount-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-linecount-uolinecount--uolinecount"></a>
#### `UO.LineCount()` — `UO.LineCount()`

**Paramètres:** Aucun paramètre.

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-7#helper-72b8d5fc64d5e7f5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalMatchCount`](FR-Runtime-Helpers-6#helper-65c6654762b535b4): `bridge.JournalMatchCount()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "linecount": return new InjectionValue(bridge.JournalMatchCount());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-lineid"></a>

[Українська](UO-Commands-22#entry-api-uo-lineid) · [Русский](RU-UO-Commands-22#entry-api-uo-lineid) · [English](EN-UO-Commands-17#entry-api-uo-lineid) · [Deutsch](DE-UO-Commands-18#entry-api-uo-lineid) · [Français](FR-UO-Commands-18#entry-api-uo-lineid) · [Italiano](IT-UO-Commands-18#entry-api-uo-lineid) · [Español](ES-UO-Commands-18#entry-api-uo-lineid) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-lineid) · [日本語](JA-UO-Commands-20#entry-api-uo-lineid) · [한국어](KO-UO-Commands-19#entry-api-uo-lineid)

<a name="entry-api-uo-lineid-uolineid"></a>
## UO.LineID

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-lineid-signatures-c"></a>
### Signatures C

```csharp
dynamic UO.LineID();
```

Renvoie le chiffre serial de l'auteur de l'entrée de journal sélectionnée.

<a name="entry-api-uo-lineid-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="entry-api-uo-lineid-valeur-de-retour"></a>
### Valeur de retour

int - 32-bit serial de l'auteur. Pas le choix - 0. Le bit le plus significatif peut donner lieu à un nombre négatif en raison du signe int ; GetFoundedTextSerial préserve la représentation hexadécimale complète. Ce n'est pas graphic/type.

<a name="entry-api-uo-lineid-comportement"></a>
### Comportement

- Recherche et Journal/GetJournal/LastJournalMessage enregistrent le texte et les champs d'une seule entrée dans le script actuel. Les nouveaux messages ne remplacent pas ces champs. Si un enregistrement est expulsé d'un journal limité, les champs conservés restent, mais LineIndex/GetFoundedTextIndex renvoie -1. La recherche ou la lecture suivante sélectionne une autre entrée ; une recherche infructueuse, un index invalide et un effacement via ce script réinitialisent la sélection.
- Getter n'exécute pas de recherche et ne sélectionne pas la ligne la plus récente. Les valeurs nulles/vides peuvent être des données valides ; considérez le résultat de la recherche.

<a name="entry-api-uo-lineid-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-lineid-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.LineID();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-lineid-1-lire-le-champ-après-la-recherche---script-direct"></a>
#### 1. Lire le champ après la recherche - script direct

**Paramètres et déroulement de l’exécution :**

- notice — un exemple du texte recherché. Getter est appelé sans paramètres uniquement après une recherche réussie.
- int - 32-bit serial de l'auteur. Pas le choix - 0. Le bit le plus significatif peut donner lieu à un nombre négatif en raison du signe int ; GetFoundedTextSerial préserve la représentation hexadécimale complète. Ce n'est pas graphic/type.

```csharp
if (Truth(UO.InJournal("notice") > 0))
{
    var value = UO.LineID();
    UO.Print("Speaker serial: " + Convert.ToString(value));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-lineid-2-lire-le-champ-dune-ligne-spécifique---fonction-de-script"></a>
#### 2. Lire le champ d'une ligne spécifique - fonction de script

**Paramètres et déroulement de l’exécution :**

- Journal(0) sélectionne une nouvelle entrée. l'index et la valeur sont lus jusqu'à Print.
- La vérification d'index permet de faire la distinction entre l'absence d'enregistrement et un champ nul ou vide valide.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var text = UO.Journal(0);
    var index = UO.LineIndex();
    var value = UO.LineID();
    if (Truth(index >= 0))
    {
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-lineid-3-enregistrer-le-champ-avant-la-prochaine-recherche---classe-de-script"></a>
#### 3. Enregistrer le champ avant la prochaine recherche - Classe de script

**Paramètres et déroulement de l’exécution :**

- La première recherche sélectionne le succès, la seconde remplace ou réinitialise la sélection. enregistré contient déjà une copie du champ obligatoire.
- Le var enregistré ne change pas avec une nouvelle recherche, un effacement ou une réception de messages.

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
        if (Truth(UO.InJournal("success") > 0))
        {
            var saved = UO.LineID();
            var nextMatch = UO.InJournal("failed");
            UO.Print("Saved: " + Convert.ToString(saved));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-lineid-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-lineid-uolineid--uolineid"></a>
#### `UO.LineID()` — `UO.LineID()`

**Paramètres:** Aucun paramètre.

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-B#helper-bb547dc37a78e6a8).

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "lineid": return new InjectionValue(selectedJournalEntry?.Serial ?? 0);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


