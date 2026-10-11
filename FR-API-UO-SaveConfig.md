[Українська](API-UO-SaveConfig) · [Русский](RU-API-UO-SaveConfig) · [English](EN-API-UO-SaveConfig) · [Deutsch](DE-API-UO-SaveConfig) · [Français](FR-API-UO-SaveConfig) · [Italiano](IT-API-UO-SaveConfig) · [Español](ES-API-UO-SaveConfig) · [繁體中文](ZH-TW-API-UO-SaveConfig) · [日本語](JA-API-UO-SaveConfig) · [한국어](KO-API-UO-SaveConfig)

# UO.SaveConfig

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.SaveConfig();
```

Enregistre le profil ClassicUO actuel.

## Paramètres

Il n'y a pas de paramètres.

## Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- SaveConfig appelle ProfileManager.SaveCurrentProfile via Invoke. La commande écrit les paramètres du profil local ; le chemin provient de ProfileManager.
- Modifie ou affiche uniquement les données locales spécifiées. Cette commande n'a pas de confirmation du serveur.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Enregistre le profil ClassicUO actuel.

```csharp
UO.SaveConfig();
```

### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- SaveConfig appelle ProfileManager.SaveCurrentProfile via Invoke. La commande écrit les paramètres du profil local ; le chemin provient de ProfileManager.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.ProfileName());
    UO.SaveConfig();
    return null;
}
```

### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Modifie ou affiche uniquement les données locales spécifiées. Cette commande n'a pas de confirmation du serveur.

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
        UO.SaveConfig();
        UO.Print(UO.ShardPath());
        return null;
    }
}
```
