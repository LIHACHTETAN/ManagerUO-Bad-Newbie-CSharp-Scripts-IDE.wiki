[Українська](API-UO-AddGate) · [Русский](RU-API-UO-AddGate) · [English](EN-API-UO-AddGate) · [Deutsch](DE-API-UO-AddGate) · [Français](FR-API-UO-AddGate) · [Italiano](IT-API-UO-AddGate) · [Español](ES-API-UO-AddGate) · [繁體中文](ZH-TW-API-UO-AddGate) · [日本語](JA-API-UO-AddGate) · [한국어](KO-API-UO-AddGate)

# UO.AddGate

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.AddGate(object? arg0);
```

## Paramètres

- `bookSerial` est une valeur d'identifiant que le script compatible enregistre en tant qu'entrée de liste héritée. Au moment de l'exécution actuelle, la valeur est sérialisée en chaîne ; La commande ne vérifie pas l'existence d'un objet dans le monde.

## Valeur de retour

`void`. L'équipe ne confirme pas la disponibilité du livre ni la création du portail de jeu.

## Comportement

- La valeur est ajoutée à la liste `AddGate` de l'état d'exécution actuel. Dans ClassicUO, cette liste de compatibilité ne déclenche pas d'action de jeu et n'a pas de getter public documenté à lire.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Enregistrez l'ID en tant que données héritées sans ouvrir le portail. - scénario direct

**Paramètres et déroulement de l’exécution :**

- Enregistrez l'ID en tant que données héritées sans ouvrir le portail.

```csharp
UO.AddGate("0x40012345");
```

### 2. Utilisez la valeur de la chaîne transmise à un script compatible. - fonction de script

**Paramètres et déroulement de l’exécution :**

- Utilisez la valeur de la chaîne transmise à un script compatible.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var bookSerial = "0x40012345";
    UO.AddGate(bookSerial);
    return null;
}
```

### 3. Écrivez la valeur dans la liste d'exécution AddGate. - cours de script

**Paramètres et déroulement de l’exécution :**

- Écrivez la valeur dans la liste d'exécution AddGate.
- L'appel stocke les données de compatibilité ; il n'utilise pas le livre dans le monde.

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
        RememberGateBook("0x40012345");
        return null;
    }

    void RememberGateBook(dynamic bookSerial)
    {
        UO.AddGate(bookSerial);
    }
}
```
