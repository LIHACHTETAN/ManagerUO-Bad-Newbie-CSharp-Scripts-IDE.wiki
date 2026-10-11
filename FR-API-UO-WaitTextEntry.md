[Українська](API-UO-WaitTextEntry) · [Русский](RU-API-UO-WaitTextEntry) · [English](EN-API-UO-WaitTextEntry) · [Deutsch](DE-API-UO-WaitTextEntry) · [Français](FR-API-UO-WaitTextEntry) · [Italiano](IT-API-UO-WaitTextEntry) · [Español](ES-API-UO-WaitTextEntry) · [繁體中文](ZH-TW-API-UO-WaitTextEntry) · [日本語](JA-API-UO-WaitTextEntry) · [한국어](KO-API-UO-WaitTextEntry)

# UO.WaitTextEntry

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.WaitTextEntry(object? arg0);
```

Essaie d'écrire du texte dans la saisie de texte du Gump actuel.

## Paramètres

- `Value` — Envoyez du texte via ToString ; enregistré comme transmis.

## Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- ExecuteClientApiCompatibility appelle SetGumpValue(-1, "textentry", -1, Text(0)). key=-1 n'est pas un index nul normal : l'écriture n'est possible que si un champ existant correspond à un tel ID dans l'implémentation de Gump.
- N'attend pas un futur gump, n'ouvre pas d'invite et n'enregistre pas de hook. S'il n'y a pas de champ correspondant, SetGumpValue affiche un message. Pour un champ connu, utilisez SetGump avec un ID/index explicite.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Essaie d'écrire du texte dans la saisie de texte du Gump actuel.

```csharp
UO.WaitTextEntry("Example");
```

### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- ExecuteClientApiCompatibility appelle SetGumpValue(-1, "textentry", -1, Text(0)). key=-1 n'est pas un index nul normal : l'écriture n'est possible que si un champ existant correspond à un tel ID dans l'implémentation de Gump.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.GetGumpsCount() > 0))
    {
        UO.WaitTextEntry("Example");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- N'attend pas un futur gump, n'ouvre pas d'invite et n'enregistre pas de hook. S'il n'y a pas de champ correspondant, SetGumpValue affiche un message. Pour un champ connu, utilisez SetGump avec un ID/index explicite.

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
        UO.WaitTextEntry("Example");
        UO.Print("Check the target field in the current gump");
        return null;
    }
}
```
