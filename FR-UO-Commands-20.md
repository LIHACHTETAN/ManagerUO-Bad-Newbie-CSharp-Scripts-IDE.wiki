# Commandes UO 20

<a name="entry-api-uo-mobilecanberenamed"></a>

[Українська](UO-Commands-23#entry-api-uo-mobilecanberenamed) · [Русский](RU-UO-Commands-23#entry-api-uo-mobilecanberenamed) · [English](EN-UO-Commands-18#entry-api-uo-mobilecanberenamed) · [Deutsch](DE-UO-Commands-19#entry-api-uo-mobilecanberenamed) · [Français](FR-UO-Commands-20#entry-api-uo-mobilecanberenamed) · [Italiano](IT-UO-Commands-19#entry-api-uo-mobilecanberenamed) · [Español](ES-UO-Commands-19#entry-api-uo-mobilecanberenamed) · [繁體中文](ZH-TW-UO-Commands-17#entry-api-uo-mobilecanberenamed) · [日本語](JA-UO-Commands-21#entry-api-uo-mobilecanberenamed) · [한국어](KO-UO-Commands-20#entry-api-uo-mobilecanberenamed)

<a name="entry-api-uo-mobilecanberenamed-uomobilecanberenamed"></a>
## UO.MobileCanBeRenamed

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-mobilecanberenamed-signatures-c"></a>
### Signatures C

```csharp
int UO.MobileCanBeRenamed(object? mobID);
```

Vérifie le signe connu du client concernant la capacité de renommer le mobile.

<a name="entry-api-uo-mobilecanberenamed-paramètres"></a>
### Paramètres

- `mobID` — Obligatoire serial/ID d'un objet spécifique : int, chaîne hexadécimale ou alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse ou nom AddObject. Ce n'est pas graphic/type. Le nom non spécifié se résout en 0 ; la commande n'ouvre aucune nouvelle cible. L'argument est requis; pour vous-même, passez self.

<a name="entry-api-uo-mobilecanberenamed-valeur-de-retour"></a>
### Valeur de retour

int 1 — le mobile chargé a l'attribut IsRenamable. int 0 - l'attribut est manquant, l'objet n'est pas mobile, inconnu ou supprimé. Il s'agit de la dernière autorisation du serveur, par exemple pour un animal de compagnie. La commande ne renomme pas l'objet et ne garantit pas qu'une requête ultérieure sera acceptée par le serveur.

Le résultat de la commande est un indicateur numérique : 1 signifie une condition remplie, 0 signifie une condition non remplie. Après var result = command(...) vérifiez si (result != 0) ou if (result == 0). Enregistrez le résultat d'un appel : un appel répété peut effectuer à nouveau l'action ou lire l'état qui a déjà changé.

<a name="entry-api-uo-mobilecanberenamed-comportement"></a>
### Comportement

- Le modèle client local est lu ; Il n'y a aucune requête au serveur, pas d'attente ni de déplacement.
- Le résultat fait référence au moment de la lecture. Après UO.Wait ou une autre action, l'objet et ses drapeaux peuvent changer.
- Il s'agit de la dernière autorisation du serveur, par exemple pour un animal de compagnie. La commande ne renomme pas l'objet et ne garantit pas qu'une requête ultérieure sera acceptée par le serveur.

<a name="entry-api-uo-mobilecanberenamed-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-mobilecanberenamed-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.MobileCanBeRenamed("self");
UO.Print("MobileCanBeRenamed: " + Convert.ToString(result));
```

<a name="entry-api-uo-mobilecanberenamed-1-vérifiez-votre-propre-état---script-direct"></a>
#### 1. Vérifiez votre propre état - script direct

**Paramètres et déroulement de l’exécution :**

- L'argument self sélectionne explicitement son caractère. état - 1/0 uniquement.
- Il s'agit de la dernière autorisation du serveur, par exemple pour un animal de compagnie. La commande ne renomme pas l'objet et ne garantit pas qu'une requête ultérieure sera acceptée par le serveur.

```csharp
var state = UO.MobileCanBeRenamed("self");
if (Truth(state))
{
    UO.Print("Rename permission flag is present");
}
else
{
    UO.Print("Rename permission flag is absent");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-mobilecanberenamed-2-vérifier-le-mobile-sélectionné---fonction-de-script"></a>
#### 2. Vérifier le mobile sélectionné - fonction de script

**Paramètres et déroulement de l’exécution :**

- IsNpc exclut le sujet et l'objet inconnu. target stocke un seul serial plutôt qu'une référence en direct à un lasttarget changeant.
- Le résultat fait référence au champ IsRenamable. Les données ne sont mises à jour qu'une fois que le client a reçu l'état approprié.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.MobileCanBeRenamed(target);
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

<a name="entry-api-uo-mobilecanberenamed-3-comparez-létat-avant-et-après-la-pause---classe-de-script"></a>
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
            var before = UO.MobileCanBeRenamed(target);
            await Delay(500);
            if (Truth(UO.IsNPC(target)))
            {
                var after = UO.MobileCanBeRenamed(target);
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
<a name="entry-api-uo-mobilecanberenamed-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-mobilecanberenamed-uomobilecanberenamedmobid--uomobilecanberenamedany"></a>
#### `UO.MobileCanBeRenamed(mobID)` — `UO.MobileCanBeRenamed(Any)`

**Paramètres:** `mobID` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-4#helper-4af8e6f6754d7046).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CanChangeName`](FR-Runtime-Helpers-4#helper-44335a6fff696da5): `bridge.CanChangeName(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "mobilecanberenamed": return new InjectionValue(bridge.CanChangeName(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-morph"></a>

[Українська](UO-Commands-23#entry-api-uo-morph) · [Русский](RU-UO-Commands-23#entry-api-uo-morph) · [English](EN-UO-Commands-18#entry-api-uo-morph) · [Deutsch](DE-UO-Commands-19#entry-api-uo-morph) · [Français](FR-UO-Commands-20#entry-api-uo-morph) · [Italiano](IT-UO-Commands-19#entry-api-uo-morph) · [Español](ES-UO-Commands-19#entry-api-uo-morph) · [繁體中文](ZH-TW-UO-Commands-17#entry-api-uo-morph) · [日本語](JA-UO-Commands-21#entry-api-uo-morph) · [한국어](KO-UO-Commands-20#entry-api-uo-morph)

<a name="entry-api-uo-morph-uomorph"></a>
## UO.Morph

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-morph-signatures-c"></a>
### Signatures C

```csharp
void UO.Morph(object? @type);
```

Modifie localement le graphic du personnage actuel.

<a name="entry-api-uo-morph-paramètres"></a>
### Paramètres

- `type` - int body graphic ou la chaîne type résolue par ResolveType. 0 restaure graphic enregistré avec le premier Morph ; un nombre non nul est réduit à ushort.

<a name="entry-api-uo-morph-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

<a name="entry-api-uo-morph-comportement"></a>
### Comportement

- Bridge.Morph sans Player ne change rien. La première fois qu'il est appelé, il enregistre _originalGraphic, puis l'attribue à Player.Graphic. Mises à jour du runtime ticksAnim=Timer même si le lecteur est manquant.
- Il s'agit d'une apparition locale, pas d'une transformation de serveur ou d'un changement de race/compétences disponibles. Les valeurs en dehors de ushort ne sont pas vérifiées par cette fonction de pont et sont réduites à 16 bits.

<a name="entry-api-uo-morph-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-morph-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.Morph");
UO.Morph("0x0190");
```

<a name="entry-api-uo-morph-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Modifie localement le graphic du personnage actuel.

```csharp
UO.Morph("0x0190");
```

<a name="entry-api-uo-morph-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- Bridge.Morph sans Player ne change rien. La première fois qu'il est appelé, il enregistre _originalGraphic, puis l'attribue à Player.Graphic. Mises à jour du runtime ticksAnim=Timer même si le lecteur est manquant.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Morph(0);
    return null;
}
```

<a name="entry-api-uo-morph-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Il s'agit d'une apparition locale, pas d'une transformation de serveur ou d'un changement de race/compétences disponibles. Les valeurs en dehors de ushort ne sont pas vérifiées par cette fonction de pont et sont réduites à 16 bits.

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
        UO.Morph("0x0190");
        UO.Wait(500);
        UO.Morph(0);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-morph-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-morph-uomorphtype--uomorphinteger"></a>
#### `UO.Morph(type)` — `UO.Morph(Integer)`

**Paramètres:** `type` (Integer/String)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Morph`](FR-Runtime-Helpers-6#helper-602327d3972ac4dc).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Morph`](FR-Runtime-Helpers-1#helper-1cd0af3bc01b64c1): `bridge.Morph(type)`.
- [`InjectionScript.Runtime.InjectionApiUO.Timer`](FR-Runtime-Helpers-D#helper-da88028ce0608a94): `Timer()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void Morph(int type)

        {

            bridge.Morph(type);

            ticksAnim = Timer();

        }
```

<a name="entry-api-uo-morph-uomorphtype--uomorphstring"></a>
#### `UO.Morph(type)` — `UO.Morph(String)`

**Paramètres:** `type` (Integer/String)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Morph`](FR-Runtime-Helpers-5#helper-5a9beab88b0c9f6f).
- [`InjectionScript.Runtime.InjectionApiUO.Morph`](FR-Runtime-Helpers-6#helper-602327d3972ac4dc): `Morph(ResolveType(type))`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](FR-Runtime-Helpers-B#helper-b7d1434bbe1d3ee1): `ResolveType(type)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void Morph(string type) => Morph(ResolveType(type));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-moveboat"></a>

[Українська](UO-Commands-23#entry-api-uo-moveboat) · [Русский](RU-UO-Commands-23#entry-api-uo-moveboat) · [English](EN-UO-Commands-18#entry-api-uo-moveboat) · [Deutsch](DE-UO-Commands-19#entry-api-uo-moveboat) · [Français](FR-UO-Commands-20#entry-api-uo-moveboat) · [Italiano](IT-UO-Commands-19#entry-api-uo-moveboat) · [Español](ES-UO-Commands-19#entry-api-uo-moveboat) · [繁體中文](ZH-TW-UO-Commands-17#entry-api-uo-moveboat) · [日本語](JA-UO-Commands-21#entry-api-uo-moveboat) · [한국어](KO-UO-Commands-20#entry-api-uo-moveboat)

<a name="entry-api-uo-moveboat-uomoveboat"></a>
## UO.MoveBoat

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-moveboat-signatures-c"></a>
### Signatures C

```csharp
void UO.MoveBoat(object? direction, object? speed);
```

Demande la direction et la vitesse du bateau.

<a name="entry-api-uo-moveboat-paramètres"></a>
### Paramètres

- `direction` - int, les bits 3 faibles spécifient la direction 0..7 : N,NE,E,SE,S,SW,W,NW.
- `speed` - int, limité à 0..255 et réduit à byte ; 0—demande d'arrêt. Code de protocole, pas vitesse en cellules/seconde.

<a name="entry-api-uo-moveboat-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

<a name="entry-api-uo-moveboat-comportement"></a>
### Comportement

- Bridge.MoveBoat appelle BoatMovingManager.MoveRequest((Direction)(direction&7), clamp(speed,0,255)). Le bateau actuel et les droits de contrôle sont déterminés par le client/serveur.
- Ne déplace pas le personnage via Pathfinder, n'attend pas une étape et ne renvoie pas les coordonnées du bateau. Le serveur peut rejeter la demande.

<a name="entry-api-uo-moveboat-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-moveboat-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.MoveBoat");
UO.MoveBoat(0, 1);
```

<a name="entry-api-uo-moveboat-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Demande la direction et la vitesse du bateau.

```csharp
UO.MoveBoat(0, 1);
```

<a name="entry-api-uo-moveboat-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- Bridge.MoveBoat appelle BoatMovingManager.MoveRequest((Direction)(direction&7), clamp(speed,0,255)). Le bateau actuel et les droits de contrôle sont déterminés par le client/serveur.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.MoveBoat(2, 1);
    UO.Wait(500);
    UO.StopBoat();
    return null;
}
```

<a name="entry-api-uo-moveboat-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Ne déplace pas le personnage via Pathfinder, n'attend pas une étape et ne renvoie pas les coordonnées du bateau. Le serveur peut rejeter la demande.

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
        UO.MoveBoat(0, 0);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-moveboat-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-moveboat-uomoveboatdirection-speed--uomoveboatanyany"></a>
#### `UO.MoveBoat(direction, speed)` — `UO.MoveBoat(Any,Any)`

**Paramètres:** `direction` (Any), `speed` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-7#helper-7779ba0956bfcc20).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MoveBoat`](FR-Runtime-Helpers-3#helper-325b0fc7a7004202): `bridge.MoveBoat(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "moveboat": bridge.MoveBoat(Arg(0), Arg(1)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-moveitem"></a>

[Українська](UO-Commands-23#entry-api-uo-moveitem) · [Русский](RU-UO-Commands-23#entry-api-uo-moveitem) · [English](EN-UO-Commands-18#entry-api-uo-moveitem) · [Deutsch](DE-UO-Commands-19#entry-api-uo-moveitem) · [Français](FR-UO-Commands-20#entry-api-uo-moveitem) · [Italiano](IT-UO-Commands-19#entry-api-uo-moveitem) · [Español](ES-UO-Commands-19#entry-api-uo-moveitem) · [繁體中文](ZH-TW-UO-Commands-17#entry-api-uo-moveitem) · [日本語](JA-UO-Commands-21#entry-api-uo-moveitem) · [한국어](KO-UO-Commands-20#entry-api-uo-moveitem)

<a name="entry-api-uo-moveitem-uomoveitem"></a>
## UO.MoveItem

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-moveitem-signatures-c"></a>
### Signatures C

```csharp
int UO.MoveItem(object? id);
int UO.MoveItem(object? id, object? amount);
int UO.MoveItem(object? id, object? amount, object? targetContainer);
int UO.MoveItem(object? item, object? amount, object? container, object? x);
int UO.MoveItem(object? item, object? amount, object? container, object? x, object? y);
int UO.MoveItem(object? id, object? amount, object? targetContainer, object? x, object? y, object? z);
int UO.MoveItem(object? item, object? amount, object? container, object? x, object? y, object? z, object? timeout);
int UO.MoveItem(object? item, object? amount, object? container, object? x, object? y, object? z, object? timeout, object? waitConfirmation);
```

Transporte un objet/une pile spécifique par serial : capturé et déposé dans un conteneur ou sur le sol.

<a name="entry-api-uo-moveitem-paramètres"></a>
### Paramètres

- `id` — Série d'un élément/caractère spécifique : numéro, chaîne hexadécimale/décimale, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus ou nom enregistré AddObject. Ce n'est pas type. L'objet doit être chargé ; vérifiez Exists avant d'agir.
- `item` — Série d'un élément/caractère spécifique : numéro, chaîne hexadécimale/décimale, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus ou nom enregistré AddObject. Ce n'est pas type. L'objet doit être chargé ; vérifiez Exists avant d'agir.
- `amount` — Nombre d'unités dans une pile. 0 ou une valeur négative signifie la pile entière ; le positif est limité par la quantité disponible. Ce n'est PAS le nombre de stacks qui limite MassMove. La valeur par défaut est 0.
- `targetContainer` — Numéro de série du conteneur ou nom d'ensemble AddObject ; backpack/self/my choisissez un sac à dos, receiving/catchbag - SetCatchBag, et sans lui un sac à dos. lastcontainer/lastobject/lasttarget/lastcorpse/finditem/laststatus sont valides lorsqu'ils sont résolus dans le bon conteneur. ground ou 0 sélectionne explicitement le terrain ; -1—le même sélecteur de sac à dos. Un nom inconnu ou non spécifié provoque une erreur avant que l'élément ne soit capturé. Sans argument de destination, le sac à dos est utilisé.
- `container` — Numéro de série du conteneur ou nom d'ensemble AddObject ; backpack/self/my choisissez un sac à dos, receiving/catchbag - SetCatchBag, et sans lui un sac à dos. lastcontainer/lastobject/lasttarget/lastcorpse/finditem/laststatus sont valides lorsqu'ils sont résolus dans le bon conteneur. ground ou 0 sélectionne explicitement le terrain ; -1—le même sélecteur de sac à dos. Un nom inconnu ou non spécifié provoque une erreur avant que l'élément ne soit capturé. Sans argument de destination, le sac à dos est utilisé.
- `x` — Avec un conteneur — X dans le gump, par défaut 65535 (automatique). Au sol - monde X, caractère par défaut X.
- `y` — Y dans le gump ou le monde Y ; la valeur par défaut est 65535 pour le conteneur ou le caractère Y pour le terrain.
- `z` — Hauteur, par défaut 0 dans un conteneur ou Z d'un personnage au sol.
- `timeout` — Septième argument : attente maximale en ms, par défaut 1000 ; une valeur négative équivaut à 0. Utilisé uniquement avec le huitième waitConfirmation=true.
- `waitConfirmation` — Huitième argument : true/1 inclut l'attente d'un changement observé dans le monde ; false/0 (par défaut) renvoie le résultat de l'envoi d'une requête.

<a name="entry-api-uo-moveitem-valeur-de-retour"></a>
### Valeur de retour

int 1 : le client a accepté la demande de capture et de réinitialisation ; 0—La demande n'a pas pu être complétée. Lorsque waitConfirmation=true on nécessite en plus un changement observable du conteneur/coordonnées ou une diminution de la pile d'origine. Il ne s'agit pas du serial de la nouvelle pile ni du nombre d'éléments transférés. Le serveur peut refuser de fonctionner.

Le résultat de la commande est un indicateur numérique : 1 signifie une condition remplie, 0 signifie une condition non remplie. Après var result = command(...) vérifiez si (result != 0) ou if (result == 0). Enregistrez le résultat d'un appel : un appel répété peut effectuer à nouveau l'action ou lire l'état qui a déjà changé.

<a name="entry-api-uo-moveitem-comportement"></a>
### Comportement

- Toutes les longueurs d'argument de 1 à 8 sont prises en charge. Étant donné x, vous pouvez omettre y/z : les valeurs par défaut décrites sont utilisées pour eux.
- Le nom de destination connu est résolu avant la capture. Pour le sol, utilisez explicitement ground/0 ; une faute de frappe dans le nom ne doit pas jeter l'article par terre.
- L'objet peut être dans un coffre, un sac ou un sac à dos : ground fixe la destination au sol, quel que soit le contenant d'origine. Le premier argument spécifie le serial de l'objet lui-même, pas le coffre ou le type. L'équipe effectue elle-même le plaquage ; Il n'est pas nécessaire de saisir au préalable l'élément avec la souris.
- Lorsque DropCheckCoord est activé, le déversement au sol au-delà de deux cellules est rejeté. Le serveur vérifie en outre la disponibilité de l'espace. X/Y sont des cellules de carte, pas des pixels inutiles ; Z : hauteur de la surface sélectionnée, y compris le négatif. Pour un conteneur, X/Y signifie toujours l'emplacement à l'intérieur de sa gump.
- L'attente de confirmation utilise l'état du monde du client : pour une pile partielle - une diminution de quantité, pour un tout - un conteneur, pour le sol un autre X/Y/Z. À l’intérieur du conteneur, l’emplacement exact de la gomme n’est pas confirmé par cette attente ; la disparition/fusion des piles peut compliquer la vérification.
- Il ne s'agit pas d'une confirmation d'une transaction distincte ID. Si l'élément était déjà dans le même conteneur, la correspondance avec le conteneur ne prouve pas un nouveau déplacement dans le gump.

<a name="entry-api-uo-moveitem-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-moveitem-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.MoveItem("lasttarget");
UO.Print("MoveItem: " + Convert.ToString(result));
```

<a name="entry-api-uo-moveitem-1-larticle-entier-dans-le-sac-à-dos-est-un-script-direct"></a>
#### 1. L'article entier dans le sac à dos est un script direct

**Paramètres et déroulement de l’exécution :**

- butin - nom AddObject ; le montant est manquant et égal à 0, la destination est le sac à dos.
- Un élément/une pile est transféré, pas tous les éléments d'un type donné.

```csharp
var ok = UO.MoveItem("loot");
UO.Print("Move request: " + Convert.ToString(ok));
```

<a name="entry-api-uo-moveitem-2-une-partie-de-la-pile-vers-un-emplacement-spécifique-du-coffre---fonction-de-script"></a>
#### 2. Une partie de la pile vers un emplacement spécifique du coffre - fonction de script

**Paramètres et déroulement de l’exécution :**

- montant=10 unités d'une pile, coffre est le nom du conteneur, x/y=60/70 à l'intérieur du gump, z=0.
- La quantité n'a pas la valeur « dix piles » adoptée par MassMove.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var ok = UO.MoveItem("loot", 10, "chest", 60, 70, 0);
    return null;
}
```

<a name="entry-api-uo-moveitem-3-le-terrain-sous-le-personnage-est-une-classe-de-scénario"></a>
#### 3. Le terrain sous le personnage est une classe de scénario

**Paramètres et déroulement de l’exécution :**

- ground sélectionne explicitement le terrain ; les X/Y/Z manquants sont extraits du personnage.
- Pour un autre point, passez ses coordonnées mondiales, en tenant compte de la portée et de DropCheckCoord.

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
        var ok = UO.MoveItem("loot", 0, "ground");
        return null;
    }
}
```

<a name="entry-api-uo-moveitem-4-de-la-poitrine-au-sol-à-côté-du-personnage---script-direct"></a>
#### 4. De la poitrine au sol à côté du personnage - script direct

**Paramètres et déroulement de l’exécution :**

- ground_item - enregistré serial de l'élément sélectionné dans un coffre ouvert. Le coffre d'origine n'est pas transmis en tant que paramètre distinct. montant=0 prend la totalité de la pile ; par exemple, 10 prendra jusqu'à dix unités de cette pile.
- ground sélectionne explicitement le sol. x/y - coordonnées absolues de la cellule à une cellule de X à partir du caractère ; z est tiré du caractère et convient si la surface adjacente est à la même hauteur. Sur un escalier, une table ou un autre sol, définissez le Z réel de la surface souhaitée.
- sent=1 signifie l'envoi d'une requête par le client ; sans le huitième paramètre, la confirmation du serveur n'est pas attendue. La valeur 0 signifie que la demande a échoué. Il s'agit du flag numérique int 1/0 : chèque envoyé != 0 ou envoyé == 0 ; la comparaison avec bool n'est pas valide.
- Pour se remettre directement à vos pieds, UO.MoveItem('ground_item', 0, 'ground') suffit : les trois coordonnées seront extraites du personnage. Pour le placer à l'intérieur d'un coffre, au lieu de ground, précisez serial/le nom du coffre et les coordonnées de son gump.

```csharp
UO.AddObject("ground_item");
var x = UO.GetX() + 1;
var y = UO.GetY();
var z = UO.GetZ();
var sent = UO.MoveItem("ground_item", 0, "ground", x, y, z);
if (Truth(sent == 1))
{
    UO.Print("Ground move request sent");
}
else
{
    UO.Print("Ground move request was not sent");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-moveitem-5-demander-une-confirmation-observable---fonction-de-script"></a>
#### 5. Demander une confirmation observable - Fonction de script

**Paramètres et déroulement de l’exécution :**

- timeout=1500 ms est utilisé car waitConfirmation=true. x/y=-1 — placement automatique.
- 0 peut indiquer un délai d'attente pour une demande déjà envoyée. Ne répétez pas le transfert aveuglément ; Veuillez d'abord vérifier l'état actuel de l'article.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var ok = UO.MoveItem("loot", 0, "backpack", -1, -1, 0, 1500, true);
    if (Truth(ok == 0))
    {
        UO.Print("Move was rejected or not confirmed");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-moveitem-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-moveitem-uomoveitemid--uomoveitemany"></a>
#### `UO.MoveItem(id)` — `UO.MoveItem(Any)`

**Paramètres:** `id` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.MoveItem`](FR-Runtime-Helpers-8#helper-868ad4e4b2e9184f).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveItem`](FR-Runtime-Helpers-5#helper-5dc3c3d9f535fb63): `CompactMoveItem(new[] { id })`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int MoveItem(InjectionValue id)

            => CompactMoveItem(new[] { id });
```

<a name="entry-api-uo-moveitem-uomoveitemid-amount--uomoveitemanyany"></a>
#### `UO.MoveItem(id, amount)` — `UO.MoveItem(Any,Any)`

**Paramètres:** `id` (Any), `amount` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.MoveItem`](FR-Runtime-Helpers-4#helper-401eee3cd0f92b94).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveItem`](FR-Runtime-Helpers-5#helper-5dc3c3d9f535fb63): `CompactMoveItem(new[] { id, amount })`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int MoveItem(InjectionValue id, InjectionValue amount)

            => CompactMoveItem(new[] { id, amount });
```

<a name="entry-api-uo-moveitem-uomoveitemid-amount-targetcontainer--uomoveitemanyanyany"></a>
#### `UO.MoveItem(id, amount, targetContainer)` — `UO.MoveItem(Any,Any,Any)`

**Paramètres:** `id` (Any), `amount` (Any), `targetContainer` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.MoveItem`](FR-Runtime-Helpers-8#helper-8a3ec2864d6ecb61).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveItem`](FR-Runtime-Helpers-5#helper-5dc3c3d9f535fb63): `CompactMoveItem(new[] { id, amount, targetContainer })`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int MoveItem(InjectionValue id, InjectionValue amount, InjectionValue targetContainer)

            => CompactMoveItem(new[] { id, amount, targetContainer });
```

<a name="entry-api-uo-moveitem-uomoveitemitem-amount-container-x--uomoveitemanyanyanyany"></a>
#### `UO.MoveItem(item, amount, container, x)` — `UO.MoveItem(Any,Any,Any,Any)`

**Paramètres:** `item` (Any), `amount` (Any), `container` (Any), `x` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [MoveItem]`](FR-Runtime-Helpers-B#helper-bb8ce0ee4e4aaca7).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveItem`](FR-Runtime-Helpers-5#helper-5dc3c3d9f535fb63): `CompactMoveItem(values)`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactMoveItem(values))
```

<a name="entry-api-uo-moveitem-uomoveitemitem-amount-container-x-y--uomoveitemanyanyanyanyany"></a>
#### `UO.MoveItem(item, amount, container, x, y)` — `UO.MoveItem(Any,Any,Any,Any,Any)`

**Paramètres:** `item` (Any), `amount` (Any), `container` (Any), `x` (Any), `y` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [MoveItem]`](FR-Runtime-Helpers-B#helper-bb8ce0ee4e4aaca7).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveItem`](FR-Runtime-Helpers-5#helper-5dc3c3d9f535fb63): `CompactMoveItem(values)`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactMoveItem(values))
```

<a name="entry-api-uo-moveitem-uomoveitemid-amount-targetcontainer-x-y-z--uomoveitemanyanyanyanyanyany"></a>
#### `UO.MoveItem(id, amount, targetContainer, x, y, z)` — `UO.MoveItem(Any,Any,Any,Any,Any,Any)`

**Paramètres:** `id` (Any), `amount` (Any), `targetContainer` (Any), `x` (Any), `y` (Any), `z` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.MoveItem`](FR-Runtime-Helpers-C#helper-c6ff602978ef5c0f).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveItem`](FR-Runtime-Helpers-5#helper-5dc3c3d9f535fb63): `CompactMoveItem(new[] { id, amount, targetContainer, x, y, z })`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int MoveItem(InjectionValue id, InjectionValue amount, InjectionValue targetContainer, InjectionValue x, InjectionValue y, InjectionValue z)

            => CompactMoveItem(new[] { id, amount, targetContainer, x, y, z });
```

<a name="entry-api-uo-moveitem-uomoveitemitem-amount-container-x-y-z-timeout--uomoveitemanyanyanyanyanyanyany"></a>
#### `UO.MoveItem(item, amount, container, x, y, z, timeout)` — `UO.MoveItem(Any,Any,Any,Any,Any,Any,Any)`

**Paramètres:** `item` (Any), `amount` (Any), `container` (Any), `x` (Any), `y` (Any), `z` (Any), `timeout` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [MoveItem]`](FR-Runtime-Helpers-B#helper-bb8ce0ee4e4aaca7).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveItem`](FR-Runtime-Helpers-5#helper-5dc3c3d9f535fb63): `CompactMoveItem(values)`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactMoveItem(values))
```

<a name="entry-api-uo-moveitem-uomoveitemitem-amount-container-x-y-z-timeout-waitconfirmation--uomoveitemanyanyanyanyanyanyanyany"></a>
#### `UO.MoveItem(item, amount, container, x, y, z, timeout, waitConfirmation)` — `UO.MoveItem(Any,Any,Any,Any,Any,Any,Any,Any)`

**Paramètres:** `item` (Any), `amount` (Any), `container` (Any), `x` (Any), `y` (Any), `z` (Any), `timeout` (Any), `waitConfirmation` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [MoveItem]`](FR-Runtime-Helpers-B#helper-bb8ce0ee4e4aaca7).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveItem`](FR-Runtime-Helpers-5#helper-5dc3c3d9f535fb63): `CompactMoveItem(values)`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactMoveItem(values))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-moveitems"></a>

[Українська](UO-Commands-23#entry-api-uo-moveitems) · [Русский](RU-UO-Commands-23#entry-api-uo-moveitems) · [English](EN-UO-Commands-18#entry-api-uo-moveitems) · [Deutsch](DE-UO-Commands-19#entry-api-uo-moveitems) · [Français](FR-UO-Commands-20#entry-api-uo-moveitems) · [Italiano](IT-UO-Commands-19#entry-api-uo-moveitems) · [Español](ES-UO-Commands-19#entry-api-uo-moveitems) · [繁體中文](ZH-TW-UO-Commands-17#entry-api-uo-moveitems) · [日本語](JA-UO-Commands-21#entry-api-uo-moveitems) · [한국어](KO-UO-Commands-20#entry-api-uo-moveitems)

<a name="entry-api-uo-moveitems-uomoveitems"></a>
## UO.MoveItems

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-moveitems-signatures-c"></a>
### Signatures C

```csharp
dynamic UO.MoveItems(object? container, object? itemsType, object? itemsColor, object? moveIntoID, object? x, object? y, object? z, object? delayMS);
```

Transfère tous les éléments appropriés directement d’un conteneur à un autre ou au sol. Les éléments sont sélectionnés par graphic et hue ; chaque pile est transférée entièrement. Il s'agit de transporter des objets, pas de marcher avec un personnage ou d'activer interactivement MassMove.

<a name="entry-api-uo-moveitems-paramètres"></a>
### Paramètres

- `container` — Numéro de série du conteneur source, tel que backpack, "backpack", nom AddObject ou hex-ID. Le contenu doit déjà être téléchargé. 0 n'est pas une source valide ; ground ne sélectionne pas les éléments autour du personnage. Pour un sac à dos, utilisez backpack plutôt que self.
- `itemsType` - Élément graphique, par exemple 0x0EED - or. Pas les choses ID ni le corps mobile. Nombre négatif ou 0xFFFF - tous types. Le masque de tableau/type n’est pas accepté.
- `itemsColor` — Teinte les choses. -1 (ou autre nombre négatif) et 0xFFFF - n'importe lequel ; 0 - uniquement hue 0. Pas de serial et pas de notoriété.
- `moveIntoID` — Série du conteneur de destination ou de l'alias de l'objet. Pour votre sac à dos - backpack. Pour les terrains - le numéro 0 (également ground/"ground"/UO.Ground()). La source et la destination doivent être différentes. -1 n'est pas l'abréviation de backpack dans cette commande. Self - serial mobile plutôt que de remplacer automatiquement son sac à dos.
- `x` — Pour un conteneur non nul, la position À L'INTÉRIEUR de sa gomme ; -1,-1 laisse le placement au serveur. Au sol - coordonnées mondiales 0..65535, les deux sont obligatoires et non négatives. Pas les pixels de l'écran du monde du jeu ni le point final du parcours.
- `y` — Pour un conteneur non nul, la position À L'INTÉRIEUR de sa gomme ; -1,-1 laisse le placement au serveur. Au sol - coordonnées mondiales 0..65535, les deux sont obligatoires et non négatives. Pas les pixels de l'écran du monde du jeu ni le point final du parcours.
- `z` — Hauteur du monde posé au sol ; utiliser l'altitude réelle du site (plage de protocole -128..127). Dans l'exemple du conteneur, indiquez 0. Il ne s’agit pas d’un index de couche d’équipement.
- `delayMS` — Délai entre les requêtes acceptées en millisecondes. En réalité, max(GrabDelay, max(0, DelayMS)); il y a aussi une attente après le dernier transfert envoyé. 350 ne signifie pas les articles 350 et ne garantit pas la confirmation dans 350 ms.

<a name="entry-api-uo-moveitems-valeur-de-retour"></a>
### Valeur de retour

Inscription object ? renvoie en fait int 1/true si au moins une demande de transfert est acceptée, sinon 0/false. Il ne s’agit pas d’un nombre d’éléments ni d’une garantie que TOUS les matchs seront reportés. Vérifiez le contenu une fois que le serveur a répondu. Une annulation d'urgence annule la procédure et n'exige pas le retour du false.

<a name="entry-api-uo-moveitems-comportement"></a>
### Comportement

- Les huit arguments sont requis. Une liste des enfants directs du conteneur d'origine est créée une seule fois ; Il n’y a pas de parcours récursif. Une fois qu'un sac est inclus dans la liste, il est déplacé comme un seul article avec son contenu, plutôt que d'être déballé.
- Prend la totalité de la pile actuelle de chaque match. La limite du nombre d'éléments ou d'unités n'est pas définie par cette commande ; pour de tels scénarios, voir [UO.MassMove](FR-UO-Commands-19#entry-api-uo-massmove). Ignore n'est pas utilisé comme filtre supplémentaire pour cet échantillon.
- Avant chaque action, il revérifie que l'élément est toujours dans son contenant d'origine. L'interdiction d'imbriquer un conteneur dans lui-même/descendant et l'indisponibilité de l'article peuvent entraîner un saut. Une file d'attente n'est pas une transaction : les actions déjà soumises ne sont pas annulées.
- Si source=0, source/destination ou masse identique avec X/Y négatif, renvoie 0 et signale une erreur. Le serveur détermine la résolution, la portée, la capacité et le résultat final. N'effectuez pas d'autres opérations avec des objets soulevés en même temps.

<a name="entry-api-uo-moveitems-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-moveitems-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.MoveItems("lasttarget", 0x0EED, -1, "backpack", -1, -1, 0, 350);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-moveitems-1-récupérez-lor-dun-coffre-sélectionné-dans-un-sac-à-dos---script-direct"></a>
#### 1. Récupérez l'or d'un coffre sélectionné dans un sac à dos - script direct

**Paramètres et déroulement de l’exécution :**

- 0x0EED - type or ; -1 à ItemsColor - n'importe quel hue. -1,-1 après backpack est la position automatique dans la gump, pas dans le sol. 350 ms - le délai minimum souhaité, en tenant compte de GrabDelay. Toutes les piles d'or droites sont prises entières.

```csharp
var source = Asc(UO.GetSerial("lasttarget"), 0);
if (Truth(source == 0) || Truth(source == UO.Backpack()) || !(Truth(UO.Exists(source))))
{
    return null;
}
var sent = UO.MoveItems(source, 0x0EED, -1, "backpack", -1, -1, 0, 350);
if (Truth(Truth(sent) == false))
{
    UO.Print("No gold transfer request was accepted");
}

int Asc(object? value, int fallback = 0) { string text = Convert.ToString(value) ?? ""; if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase)) return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback; return int.TryParse(text, out int number) ? number : fallback; }
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-moveitems-2-placer-des-bandages-à-lemplacement-spécifié-de-la-gencive-thoracique---fonction-script"></a>
#### 2. Placer des bandages à l'emplacement spécifié de la gencive thoracique - fonction script

**Paramètres et déroulement de l’exécution :**

- 0x0E21 - des bandages, pas le corps humain. backpack est la source, la destination est serial du coffre. Tous les matchs sont dirigés vers un point 30,40 ; le serveur peut fusionner les piles ou ajuster la position.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var destination = Asc(UO.GetSerial("lasttarget"), 0);
    if (Truth(destination == 0) || Truth(destination == UO.Backpack()) || !(Truth(UO.Exists(destination))))
    {
        return null;
    }

    var sent = UO.MoveItems("backpack", 0x0E21, -1, destination, 30, 40, 0, 350);
    if (Truth(sent != 0))
    {
        UO.Print("Transfer requested; verify the destination contents");
    }

    return null;
}

int Asc(object? value, int fallback = 0)
{
    string text = Convert.ToString(value) ?? "";
    if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
        return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
    return int.TryParse(text, out int number) ? number : fallback;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-moveitems-3-placer-toutes-les-piles-droites-du-type-sélectionné-côte-à-côte-sur-le-sol---classe-de-scénario"></a>
#### 3. Placer toutes les piles droites du type sélectionné côte à côte sur le sol - classe de scénario

**Paramètres et déroulement de l’exécution :**

- itemType spécifie le type, pas la quantité ; toutes ses piles droites sont transportées dans un sac à dos. X+1/Y/Z est un exemple de point adjacent à la même hauteur : pour une pente/un mur, sélectionnez la bonne coordonnée. L'affectation 0 est requise pour le mode monde. true indique uniquement une demande acceptée, pas un sac à dos libéré.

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
        if (!(Truth(DropTypeBesideMe(0x0EED))))
        {
            UO.Print("No ground drop request was accepted");
        }

        return null;
    }

    dynamic DropTypeBesideMe(dynamic itemType)
    {
        if (!(Truth(UO.Connected())) || Truth(UO.Dead()))
        {
            return false;
        }

        var x = UO.GetX() + 1;
        var y = UO.GetY();
        var z = UO.GetZ();
        return UO.MoveItems("backpack", itemType, -1, 0, x, y, z, 350);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-moveitems-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-moveitems-uomoveitemscontainer-itemstype-itemscolor-moveintoid-x-y-z-delayms--uomoveitemsanyanyanyanyanyanyanyany"></a>
#### `UO.MoveItems(container, itemsType, itemsColor, moveIntoID, x, y, z, delayMS)` — `UO.MoveItems(Any,Any,Any,Any,Any,Any,Any,Any)`

**Paramètres:** `container` (Any), `itemsType` (Any), `itemsColor` (Any), `moveIntoID` (Any), `x` (Any), `y` (Any), `z` (Any), `delayMS` (Any)

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-4#helper-4bd96a4eb4b62879).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MoveItems`](FR-Runtime-Helpers-7#helper-7261a5608a571268): `bridge.MoveItems(Arg(0), ResolveType(arguments[1]), Arg(2), Arg(3), Arg(4), Arg(5), Arg(6), Arg(7))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](FR-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[1])`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "moveitems": return new InjectionValue(bridge.MoveItems(Arg(0), ResolveType(arguments[1]), Arg(2), Arg(3), Arg(4), Arg(5), Arg(6), Arg(7)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-moveoff"></a>

<a name="entry-api-uo-moveoff-uomoveoff"></a>
## UO.MoveOff

[Українська](UO-Topic-movement#uo-moveoff) · [Русский](RU-UO-Topic-movement#uo-moveoff) · [English](EN-UO-Topic-movement#uo-moveoff) · [Deutsch](DE-UO-Topic-movement#uo-moveoff) · [Français](FR-UO-Topic-movement#uo-moveoff) · [Italiano](IT-UO-Topic-movement#uo-moveoff) · [Español](ES-UO-Topic-movement#uo-moveoff) · [繁體中文](ZH-TW-UO-Topic-movement#uo-moveoff) · [日本語](JA-UO-Topic-movement#uo-moveoff) · [한국어](KO-UO-Topic-movement#uo-moveoff)

<a name="entry-api-uo-moveoff-uo-moveoff-signatures-c"></a>
<a name="entry-api-uo-moveoff-signatures-c"></a>
### Signatures C

```csharp
void UO.MoveOff();
```


<a name="entry-api-uo-moveoff-uo-moveoff-paramètres"></a>
<a name="entry-api-uo-moveoff-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="entry-api-uo-moveoff-uo-moveoff-valeur-de-retour"></a>
<a name="entry-api-uo-moveoff-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur de retour. Appelez sur une ligne séparée ; ce n'est pas true/false ou le nombre d'étapes.

<a name="entry-api-uo-moveoff-uo-moveoff-comportement"></a>
<a name="entry-api-uo-moveoff-comportement"></a>
### Comportement

- Modifie l'indicateur MoveEnabled dans l'état d'exécution. Il ne s'agit pas d'un verrouillage de caractères universel : MoveXYZ, Step et la souris ne sont pas contrôlés par ce flag.
- MoveOff n'arrête pas un Pathfinder déjà en cours d'exécution ; cela nécessite MoverStop.
- Ce paramètre appartient à l’exécution actuelle du script. Un nouveau lancement copie une fois les valeurs indépendantes du moteur/chat, jamais le Profile graphique. Le setter d’un script ne modifie ni l’interface ni les autres scripts en cours. Les objets nommés, types, ensembles d’équipement, listes Ignore et valeurs globales gardent volontairement leur portée partagée documentée. Une commande isolée du chat modifie le contexte durable du moteur. Les commandes suivantes lisent cette valeur et les nouveaux lancements la copient ; les scripts déjà actifs conservent leurs valeurs. L’automatisation du chat possède son propre contrôleur, actif après le retour de la commande. L’automatisation graphique a des paramètres distincts.

<a name="entry-api-uo-moveoff-uo-moveoff-scripts-c-autonomes"></a>
<a name="entry-api-uo-moveoff-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-moveoff-uo-moveoff-exemple-simple"></a>
<a name="entry-api-uo-moveoff-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.MoveOff");
UO.MoveOff();
```

<a name="entry-api-uo-moveoff-uo-moveoff-1-modifier-la-résolution-des-étapes-clés---script-direct"></a>
<a name="entry-api-uo-moveoff-1-modifier-la-résolution-des-étapes-clés---script-direct"></a>
#### 1. Modifier la résolution des étapes clés - Script direct

**Paramètres et déroulement de l’exécution :**

- Il n'y a pas d'arguments.

```csharp
UO.MoveOff();
```

<a name="entry-api-uo-moveoff-uo-moveoff-3-désactivez-les-étapes-et-supprimez-litinéraire-automatique-séparément---classe-de-script"></a>
<a name="entry-api-uo-moveoff-3-désactivez-les-étapes-et-supprimez-litinéraire-automatique-séparément---classe-de-script"></a>
#### 3. Désactivez les étapes et supprimez l'itinéraire automatique séparément - classe de script

**Paramètres et déroulement de l’exécution :**

- Les deux équipes contrôlent des mécanismes de mouvement différents.
- Move() lit l'itinéraire automatique ; ne considérez pas cela comme un test de MoveEnabled.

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
        UO.MoveOff();
        UO.MoverStop();
        UO.Print(Convert.ToString(UO.Move()));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-moveoff-uo-moveoff-implémentation-de-la-commande"></a>
<a name="entry-api-uo-moveoff-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-moveoff-uo-moveoff-uomoveoff--uomoveoff"></a>
<a name="entry-api-uo-moveoff-uomoveoff--uomoveoff"></a>
#### `UO.MoveOff()` — `UO.MoveOff()`

**Paramètres:** Aucun paramètre.

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.MoveOff`](FR-Runtime-Helpers-E#helper-ea8c1cf03da978bf).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EnableMove`](FR-Runtime-Helpers-4#helper-4522f6fec946a11c): `bridge.EnableMove(false)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void MoveOff() => bridge.EnableMove(false);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-moveoff-uo-moveon"></a>


<a name="entry-api-uo-moveon"></a>

<a name="entry-api-uo-moveon-uomoveon"></a>
## UO.MoveOn

[Українська](UO-Topic-movement#uo-moveon) · [Русский](RU-UO-Topic-movement#uo-moveon) · [English](EN-UO-Topic-movement#uo-moveon) · [Deutsch](DE-UO-Topic-movement#uo-moveon) · [Français](FR-UO-Topic-movement#uo-moveon) · [Italiano](IT-UO-Topic-movement#uo-moveon) · [Español](ES-UO-Topic-movement#uo-moveon) · [繁體中文](ZH-TW-UO-Topic-movement#uo-moveon) · [日本語](JA-UO-Topic-movement#uo-moveon) · [한국어](KO-UO-Topic-movement#uo-moveon)

<a name="entry-api-uo-moveon-uo-moveon-signatures-c"></a>
<a name="entry-api-uo-moveon-signatures-c"></a>
### Signatures C

```csharp
void UO.MoveOn();
```


<a name="entry-api-uo-moveon-uo-moveon-paramètres"></a>
<a name="entry-api-uo-moveon-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="entry-api-uo-moveon-uo-moveon-valeur-de-retour"></a>
<a name="entry-api-uo-moveon-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur de retour. Appelez sur une ligne séparée ; ce n'est pas true/false ou le nombre d'étapes.

<a name="entry-api-uo-moveon-uo-moveon-comportement"></a>
<a name="entry-api-uo-moveon-comportement"></a>
### Comportement

- Modifie l'indicateur MoveEnabled dans l'état d'exécution. Il ne s'agit pas d'un verrouillage de caractères universel : MoveXYZ, Step et la souris ne sont pas contrôlés par ce flag.
- MoveOff n'arrête pas un Pathfinder déjà en cours d'exécution ; cela nécessite MoverStop.
- Ce paramètre appartient à l’exécution actuelle du script. Un nouveau lancement copie une fois les valeurs indépendantes du moteur/chat, jamais le Profile graphique. Le setter d’un script ne modifie ni l’interface ni les autres scripts en cours. Les objets nommés, types, ensembles d’équipement, listes Ignore et valeurs globales gardent volontairement leur portée partagée documentée. Une commande isolée du chat modifie le contexte durable du moteur. Les commandes suivantes lisent cette valeur et les nouveaux lancements la copient ; les scripts déjà actifs conservent leurs valeurs. L’automatisation du chat possède son propre contrôleur, actif après le retour de la commande. L’automatisation graphique a des paramètres distincts.

<a name="entry-api-uo-moveon-uo-moveon-scripts-c-autonomes"></a>
<a name="entry-api-uo-moveon-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-moveon-uo-moveon-exemple-simple"></a>
<a name="entry-api-uo-moveon-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.MoveOn");
UO.MoveOn();
```

<a name="entry-api-uo-moveon-uo-moveon-1-modifier-la-résolution-des-étapes-clés---script-direct"></a>
<a name="entry-api-uo-moveon-1-modifier-la-résolution-des-étapes-clés---script-direct"></a>
#### 1. Modifier la résolution des étapes clés - Script direct

**Paramètres et déroulement de l’exécution :**

- Il n'y a pas d'arguments.

```csharp
UO.MoveOn();
```

<a name="entry-api-uo-moveon-uo-moveon-implémentation-de-la-commande"></a>
<a name="entry-api-uo-moveon-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-moveon-uo-moveon-uomoveon--uomoveon"></a>
<a name="entry-api-uo-moveon-uomoveon--uomoveon"></a>
#### `UO.MoveOn()` — `UO.MoveOn()`

**Paramètres:** Aucun paramètre.

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.MoveOn`](FR-Runtime-Helpers-3#helper-390b4557b5fb67a5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EnableMove`](FR-Runtime-Helpers-4#helper-4522f6fec946a11c): `bridge.EnableMove(true)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void MoveOn() => bridge.EnableMove(true);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-moveon-uo-movexy"></a>


<a name="entry-api-uo-moverstop"></a>

<a name="entry-api-uo-moverstop-uomoverstop"></a>
## UO.MoverStop

[Українська](UO-Topic-movement#uo-moverstop) · [Русский](RU-UO-Topic-movement#uo-moverstop) · [English](EN-UO-Topic-movement#uo-moverstop) · [Deutsch](DE-UO-Topic-movement#uo-moverstop) · [Français](FR-UO-Topic-movement#uo-moverstop) · [Italiano](IT-UO-Topic-movement#uo-moverstop) · [Español](ES-UO-Topic-movement#uo-moverstop) · [繁體中文](ZH-TW-UO-Topic-movement#uo-moverstop) · [日本語](JA-UO-Topic-movement#uo-moverstop) · [한국어](KO-UO-Topic-movement#uo-moverstop)

<a name="entry-api-uo-moverstop-uo-moverstop-signatures-c"></a>
<a name="entry-api-uo-moverstop-signatures-c"></a>
### Signatures C

```csharp
void UO.MoverStop();
```

Arrête l'itinéraire automatique de Pathfinder.

<a name="entry-api-uo-moverstop-uo-moverstop-paramètres"></a>
<a name="entry-api-uo-moverstop-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="entry-api-uo-moverstop-uo-moverstop-valeur-de-retour"></a>
<a name="entry-api-uo-moverstop-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur de retour. Appelez sur une ligne séparée ; ce n'est pas true/false ou le nombre d'étapes.

<a name="entry-api-uo-moverstop-uo-moverstop-comportement"></a>
<a name="entry-api-uo-moverstop-comportement"></a>
### Comportement

- Supprime le mouvement automatique local. Les étapes déjà envoyées et les confirmations du serveur ne sont pas rappelées.
- Ce n'est pas TerminateAll : l'exécution des lignes de script restantes et des autres procédures continue.

<a name="entry-api-uo-moverstop-uo-moverstop-scripts-c-autonomes"></a>
<a name="entry-api-uo-moverstop-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-moverstop-uo-moverstop-exemple-simple"></a>
<a name="entry-api-uo-moverstop-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.MoverStop");
UO.MoverStop();
```

<a name="entry-api-uo-moverstop-uo-moverstop-1-supprimer-litinéraire---script-direct"></a>
<a name="entry-api-uo-moverstop-1-supprimer-litinéraire---script-direct"></a>
#### 1. Supprimer l'itinéraire - script direct

**Paramètres et déroulement de l’exécution :**

- Il n'y a pas d'arguments.
- La commande ne renvoie pas de code de réussite.

```csharp
UO.MoverStop();
```

<a name="entry-api-uo-moverstop-uo-moverstop-2-arrêtez-vous-uniquement-lorsque-la-route-est-active---fonction-de-script"></a>
<a name="entry-api-uo-moverstop-2-arrêtez-vous-uniquement-lorsque-la-route-est-active---fonction-de-script"></a>
#### 2. Arrêtez-vous uniquement lorsque la route est active - fonction de script

**Paramètres et déroulement de l’exécution :**

- Move() lit le mouvement automatique.
- Print — message de script local ; ce n'est pas une confirmation du serveur.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Move()))
    {
        UO.MoverStop();
        UO.Print("Route stopped");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-moverstop-uo-moverstop-3-arrêtez-de-bouger-et-vérifiez-la-position---classe-de-script"></a>
<a name="entry-api-uo-moverstop-3-arrêtez-de-bouger-et-vérifiez-la-position---classe-de-script"></a>
#### 3. Arrêtez de bouger et vérifiez la position - classe de script

**Paramètres et déroulement de l’exécution :**

- UO.Wait=100 ms permet au client de traiter les prochains événements.
- Après l'arrêt, les coordonnées sont lues séparément ; le délai ne garantit pas la réception de tous les accusés de réception du réseau.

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
        UO.MoverStop();
        await Delay(100);
        UO.Print(Convert.ToString(UO.GetX()) + "," + Convert.ToString(UO.GetY()));
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-moverstop-uo-moverstop-implémentation-de-la-commande"></a>
<a name="entry-api-uo-moverstop-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-moverstop-uo-moverstop-uomoverstop--uomoverstop"></a>
<a name="entry-api-uo-moverstop-uomoverstop--uomoverstop"></a>
#### `UO.MoverStop()` — `UO.MoverStop()`

**Paramètres:** Aucun paramètre.

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-C#helper-cb77bbb81037f93d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StopMoving`](FR-Runtime-Helpers-F#helper-f8d64fb3c413a3c5): `bridge.StopMoving()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "moverstop": bridge.StopMoving(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-moverstop-uo-moving"></a>


<a name="entry-api-uo-moving"></a>

<a name="entry-api-uo-moving-uomoving"></a>
## UO.Moving

[Українська](UO-Topic-movement#uo-moving) · [Русский](RU-UO-Topic-movement#uo-moving) · [English](EN-UO-Topic-movement#uo-moving) · [Deutsch](DE-UO-Topic-movement#uo-moving) · [Français](FR-UO-Topic-movement#uo-moving) · [Italiano](IT-UO-Topic-movement#uo-moving) · [Español](ES-UO-Topic-movement#uo-moving) · [繁體中文](ZH-TW-UO-Topic-movement#uo-moving) · [日本語](JA-UO-Topic-movement#uo-moving) · [한국어](KO-UO-Topic-movement#uo-moving)

<a name="entry-api-uo-moving-uo-moving-signatures-c"></a>
<a name="entry-api-uo-moving-signatures-c"></a>
### Signatures C

```csharp
int UO.Moving();
```

Lit le déplacement actuel du personnage sur la carte du client.

<a name="entry-api-uo-moving-uo-moving-paramètres"></a>
<a name="entry-api-uo-moving-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="entry-api-uo-moving-uo-moving-valeur-de-retour"></a>
<a name="entry-api-uo-moving-valeur-de-retour"></a>
### Valeur de retour

Renvoie un entier. `1` indique un pas vers une autre case. `0` indique un arrêt, une rotation sur place ou l’attente du calcul du trajet.

Le résultat de la commande est un indicateur numérique : 1 signifie une condition remplie, 0 signifie une condition non remplie. Après var result = command(...) vérifiez si (result != 0) ou if (result == 0). Enregistrez le résultat d'un appel : un appel répété peut effectuer à nouveau l'action ou lire l'état qui a déjà changé.

<a name="entry-api-uo-moving-uo-moving-comportement"></a>
<a name="entry-api-uo-moving-comportement"></a>
### Comportement

- Les données locales déjà reçues sont lues. La requête n'ouvre pas le statut et n'oblige pas le serveur à envoyer une mise à jour. Après un décès, une transition de map ou une suppression d'objet, les valeurs peuvent changer entre deux appels.
- C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-moving-uo-moving-scripts-c-autonomes"></a>
<a name="entry-api-uo-moving-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-moving-uo-moving-exemple-simple"></a>
<a name="entry-api-uo-moving-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.Moving();
UO.Print("Moving: " + Convert.ToString(result));
```

<a name="entry-api-uo-moving-uo-moving-1-vérifiez-votre-propre-état---script-direct"></a>
<a name="entry-api-uo-moving-1-vérifiez-votre-propre-état---script-direct"></a>
#### 1. Vérifiez votre propre état - script direct

**Paramètres et déroulement de l’exécution :**

- Les parenthèses vides indiquent self. actif — numéro 1 ou 0 ; Le texte du message sert d'exemple de traitement de branchement.
- Renvoie un entier. `1` indique un pas vers une autre case. `0` indique un arrêt, une rotation sur place ou l’attente du calcul du trajet.

```csharp
var active = UO.Moving();
if (Truth(active))
{
    UO.Print("State is active");
}
else
{
    UO.Print("State is inactive or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-moving-uo-moving-2-vérifier-la-présence-dun-personnage-est-une-fonction-du-script"></a>
<a name="entry-api-uo-moving-2-vérifier-la-présence-dun-personnage-est-une-fonction-du-script"></a>
#### 2. Vérifier la présence d'un personnage est une fonction du script

**Paramètres et déroulement de l’exécution :**

- La commande n'a pas d'argument objet : même après Exists(self), elle ne lit que son propre état.
- Exists(self) vérifie la charge du joueur séparément du drapeau demandé. Le monde peut changer entre les contrôles.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Exists("self")))
    {
        var state = UO.Moving();
        UO.Print("State 1/0: " + Convert.ToString(state));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-moving-uo-moving-3-remarquez-le-changement-détat-sans-attendre-indéfiniment---classe-de-script"></a>
<a name="entry-api-uo-moving-3-remarquez-le-changement-détat-sans-attendre-indéfiniment---classe-de-script"></a>
#### 3. Remarquez le changement d'état sans attendre indéfiniment - classe de script

**Paramètres et déroulement de l’exécution :**

- Les deux appels sans arguments se lisent self ; UO.Wait(500) - faites une pause d'une demi-seconde.
- Deux instantanés de drapeau sont comparés. Les transitions entre les prises de vue peuvent être ignorées ; ce n'est pas un abonnement à tous les événements du serveur.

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
        var before = UO.Moving();
        await Delay(500);
        var after = UO.Moving();
        if (Truth(before != after))
        {
            UO.Print("State changed from " + Convert.ToString(before) + " to " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-moving-uo-moving-implémentation-de-la-commande"></a>
<a name="entry-api-uo-moving-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-moving-uo-moving-uomoving--uomoving"></a>
<a name="entry-api-uo-moving-uomoving--uomoving"></a>
#### `UO.Moving()` — `UO.Moving()`

**Paramètres:** Aucun paramètre.

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Moving]`](FR-Runtime-Helpers-F#helper-f340681abf4115e4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsMoving`](FR-Runtime-Helpers-F#helper-f441b7694ce5c2a7): `bridge.IsMoving()`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
() => bridge.IsMoving()
```

**Création de l’API:** Ces fonctions enregistrent l’API. Elles ne sont pas exécutées à nouveau pour chaque appel de commande.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](FR-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

[UO.LimitMove](FR-API-UO-LimitMove) — Limite de distance du déplacement. UO.LimitMove limite la distance à la destination : 2000 par défaut, zéro sans limite. Les limites cachées de 4096 pas/nœuds et 10000 nœuds sont supprimées. Le travail se déroule par tranches interruptibles. GetPathArray respecte le seuil d’endurance moveThroughNPC et moveOpenDoor.


<a name="entry-api-uo-msg"></a>

[Українська](UO-Commands-23#entry-api-uo-msg) · [Русский](RU-UO-Commands-23#entry-api-uo-msg) · [English](EN-UO-Commands-18#entry-api-uo-msg) · [Deutsch](DE-UO-Commands-19#entry-api-uo-msg) · [Français](FR-UO-Commands-20#entry-api-uo-msg) · [Italiano](IT-UO-Commands-19#entry-api-uo-msg) · [Español](ES-UO-Commands-19#entry-api-uo-msg) · [繁體中文](ZH-TW-UO-Commands-17#entry-api-uo-msg) · [日本語](JA-UO-Commands-21#entry-api-uo-msg) · [한국어](KO-UO-Commands-20#entry-api-uo-msg)

<a name="entry-api-uo-msg-uomsg"></a>
## UO.Msg

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-msg-signatures-c"></a>
### Signatures C

```csharp
void UO.Msg(object? message);
```

Affiche un message local sur la progression du script ou la condition d'arrêt. Vous le voyez, pas les autres joueurs.

<a name="entry-api-uo-msg-paramètres"></a>
### Paramètres

<a name="entry-api-uo-msg-valeur-de-retour"></a>
### Valeur de retour

Un appel à une méthode avec un type de retour `void` est écrit sous la forme d'une instruction autonome C# ; le résultat ne peut pas être attribué ou vérifié. Le fait de remplir la déclaration ne constitue pas une confirmation de la part du serveur de jeu.

<a name="entry-api-uo-msg-comportement"></a>
### Comportement

- Le message va dans la zone inférieure gauche de la fenêtre de jeu et dans le journal local. Une copie est disponible en sortie IDE. Dans le journal général du manager, activez le filtre des messages du script : l'entrée est disponible sans la fenêtre de jeu. Le filtre de messages du système serveur ne sélectionne pas ces enregistrements. Le paquet vocal réseau n'est pas envoyé. Pour l'inscription au dessus de la tête il y a UO.CharPrint.
- `UO.Print` ajoute une nouvelle entrée au journal des messages du jeu : lisez ou enregistrez d'abord la chaîne/le résultat de recherche souhaité, puis enregistrez le message de diagnostic. Dans une boucle rapide, enregistrez les messages lorsque des changements se produisent plutôt qu'à chaque itération.
- Sans couleur, hue 0x03B2 est utilisé. UO.Print(text, color) accepte le texte en premier ; UO.ColorPrint(color, text) – la couleur d'abord.
- Malgré le nom du serveur ou la similitude avec un message réseau, la commande n'imprime que le texte local. Pour parler au monde, utilisez UO.Say.
- [UO.Print](FR-UO-Commands-21#entry-api-uo-print) · [UO.CharPrint](FR-UO-Commands-03#entry-api-uo-charprint) · [UO.Say](FR-UO-Commands-22#entry-api-uo-say) · [UO.ConColor](FR-UO-Commands-04#entry-api-uo-concolor)

<a name="entry-api-uo-msg-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-msg-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande est une instruction séparée sans valeur de retour (`void`). Le texte du message figure directement dans l’appel.

```csharp
UO.Msg("Hello from C#");
```

<a name="entry-api-uo-msg-1-bref-rapport---script-direct"></a>
#### 1. Bref rapport - script direct

**Paramètres et déroulement de l’exécution :**

- Processed=12 — nombre de démonstration d'éléments déjà traités. Convert.ToString le transforme en chaîne. Cet exemple ne rapporte qu'un nombre ; il ne transfère pas les objets eux-mêmes.

```csharp
var processed = 12;
UO.Msg("Processed item entries: " + Convert.ToString(processed));
```

<a name="entry-api-uo-msg-2-avertissement-de-surcharge---fonction-de-script"></a>
#### 2. Avertissement de surcharge - Fonction de script

**Paramètres et déroulement de l’exécution :**

- Le poids et le maximum du personnage sont lus. Un maximum nul/inconnu n’est pas considéré comme une surcharge. Si poids >= maximum, une ligne est imprimée et Main se termine ; les objets ne sont pas jetés.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var weight = UO.Weight();
    var maximum = UO.MaxWeight();
    if (Truth(maximum > 0) && Truth(weight >= maximum))
    {
        UO.Msg("Too heavy: " + Convert.ToString(weight) + "/" + Convert.ToString(maximum));
        return null;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-msg-3-signaler-les-modifications-de-poids-uniquement---classe-de-script"></a>
#### 3. Signaler les modifications de poids uniquement - Classe de script

**Paramètres et déroulement de l’exécution :**

- Main se souvient du poids, attend 1000 millisecondes et appelle le ReportWeight entièrement déclaré. L'assistant n'imprime que si le poids a changé et renvoie le nouveau poids pour le prochain contrôle. Il ne crée pas lui-même une boucle infinie.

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
        var previous = UO.Weight();
        UO.Wait(1000);
        previous = ReportWeight(previous, UO.Weight());
        return null;
    }

    dynamic ReportWeight(dynamic previous, dynamic current)
    {
        if (Truth(previous != current))
        {
            UO.Msg("Weight changed: " + Convert.ToString(current));
        }

        return current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-msg-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-msg-uomsgmessage--uomsgstring"></a>
#### `UO.Msg(message)` — `UO.Msg(String)`

**Paramètres:** `message` (String)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Msg`](FR-Runtime-Helpers-0#helper-0153fb60b97570b9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ServerPrint`](FR-Runtime-Helpers-A#helper-a346bde8beea23df): `bridge.ServerPrint(message)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void Msg(string message) => bridge.ServerPrint(message);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-name"></a>

[Українська](UO-Commands-23#entry-api-uo-name) · [Русский](RU-UO-Commands-23#entry-api-uo-name) · [English](EN-UO-Commands-18#entry-api-uo-name) · [Deutsch](DE-UO-Commands-19#entry-api-uo-name) · [Français](FR-UO-Commands-20#entry-api-uo-name) · [Italiano](IT-UO-Commands-19#entry-api-uo-name) · [Español](ES-UO-Commands-19#entry-api-uo-name) · [繁體中文](ZH-TW-UO-Commands-17#entry-api-uo-name) · [日本語](JA-UO-Commands-21#entry-api-uo-name) · [한국어](KO-UO-Commands-20#entry-api-uo-name)

<a name="entry-api-uo-name-uoname"></a>
## UO.Name

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-name-signatures-c"></a>
### Signatures C

```csharp
string UO.Name();
```

Lit le nom du personnage.

<a name="entry-api-uo-name-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="entry-api-uo-name-valeur-de-retour"></a>
### Valeur de retour

string est un nom connu du client. Une chaîne vide signifie une valeur vide/inconnue ou aucun objet. Ce n'est pas serial ou un chemin de profil. Le nom/titre du jeu n'est pas traduit par la langue IDE.

<a name="entry-api-uo-name-comportement"></a>
### Comportement

- Les données locales déjà reçues sont lues. La requête n'ouvre pas le statut et n'oblige pas le serveur à envoyer une mise à jour. Après un décès, une transition de map ou une suppression d'objet, les valeurs peuvent changer entre deux appels.
- C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-name-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-name-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.Name();
UO.Print("Name: " + Convert.ToString(result));
```

<a name="entry-api-uo-name-1-afficher-le-texte-après-la-connexion---script-direct"></a>
#### 1. Afficher le texte après la connexion - script direct

**Paramètres et déroulement de l’exécution :**

- Il n'y a pas de paramètres : self est lu.
- La chaîne vide est gérée explicitement ; ce n'est pas le texte "0".

```csharp
var text = UO.Name();
if (Truth(text != ""))
{
    UO.Print(text);
}
else
{
    UO.Print("Text is unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-name-2-ajouter-du-texte-au-message-du-journal---fonction-de-script"></a>
#### 2. Ajouter du texte au message du journal - fonction de script

**Paramètres et déroulement de l’exécution :**

- Votre caractère est lu, la valeur est stockée sous forme de ligne.
- L'opérateur + joint les chaînes ; Convert.ToString n'est pas nécessaire pour ce résultat.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var text = UO.Name();
    UO.Print("Player имя: " + text);
    return null;
}
```

<a name="entry-api-uo-name-3-comparer-deux-instantanés---classe-de-scénario"></a>
#### 3. Comparer deux instantanés - classe de scénario

**Paramètres et déroulement de l’exécution :**

- Les deux appels font référence à self ; UO.Wait définit la pause 1000 ms.
- La différence peut signifier mettre à jour les données ou quitter le monde. L'exemple ne change ni le nom ni le titre.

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
        var previous = UO.Name();
        await Delay(1000);
        var current = UO.Name();
        if (Truth(previous != current))
        {
            UO.Print("Updated text: " + current);
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-name-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-name-uoname--uoname"></a>
#### `UO.Name()` — `UO.Name()`

**Paramètres:** Aucun paramètre.

**Résultat:** `string` / `String`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Name]`](FR-Runtime-Helpers-3#helper-32330721e3724d05).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName`](FR-Runtime-Helpers-8#helper-85a5bc26826c730b): `bridge.GetName(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](FR-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetName(bridge.Self)
```

**Création de l’API:** Ces fonctions enregistrent l’API. Elles ne sont pas exécutées à nouveau pour chaque appel de commande.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddText`](FR-Runtime-Helpers-6#helper-69230d5b0add3341).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-notoriety"></a>

[Українська](UO-Commands-23#entry-api-uo-notoriety) · [Русский](RU-UO-Commands-24#entry-api-uo-notoriety) · [English](EN-UO-Commands-18#entry-api-uo-notoriety) · [Deutsch](DE-UO-Commands-19#entry-api-uo-notoriety) · [Français](FR-UO-Commands-20#entry-api-uo-notoriety) · [Italiano](IT-UO-Commands-19#entry-api-uo-notoriety) · [Español](ES-UO-Commands-19#entry-api-uo-notoriety) · [繁體中文](ZH-TW-UO-Commands-17#entry-api-uo-notoriety) · [日本語](JA-UO-Commands-21#entry-api-uo-notoriety) · [한국어](KO-UO-Commands-20#entry-api-uo-notoriety)

<a name="entry-api-uo-notoriety-uonotoriety"></a>
## UO.Notoriety

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-notoriety-signatures-c"></a>
### Signatures C

```csharp
int UO.Notoriety();
```

Lit la réputation du personnage à partir du modèle client.

<a name="entry-api-uo-notoriety-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="entry-api-uo-notoriety-valeur-de-retour"></a>
### Valeur de retour

int — 0=inconnu, 1=innocent, 2=allié, 3=gris, 4=criminel, 5=ennemi, 6=meurtrier, 7=invulnérable. Il s'agit d'un code de statut, pas de hue, de karma ou de renommée. Inconnu mobile donne 0.

<a name="entry-api-uo-notoriety-comportement"></a>
### Comportement

- Les données locales déjà reçues sont lues. La requête n'ouvre pas le statut et n'oblige pas le serveur à envoyer une mise à jour. Après un décès, une transition de map ou une suppression d'objet, les valeurs peuvent changer entre deux appels.
- C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-notoriety-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-notoriety-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.Notoriety();
UO.Print("Notoriety: " + Convert.ToString(result));
```

<a name="entry-api-uo-notoriety-1-afficher-la-valeur-actuelle-de-votre-personnage---script-direct"></a>
#### 1. Afficher la valeur actuelle de votre personnage - script direct

**Paramètres et déroulement de l’exécution :**

- L'appel sans arguments fait référence à self. La réputation du personnage est stockée en valeur.
- Convert.ToString convertit le nombre à sortir et ne change pas la signification du résultat.

```csharp
var value = UO.Notoriety();
UO.Print("Notoriety: " + Convert.ToString(value));
```

<a name="entry-api-uo-notoriety-2-utiliser-la-valeur-dans-la-validation-de-lapplication---fonction-de-script"></a>
#### 2. Utiliser la valeur dans la validation de l'application - Fonction de script

**Paramètres et déroulement de l’exécution :**

- La valeur est lue une fois sans aucun argument. La réputation du personnage est utilisée dans le calcul ou la condition affichée.
- Les seuils numériques sont des exemples de conditions de script et non de nouvelles limites client. Le champ stocke les unités de serveur et les restrictions décrites ci-dessus.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.Notoriety();
    if (Truth(value == 3) || Truth(value == 4))
    {
        UO.Print("Gray or criminal notoriety");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-notoriety-3-regardez-le-changement-en-une-seconde---cours-de-script"></a>
#### 3. Regardez le changement en une seconde - cours de script

**Paramètres et déroulement de l’exécution :**

- Les deux appels sans argument lisent leur valeur actuelle. UO.Wait(1000) donne une pause en millisecondes entre les prises de vue.
- Le changement comparé est la réputation du personnage. Un exemple ne change rien au monde et n’attend pas indéfiniment. Les événements au cours de cette seconde peuvent être manqués.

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
        var before = UO.Notoriety();
        await Delay(1000);
        var after = UO.Notoriety();
        if (Truth(before != after))
        {
            UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-notoriety-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-notoriety-uonotoriety--uonotoriety"></a>
#### `UO.Notoriety()` — `UO.Notoriety()`

**Paramètres:** Aucun paramètre.

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Notoriety]`](FR-Runtime-Helpers-3#helper-3f96de6c201325eb).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetNotoriety`](FR-Runtime-Helpers-2#helper-21db4f1b9aa0cfa5): `bridge.GetNotoriety(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](FR-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetNotoriety(bridge.Self)
```

**Création de l’API:** Ces fonctions enregistrent l’API. Elles ne sont pas exécutées à nouveau pour chaque appel de commande.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](FR-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-numgumpbutton"></a>

[Українська](UO-Commands-23#entry-api-uo-numgumpbutton) · [Русский](RU-UO-Commands-24#entry-api-uo-numgumpbutton) · [English](EN-UO-Commands-18#entry-api-uo-numgumpbutton) · [Deutsch](DE-UO-Commands-19#entry-api-uo-numgumpbutton) · [Français](FR-UO-Commands-20#entry-api-uo-numgumpbutton) · [Italiano](IT-UO-Commands-19#entry-api-uo-numgumpbutton) · [Español](ES-UO-Commands-19#entry-api-uo-numgumpbutton) · [繁體中文](ZH-TW-UO-Commands-17#entry-api-uo-numgumpbutton) · [日本語](JA-UO-Commands-21#entry-api-uo-numgumpbutton) · [한국어](KO-UO-Commands-20#entry-api-uo-numgumpbutton)

<a name="entry-api-uo-numgumpbutton-uonumgumpbutton"></a>
## UO.NumGumpButton

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-numgumpbutton-signatures-c"></a>
### Signatures C

```csharp
int UO.NumGumpButton(object? gumpIndex, object? value);
```

Active un bouton Gump de serveur existant en fonction de l'index de fenêtre strict et de l'ID de bouton exact.

<a name="entry-api-uo-numgumpbutton-paramètres"></a>
### Paramètres

- `gumpIndex` — Obligatoire int — index du serveur Gump actif, de 0 à GetGumpsCount()-1. This is not GumpID/serial. Les nombres négatifs et les index en dehors de la liste ne sont pas valides. L'ouverture, la fermeture et la réorganisation des fenêtres peuvent modifier l'index ; check GetGumpID/GetGumpSerial before acting.
- `value` - int - ButtonID à partir de la description d'un bouton normal. Pas le numéro de ligne, pas le bouton graphic, pas le GumpID.

<a name="entry-api-uo-numgumpbutton-valeur-de-retour"></a>
### Valeur de retour

int (bool) - 1, si la fenêtre et le bouton sont trouvés et que l'action locale est effectuée ; 0 s'il n'y a pas de fenêtre/bouton. Changer la page renvoie également 1. Ceci ne constitue pas une confirmation du traitement du serveur.

Le résultat de la commande est un indicateur numérique : 1 signifie une condition remplie, 0 signifie une condition non remplie. Après var result = command(...) vérifiez si (result != 0) ou if (result == 0). Enregistrez le résultat d'un appel : un appel répété peut effectuer à nouveau l'action ou lire l'état qui a déjà changé.

<a name="entry-api-uo-numgumpbutton-comportement"></a>
### Comportement

- Fonctionne avec les Gumps de serveur actifs. Le sac à dos, la carte, les paramètres et autres fenêtres locales ne sont pas inclus dans cette liste. Un appel lit les données dans le fil de jeu ; différents appels peuvent voir différents états de la liste.
- Le bouton SwitchPage change de page localement. Le bouton Activer provoque une réponse instinctive ; la fenêtre se ferme généralement. Contrairement à SendGumpSelect, cette commande nécessite un ButtonID existant dans l'arborescence de contrôle.

<a name="entry-api-uo-numgumpbutton-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-numgumpbutton-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.NumGumpButton(0, 77);
UO.Print("NumGumpButton: " + Convert.ToString(result));
```

<a name="entry-api-uo-numgumpbutton-1-appuyez-sur-un-bouton-bien-connu---script-direct"></a>
#### 1. Appuyez sur un bouton bien connu - script direct

**Paramètres et déroulement de l’exécution :**

- 0 est l'index de la fenêtre, 77 est un exemple de ButtonID de l'inspecteur. Votre formulaire a besoin de son vrai ID.

```csharp
var ok = UO.NumGumpButton(0, 77);
if (Truth(ok == 0))
{
    UO.Print("Button not found");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-numgumpbutton-2-vérifiez-dabord-le-type-de-fenêtre---fonction-de-script"></a>
#### 2. Vérifiez d'abord le type de fenêtre - Fonction de script

**Paramètres et déroulement de l’exécution :**

- 0x12345678 est le GumpID attendu, 100 est le ButtonID. Ces deux nombres appartiennent à des espaces ID différents.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.GetGumpID(0) == 0x12345678))
    {
        var ok = UO.NumGumpButton(0, 100);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-numgumpbutton-3-changer-la-case-à-cocher-avant-le-bouton---classe-de-script"></a>
#### 3. Changer la case à cocher avant le bouton - Classe de script

**Paramètres et déroulement de l’exécution :**

- 33 - case à cocher ID, 1 - activer, 100 - bouton ID. L’état de la case à cocher sera inclus dans la réponse uniquement pour le bouton Activer.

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
        if (Truth(UO.NumGumpCheckBox(0, 33, 1)))
        {
            var ok = UO.NumGumpButton(0, 100);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-numgumpbutton-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-numgumpbutton-uonumgumpbuttongumpindex-value--uonumgumpbuttonanyany"></a>
#### `UO.NumGumpButton(gumpIndex, value)` — `UO.NumGumpButton(Any,Any)`

**Paramètres:** `gumpIndex` (Any), `value` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-3#helper-3eee58472c3d56a3).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ActivateGumpButton`](FR-Runtime-Helpers-B#helper-b514c45414447071): `bridge.ActivateGumpButton(Arg(0), Arg(1))`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "numgumpbutton": return (bridge is IApiGumpAccess buttons

                    ? buttons.ActivateGumpButtonAtIndex(Arg(0), Arg(1)) : bridge.ActivateGumpButton(Arg(0), Arg(1))) != 0 ? InjectionValue.True : InjectionValue.False;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-numgumpcheckbox"></a>

[Українська](UO-Commands-23#entry-api-uo-numgumpcheckbox) · [Русский](RU-UO-Commands-24#entry-api-uo-numgumpcheckbox) · [English](EN-UO-Commands-18#entry-api-uo-numgumpcheckbox) · [Deutsch](DE-UO-Commands-20#entry-api-uo-numgumpcheckbox) · [Français](FR-UO-Commands-20#entry-api-uo-numgumpcheckbox) · [Italiano](IT-UO-Commands-19#entry-api-uo-numgumpcheckbox) · [Español](ES-UO-Commands-19#entry-api-uo-numgumpcheckbox) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-numgumpcheckbox) · [日本語](JA-UO-Commands-21#entry-api-uo-numgumpcheckbox) · [한국어](KO-UO-Commands-20#entry-api-uo-numgumpcheckbox)

<a name="entry-api-uo-numgumpcheckbox-uonumgumpcheckbox"></a>
## UO.NumGumpCheckBox

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-numgumpcheckbox-signatures-c"></a>
### Signatures C

```csharp
int UO.NumGumpCheckBox(object? gumpIndex, object? cbid, object? value);
```

Définit l'état de l'indicateur dans le serveur Gump par index.

<a name="entry-api-uo-numgumpcheckbox-paramètres"></a>
### Paramètres

- `gumpIndex` — Obligatoire int — index du serveur Gump actif, de 0 à GetGumpsCount()-1. This is not GumpID/serial. Les nombres négatifs et les index en dehors de la liste ne sont pas valides. L'ouverture, la fermeture et la réorganisation des fenêtres peuvent modifier l'index ; check GetGumpID/GetGumpSerial before acting.
- `cbid` - int - l'élément ID exact de la description de Gump. Il ne s'agit pas du numéro de série de l'élément ; le ID manquant n'est pas remplacé par un index.
- `value` - int - 1 activer/sélectionner, 0 désactiver. Les valeurs numériques non nulles, true et cochées sont également reconnues. 0 et 1 sont recommandés.

<a name="entry-api-uo-numgumpcheckbox-valeur-de-retour"></a>
### Valeur de retour

int (bool) — 1, si l'élément requis est trouvé et que sa valeur finale correspond à celle spécifiée ; 0 si l'index est invalide, le type ID/element est manquant, ou si le champ n'a pas pris une valeur exacte. La réinitialisation d'une valeur déjà définie réussit également.

Le résultat de la commande est un indicateur numérique : 1 signifie une condition remplie, 0 signifie une condition non remplie. Après var result = command(...) vérifiez si (result != 0) ou if (result == 0). Enregistrez le résultat d'un appel : un appel répété peut effectuer à nouveau l'action ou lire l'état qui a déjà changé.

<a name="entry-api-uo-numgumpcheckbox-comportement"></a>
### Comportement

- Fonctionne avec les Gumps de serveur actifs. Le sac à dos, la carte, les paramètres et autres fenêtres locales ne sont pas inclus dans cette liste. Un appel lit les données dans le fil de jeu ; différents appels peuvent voir différents états de la liste.
- Modifie l'état local. Les champs et boutons radio cochés sont envoyés suivis de la réponse du bouton.
- La sélection d'un bouton radio désélectionne le bouton radio adjacent du même groupe ; les cases à cocher régulières sont indépendantes.

<a name="entry-api-uo-numgumpcheckbox-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-numgumpcheckbox-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.NumGumpCheckBox(0, 33, 1);
UO.Print("NumGumpCheckBox: " + Convert.ToString(result));
```

<a name="entry-api-uo-numgumpcheckbox-1-définissez-la-valeur-et-vérifiez-le-résultat---script-direct"></a>
#### 1. Définissez la valeur et vérifiez le résultat - script direct

**Paramètres et déroulement de l’exécution :**

- 0 — index de la fenêtre ; 33 — exact CBID ; 1 - nouvelle valeur. Remplacez 33 par ID de votre gump.

```csharp
var ok = UO.NumGumpCheckBox(0, 33, 1);
if (Truth(ok == 0))
{
    UO.Print("Control missing or value rejected");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-numgumpcheckbox-2-effacer-la-valeur---fonction-de-script"></a>
#### 2. Effacer la valeur - Fonction de script

**Paramètres et déroulement de l’exécution :**

- 0 efface le champ ou le décoche. Le succès du changement est renvoyé, et non la nouvelle valeur du champ.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var ok = UO.NumGumpCheckBox(0, 33, 0);
    UO.Print(Convert.ToString(ok));
    return null;
}
```

<a name="entry-api-uo-numgumpcheckbox-3-remplir-avant-de-répondre---classe-de-script"></a>
#### 3. Remplir avant de répondre - Classe de script

**Paramètres et déroulement de l’exécution :**

- 100 - exemple de confirmation ButtonID du serveur ; il doit être remplacé ID de votre fenêtre. 0 à SendGumpSelect(0,100) est l'index de la fenêtre.
- La réponse peut fermer le gump et modifier les index. envoyé désigne un envoi local, résultat d'une opération non confirmée par le serveur.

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
        if (Truth(UO.NumGumpCheckBox(0, 33, 1)))
        {
            var sent = UO.SendGumpSelect(0, 100);
            UO.Print(Convert.ToString(sent));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-numgumpcheckbox-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-numgumpcheckbox-uonumgumpcheckboxgumpindex-cbid-value--uonumgumpcheckboxanyanyany"></a>
#### `UO.NumGumpCheckBox(gumpIndex, cbid, value)` — `UO.NumGumpCheckBox(Any,Any,Any)`

**Paramètres:** `gumpIndex` (Any), `cbid` (Any), `value` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-7#helper-7784e001c8ba1ba0).
- [`InjectionScript.Runtime.InjectionApiUO.SetIndexedGumpValue`](FR-Runtime-Helpers-4#helper-4a1554e8782dbe71): `SetIndexedGumpValue(Arg(0), "checkbox", Arg(1), Text(2))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](FR-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(2)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "numgumpcheckbox": return SetIndexedGumpValue(Arg(0), "checkbox", Arg(1), Text(2));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-numgumpradiobutton"></a>

[Українська](UO-Commands-24#entry-api-uo-numgumpradiobutton) · [Русский](RU-UO-Commands-24#entry-api-uo-numgumpradiobutton) · [English](EN-UO-Commands-18#entry-api-uo-numgumpradiobutton) · [Deutsch](DE-UO-Commands-20#entry-api-uo-numgumpradiobutton) · [Français](FR-UO-Commands-20#entry-api-uo-numgumpradiobutton) · [Italiano](IT-UO-Commands-19#entry-api-uo-numgumpradiobutton) · [Español](ES-UO-Commands-19#entry-api-uo-numgumpradiobutton) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-numgumpradiobutton) · [日本語](JA-UO-Commands-21#entry-api-uo-numgumpradiobutton) · [한국어](KO-UO-Commands-20#entry-api-uo-numgumpradiobutton)

<a name="entry-api-uo-numgumpradiobutton-uonumgumpradiobutton"></a>
## UO.NumGumpRadiobutton

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-numgumpradiobutton-signatures-c"></a>
### Signatures C

```csharp
int UO.NumGumpRadiobutton(object? gumpIndex, object? radiobuttonID, object? value);
```

Définit l'état d'un bouton radio dans un serveur Gump par index.

<a name="entry-api-uo-numgumpradiobutton-paramètres"></a>
### Paramètres

- `gumpIndex` — Obligatoire int — index du serveur Gump actif, de 0 à GetGumpsCount()-1. This is not GumpID/serial. Les nombres négatifs et les index en dehors de la liste ne sont pas valides. L'ouverture, la fermeture et la réorganisation des fenêtres peuvent modifier l'index ; check GetGumpID/GetGumpSerial before acting.
- `radiobuttonID` - int - l'élément ID exact de la description de Gump. Il ne s'agit pas du numéro de série de l'élément ; le ID manquant n'est pas remplacé par un index.
- `value` - int - 1 activer/sélectionner, 0 désactiver. Les valeurs numériques non nulles, true et cochées sont également reconnues. 0 et 1 sont recommandés.

<a name="entry-api-uo-numgumpradiobutton-valeur-de-retour"></a>
### Valeur de retour

int (bool) — 1, si l'élément requis est trouvé et que sa valeur finale correspond à celle spécifiée ; 0 si l'index est invalide, le type ID/element est manquant, ou si le champ n'a pas pris une valeur exacte. La réinitialisation d'une valeur déjà définie réussit également.

Le résultat de la commande est un indicateur numérique : 1 signifie une condition remplie, 0 signifie une condition non remplie. Après var result = command(...) vérifiez si (result != 0) ou if (result == 0). Enregistrez le résultat d'un appel : un appel répété peut effectuer à nouveau l'action ou lire l'état qui a déjà changé.

<a name="entry-api-uo-numgumpradiobutton-comportement"></a>
### Comportement

- Fonctionne avec les Gumps de serveur actifs. Le sac à dos, la carte, les paramètres et autres fenêtres locales ne sont pas inclus dans cette liste. Un appel lit les données dans le fil de jeu ; différents appels peuvent voir différents états de la liste.
- Modifie l'état local. Les champs et boutons radio cochés sont envoyés suivis de la réponse du bouton.
- La sélection d'un bouton radio désélectionne le bouton radio adjacent du même groupe ; les cases à cocher régulières sont indépendantes.

<a name="entry-api-uo-numgumpradiobutton-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-numgumpradiobutton-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.NumGumpRadiobutton(0, 33, 1);
UO.Print("NumGumpRadiobutton: " + Convert.ToString(result));
```

<a name="entry-api-uo-numgumpradiobutton-1-définissez-la-valeur-et-vérifiez-le-résultat---script-direct"></a>
#### 1. Définissez la valeur et vérifiez le résultat - script direct

**Paramètres et déroulement de l’exécution :**

- 0 — index de la fenêtre ; 33 — RadiobuttonID exact ; 1 - nouvelle valeur. Remplacez 33 par ID de votre gump.

```csharp
var ok = UO.NumGumpRadiobutton(0, 33, 1);
if (Truth(ok == 0))
{
    UO.Print("Control missing or value rejected");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-numgumpradiobutton-2-effacer-la-valeur---fonction-de-script"></a>
#### 2. Effacer la valeur - Fonction de script

**Paramètres et déroulement de l’exécution :**

- 0 efface le champ ou le décoche. Le succès du changement est renvoyé, et non la nouvelle valeur du champ.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var ok = UO.NumGumpRadiobutton(0, 33, 0);
    UO.Print(Convert.ToString(ok));
    return null;
}
```

<a name="entry-api-uo-numgumpradiobutton-3-remplir-avant-de-répondre---classe-de-script"></a>
#### 3. Remplir avant de répondre - Classe de script

**Paramètres et déroulement de l’exécution :**

- 100 - exemple de confirmation ButtonID du serveur ; il doit être remplacé ID de votre fenêtre. 0 à SendGumpSelect(0,100) est l'index de la fenêtre.
- La réponse peut fermer le gump et modifier les index. envoyé désigne un envoi local, résultat d'une opération non confirmée par le serveur.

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
        if (Truth(UO.NumGumpRadiobutton(0, 33, 1)))
        {
            var sent = UO.SendGumpSelect(0, 100);
            UO.Print(Convert.ToString(sent));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-numgumpradiobutton-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-numgumpradiobutton-uonumgumpradiobuttongumpindex-radiobuttonid-value--uonumgumpradiobuttonanyanyany"></a>
#### `UO.NumGumpRadiobutton(gumpIndex, radiobuttonID, value)` — `UO.NumGumpRadiobutton(Any,Any,Any)`

**Paramètres:** `gumpIndex` (Any), `radiobuttonID` (Any), `value` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-F#helper-f7b8d2ff632f4086).
- [`InjectionScript.Runtime.InjectionApiUO.SetIndexedGumpValue`](FR-Runtime-Helpers-4#helper-4a1554e8782dbe71): `SetIndexedGumpValue(Arg(0), "radio", Arg(1), Text(2))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](FR-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(2)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "numgumpradiobutton": return SetIndexedGumpValue(Arg(0), "radio", Arg(1), Text(2));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-numgumptextentry"></a>

[Українська](UO-Commands-24#entry-api-uo-numgumptextentry) · [Русский](RU-UO-Commands-24#entry-api-uo-numgumptextentry) · [English](EN-UO-Commands-18#entry-api-uo-numgumptextentry) · [Deutsch](DE-UO-Commands-20#entry-api-uo-numgumptextentry) · [Français](FR-UO-Commands-20#entry-api-uo-numgumptextentry) · [Italiano](IT-UO-Commands-19#entry-api-uo-numgumptextentry) · [Español](ES-UO-Commands-19#entry-api-uo-numgumptextentry) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-numgumptextentry) · [日本語](JA-UO-Commands-21#entry-api-uo-numgumptextentry) · [한국어](KO-UO-Commands-20#entry-api-uo-numgumptextentry)

<a name="entry-api-uo-numgumptextentry-uonumgumptextentry"></a>
## UO.NumGumpTextEntry

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-numgumptextentry-signatures-c"></a>
### Signatures C

```csharp
int UO.NumGumpTextEntry(object? gumpIndex, object? textEntryID, object? value);
```

Définit le texte du champ de saisie dans le serveur Gump par index.

<a name="entry-api-uo-numgumptextentry-paramètres"></a>
### Paramètres

- `gumpIndex` — Obligatoire int — index du serveur Gump actif, de 0 à GetGumpsCount()-1. This is not GumpID/serial. Les nombres négatifs et les index en dehors de la liste ne sont pas valides. L'ouverture, la fermeture et la réorganisation des fenêtres peuvent modifier l'index ; check GetGumpID/GetGumpSerial before acting.
- `textEntryID` - int - l'élément ID exact de la description de Gump. Il ne s'agit pas du numéro de série de l'élément ; le ID manquant n'est pas remplacé par un index.
- `value` - string - nouveau texte. Une chaîne vide efface le champ ; les restrictions de longueur/caractère sur le champ lui-même sont conservées.

<a name="entry-api-uo-numgumptextentry-valeur-de-retour"></a>
### Valeur de retour

int (bool) — 1, si l'élément requis est trouvé et que sa valeur finale correspond à celle spécifiée ; 0 si l'index est invalide, le type ID/element est manquant, ou si le champ n'a pas pris une valeur exacte. La réinitialisation d'une valeur déjà définie réussit également.

Le résultat de la commande est un indicateur numérique : 1 signifie une condition remplie, 0 signifie une condition non remplie. Après var result = command(...) vérifiez si (result != 0) ou if (result == 0). Enregistrez le résultat d'un appel : un appel répété peut effectuer à nouveau l'action ou lire l'état qui a déjà changé.

<a name="entry-api-uo-numgumptextentry-comportement"></a>
### Comportement

- Fonctionne avec les Gumps de serveur actifs. Le sac à dos, la carte, les paramètres et autres fenêtres locales ne sont pas inclus dans cette liste. Un appel lit les données dans le fil de jeu ; différents appels peuvent voir différents états de la liste.
- Modifie l'état local. Les champs et boutons radio cochés sont envoyés suivis de la réponse du bouton.
- La sélection d'un bouton radio désélectionne le bouton radio adjacent du même groupe ; les cases à cocher régulières sont indépendantes.

<a name="entry-api-uo-numgumptextentry-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-numgumptextentry-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.NumGumpTextEntry(0, 33, "500");
UO.Print("NumGumpTextEntry: " + Convert.ToString(result));
```

<a name="entry-api-uo-numgumptextentry-1-définissez-la-valeur-et-vérifiez-le-résultat---script-direct"></a>
#### 1. Définissez la valeur et vérifiez le résultat - script direct

**Paramètres et déroulement de l’exécution :**

- 0 — index de la fenêtre ; 33 — exact TextEntryID ; '500' est la nouvelle valeur. Remplacez 33 par ID de votre gump.

```csharp
var ok = UO.NumGumpTextEntry(0, 33, "500");
if (Truth(ok == 0))
{
    UO.Print("Control missing or value rejected");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-numgumptextentry-2-effacer-la-valeur---fonction-de-script"></a>
#### 2. Effacer la valeur - Fonction de script

**Paramètres et déroulement de l’exécution :**

- '' efface le champ ou le décoche. Le succès du changement est renvoyé, et non la nouvelle valeur du champ.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var ok = UO.NumGumpTextEntry(0, 33, "");
    UO.Print(Convert.ToString(ok));
    return null;
}
```

<a name="entry-api-uo-numgumptextentry-3-remplir-avant-de-répondre---classe-de-script"></a>
#### 3. Remplir avant de répondre - Classe de script

**Paramètres et déroulement de l’exécution :**

- 100 - exemple de confirmation ButtonID du serveur ; il doit être remplacé ID de votre fenêtre. 0 à SendGumpSelect(0,100) est l'index de la fenêtre.
- La réponse peut fermer le gump et modifier les index. envoyé désigne un envoi local, résultat d'une opération non confirmée par le serveur.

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
        if (Truth(UO.NumGumpTextEntry(0, 33, "500")))
        {
            var sent = UO.SendGumpSelect(0, 100);
            UO.Print(Convert.ToString(sent));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-numgumptextentry-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-numgumptextentry-uonumgumptextentrygumpindex-textentryid-value--uonumgumptextentryanyanyany"></a>
#### `UO.NumGumpTextEntry(gumpIndex, textEntryID, value)` — `UO.NumGumpTextEntry(Any,Any,Any)`

**Paramètres:** `gumpIndex` (Any), `textEntryID` (Any), `value` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-5#helper-52edb019b57501d2).
- [`InjectionScript.Runtime.InjectionApiUO.SetIndexedGumpValue`](FR-Runtime-Helpers-4#helper-4a1554e8782dbe71): `SetIndexedGumpValue(Arg(0), "textentry", Arg(1), Text(2))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](FR-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(2)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "numgumptextentry": return SetIndexedGumpValue(Arg(0), "textentry", Arg(1), Text(2));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-objatlayer"></a>

[Українська](UO-Commands-24#entry-api-uo-objatlayer) · [Русский](RU-UO-Commands-24#entry-api-uo-objatlayer) · [English](EN-UO-Commands-18#entry-api-uo-objatlayer) · [Deutsch](DE-UO-Commands-20#entry-api-uo-objatlayer) · [Français](FR-UO-Commands-20#entry-api-uo-objatlayer) · [Italiano](IT-UO-Commands-19#entry-api-uo-objatlayer) · [Español](ES-UO-Commands-19#entry-api-uo-objatlayer) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-objatlayer) · [日本語](JA-UO-Commands-21#entry-api-uo-objatlayer) · [한국어](KO-UO-Commands-20#entry-api-uo-objatlayer)

<a name="entry-api-uo-objatlayer-uoobjatlayer"></a>
## UO.ObjAtLayer

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-objatlayer-signatures-c"></a>
### Signatures C

```csharp
dynamic UO.ObjAtLayer(object? layer);
```

Trouve un élément sur la couche spécifiée de l'équipement de votre propre personnage.

<a name="entry-api-uo-objatlayer-paramètres"></a>
### Paramètres

- `layer` — Un argument obligatoire : le numéro de couche 1..29 ou un nom de chaîne dans la liste ci-dessous. Le numéro 0 et le nom Invalid donnent 0. La casse et les espaces de fin du nom sont ignorés. Un nom de chaîne inconnu provoque une erreur de script ; la chaîne numérique "1" ne remplace pas le nombre 1.

<a name="entry-api-uo-objatlayer-valeur-de-retour"></a>
### Valeur de retour

La forme numérique renvoie int - serial pour l'élément, ou 0 pour une couche vide/invalide. La forme chaîne renvoie string de la forme "0x40001001" si l'élément est trouvé, sinon int 0. Il s'agit du ID de l'article, pas du numéro de couche, du graphic/type ou de la quantité. Métadonnées object ? La forme de chaîne reflète deux types de résultats possibles.

<a name="entry-api-uo-objatlayer-comportement"></a>
### Comportement

- Le modèle client local est lu ; Il n'y a aucune requête au serveur, pas d'attente ni de déplacement.
- Le résultat fait référence au moment de la lecture. Après UO.Wait ou une autre action, l'objet et ses drapeaux peuvent changer.
- Les données de l'équipement self sont vérifiées. L’équipe n’ouvre pas le sac, n’enfile pas l’article et n’envoie pas de demande d’inspection.
- Les nombres en dehors de 1..29 donnent 0 sans conversion modulo 256 ; par exemple, 257 ne peut pas sélectionner la main droite.
- Toutes les couches numériques et noms de chaînes pris en charge :
- 1 OneHanded/Rhand/RightHand; 2 TwoHanded/Lhand/LeftHand; 3 Shoes; 4 Pants; 5 Shirt; 6 Helmet/Hat; 7 Gloves; 8 Ring; 9 Talisman; 10 Necklace/Neck.
- 11 Hair; 12 Waist; 13 Torso; 14 Bracelet/Brace; 15 Face; 16 Beard; 17 Tunic; 18 Earrings/Ear; 19 Arms; 20 Cloak.
- 21 Backpack/Bpack/BackpackLayer; 22 Robe; 23 Skirt; 24 Legs; 25 Mount; 26 ShopBuyRestock/Rstk; 27 ShopBuy/NRstk; 28 ShopSell/Sell; 29 Bank.

<a name="entry-api-uo-objatlayer-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-objatlayer-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

```csharp
object? item = UO.ObjAtLayer("Rhand");
if (item is string serial) UO.Print("Equipped serial: " + serial);
else UO.Print("The layer is empty");
```

<a name="entry-api-uo-objatlayer-1-élément-dans-la-main-droite-par-nom-de-calque---script-direct"></a>
#### 1. Élément dans la main droite par nom de calque - script direct

**Paramètres et déroulement de l’exécution :**

- Rhand sélectionne le calque 1. En cas de succès, la main est une chaîne hexadécimale ; en cas d'absence, le numéro 0.
- Convert.ToString vous permet de générer les deux types possibles. Le résultat ne peut pas être considéré comme le graphic de l'arme.

```csharp
object? hand = UO.ObjAtLayer("Rhand");
if (hand is string serial)
{
    UO.Print("Right hand serial: " + serial);
}
else
{
    UO.Print("Right hand is empty or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-objatlayer-2-propriétés-des-couches-numériques-et-des-éléments---fonction-de-script"></a>
#### 2. Propriétés des couches numériques et des éléments - fonction de script

**Paramètres et déroulement de l’exécution :**

- Le nombre 2 sélectionne TwoHanded. Ce formulaire renvoie toujours int.
- Exists vérifie que l'élément est disponible pour lire ses propriétés. GetGraphic renvoie un type distinct.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var item = UO.ObjAtLayer(2);
    if (Truth(UO.Exists(item)))
    {
        UO.Print("Two-handed layer serial: " + Convert.ToString(item));
        UO.Print("Graphic: " + UO.GetGraphic(item));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-objatlayer-3-récupérez-le-sac-à-dos-et-recherchez-la-couche-invalide---classe-de-script"></a>
#### 3. Récupérez le sac à dos et recherchez la couche invalide - classe de script

**Paramètres et déroulement de l’exécution :**

- 21—couche Backpack ; Le résultat 0 est possible avant le chargement de l'équipement.
- 257 est en dehors de la liste et donne toujours 0. Il ne s'agit pas d'une désignation alternative pour la couche 1.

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
        var bag = UO.ObjAtLayer(21);
        var invalid = UO.ObjAtLayer(257);
        UO.Print("Backpack serial: " + Convert.ToString(bag));
        UO.Print("Invalid layer: " + Convert.ToString(invalid));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-objatlayer-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-objatlayer-uoobjatlayerlayer--uoobjatlayerany"></a>
#### `UO.ObjAtLayer(layer)` — `UO.ObjAtLayer(Any)`

**Paramètres:** `layer` (Any/String)

**Résultat:** `dynamic` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-2#helper-28339a76fe87e261).
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](FR-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(ObjAtLayer(Text(0)))`.
- [`InjectionScript.Runtime.InjectionApiUO.ObjAtLayer`](FR-Runtime-Helpers-E#helper-e3833f35f4752c8a): `ObjAtLayer(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](FR-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ObjAtLayer`](FR-Runtime-Helpers-D#helper-dc85d6b7f60a5bbd): `bridge.ObjAtLayer(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "objatlayer":

                    return new InjectionValue(arguments[0].Kind == InjectionValueKind.String

                        ? GetObject(ObjAtLayer(Text(0))) : bridge.ObjAtLayer(Arg(0)));
```

<a name="entry-api-uo-objatlayer-uoobjatlayerlayer--uoobjatlayerstring"></a>
#### `UO.ObjAtLayer(layer)` — `UO.ObjAtLayer(String)`

**Paramètres:** `layer` (Any/String)

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ObjAtLayer`](FR-Runtime-Helpers-E#helper-e3833f35f4752c8a).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ObjAtLayer`](FR-Runtime-Helpers-D#helper-dc85d6b7f60a5bbd): `bridge.ObjAtLayer(ConvertLayer(layer))`.
- [`InjectionScript.Runtime.InjectionApiUO.ConvertLayer`](FR-Runtime-Helpers-6#helper-690790caec713dac): `ConvertLayer(layer)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public InjectionValue ObjAtLayer(string layer)

        {

            var id = bridge.ObjAtLayer(ConvertLayer(layer));

            if (id == 0)

                return InjectionValue.Zero;



            return new InjectionValue("0x" + id.ToString("X8"));

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-objatlayerex"></a>

[Українська](UO-Commands-24#entry-api-uo-objatlayerex) · [Русский](RU-UO-Commands-24#entry-api-uo-objatlayerex) · [English](EN-UO-Commands-18#entry-api-uo-objatlayerex) · [Deutsch](DE-UO-Commands-20#entry-api-uo-objatlayerex) · [Français](FR-UO-Commands-20#entry-api-uo-objatlayerex) · [Italiano](IT-UO-Commands-19#entry-api-uo-objatlayerex) · [Español](ES-UO-Commands-20#entry-api-uo-objatlayerex) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-objatlayerex) · [日本語](JA-UO-Commands-21#entry-api-uo-objatlayerex) · [한국어](KO-UO-Commands-20#entry-api-uo-objatlayerex)

<a name="entry-api-uo-objatlayerex-uoobjatlayerex"></a>
## UO.ObjAtLayerEx

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-objatlayerex-signatures-c"></a>
### Signatures C

```csharp
int UO.ObjAtLayerEx(object? layerType, object? playerID);
```

Lit un élément/conteneur dans le calque spécifié pour le caractère chargé spécifié.

<a name="entry-api-uo-objatlayerex-paramètres"></a>
### Paramètres

- `layerType` — Numéro numérique de la couche 1..29. Accepte un entier ou une chaîne numérique, telle que 26 ou "0x1A". Les noms de chaînes Rhand/ShopBuyRestock et les constantes de couche nue ne sont pas convertis en nombres ici. Utilisez un numéro.
- `playerID` — Série du personnage/mobile, un nombre, une chaîne hexadécimale ou un nom d'objet résoluble, tel que "self"/"lasttarget". Le Graphique/type de l'article ou le ID du conteneur lui-même ne conviennent pas.

<a name="entry-api-uo-objatlayerex-valeur-de-retour"></a>
### Valeur de retour

int : serial de l'élément/conteneur sur le calque ou 0 si le calque est vide/inconnu, le numéro est invalide ou il n'y a pas de Mobile chargé. Ce n'est pas bool ou un numéro de couche.

<a name="entry-api-uo-objatlayerex-comportement"></a>
### Comportement

- La lecture est locale, sans objectif, achat, ouverture de conteneur et demande de réseau.
- La plage 1..29 est vérifiée. La conversion d'un paramètre de chaîne inapproprié peut provoquer une erreur ; Un nom de calque arbitraire ne doit pas être transmis à la place d'un numéro.
- Un UO.ObjAtLayer distinct est disponible pour un caractère personnalisé avec un nom de couche de chaîne. Ne confondez pas le calque avec world Z, l'index statique ou la coordonnée Gump.

<a name="entry-api-uo-objatlayerex-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-objatlayerex-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.ObjAtLayerEx(26, UO.GetSerial("lasttarget"));
UO.Print("ObjAtLayerEx: " + Convert.ToString(result));
```

<a name="entry-api-uo-objatlayerex-1-recevoir-un-conteneur-de-magasin-et-lister-les-produits---script-direct"></a>
#### 1. Recevoir un conteneur de magasin et lister les produits - script direct

**Paramètres et déroulement de l’exécution :**

- LayerType=26; PlayerID=fournisseur ; boutique — conteneur serial. Pour GetContent, la boutique est transmise, pas le numéro de couche.
- Le tableau est indexé de 0 à la longueur moins 1. Chaque élément est serial. Un tableau vide signifie qu’aucun élément immédiat n’est chargé ; l'achat n'est pas honoré.

```csharp
var vendor = UO.GetSerial("lasttarget");
if (Truth(vendor == "0x00000000"))
{
    UO.Print("Vendor not selected");
    return null;
}
var shop = UO.ObjAtLayerEx(26, vendor);
if (Truth(shop == 0))
{
    UO.Print("ShopBuyRestock container is not loaded");
    return null;
}
UO.Print("Shop container ID: " + Convert.ToString(shop));
var items = UO.GetContent(shop);
var i = 0;
while (Truth(i < ArrayLength(items)))
{
    var item = items[i];
    UO.Print(UO.GetName(item) + " | ID: " + Convert.ToString(item));
    UO.Print("Graphic: " + Convert.ToString(UO.GetType(item)));
    i = i + 1;
}
UO.Print("Loaded entries: " + Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-objatlayerex-2-sélectionnez-les-biens-du-graphic-souhaité-et-comptez-les-unités---fonction-de-script"></a>
#### 2. Sélectionnez les biens du graphic souhaité et comptez les unités - fonction de script

**Paramètres et déroulement de l’exécution :**

- wantedType est graphic et l'élément est ID d'un élément individuel. les piles comptent les enregistrements/piles ; unités ajoute le nombre qu'elles contiennent.
- Il s'agit d'un relevé de la quantité déjà reçue et non du solde garanti par un prochain achat. Il n'y a pas de prix spécifié ici.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var vendor = UO.GetSerial("lasttarget");
    if (Truth(vendor == "0x00000000"))
    {
        UO.Print("Vendor not selected");
        return null;
    }

    var shop = UO.ObjAtLayerEx(26, vendor);
    if (Truth(shop == 0))
    {
        UO.Print("Shop layer is not loaded");
        return null;
    }

    var wantedType = 0x1766;
    var stacks = 0;
    var units = 0;
    var items = UO.GetContent(shop);
    var i = 0;
    while (Truth(i < ArrayLength(items)))
    {
        var item = items[i];
        if (Truth(UO.GetType(item) == wantedType))
        {
            stacks = stacks + 1;
            units = units + UO.GetQuantity(item);
        }

        i = i + 1;
    }

    UO.Print("Stacks: " + Convert.ToString(stacks) + " | Units: " + Convert.ToString(units));
    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-objatlayerex-3-comparez-trois-couches-de-magasin-via-une-procédure-complète---classe-de-script"></a>
#### 3. Comparez trois couches de magasin via une procédure complète - classe de script

**Paramètres et déroulement de l’exécution :**

- ShowVendorLayer est déclaré dans son intégralité. fournisseur - ID NPC, layerNumber - 26/27/28, légende - signature uniquement.
- Les conteneurs peuvent être inconnus du client. 0 est coché avant GetContent : un GetContent(0) explicite reviendrait à demander des objets au sol, ce qui n'est pas obligatoire ici.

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
        var vendor = UO.GetSerial("lasttarget");
        if (Truth(vendor == "0x00000000"))
        {
            UO.Print("Vendor not selected");
            return null;
        }

        ShowVendorLayer(vendor, 26, "ShopBuyRestock / Rstk");
        ShowVendorLayer(vendor, 27, "ShopBuy / NRstk");
        ShowVendorLayer(vendor, 28, "ShopSell / Sell");
        return null;
    }

    void ShowVendorLayer(dynamic vendor, dynamic layerNumber, dynamic caption)
    {
        var container = UO.ObjAtLayerEx(layerNumber, vendor);
        if (Truth(container == 0))
        {
            UO.Print(caption + ": not loaded");
            return;
        }

        var items = UO.GetContent(container);
        UO.Print(caption + " | Container ID: " + Convert.ToString(container));
        UO.Print("Loaded entries: " + Convert.ToString(ArrayLength(items)));
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-objatlayerex-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-objatlayerex-uoobjatlayerexlayertype-playerid--uoobjatlayerexanyany"></a>
#### `UO.ObjAtLayerEx(layerType, playerID)` — `UO.ObjAtLayerEx(Any,Any)`

**Paramètres:** `layerType` (Any), `playerID` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-7#helper-7a35ccd56cf11be0).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ObjAtLayerEx`](FR-Runtime-Helpers-4#helper-4c0cced5e4e97076): `bridge.ObjAtLayerEx(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "objatlayerex": return new InjectionValue(bridge.ObjAtLayerEx(Arg(0), Arg(1)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-obstaclelookahead"></a>

<a name="entry-api-uo-obstaclelookahead-uo-obstaclelookahead"></a>
<a name="entry-api-uo-obstaclelookahead-uoobstaclelookahead"></a>
## UO.ObstacleLookAhead

[Implémentation du point d’entrée](FR-Runtime-Entry-Points#entry-uo-obstaclelookahead)

[Українська](UO-Topic-gameplay-settings#uo-obstaclelookahead) · [English](EN-UO-Topic-gameplay-settings#uo-obstaclelookahead) · [Русский](RU-UO-Topic-gameplay-settings#uo-obstaclelookahead) · [Deutsch](DE-UO-Topic-gameplay-settings#uo-obstaclelookahead) · [Français](FR-UO-Topic-gameplay-settings#uo-obstaclelookahead) · [Italiano](IT-UO-Topic-gameplay-settings#uo-obstaclelookahead) · [Español](ES-UO-Topic-gameplay-settings#uo-obstaclelookahead) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uo-obstaclelookahead) · [日本語](JA-UO-Topic-gameplay-settings#uo-obstaclelookahead) · [한국어](KO-UO-Topic-gameplay-settings#uo-obstaclelookahead)

<a name="entry-api-uo-obstaclelookahead-uo-obstaclelookahead-signatures"></a>
<a name="entry-api-uo-obstaclelookahead-signatures-c"></a>
### Signatures C

```csharp
int UO.ObstacleLookAhead();
void UO.ObstacleLookAhead(int value);
```

<a name="entry-api-uo-obstaclelookahead-uo-obstaclelookahead-purpose"></a>
<a name="entry-api-uo-obstaclelookahead-rôle"></a>
### Rôle

Lire sans argument ; modifier avec un argument — anticipation du trajet.

<a name="entry-api-uo-obstaclelookahead-uo-obstaclelookahead-parameters"></a>
<a name="entry-api-uo-obstaclelookahead-paramètres"></a>
### Paramètres

| Paramètre | Type | Signification |
| --- | --- | --- |
| `value` | `int` | anticipation du trajet. cases du monde. La valeur est bornée à 0…5. |

Aucun paramètre. → getter.

<a name="entry-api-uo-obstaclelookahead-uo-obstaclelookahead-returns"></a>
<a name="entry-api-uo-obstaclelookahead-valeur-renvoyée"></a>
### Valeur renvoyée

`int` — La valeur actuelle ; la lecture ne déclenche aucune action. Le setter ne renvoie rien.

Valeur initiale: `3`.

<a name="entry-api-uo-obstaclelookahead-uo-obstaclelookahead-ownership"></a>
<a name="entry-api-uo-obstaclelookahead-portée"></a>
### Portée

Ce paramètre appartient à l’exécution actuelle du script. Un nouveau lancement copie une fois les valeurs indépendantes du moteur/chat, jamais le Profile graphique. Le setter d’un script ne modifie ni l’interface ni les autres scripts en cours. Les objets nommés, types, ensembles d’équipement, listes Ignore et valeurs globales gardent volontairement leur portée partagée documentée.

Une commande isolée du chat modifie le contexte durable du moteur. Les commandes suivantes lisent cette valeur et les nouveaux lancements la copient ; les scripts déjà actifs conservent leurs valeurs. L’automatisation du chat possède son propre contrôleur, actif après le retour de la commande. L’automatisation graphique a des paramètres distincts.

Voir [état d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings).

<a name="entry-api-uo-obstaclelookahead-uo-obstaclelookahead-behavior"></a>
<a name="entry-api-uo-obstaclelookahead-comportement-réel"></a>
### Comportement réel

Les commandes Step utilisent le planificateur local de contournement borné. La recherche progresse par petites tranches ; un budget 0 désactive les détours. La prochaine case reste vérifiée même avec une anticipation 0. Les routes MoveTo ont leurs propres paramètres explicites.

`InjectionRuntimeState.ObstacleLookAhead → BackNewbieNavigationRoute.IsClearAhead`.

<a name="entry-api-uo-obstaclelookahead-uo-obstaclelookahead-examples"></a>
<a name="entry-api-uo-obstaclelookahead-exemples-autonomes"></a>
### Exemples autonomes

Remplacez les identifiants et noms de démonstration avant l’exécution. Chaque bloc est un fichier `.csx` autonome complet, sans enveloppe cachée.

```csharp
int current = UO.ObstacleLookAhead();
UO.Print("ObstacleLookAhead: " + current);
```

```csharp
UO.AutoNavigateAroundObstacles(true);
UO.ObstacleLookAhead(5);
UO.Print("Look-ahead: " + UO.ObstacleLookAhead());
UO.Print("Step result: " + UO.Step(2, false));
```

<a name="entry-api-uo-obstaclelookahead-uo-obstaclelookahead-chat"></a>
<a name="entry-api-uo-obstaclelookahead-dans-le-chat"></a>
### Dans le chat

Utilisez le préfixe actuel du chat, initialement `,`. Séparez les arguments par des espaces. Une lecture affiche la valeur ; une écriture ne renvoie pas de texte. Bool accepte `true`/`false` ou `1`/`0`. Mettez entre guillemets les chaînes contenant des espaces et l’argument JSON entier. C# et le chat utilisent le même registre natif.

```text
,ObstacleLookAhead
,ObstacleLookAhead 5
```

<a name="entry-api-uo-obstaclelookahead-uo-obstaclelookahead-related"></a>
<a name="entry-api-uo-obstaclelookahead-commandes-associées"></a>
### Commandes associées

[État d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings) · [UO.AutoNavigateAroundObstacles](FR-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) · [UO.ObstacleScanDistance](FR-UO-Topic-gameplay-settings#uo-obstaclescandistance)


<a name="entry-api-uo-obstaclescandistance"></a>

<a name="entry-api-uo-obstaclescandistance-uo-obstaclescandistance"></a>
<a name="entry-api-uo-obstaclescandistance-uoobstaclescandistance"></a>
## UO.ObstacleScanDistance

[Implémentation du point d’entrée](FR-Runtime-Entry-Points#entry-uo-obstaclescandistance)

[Українська](UO-Topic-gameplay-settings#uo-obstaclescandistance) · [English](EN-UO-Topic-gameplay-settings#uo-obstaclescandistance) · [Русский](RU-UO-Topic-gameplay-settings#uo-obstaclescandistance) · [Deutsch](DE-UO-Topic-gameplay-settings#uo-obstaclescandistance) · [Français](FR-UO-Topic-gameplay-settings#uo-obstaclescandistance) · [Italiano](IT-UO-Topic-gameplay-settings#uo-obstaclescandistance) · [Español](ES-UO-Topic-gameplay-settings#uo-obstaclescandistance) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uo-obstaclescandistance) · [日本語](JA-UO-Topic-gameplay-settings#uo-obstaclescandistance) · [한국어](KO-UO-Topic-gameplay-settings#uo-obstaclescandistance)

<a name="entry-api-uo-obstaclescandistance-uo-obstaclescandistance-signatures"></a>
<a name="entry-api-uo-obstaclescandistance-signatures-c"></a>
### Signatures C

```csharp
int UO.ObstacleScanDistance();
void UO.ObstacleScanDistance(int value);
```

<a name="entry-api-uo-obstaclescandistance-uo-obstaclescandistance-purpose"></a>
<a name="entry-api-uo-obstaclescandistance-rôle"></a>
### Rôle

Lire sans argument ; modifier avec un argument — budget latéral de contournement.

<a name="entry-api-uo-obstaclescandistance-uo-obstaclescandistance-parameters"></a>
<a name="entry-api-uo-obstaclescandistance-paramètres"></a>
### Paramètres

| Paramètre | Type | Signification |
| --- | --- | --- |
| `value` | `int` | budget latéral de contournement. cases du monde. La valeur est bornée à 0…5. |

Aucun paramètre. → getter.

<a name="entry-api-uo-obstaclescandistance-uo-obstaclescandistance-returns"></a>
<a name="entry-api-uo-obstaclescandistance-valeur-renvoyée"></a>
### Valeur renvoyée

`int` — La valeur actuelle ; la lecture ne déclenche aucune action. Le setter ne renvoie rien.

Valeur initiale: `2`.

<a name="entry-api-uo-obstaclescandistance-uo-obstaclescandistance-ownership"></a>
<a name="entry-api-uo-obstaclescandistance-portée"></a>
### Portée

Ce paramètre appartient à l’exécution actuelle du script. Un nouveau lancement copie une fois les valeurs indépendantes du moteur/chat, jamais le Profile graphique. Le setter d’un script ne modifie ni l’interface ni les autres scripts en cours. Les objets nommés, types, ensembles d’équipement, listes Ignore et valeurs globales gardent volontairement leur portée partagée documentée.

Une commande isolée du chat modifie le contexte durable du moteur. Les commandes suivantes lisent cette valeur et les nouveaux lancements la copient ; les scripts déjà actifs conservent leurs valeurs. L’automatisation du chat possède son propre contrôleur, actif après le retour de la commande. L’automatisation graphique a des paramètres distincts.

Voir [état d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings).

<a name="entry-api-uo-obstaclescandistance-uo-obstaclescandistance-behavior"></a>
<a name="entry-api-uo-obstaclescandistance-comportement-réel"></a>
### Comportement réel

Les commandes Step utilisent le planificateur local de contournement borné. La recherche progresse par petites tranches ; un budget 0 désactive les détours. La prochaine case reste vérifiée même avec une anticipation 0. Les routes MoveTo ont leurs propres paramètres explicites.

`InjectionRuntimeState.ObstacleScanDistance → bounded Step detour planner`.

<a name="entry-api-uo-obstaclescandistance-uo-obstaclescandistance-examples"></a>
<a name="entry-api-uo-obstaclescandistance-exemples-autonomes"></a>
### Exemples autonomes

Remplacez les identifiants et noms de démonstration avant l’exécution. Chaque bloc est un fichier `.csx` autonome complet, sans enveloppe cachée.

```csharp
int current = UO.ObstacleScanDistance();
UO.Print("ObstacleScanDistance: " + current);
```

```csharp
UO.AutoNavigateAroundObstacles(true);
UO.ObstacleScanDistance(0);
UO.Print("No detour search: " + UO.ObstacleScanDistance());
UO.ObstacleScanDistance(3);
UO.Print("Lateral budget: " + UO.ObstacleScanDistance());
```

<a name="entry-api-uo-obstaclescandistance-uo-obstaclescandistance-chat"></a>
<a name="entry-api-uo-obstaclescandistance-dans-le-chat"></a>
### Dans le chat

Utilisez le préfixe actuel du chat, initialement `,`. Séparez les arguments par des espaces. Une lecture affiche la valeur ; une écriture ne renvoie pas de texte. Bool accepte `true`/`false` ou `1`/`0`. Mettez entre guillemets les chaînes contenant des espaces et l’argument JSON entier. C# et le chat utilisent le même registre natif.

```text
,ObstacleScanDistance
,ObstacleScanDistance 3
```

<a name="entry-api-uo-obstaclescandistance-uo-obstaclescandistance-related"></a>
<a name="entry-api-uo-obstaclescandistance-commandes-associées"></a>
### Commandes associées

[État d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings) · [UO.AutoNavigateAroundObstacles](FR-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) · [UO.ObstacleLookAhead](FR-UO-Topic-gameplay-settings#uo-obstaclelookahead)


<a name="entry-api-uo-online"></a>

[Українська](UO-Commands-24#entry-api-uo-online) · [Русский](RU-UO-Commands-24#entry-api-uo-online) · [English](EN-UO-Commands-18#entry-api-uo-online) · [Deutsch](DE-UO-Commands-20#entry-api-uo-online) · [Français](FR-UO-Commands-20#entry-api-uo-online) · [Italiano](IT-UO-Commands-20#entry-api-uo-online) · [Español](ES-UO-Commands-20#entry-api-uo-online) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-online) · [日本語](JA-UO-Commands-22#entry-api-uo-online) · [한국어](KO-UO-Commands-20#entry-api-uo-online)

<a name="entry-api-uo-online-uoonline"></a>
## UO.Online

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-online-signatures-c"></a>
### Signatures C

```csharp
int UO.Online();
```

Vérifie si la session en cours est dans le monde du jeu et si sa connexion au jeu est ouverte. À utiliser avant une action de personnage ou en attendant l'entrée.

<a name="entry-api-uo-online-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="entry-api-uo-online-valeur-de-retour"></a>
### Valeur de retour

int. 1 - il y a un joueur, une carte chargée et une prise de jeu active en même temps ; sinon 0. Une fenêtre client ouverte, une liste de caractères ou une connexion TCP lors de la phase de connexion ne signifie pas 1. Indicateur numérique int : 1 (condition remplie), 0 (condition non remplie). Il s'agit d'un indicateur numérique : dans C#, vérifiez le résultat != 0 ou le résultat == 0. La comparaison directe de int avec true/false et if (résultat) n'est pas autorisée.

Le résultat de la commande est un indicateur numérique : 1 signifie une condition remplie, 0 signifie une condition non remplie. Après var result = command(...) vérifiez si (result != 0) ou if (result == 0). Enregistrez le résultat d'un appel : un appel répété peut effectuer à nouveau l'action ou lire l'état qui a déjà changé.

<a name="entry-api-uo-online-comportement"></a>
### Comportement

- Il n'y a pas de paramètres : serial, type, nom du personnage et IP ne peuvent pas être transférés. UO.Online(), UO.Connected() et UO.IsOnline() vérifient la même chose. Il s'agit de l'état du propriétaire de session donné, et non d'un autre profil de gestionnaire.
- La commande lit uniquement l'état local. Il n'envoie pas de ping, ne se connecte pas, ne fait pas de pause et ne vérifie pas la disponibilité d'Internet. Après lecture, la connexion peut changer ; 1 ne garantit pas le succès de l'action suivante.
- UO.Wait prend des millisecondes. La pause automatique en cas de perte de connexion et la pause manuelle retardent l'exécution des exemples : la vérification du délai d'attente ne se poursuivra qu'après la suppression de la pause. Ces commandes ne se réactivent pas et ne permettent pas la reconnexion automatique.

<a name="entry-api-uo-online-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-online-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.Online();
UO.Print("Online: " + Convert.ToString(result));
```

<a name="entry-api-uo-online-1-nexécutez-pas-la-compétence-de-jeu-hors-ligne---script-direct"></a>
#### 1. N'exécutez pas la compétence de jeu hors ligne - script direct

**Paramètres et déroulement de l’exécution :**

- false est équivalent à 0. return termine Main à UseSkill. Le masquage est le seul paramètre de UseSkill, le nom de la compétence. Avec 1 le script demande uniquement d'utiliser la compétence ; le résultat dépend de l'état du personnage et du serveur.
- La commande lit uniquement l'état local. Il n'envoie pas de ping, ne se connecte pas, ne fait pas de pause et ne vérifie pas la disponibilité d'Internet. Après lecture, la connexion peut changer ; 1 ne garantit pas le succès de l'action suivante.

```csharp
if (Truth(Truth(UO.Online()) == false))
{
    return null;
}
UO.UseSkill("Hiding");

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-online-2-demander-une-connexion-en-labsence-de-connexion---fonction-script"></a>
#### 2. Demander une connexion en l'absence de connexion - fonction script

**Paramètres et déroulement de l’exécution :**

- La comparaison avec 0 vérifie la connexion actuelle, pas le paramètre de reconnexion automatique. Connect sans arguments utilise les paramètres enregistrés et n'attend pas la fin de la connexion. La répétition d'une commande lors d'une connexion déjà démarrée ne doit pas créer de deuxième session.
- La commande lit uniquement l'état local. Il n'envoie pas de ping, ne se connecte pas, ne fait pas de pause et ne vérifie pas la disponibilité d'Internet. Après lecture, la connexion peut changer ; 1 ne garantit pas le succès de l'action suivante.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Online() == 0))
    {
        UO.Connect();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-online-3-attendez-que-le-monde-soit-prêt-avec-une-limite-de-temps---classe-de-scénario"></a>
#### 3. Attendez que le monde soit prêt avec une limite de temps - classe de scénario

**Paramètres et déroulement de l’exécution :**

- WaitForWorld(timeoutMs) est une fonction définie par l'utilisateur entièrement affichée, pas une commande intégrée. 5000 — budget en ms, UO.Wait(50) — intervalle de contrôle. Une valeur négative donne false ; 0 ne permet qu'un monde tout fait. Timer mesure les secondes, donc la différence est multipliée par 1000. La pause automatique doit être désactivée à l'avance, sinon Main quitte. La fonction n'appelle pas Connect et n'annule pas l'entrée démarrée à l'expiration du délai.
- La commande lit uniquement l'état local. Il n'envoie pas de ping, ne se connecte pas, ne fait pas de pause et ne vérifie pas la disponibilité d'Internet. Après lecture, la connexion peut changer ; 1 ne garantit pas le succès de l'action suivante.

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
        if (Truth(UO.GetPauseScriptOnDisconnectStatus()))
        {
            return null;
        }

        if (Truth(await WaitForWorld(5000)))
        {
            UO.UseSkill("Hiding");
        }

        return null;
    }

    async Task<dynamic> WaitForWorld(dynamic timeoutMs)
    {
        if (Truth(timeoutMs < 0))
        {
            return false;
        }

        var started = Environment.TickCount;
        while (!(Truth(UO.Online())))
        {
            if (Truth((Environment.TickCount - started) * 1000.0 >= timeoutMs))
            {
                return false;
            }

            await Delay(50);
        }

        return true;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-online-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-online-uoonline--uoonline"></a>
#### `UO.Online()` — `UO.Online()`

**Paramètres:** Aucun paramètre.

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Online]`](FR-Runtime-Helpers-C#helper-ca87f1a438835003).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsOnline`](FR-Runtime-Helpers-C#helper-c5014b34d35385e7): `bridge.IsOnline()`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
() => bridge.IsOnline()
```

**Création de l’API:** Ces fonctions enregistrent l’API. Elles ne sont pas exécutées à nouveau pour chaque appel de commande.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](FR-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-opendoor"></a>

<a name="entry-api-uo-opendoor-uoopendoor"></a>
## UO.OpenDoor

[Українська](UO-Topic-movement-Part-2#uo-opendoor) · [Русский](RU-UO-Topic-movement-Part-2#uo-opendoor) · [English](EN-UO-Topic-movement-Part-2#uo-opendoor) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-opendoor) · [Français](FR-UO-Topic-movement-Part-2#uo-opendoor) · [Italiano](IT-UO-Topic-movement-Part-2#uo-opendoor) · [Español](ES-UO-Topic-movement-Part-2#uo-opendoor) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-opendoor) · [日本語](JA-UO-Topic-movement-Part-2#uo-opendoor) · [한국어](KO-UO-Topic-movement-Part-2#uo-opendoor)

<a name="entry-api-uo-opendoor-uo-opendoor-signatures-c"></a>
<a name="entry-api-uo-opendoor-signatures-c"></a>
### Signatures C

```csharp
void UO.OpenDoor();
```

Demande que la porte soit ouverte pour le personnage.

<a name="entry-api-uo-opendoor-uo-opendoor-paramètres"></a>
<a name="entry-api-uo-opendoor-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="entry-api-uo-opendoor-uo-opendoor-valeur-de-retour"></a>
<a name="entry-api-uo-opendoor-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

<a name="entry-api-uo-opendoor-uo-opendoor-comportement"></a>
<a name="entry-api-uo-opendoor-comportement"></a>
### Comportement

- OpenDoor appelle GameActions.OpenDoor via Invoke. La porte série n'est pas acceptée ; les règles de recherche et de découverte appartiennent à GameActions/server.
- Dans les exemples, UO.Wait spécifie uniquement une pause de script ; la fin de la pause ne prouve pas que le serveur a complété la requête.

<a name="entry-api-uo-opendoor-uo-opendoor-scripts-c-autonomes"></a>
<a name="entry-api-uo-opendoor-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-opendoor-uo-opendoor-exemple-simple"></a>
<a name="entry-api-uo-opendoor-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.OpenDoor");
UO.OpenDoor();
```

<a name="entry-api-uo-opendoor-uo-opendoor-1-appel-direct---script-direct"></a>
<a name="entry-api-uo-opendoor-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Demande que la porte soit ouverte pour le personnage.

```csharp
UO.OpenDoor();
```

<a name="entry-api-uo-opendoor-uo-opendoor-2-option-explicite---fonction-de-script"></a>
<a name="entry-api-uo-opendoor-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- OpenDoor appelle GameActions.OpenDoor via Invoke. La porte série n'est pas acceptée ; les règles de recherche et de découverte appartiennent à GameActions/server.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.IsOnline()))
    {
        UO.OpenDoor();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-opendoor-uo-opendoor-3-fonction-dassistance-complète---classe-de-script"></a>
<a name="entry-api-uo-opendoor-3-fonction-dassistance-complète---classe-de-script"></a>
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
        UO.OpenDoor();
        UO.Wait(250);
        UO.Print("Door request sent");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-opendoor-uo-opendoor-implémentation-de-la-commande"></a>
<a name="entry-api-uo-opendoor-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-opendoor-uo-opendoor-uoopendoor--uoopendoor"></a>
<a name="entry-api-uo-opendoor-uoopendoor--uoopendoor"></a>
#### `UO.OpenDoor()` — `UO.OpenDoor()`

**Paramètres:** Aucun paramètre.

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](FR-Runtime-Helpers-C#helper-c0d3da23d94e3998).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.OpenDoor`](FR-Runtime-Helpers-D#helper-ddf8ee58689cc375): `bridge.OpenDoor()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "opendoor": bridge.OpenDoor(); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---


<a name="entry-api-uo-paralyzed"></a>

[Українська](UO-Commands-24#entry-api-uo-paralyzed) · [Русский](RU-UO-Commands-24#entry-api-uo-paralyzed) · [English](EN-UO-Commands-19#entry-api-uo-paralyzed) · [Deutsch](DE-UO-Commands-20#entry-api-uo-paralyzed) · [Français](FR-UO-Commands-20#entry-api-uo-paralyzed) · [Italiano](IT-UO-Commands-20#entry-api-uo-paralyzed) · [Español](ES-UO-Commands-20#entry-api-uo-paralyzed) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-paralyzed) · [日本語](JA-UO-Commands-22#entry-api-uo-paralyzed) · [한국어](KO-UO-Commands-20#entry-api-uo-paralyzed)

<a name="entry-api-uo-paralyzed-uoparalyzed"></a>
## UO.Paralyzed

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-paralyzed-signatures-c"></a>
### Signatures C

```csharp
int UO.Paralyzed();
int UO.Paralyzed(object? value);
```

Vérifie l'indicateur de paralysie du personnage connu du client.

<a name="entry-api-uo-paralyzed-paramètres"></a>
### Paramètres

- `value` - Facultatif serial/ID mobile : nombre, chaîne hexadécimale, self, lasttarget ou autre nom d'objet standard ou nom AddObject. Ce n'est pas graphic/type. Sans argument, self est utilisé. Le nom inconnu est résolu dans 0 ; la cible ne s'ouvre pas.

<a name="entry-api-uo-paralyzed-valeur-de-retour"></a>
### Valeur de retour

Indicateur numérique int : 1 (condition remplie) - mobile chargé a l'indicateur IsParalyzed ; 0 (condition non remplie) - aucun indicateur, mobile inconnu, supprimé ou l'objet est un élément. Ce n'est pas une période de paralysie et ne garantit pas la capacité de se déplacer avec un résultat de 0.

<a name="entry-api-uo-paralyzed-comportement"></a>
### Comportement

- Utilisez Paralyzed pour vérifier le drapeau de paralysie. Les options Is/Get, GetParalisa, Frozen et GetLocked lisent le même indicateur.
- La commande lit uniquement les données locales. Il n'applique ni ne supprime la paralysie, n'attend pas sa fin et n'envoie pas de demande de mise à jour au serveur.
- Le résultat de cette commande est de type int : utilisez if (value != 0) ou if (value == 0). Les comparaisons directes avec true/false et if (valeur) dans C# ne sont pas autorisées. La valeur préserve la signification du drapeau, pas la quantité ou ID.

<a name="entry-api-uo-paralyzed-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-paralyzed-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.Paralyzed();
UO.Print("Paralyzed: " + Convert.ToString(result));
```

<a name="entry-api-uo-paralyzed-1-testez-vous-via-true---script-direct"></a>
#### 1. Testez-vous via true - script direct

**Paramètres et déroulement de l’exécution :**

- Les parenthèses vides sélectionnent self. state stocke un instantané du drapeau ; true est la constante numérique 1.
- Un résultat de false n'exclut pas un mur, un manque d'endurance ou toute autre raison d'arrêt.

```csharp
var state = UO.Paralyzed();
if (Truth(Truth(state) == true))
{
    UO.Print("Paralysis flag is set");
}
else
{
    UO.Print("Paralysis flag is absent or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-paralyzed-2-vérifier-le-mobile-sélectionné---fonction-de-script"></a>
#### 2. Vérifier le mobile sélectionné - fonction de script

**Paramètres et déroulement de l’exécution :**

- target stocke la chaîne hexadécimale serial de la dernière cible. IsNpc vérifie qu'il s'agit du mobile chargé, y compris les joueurs.
- La commande avec l'argument lit target. Elle ne choisit pas de nouveau personnage et ne change pas lasttarget.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.Paralyzed(target);
        UO.Print("Selected mobile paralysis 1/0: " + Convert.ToString(state));
    }
    else
    {
        UO.Print("No loaded mobile selected");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-paralyzed-3-attente-limitée-pour-la-levée-de-la-paralysie---classe-de-scénario"></a>
#### 3. Attente limitée pour la levée de la paralysie - classe de scénario

**Paramètres et déroulement de l’exécution :**

- Pas plus de 10 pauses pendant 100 ms. Chaque appel sans argument lit à nouveau self.
- Après le cycle, la présence de self est vérifiée séparément. Il s'agit d'une observation pendant environ une seconde plus l'exécution des commandes, et non d'une suppression garantie de la paralysie.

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
        while (Truth(Truth(UO.Paralyzed()) == true) && Truth(attempts < 10))
        {
            await Delay(100);
            attempts = attempts + 1;
        }

        if (Truth(UO.IsNPC("self")))
        {
            if (Truth(Truth(UO.Paralyzed()) == false))
            {
                UO.Print("Paralysis flag is clear");
            }
            else
            {
                UO.Print("Still paralyzed");
            }
        }
        else
        {
            UO.Print("Self is unavailable");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-paralyzed-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-paralyzed-uoparalyzed--uoparalyzed"></a>
#### `UO.Paralyzed()` — `UO.Paralyzed()`

**Paramètres:** Aucun paramètre.

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-5#helper-54eaf71af84ac0d0).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](FR-Runtime-Helpers-7#helper-7a1aaaf8940159a3): `bridge.GetLocked(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](FR-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "paralyzed": return new InjectionValue(bridge.GetLocked(bridge.Self));
```

<a name="entry-api-uo-paralyzed-uoparalyzedvalue--uoparalyzedany"></a>
#### `UO.Paralyzed(value)` — `UO.Paralyzed(Any)`

**Paramètres:** `value` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Paralyzed]`](FR-Runtime-Helpers-A#helper-ae0a936722d56b88).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](FR-Runtime-Helpers-3#helper-3af2b32770c25baa).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](FR-Runtime-Helpers-7#helper-7a1aaaf8940159a3): `bridge.GetLocked(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](FR-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
serial => bridge.GetLocked(serial)
```

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

**Création de l’API:** Ces fonctions enregistrent l’API. Elles ne sont pas exécutées à nouveau pour chaque appel de commande.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](FR-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-partyacceptinvite"></a>

[Українська](UO-Commands-24#entry-api-uo-partyacceptinvite) · [Русский](RU-UO-Commands-24#entry-api-uo-partyacceptinvite) · [English](EN-UO-Commands-19#entry-api-uo-partyacceptinvite) · [Deutsch](DE-UO-Commands-20#entry-api-uo-partyacceptinvite) · [Français](FR-UO-Commands-20#entry-api-uo-partyacceptinvite) · [Italiano](IT-UO-Commands-20#entry-api-uo-partyacceptinvite) · [Español](ES-UO-Commands-20#entry-api-uo-partyacceptinvite) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-partyacceptinvite) · [日本語](JA-UO-Commands-22#entry-api-uo-partyacceptinvite) · [한국어](KO-UO-Commands-20#entry-api-uo-partyacceptinvite)

<a name="entry-api-uo-partyacceptinvite-uopartyacceptinvite"></a>
## UO.PartyAcceptInvite

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-partyacceptinvite-signatures-c"></a>
### Signatures C

```csharp
void UO.PartyAcceptInvite();
```

Accepte l'invitation enregistrée au groupe.

<a name="entry-api-uo-partyacceptinvite-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="entry-api-uo-partyacceptinvite-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

<a name="entry-api-uo-partyacceptinvite-comportement"></a>
### Comportement

- PartyAcceptInvite si Party.Inviter est différent de zéro, envoie RequestPartyAccept, attribue localement Leader=Inviter et efface Inviter. Sans invitation, il n’y a pas d’action.
- Dans les exemples, UO.Wait spécifie uniquement une pause de script ; la fin de la pause ne prouve pas que le serveur a complété la requête.

<a name="entry-api-uo-partyacceptinvite-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-partyacceptinvite-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.PartyAcceptInvite");
UO.PartyAcceptInvite();
```

<a name="entry-api-uo-partyacceptinvite-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Accepte l'invitation enregistrée au groupe.

```csharp
UO.PartyAcceptInvite();
```

<a name="entry-api-uo-partyacceptinvite-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- PartyAcceptInvite si Party.Inviter est différent de zéro, envoie RequestPartyAccept, attribue localement Leader=Inviter et efface Inviter. Sans invitation, il n’y a pas d’action.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.PartyAcceptInvite();
    UO.Print(UO.InParty());
    return null;
}
```

<a name="entry-api-uo-partyacceptinvite-3-fonction-dassistance-complète---classe-de-script"></a>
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
        UO.PartyAcceptInvite();
        UO.Wait(500);
        UO.Print(UO.GetArrayLength(UO.PartyMembersList()));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-partyacceptinvite-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-partyacceptinvite-uopartyacceptinvite--uopartyacceptinvite"></a>
#### `UO.PartyAcceptInvite()` — `UO.PartyAcceptInvite()`

**Paramètres:** Aucun paramètre.

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-7#helper-7e84cbf9516be394).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyAcceptInvite`](FR-Runtime-Helpers-2#helper-27205c40bd7c2bd4): `bridge.PartyAcceptInvite()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "partyacceptinvite": bridge.PartyAcceptInvite(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-partycanlootme"></a>

[Українська](UO-Commands-24#entry-api-uo-partycanlootme) · [Русский](RU-UO-Commands-24#entry-api-uo-partycanlootme) · [English](EN-UO-Commands-19#entry-api-uo-partycanlootme) · [Deutsch](DE-UO-Commands-20#entry-api-uo-partycanlootme) · [Français](FR-UO-Commands-20#entry-api-uo-partycanlootme) · [Italiano](IT-UO-Commands-20#entry-api-uo-partycanlootme) · [Español](ES-UO-Commands-20#entry-api-uo-partycanlootme) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-partycanlootme) · [日本語](JA-UO-Commands-22#entry-api-uo-partycanlootme) · [한국어](KO-UO-Commands-20#entry-api-uo-partycanlootme)

<a name="entry-api-uo-partycanlootme-uopartycanlootme"></a>
## UO.PartyCanLootMe

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-partycanlootme-signatures-c"></a>
### Signatures C

```csharp
void UO.PartyCanLootMe(object? value);
```

Change si les membres du groupe sont autorisés à retirer des objets d'un cadavre.

<a name="entry-api-uo-partycanlootme-paramètres"></a>
### Paramètres

- `value` - 0 s'éteint ; tout entier non nul inclut.

<a name="entry-api-uo-partycanlootme-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

<a name="entry-api-uo-partycanlootme-comportement"></a>
### Comportement

- PartyCanLoot définit localement Party.CanLoot et appelle RequestPartyLootState (activé). La valeur non nulle s'active, 0 s'éteint. Le serveur vérifie toujours les règles.
- Bridge envoie la requête sur le flux du jeu. Les règles du serveur s'appliquent ; Il n’y a pas d’attente de confirmation intégrée.

<a name="entry-api-uo-partycanlootme-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-partycanlootme-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.PartyCanLootMe");
UO.PartyCanLootMe(1);
```

<a name="entry-api-uo-partycanlootme-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Change si les membres du groupe sont autorisés à retirer des objets d'un cadavre.

```csharp
UO.PartyCanLootMe(1);
```

<a name="entry-api-uo-partycanlootme-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- PartyCanLoot définit localement Party.CanLoot et appelle RequestPartyLootState (activé). La valeur non nulle s'active, 0 s'éteint. Le serveur vérifie toujours les règles.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.PartyCanLootMe(0);
    return null;
}
```

<a name="entry-api-uo-partycanlootme-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Bridge envoie la requête sur le flux du jeu. Les règles du serveur s'appliquent ; Il n’y a pas d’attente de confirmation intégrée.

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
        ApplyMode(1);
        return null;
    }

    void ApplyMode(dynamic mode)
    {
        UO.PartyCanLootMe(mode);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-partycanlootme-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-partycanlootme-uopartycanlootmevalue--uopartycanlootmeany"></a>
#### `UO.PartyCanLootMe(value)` — `UO.PartyCanLootMe(Any)`

**Paramètres:** `value` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-8#helper-8e3b20d44576e177).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyCanLoot`](FR-Runtime-Helpers-1#helper-1f2ec060ab360d7d): `bridge.PartyCanLoot(Arg(0) != 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "partycanlootme": bridge.PartyCanLoot(Arg(0) != 0); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-partydeclineinvite"></a>

[Українська](UO-Commands-24#entry-api-uo-partydeclineinvite) · [Русский](RU-UO-Commands-24#entry-api-uo-partydeclineinvite) · [English](EN-UO-Commands-19#entry-api-uo-partydeclineinvite) · [Deutsch](DE-UO-Commands-20#entry-api-uo-partydeclineinvite) · [Français](FR-UO-Commands-20#entry-api-uo-partydeclineinvite) · [Italiano](IT-UO-Commands-20#entry-api-uo-partydeclineinvite) · [Español](ES-UO-Commands-20#entry-api-uo-partydeclineinvite) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-partydeclineinvite) · [日本語](JA-UO-Commands-22#entry-api-uo-partydeclineinvite) · [한국어](KO-UO-Commands-20#entry-api-uo-partydeclineinvite)

<a name="entry-api-uo-partydeclineinvite-uopartydeclineinvite"></a>
## UO.PartyDeclineInvite

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-partydeclineinvite-signatures-c"></a>
### Signatures C

```csharp
void UO.PartyDeclineInvite();
```

Refuse une invitation de groupe enregistrée.

<a name="entry-api-uo-partydeclineinvite-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="entry-api-uo-partydeclineinvite-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

<a name="entry-api-uo-partydeclineinvite-comportement"></a>
### Comportement

- PartyDeclineInvite si Party.Inviter est différent de zéro, envoie Send_PartyDecline et efface Inviter. Sans invitation, il n’y a pas d’action.
- Dans les exemples, UO.Wait spécifie uniquement une pause de script ; la fin de la pause ne prouve pas que le serveur a complété la requête.

<a name="entry-api-uo-partydeclineinvite-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-partydeclineinvite-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.PartyDeclineInvite");
UO.PartyDeclineInvite();
```

<a name="entry-api-uo-partydeclineinvite-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Refuse une invitation de groupe enregistrée.

```csharp
UO.PartyDeclineInvite();
```

<a name="entry-api-uo-partydeclineinvite-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- PartyDeclineInvite si Party.Inviter est différent de zéro, envoie Send_PartyDecline et efface Inviter. Sans invitation, il n’y a pas d’action.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.PartyDeclineInvite();
    UO.Print(UO.InParty());
    return null;
}
```

<a name="entry-api-uo-partydeclineinvite-3-fonction-dassistance-complète---classe-de-script"></a>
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
        UO.PartyDeclineInvite();
        UO.Wait(500);
        UO.Print(UO.GetArrayLength(UO.PartyMembersList()));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-partydeclineinvite-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-partydeclineinvite-uopartydeclineinvite--uopartydeclineinvite"></a>
#### `UO.PartyDeclineInvite()` — `UO.PartyDeclineInvite()`

**Paramètres:** Aucun paramètre.

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-7#helper-7ce7397bff30c9c4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyDeclineInvite`](FR-Runtime-Helpers-4#helper-4dd2b45d8ec7b8b8): `bridge.PartyDeclineInvite()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "partydeclineinvite": bridge.PartyDeclineInvite(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-partyleave"></a>

[Українська](UO-Commands-24#entry-api-uo-partyleave) · [Русский](RU-UO-Commands-24#entry-api-uo-partyleave) · [English](EN-UO-Commands-19#entry-api-uo-partyleave) · [Deutsch](DE-UO-Commands-20#entry-api-uo-partyleave) · [Français](FR-UO-Commands-20#entry-api-uo-partyleave) · [Italiano](IT-UO-Commands-20#entry-api-uo-partyleave) · [Español](ES-UO-Commands-20#entry-api-uo-partyleave) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-partyleave) · [日本語](JA-UO-Commands-22#entry-api-uo-partyleave) · [한국어](KO-UO-Commands-20#entry-api-uo-partyleave)

<a name="entry-api-uo-partyleave-uopartyleave"></a>
## UO.PartyLeave

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-partyleave-signatures-c"></a>
### Signatures C

```csharp
void UO.PartyLeave();
```

Demande au personnage actuel de quitter le groupe.

<a name="entry-api-uo-partyleave-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="entry-api-uo-partyleave-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

<a name="entry-api-uo-partyleave-comportement"></a>
### Comportement

- PartyLeave s'il y a un Joueur, appelle GameActions.RequestPartyQuit(_world.Player) ; sans Player, il n'envoie rien.
- Dans les exemples, UO.Wait spécifie uniquement une pause de script ; la fin de la pause ne prouve pas que le serveur a complété la requête.

<a name="entry-api-uo-partyleave-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-partyleave-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.PartyLeave");
UO.PartyLeave();
```

<a name="entry-api-uo-partyleave-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Demande au personnage actuel de quitter le groupe.

```csharp
UO.PartyLeave();
```

<a name="entry-api-uo-partyleave-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- PartyLeave s'il y a un Joueur, appelle GameActions.RequestPartyQuit(_world.Player) ; sans Player, il n'envoie rien.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.InParty()))
    {
        UO.PartyLeave();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-partyleave-3-fonction-dassistance-complète---classe-de-script"></a>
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
        UO.PartyLeave();
        UO.Wait(500);
        UO.Print(UO.InParty());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-partyleave-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-partyleave-uopartyleave--uopartyleave"></a>
#### `UO.PartyLeave()` — `UO.PartyLeave()`

**Paramètres:** Aucun paramètre.

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-7#helper-7753cf59007b65e8).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyLeave`](FR-Runtime-Helpers-E#helper-ec77b11e3257b27d): `bridge.PartyLeave()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "partyleave": bridge.PartyLeave(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-partymemberslist"></a>

[Українська](UO-Commands-24#entry-api-uo-partymemberslist) · [Русский](RU-UO-Commands-24#entry-api-uo-partymemberslist) · [English](EN-UO-Commands-19#entry-api-uo-partymemberslist) · [Deutsch](DE-UO-Commands-20#entry-api-uo-partymemberslist) · [Français](FR-UO-Commands-20#entry-api-uo-partymemberslist) · [Italiano](IT-UO-Commands-20#entry-api-uo-partymemberslist) · [Español](ES-UO-Commands-20#entry-api-uo-partymemberslist) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-partymemberslist) · [日本語](JA-UO-Commands-22#entry-api-uo-partymemberslist) · [한국어](KO-UO-Commands-20#entry-api-uo-partymemberslist)

<a name="entry-api-uo-partymemberslist-uopartymemberslist"></a>
## UO.PartyMembersList

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-partymemberslist-signatures-c"></a>
### Signatures C

```csharp
dynamic UO.PartyMembersList();
```

Bridge filtre les entrées Party.Members non vides et les stocke serial dans l'ordre de la liste.

<a name="entry-api-uo-partymemberslist-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="entry-api-uo-partymemberslist-valeur-de-retour"></a>
### Valeur de retour

Regroupez les membres int serial du Party.Members local. Les entrées vides/Serial=0 sont exclues. Le tableau est peut-être vide.

<a name="entry-api-uo-partymemberslist-comportement"></a>
### Comportement

- Bridge filtre les entrées Party.Members non vides et les stocke serial dans l'ordre de la liste. L'appel ne met pas à jour le groupe depuis le serveur et n'invite pas de membres.
- Lit l'état local actuel. Il n’y a pas de package, de cible ou de mise à jour automatique ; les lectures individuelles peuvent voir différents états.

<a name="entry-api-uo-partymemberslist-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-partymemberslist-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.PartyMembersList();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-partymemberslist-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Bridge filtre les entrées Party.Members non vides et les stocke serial dans l'ordre de la liste.

```csharp
var members = UO.PartyMembersList();
UO.Print(UO.GetArrayLength(members));
```

<a name="entry-api-uo-partymemberslist-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- Bridge filtre les entrées Party.Members non vides et les stocke serial dans l'ordre de la liste. L'appel ne met pas à jour le groupe depuis le serveur et n'invite pas de membres.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var members = UO.PartyMembersList();
    if (Truth(UO.GetArrayLength(members) > 0))
    {
        UO.Print(Hex(members[0]));
    }

    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-partymemberslist-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Lit l'état local actuel. Il n’y a pas de package, de cible ou de mise à jour automatique ; les lectures individuelles peuvent voir différents états.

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
        var before = UO.PartyMembersList();
        UO.Wait(500);
        var after = UO.PartyMembersList();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-partymemberslist-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-partymemberslist-uopartymemberslist--uopartymemberslist"></a>
#### `UO.PartyMembersList()` — `UO.PartyMembersList()`

**Paramètres:** Aucun paramètre.

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-F#helper-f57d4a0c8a2f4e9d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyMembersList`](FR-Runtime-Helpers-E#helper-e7392d5628e42c16): `bridge.PartyMembersList()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "partymemberslist":

                    return new InjectionValue(bridge.PartyMembersList().Select(serial => new InjectionValue(serial)).ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-partyprivatemessageto"></a>

[Українська](UO-Commands-24#entry-api-uo-partyprivatemessageto) · [Русский](RU-UO-Commands-24#entry-api-uo-partyprivatemessageto) · [English](EN-UO-Commands-19#entry-api-uo-partyprivatemessageto) · [Deutsch](DE-UO-Commands-20#entry-api-uo-partyprivatemessageto) · [Français](FR-UO-Commands-20#entry-api-uo-partyprivatemessageto) · [Italiano](IT-UO-Commands-20#entry-api-uo-partyprivatemessageto) · [Español](ES-UO-Commands-20#entry-api-uo-partyprivatemessageto) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-partyprivatemessageto) · [日本語](JA-UO-Commands-22#entry-api-uo-partyprivatemessageto) · [한국어](KO-UO-Commands-21#entry-api-uo-partyprivatemessageto)

<a name="entry-api-uo-partyprivatemessageto-uopartyprivatemessageto"></a>
## UO.PartyPrivateMessageTo

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-partyprivatemessageto-signatures-c"></a>
### Signatures C

```csharp
void UO.PartyPrivateMessageTo(object? objID, object? msg);
```

Envoie un message privé à un membre du groupe.

<a name="entry-api-uo-partyprivatemessageto-paramètres"></a>
### Paramètres

- `objID` — Objet série/ID : int, chaîne numérique/hexadécimale ou alias établi, par exemple "lasttarget". Ce n'est pas graphic/type. Vérifiez l’objet chargé avant d’agir.
- `msg` — Envoyez du texte via ToString ; enregistré comme transmis.

<a name="entry-api-uo-partyprivatemessageto-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

<a name="entry-api-uo-partyprivatemessageto-comportement"></a>
### Comportement

- PartySay obtient Text(1) et Arg(0); GameActions.SayParty(texte, serial) adresse le message au serial transmis. L'ordre est d'abord ObjID, puis Msg.
- Bridge envoie la requête sur le flux du jeu. Les règles du serveur s'appliquent ; Il n’y a pas d’attente de confirmation intégrée.

<a name="entry-api-uo-partyprivatemessageto-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-partyprivatemessageto-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.PartyPrivateMessageTo");
UO.PartyPrivateMessageTo("lasttarget", "Ready");
```

<a name="entry-api-uo-partyprivatemessageto-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Envoie un message privé à un membre du groupe.

```csharp
UO.PartyPrivateMessageTo("lasttarget", "Ready");
```

<a name="entry-api-uo-partyprivatemessageto-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- PartySay obtient Text(1) et Arg(0); GameActions.SayParty(texte, serial) adresse le message au serial transmis. L'ordre est d'abord ObjID, puis Msg.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(id)))
    {
        UO.PartyPrivateMessageTo(id, "Ready");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-partyprivatemessageto-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Bridge envoie la requête sur le flux du jeu. Les règles du serveur s'appliquent ; Il n’y a pas d’attente de confirmation intégrée.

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
        SendPartyMessage(UO.GetSerial("lasttarget"), "Ready");
        return null;
    }

    void SendPartyMessage(dynamic id, dynamic message)
    {
        if (Truth(id != "0x00000000") && Truth(Len(message) > 0))
        {
            UO.PartyPrivateMessageTo(id, message);
        }
    }

    int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-partyprivatemessageto-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-partyprivatemessageto-uopartyprivatemessagetoobjid-msg--uopartyprivatemessagetoanyany"></a>
#### `UO.PartyPrivateMessageTo(objID, msg)` — `UO.PartyPrivateMessageTo(Any,Any)`

**Paramètres:** `objID` (Any), `msg` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-8#helper-8773db800170fd7c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartySay`](FR-Runtime-Helpers-5#helper-5b4dd54cb4f3c7c1): `bridge.PartySay(Text(1), Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](FR-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "partyprivatemessageto": bridge.PartySay(Text(1), Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-partysay"></a>

[Українська](UO-Commands-24#entry-api-uo-partysay) · [Русский](RU-UO-Commands-24#entry-api-uo-partysay) · [English](EN-UO-Commands-19#entry-api-uo-partysay) · [Deutsch](DE-UO-Commands-20#entry-api-uo-partysay) · [Français](FR-UO-Commands-20#entry-api-uo-partysay) · [Italiano](IT-UO-Commands-20#entry-api-uo-partysay) · [Español](ES-UO-Commands-20#entry-api-uo-partysay) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-partysay) · [日本語](JA-UO-Commands-22#entry-api-uo-partysay) · [한국어](KO-UO-Commands-21#entry-api-uo-partysay)

<a name="entry-api-uo-partysay-uopartysay"></a>
## UO.PartySay

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

<a name="entry-api-uo-partysay-signatures-c"></a>
### Signatures C

```csharp
void UO.PartySay(object? msg);
```

Envoie un message à l'ensemble du groupe.

<a name="entry-api-uo-partysay-paramètres"></a>
### Paramètres

- `msg` — Envoyez du texte via ToString ; enregistré comme transmis.

<a name="entry-api-uo-partysay-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

<a name="entry-api-uo-partysay-comportement"></a>
### Comportement

- Appelle GameActions.SayParty(texte, 0). Null serial signifie un message de groupe ; la composition et la livraison du groupe sont déterminées par le serveur.
- Bridge envoie la requête sur le flux du jeu. Les règles du serveur s'appliquent ; Il n’y a pas d’attente de confirmation intégrée.

<a name="entry-api-uo-partysay-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="entry-api-uo-partysay-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.PartySay");
UO.PartySay("Ready");
```

<a name="entry-api-uo-partysay-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Envoie un message à l'ensemble du groupe.

```csharp
UO.PartySay("Ready");
```

<a name="entry-api-uo-partysay-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- Appelle GameActions.SayParty(texte, 0). Null serial signifie un message de groupe ; la composition et la livraison du groupe sont déterminées par le serveur.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var message = "Ready";
    if (Truth(UO.IsOnline()))
    {
        UO.PartySay(message);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-partysay-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Bridge envoie la requête sur le flux du jeu. Les règles du serveur s'appliquent ; Il n’y a pas d’attente de confirmation intégrée.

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
        SendText("Ready");
        return null;
    }

    void SendText(dynamic message)
    {
        if (Truth(Len(message) > 0))
        {
            UO.PartySay(message);
        }
    }

    int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-partysay-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="entry-api-uo-partysay-uopartysaymsg--uopartysayany"></a>
#### `UO.PartySay(msg)` — `UO.PartySay(Any)`

**Paramètres:** `msg` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-1#helper-1e4971317e7327c9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartySay`](FR-Runtime-Helpers-5#helper-5b4dd54cb4f3c7c1): `bridge.PartySay(Text(0), 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](FR-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "partysay": bridge.PartySay(Text(0), 0); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


