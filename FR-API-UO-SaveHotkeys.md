[Українська](API-UO-SaveHotkeys) · [Русский](RU-API-UO-SaveHotkeys) · [English](EN-API-UO-SaveHotkeys) · [Deutsch](DE-API-UO-SaveHotkeys) · [Français](FR-API-UO-SaveHotkeys) · [Italiano](IT-API-UO-SaveHotkeys) · [Español](ES-API-UO-SaveHotkeys) · [繁體中文](ZH-TW-API-UO-SaveHotkeys) · [日本語](JA-API-UO-SaveHotkeys) · [한국어](KO-API-UO-SaveHotkeys)

# UO.SaveHotkeys

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.SaveHotkeys();
```

Enregistre les macros et les raccourcis clavier.

## Paramètres

Il n'y a pas de paramètres.

## Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- SaveHotkeys appelle _world.Macros.Save via Invoke. La table de macros locales du profil actuel est enregistrée.
- Modifie ou affiche uniquement les données locales spécifiées. Cette commande n'a pas de confirmation du serveur.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Enregistre les macros et les raccourcis clavier.

```csharp
UO.SaveHotkeys();
```

### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- SaveHotkeys appelle _world.Macros.Save via Invoke. La table de macros locales du profil actuel est enregistrée.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.ProfileName());
    UO.SaveHotkeys();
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
        UO.SaveHotkeys();
        UO.LoadHotkeys();
        return null;
    }
}
```
