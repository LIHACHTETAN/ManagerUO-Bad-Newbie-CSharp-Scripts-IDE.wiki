[Українська](UO-Topic-boats) · [Русский](RU-UO-Topic-boats) · [English](EN-UO-Topic-boats) · [Deutsch](DE-UO-Topic-boats) · [Français](FR-UO-Topic-boats) · [Italiano](IT-UO-Topic-boats) · [Español](ES-UO-Topic-boats) · [繁體中文](ZH-TW-UO-Topic-boats) · [日本語](JA-UO-Topic-boats) · [한국어](KO-UO-Topic-boats)

# Bateaux

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

Contrôler le mouvement et l'arrêt du bateau ; La disponibilité des équipes est déterminée par le bateau et le serveur actuels.

## Sections

| Sujet | Commandes et explications |
| --- | --- |
| MoveBoat | [UO.MoveBoat](FR-UO-Topic-boats#uo-moveboat) |
| StopBoat | [UO.StopBoat](FR-UO-Topic-boats#uo-stopboat) |

<a id="все-команды-темы"></a>
## Toutes les commandes du thème

### Contrôle du bateau

[UO.MoveBoat](FR-UO-Topic-boats#uo-moveboat) · [UO.StopBoat](FR-UO-Topic-boats#uo-stopboat)

## Exemples sur le sujet

Chaque carte de commande possède plusieurs scénarios indépendants : code direct, fonctions et classes. Vous trouverez ci-dessous une sélection de courts scénarios ; des restrictions et une analyse complète sont à prévoir.

### UO.MoveBoat

[Paramètres, résultat et tous les scénarios](FR-UO-Topic-boats#uo-moveboat)

```csharp
UO.MoveBoat(0, 1);
```

### UO.StopBoat

[Paramètres, résultat et tous les scénarios](FR-UO-Topic-boats#uo-stopboat)

```csharp
UO.StopBoat();
```

## Référence complète des commandes

---

<a name="uo-moveboat"></a>
## UO.MoveBoat

[Українська](UO-Topic-boats#uo-moveboat) · [Русский](RU-UO-Topic-boats#uo-moveboat) · [English](EN-UO-Topic-boats#uo-moveboat) · [Deutsch](DE-UO-Topic-boats#uo-moveboat) · [Français](FR-UO-Topic-boats#uo-moveboat) · [Italiano](IT-UO-Topic-boats#uo-moveboat) · [Español](ES-UO-Topic-boats#uo-moveboat) · [繁體中文](ZH-TW-UO-Topic-boats#uo-moveboat) · [日本語](JA-UO-Topic-boats#uo-moveboat) · [한국어](KO-UO-Topic-boats#uo-moveboat)

<a name="uo-moveboat-signatures-c"></a>
### Signatures C#

```csharp
void UO.MoveBoat(object? arg0, object? arg1);
```

Demande la direction et la vitesse du bateau.

<a name="uo-moveboat-paramètres"></a>
### Paramètres

- `Direction` - int, les bits 3 faibles spécifient la direction 0..7 : N,NE,E,SE,S,SW,W,NW.
- `Speed` - int, limité à 0..255 et réduit à byte ; 0—demande d'arrêt. Code de protocole, pas vitesse en cellules/seconde.

<a name="uo-moveboat-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

<a name="uo-moveboat-comportement"></a>
### Comportement

- Bridge.MoveBoat appelle BoatMovingManager.MoveRequest((Direction)(direction&7), clamp(speed,0,255)). Le bateau actuel et les droits de contrôle sont déterminés par le client/serveur.
- Ne déplace pas le personnage via Pathfinder, n'attend pas une étape et ne renvoie pas les coordonnées du bateau. Le serveur peut rejeter la demande.

<a name="uo-moveboat-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-moveboat-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.MoveBoat");
UO.MoveBoat(0, 1);
```

<a name="uo-moveboat-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Demande la direction et la vitesse du bateau.

```csharp
UO.MoveBoat(0, 1);
```

<a name="uo-moveboat-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- Bridge.MoveBoat appelle BoatMovingManager.MoveRequest((Direction)(direction&7), clamp(speed,0,255)). Le bateau actuel et les droits de contrôle sont déterminés par le client/serveur.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.MoveBoat(2, 1);
    UO.Wait(500);
    UO.StopBoat();
    return null;
}
```

<a name="uo-moveboat-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Ne déplace pas le personnage via Pathfinder, n'attend pas une étape et ne renvoie pas les coordonnées du bateau. Le serveur peut rejeter la demande.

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
        UO.MoveBoat(0, 0);
        return null;
    }
}
```

---

<a name="uo-stopboat"></a>
## UO.StopBoat

[Українська](UO-Topic-boats#uo-stopboat) · [Русский](RU-UO-Topic-boats#uo-stopboat) · [English](EN-UO-Topic-boats#uo-stopboat) · [Deutsch](DE-UO-Topic-boats#uo-stopboat) · [Français](FR-UO-Topic-boats#uo-stopboat) · [Italiano](IT-UO-Topic-boats#uo-stopboat) · [Español](ES-UO-Topic-boats#uo-stopboat) · [繁體中文](ZH-TW-UO-Topic-boats#uo-stopboat) · [日本語](JA-UO-Topic-boats#uo-stopboat) · [한국어](KO-UO-Topic-boats#uo-stopboat)

<a name="uo-stopboat-signatures-c"></a>
### Signatures C#

```csharp
void UO.StopBoat();
```

Demande au bateau de s'arrêter.

<a name="uo-stopboat-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-stopboat-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

<a name="uo-stopboat-comportement"></a>
### Comportement

- StopBoat appelle BoatMovingManager.MoveRequest avec Player.Direction (ou Nord sans Player) et speed=0. La requête ne renvoie pas la position serveur du bateau.
- Dans les exemples, UO.Wait spécifie uniquement une pause de script ; la fin de la pause ne prouve pas que le serveur a complété la requête.

<a name="uo-stopboat-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-stopboat-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.StopBoat");
UO.StopBoat();
```

<a name="uo-stopboat-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Demande au bateau de s'arrêter.

```csharp
UO.StopBoat();
```

<a name="uo-stopboat-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- StopBoat appelle BoatMovingManager.MoveRequest avec Player.Direction (ou Nord sans Player) et speed=0. La requête ne renvoie pas la position serveur du bateau.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.IsOnline()))
    {
        UO.StopBoat();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-stopboat-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Dans les exemples, UO.Wait spécifie uniquement une pause de script ; la fin de la pause ne prouve pas que le serveur a complété la requête.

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
        UO.StopBoat();
        UO.Wait(250);
        UO.Print(UO.GetX());
        return null;
    }
}
```
