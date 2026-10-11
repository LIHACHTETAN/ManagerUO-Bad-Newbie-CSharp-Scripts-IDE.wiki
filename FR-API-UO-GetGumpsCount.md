[Українська](API-UO-GetGumpsCount) · [Русский](RU-API-UO-GetGumpsCount) · [English](EN-API-UO-GetGumpsCount) · [Deutsch](DE-API-UO-GetGumpsCount) · [Français](FR-API-UO-GetGumpsCount) · [Italiano](IT-API-UO-GetGumpsCount) · [Español](ES-API-UO-GetGumpsCount) · [繁體中文](ZH-TW-API-UO-GetGumpsCount) · [日本語](JA-API-UO-GetGumpsCount) · [한국어](KO-API-UO-GetGumpsCount)

# UO.GetGumpsCount

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
int UO.GetGumpsCount();
```

Renvoie le nombre de Gumps de serveur actifs.

## Paramètres

Il n'y a pas de paramètres.

## Valeur de retour

int >= 0 — nombre de fenêtres, pas l'index de la dernière fenêtre. 0 — la liste est vide.

## Comportement

- Fonctionne avec les Gumps de serveur actifs. Le sac à dos, la carte, les paramètres et autres fenêtres locales ne sont pas inclus dans cette liste. Un appel lit les données dans le fil de jeu ; différents appels peuvent voir différents états de la liste.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Rechercher Windows - script direct

**Paramètres et déroulement de l’exécution :**

- Il n'y a pas d'arguments. count=0 signifie qu'il n'y a aucune fenêtre de serveur dans la liste actuelle.

```csharp
var count = UO.GetGumpsCount();
if (Truth(count == 0))
{
    UO.Print("No server gumps");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Liste ID - fonction de script

**Paramètres et déroulement de l’exécution :**

- i est l'index avec 0. Le ID résultant identifie les types de fenêtres plutôt que les positions dans la liste.
- Si les fenêtres changent au cours de la promenade, la liste doit être relue ; count ne bloque pas l’interface.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var count = UO.GetGumpsCount();
    var i = 0;
    while (Truth(i < count))
    {
        UO.Print(Hex(UO.GetGumpID(i)));
        i = i + 1;
    }

    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Lire le dernier élément de la liste - classe de script

**Paramètres et déroulement de l’exécution :**

- count-1 est le dernier index de la liste actuelle, et non une garantie de la fenêtre la plus récente. info est vide si la fenêtre a disparu avant la lecture.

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
        var count = UO.GetGumpsCount();
        if (Truth(count > 0))
        {
            var info = UO.GetGumpInfo(count - 1);
            UO.Print(ArrayLength(info));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
