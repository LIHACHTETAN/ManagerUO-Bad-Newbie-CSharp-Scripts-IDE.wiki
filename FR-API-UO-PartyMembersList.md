[Українська](API-UO-PartyMembersList) · [Русский](RU-API-UO-PartyMembersList) · [English](EN-API-UO-PartyMembersList) · [Deutsch](DE-API-UO-PartyMembersList) · [Français](FR-API-UO-PartyMembersList) · [Italiano](IT-API-UO-PartyMembersList) · [Español](ES-API-UO-PartyMembersList) · [繁體中文](ZH-TW-API-UO-PartyMembersList) · [日本語](JA-API-UO-PartyMembersList) · [한국어](KO-API-UO-PartyMembersList)

# UO.PartyMembersList

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
dynamic UO.PartyMembersList();
```

Bridge filtre les entrées Party.Members non vides et les stocke serial dans l'ordre de la liste.

## Paramètres

Il n'y a pas de paramètres.

## Valeur de retour

Regroupez les membres int serial du Party.Members local. Les entrées vides/Serial=0 sont exclues. Le tableau est peut-être vide.

## Comportement

- Bridge filtre les entrées Party.Members non vides et les stocke serial dans l'ordre de la liste. L'appel ne met pas à jour le groupe depuis le serveur et n'invite pas de membres.
- Lit l'état local actuel. Il n’y a pas de package, de cible ou de mise à jour automatique ; les lectures individuelles peuvent voir différents états.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Bridge filtre les entrées Party.Members non vides et les stocke serial dans l'ordre de la liste.

```csharp
var members = UO.PartyMembersList();
UO.Print(UO.GetArrayLength(members));
```

### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- Bridge filtre les entrées Party.Members non vides et les stocke serial dans l'ordre de la liste. L'appel ne met pas à jour le groupe depuis le serveur et n'invite pas de membres.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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

### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Lit l'état local actuel. Il n’y a pas de package, de cible ou de mise à jour automatique ; les lectures individuelles peuvent voir différents états.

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
        var before = UO.PartyMembersList();
        UO.Wait(500);
        var after = UO.PartyMembersList();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```
