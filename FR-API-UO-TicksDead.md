[Українська](API-UO-TicksDead) · [Русский](RU-API-UO-TicksDead) · [English](EN-API-UO-TicksDead) · [Deutsch](DE-API-UO-TicksDead) · [Français](FR-API-UO-TicksDead) · [Italiano](IT-API-UO-TicksDead) · [Español](ES-API-UO-TicksDead) · [繁體中文](ZH-TW-API-UO-TicksDead) · [日本語](JA-API-UO-TicksDead) · [한국어](KO-API-UO-TicksDead)

# UO.TicksDead

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
int UO.TicksDead();
```

Lit ou marque un décès constaté pour la première fois.

## Paramètres

Il n'y a pas de paramètres.

## Valeur de retour

int — UO.Timer en dixièmes de seconde à partir du début de l'exécution, initialement 0. Pas le nombre de décès ni la durée du décès.

## Comportement

- A chaque appel, si bridge.Dead()!=0 et ticksDead==0, enregistre Timer(). Sinon, il renvoie le ticksDead précédent. Après la réactivation, le champ n'est pas réinitialisé par cette méthode.
- Il s'agit de la marque du premier appel TicksDead au moment du décès observé, et non de l'heure exacte de l'événement serveur. Dans le premier dixième de seconde, la valeur de 0 peut être réinitialisée.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Lit ou marque un décès constaté pour la première fois.

```csharp
UO.Print(UO.TicksDead());
```

### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- A chaque appel, si bridge.Dead()!=0 et ticksDead==0, enregistre Timer(). Sinon, il renvoie le ticksDead précédent. Après la réactivation, le champ n'est pas réinitialisé par cette méthode.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.IsDead()))
    {
        var stamp = UO.TicksDead();
        UO.Print(UO.Timer() - stamp);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Il s'agit de la marque du premier appel TicksDead au moment du décès observé, et non de l'heure exacte de l'événement serveur. Dans le premier dixième de seconde, la valeur de 0 peut être réinitialisée.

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
        var before = UO.TicksDead();
        UO.Wait(500);
        UO.Print(before = UO.TicksDead());
        return null;
    }
}
```
