[Українська](API-UO-DressSpeed) · [Русский](RU-API-UO-DressSpeed) · [English](EN-API-UO-DressSpeed) · [Deutsch](DE-API-UO-DressSpeed) · [Français](FR-API-UO-DressSpeed) · [Italiano](IT-API-UO-DressSpeed) · [Español](ES-API-UO-DressSpeed) · [繁體中文](ZH-TW-API-UO-DressSpeed) · [日本語](JA-API-UO-DressSpeed) · [한국어](KO-API-UO-DressSpeed)

# UO.DressSpeed

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
dynamic UO.DressSpeed();
dynamic UO.DressSpeed(object? arg0);
```

Lit ou définit la pause entre les opérations d'habillage/déshabillage dans l'exécution en cours. Permet d'éviter d'envoyer une série d'actions trop rapidement pour les règles du serveur.

## Paramètres

- `value` - Millisecondes facultatives. Sans argument - lecture ; avec argument, la valeur est limitée à 10..10000. La valeur initiale du temps d'exécution peut être 0 si le délai n'a pas encore été spécifié ; Vous ne pouvez pas écrire 0 en utilisant cette commande.

## Valeur de retour

Sans argument : int, millisecondes actuelles. Avec argument : null, pas de valeur de retour ; puis lisez UO.DressSpeed() séparément. Ce n'est pas bool.

## Comportement

- EquipItems/UnequipItems applique DressSpeed après l'opération acceptée avant l'élément suivant ; Disarm/Undress - après chaque couche occupée. Le retrait respecte en outre DropDelay lorsque le carry est accepté. Les mêmes paramètres des autres environnements d'exécution ne changent pas ; l'accélération ne remplace pas les limitations du serveur.
- [UO.EquipItems](FR-API-UO-EquipItems) · [UO.UnequipItems](FR-API-UO-UnequipItems) · [UO.DressSpeed](FR-API-UO-DressSpeed) · [UO.DropDelay](FR-API-UO-DropDelay) · [UO.ObjAtLayerEx](FR-API-UO-ObjAtLayerEx)

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. DressSpeed - 1 - script direct

**Paramètres et déroulement de l’exécution :**

- Lisez la pause en cours et sélectionnez le minimum pour la prochaine série ; 0 signifie un délai qui n'a pas encore été spécifié.

```csharp
var delay = UO.DressSpeed();
if (Truth(delay < 350))
{
    UO.DressSpeed(350);
}
return UO.DressSpeed();

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. DressSpeed — 2 — fonction de script

**Paramètres et déroulement de l’exécution :**

- Réglez 350 ms et vérifiez la valeur stockée séparément. Vous ne pouvez pas affecter le résultat d'un setter à une variable : setter renvoie Unit.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.DressSpeed(350);
    return UO.DressSpeed();
    return null;
}
```

### 3. DressSpeed - 3 - classe de scénario

**Paramètres et déroulement de l’exécution :**

- ConfigureDressDelay accepte le paramètre de script. 15000 est limité à 10000 ms ; L'assistant renvoie les millisecondes réellement enregistrées.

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
        return ConfigureDressDelay(15000);
        return null;
    }

    dynamic ConfigureDressDelay(dynamic requested)
    {
        UO.DressSpeed(requested);
        return UO.DressSpeed();
    }
}
```
