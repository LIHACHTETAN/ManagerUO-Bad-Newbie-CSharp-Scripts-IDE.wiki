[Українська](API-UO-LoadHotkeys) · [Русский](RU-API-UO-LoadHotkeys) · [English](EN-API-UO-LoadHotkeys) · [Deutsch](DE-API-UO-LoadHotkeys) · [Français](FR-API-UO-LoadHotkeys) · [Italiano](IT-API-UO-LoadHotkeys) · [Español](ES-API-UO-LoadHotkeys) · [繁體中文](ZH-TW-API-UO-LoadHotkeys) · [日本語](JA-API-UO-LoadHotkeys) · [한국어](KO-API-UO-LoadHotkeys)

# UO.LoadHotkeys

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.LoadHotkeys();
```

Charge les macros et les raccourcis clavier enregistrés.

## Paramètres

Il n'y a pas de paramètres.

## Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- LoadHotkeys appelle _world.Macros.Load via Invoke. La table de macros actuelle est remplacée par les données de profil local.
- Modifie ou affiche uniquement les données locales spécifiées. Cette commande n'a pas de confirmation du serveur.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Charge les macros et les raccourcis clavier enregistrés.

```csharp
UO.LoadHotkeys();
```

### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- LoadHotkeys appelle _world.Macros.Load via Invoke. La table de macros actuelle est remplacée par les données de profil local.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.ProfileName());
    UO.LoadHotkeys();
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
        UO.LoadHotkeys();
        UO.Print("Macros loaded");
        return null;
    }
}
```
