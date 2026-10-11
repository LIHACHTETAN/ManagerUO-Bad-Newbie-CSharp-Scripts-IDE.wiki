[Українська](API-UO-SetShowZ) · [Русский](RU-API-UO-SetShowZ) · [English](EN-API-UO-SetShowZ) · [Deutsch](DE-API-UO-SetShowZ) · [Français](FR-API-UO-SetShowZ) · [Italiano](IT-API-UO-SetShowZ) · [Español](ES-API-UO-SetShowZ) · [繁體中文](ZH-TW-API-UO-SetShowZ) · [日本語](JA-API-UO-SetShowZ) · [한국어](KO-API-UO-SetShowZ)

# UO.SetShowZ

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.SetShowZ(object? arg0);
```

Modifie le runtime du drapeau local showZ.

## Paramètres

- `stateValue` - 0 s'éteint ; tout entier non nul inclut.

## Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- Attribue à showZ la valeur de 0 ou 1 après NumberConversions.ToInt. Cette fonction elle-même ne modifie pas les coordonnées et n'envoie pas le paquet.
- Il s'agit du stockage de compatibilité du runtime actuel. Il n'y a aucun consommateur dans le projet privé mulPath/showZ ; le changement ne recharge pas les ressources et ne modifie pas l'affichage de la hauteur.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Modifie le runtime du drapeau local showZ.

```csharp
UO.SetShowZ(1);
```

### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- Attribue à showZ la valeur de 0 ou 1 après NumberConversions.ToInt. Cette fonction elle-même ne modifie pas les coordonnées et n'envoie pas le paquet.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetShowZ(0);
    return null;
}
```

### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Il s'agit du stockage de compatibilité du runtime actuel. Il n'y a aucun consommateur dans le projet privé mulPath/showZ ; le changement ne recharge pas les ressources et ne modifie pas l'affichage de la hauteur.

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
        ApplyValue(1);
        return null;
    }

    void ApplyValue(dynamic value)
    {
        UO.SetShowZ(value);
    }
}
```
