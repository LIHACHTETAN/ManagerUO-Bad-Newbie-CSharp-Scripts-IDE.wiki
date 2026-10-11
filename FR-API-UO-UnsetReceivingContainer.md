[Українська](API-UO-UnsetReceivingContainer) · [Русский](RU-API-UO-UnsetReceivingContainer) · [English](EN-API-UO-UnsetReceivingContainer) · [Deutsch](DE-API-UO-UnsetReceivingContainer) · [Français](FR-API-UO-UnsetReceivingContainer) · [Italiano](IT-API-UO-UnsetReceivingContainer) · [Español](ES-API-UO-UnsetReceivingContainer) · [繁體中文](ZH-TW-API-UO-UnsetReceivingContainer) · [日本語](JA-API-UO-UnsetReceivingContainer) · [한국어](KO-API-UO-UnsetReceivingContainer)

# UO.UnsetReceivingContainer

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.UnsetReceivingContainer();
```

Efface le conteneur de réception enregistré.

## Paramètres

Il n'y a pas de paramètres.

## Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- UnsetReceivingContainer attribue ReceivingContainer=0. Next Grab utilise un sac à dos sans but explicite. Les articles ne sont pas transférés.
- Modifie ou affiche uniquement les données locales spécifiées. Cette commande n'a pas de confirmation du serveur.
- Dans un hôte client standard, ces données d'état sont extraites du gestionnaire GetPersistentState et sont communes aux scripts/chat/macros du même monde/profil, et n'appartiennent pas à un seul script. Un autre processus ou un InjectionRuntimeState apparemment séparé a un état différent. Charger/effacer un profil peut le remplacer ; Les serial enregistrés sont toujours comparés au monde chargé.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Efface le conteneur de réception enregistré.

```csharp
UO.UnsetReceivingContainer();
```

### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- UnsetReceivingContainer attribue ReceivingContainer=0. Next Grab utilise un sac à dos sans but explicite. Les articles ne sont pas transférés.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetReceivingContainer("backpack");
    UO.UnsetReceivingContainer();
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
        UO.UnsetReceivingContainer();
        UO.Print(UO.Backpack());
        return null;
    }
}
```
