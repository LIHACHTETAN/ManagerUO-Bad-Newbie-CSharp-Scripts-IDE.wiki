[Українська](API-UO-GetUserStatic) · [Русский](RU-API-UO-GetUserStatic) · [English](EN-API-UO-GetUserStatic) · [Deutsch](DE-API-UO-GetUserStatic) · [Français](FR-API-UO-GetUserStatic) · [Italiano](IT-API-UO-GetUserStatic) · [Español](ES-API-UO-GetUserStatic) · [繁體中文](ZH-TW-API-UO-GetUserStatic) · [日本語](JA-API-UO-GetUserStatic) · [한국어](KO-API-UO-GetUserStatic)

# UO.GetUserStatic

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
string UO.GetUserStatic(object? arg0);
```

Lit un enregistrement statique utilisateur enregistré.

## Paramètres

- `id` - int ID, obtenu par AddUserStatic ; pas le graphic/type et pas le serial du monde.

## Valeur de retour

string — enregistrement sérialisé enregistré ; inconnu ID donne une chaîne vide.

## Comportement

- state.UserStatics.TryGetValue renvoie la chaîne sans l'analyser. Notation géométrique - "graphic|x|y|z|hue|map" ; les anciennes entrées de texte peuvent être un texte différent.
- Lit l'état local actuel. Il n’y a pas de package, de cible ou de mise à jour automatique ; les lectures individuelles peuvent voir différents états.
- Dans un hôte client standard, ces données d'état sont extraites du gestionnaire GetPersistentState et sont communes aux scripts/chat/macros du même monde/profil, et n'appartiennent pas à un seul script. Un autre processus ou un InjectionRuntimeState apparemment séparé a un état différent. Charger/effacer un profil peut le remplacer ; Les serial enregistrés sont toujours comparés au monde chargé.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Lit un enregistrement statique utilisateur enregistré.

```csharp
UO.Print(UO.GetUserStatic(1));
```

### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- state.UserStatics.TryGetValue renvoie la chaîne sans l'analyser. Notation géométrique - "graphic|x|y|z|hue|map" ; les anciennes entrées de texte peuvent être un texte différent.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.UserStaticExists(1)))
    {
        UO.Print(UO.GetUserStatic(1));
    }

    return null;
}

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
        var records = UO.GetUserStatics();
        if (Truth(UO.GetArrayLength(records) > 0))
        {
            UO.Print(UO.GetUserStatic(records[0][0]));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
