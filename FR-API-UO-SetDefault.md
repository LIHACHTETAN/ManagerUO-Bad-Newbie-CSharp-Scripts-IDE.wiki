[Українська](API-UO-SetDefault) · [Русский](RU-API-UO-SetDefault) · [English](EN-API-UO-SetDefault) · [Deutsch](DE-API-UO-SetDefault) · [Français](FR-API-UO-SetDefault) · [Italiano](IT-API-UO-SetDefault) · [Español](ES-API-UO-SetDefault) · [繁體中文](ZH-TW-API-UO-SetDefault) · [日本語](JA-API-UO-SetDefault) · [한국어](KO-API-UO-SetDefault)

# UO.SetDefault

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.SetDefault(object? arg0, object? arg1);
```

Enregistre l'alias nommé serial dans l'état d'exécution.

## Paramètres

- `name` — Nommez l'alias sous forme de texte, la casse gère le dictionnaire d'objets.
- `object` — Série/alias via Arg/GetObject. Le nom et serial vont dans cet ordre.

## Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- ExecuteLegacyManualAlias appelle state.Objects.Set(Text(0),Arg(1)). Il n'y a pas de choix interactif ; l'existence de serial n'est pas vérifiée.
- Il s'agit d'enregistrer le nom de l'objet, de ne pas réinitialiser le profil ni de modifier tous les paramètres par défaut. Lors des appels suivants, l'alias est à nouveau résolu.
- Dans un hôte client standard, ces données d'état sont extraites du gestionnaire GetPersistentState et sont communes aux scripts/chat/macros du même monde/profil, et n'appartiennent pas à un seul script. Un autre processus ou un InjectionRuntimeState apparemment séparé a un état différent. Charger/effacer un profil peut le remplacer ; Les serial enregistrés sont toujours comparés au monde chargé.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Enregistre l'alias nommé serial dans l'état d'exécution.

```csharp
UO.SetDefault("manualObject", UO.Self());
```

### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- ExecuteLegacyManualAlias appelle state.Objects.Set(Text(0),Arg(1)). Il n'y a pas de choix interactif ; l'existence de serial n'est pas vérifiée.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetDefault("manualBag", UO.Backpack());
    UO.Print(UO.GetSerial("manualBag"));
    return null;
}
```

### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Il s'agit d'enregistrer le nom de l'objet, de ne pas réinitialiser le profil ni de modifier tous les paramètres par défaut. Lors des appels suivants, l'alias est à nouveau résolu.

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
        var id = UO.GetSerial("lasttarget");
        if (Truth(UO.Exists(id)))
        {
            UO.SetDefault("manualTarget", id);
            UO.Print(UO.GetName("manualTarget"));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
