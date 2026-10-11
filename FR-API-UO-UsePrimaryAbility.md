[Українська](API-UO-UsePrimaryAbility) · [Русский](RU-API-UO-UsePrimaryAbility) · [English](EN-API-UO-UsePrimaryAbility) · [Deutsch](DE-API-UO-UsePrimaryAbility) · [Français](FR-API-UO-UsePrimaryAbility) · [Italiano](IT-API-UO-UsePrimaryAbility) · [Español](ES-API-UO-UsePrimaryAbility) · [繁體中文](ZH-TW-API-UO-UsePrimaryAbility) · [日本語](JA-API-UO-UsePrimaryAbility) · [한국어](KO-API-UO-UsePrimaryAbility)

# UO.UsePrimaryAbility

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.UsePrimaryAbility();
```

Invoque la capacité principale de l'arme.

## Paramètres

Il n'y a pas de paramètres.

## Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- UsePrimaryAbility transmet GameActions.UsePrimaryAbility(_world) via Invoke. Aucun signe d'acceptation n'est renvoyé ; la capacité active est vérifiée séparément.
- Dans les exemples, UO.Wait spécifie uniquement une pause de script ; la fin de la pause ne prouve pas que le serveur a complété la requête.
- GameActions bascule le bit de sélection de capacité 0x80. Une capacité déjà sélectionnée envoie ID 0 et la désélectionne ; sinon, les deux bits de sélection sont effacés, le ID sélectionné est envoyé, puis son bit est défini localement. Par conséquent, l’appeler à nouveau peut désactiver cette capacité. Un changement local ne signifie pas un hit réussi ou une confirmation du serveur.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Invoque la capacité principale de l'arme.

```csharp
UO.UsePrimaryAbility();
```

### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- UsePrimaryAbility transmet GameActions.UsePrimaryAbility(_world) via Invoke. Aucun signe d'acceptation n'est renvoyé ; la capacité active est vérifiée séparément.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.GetWeaponAbilities());
    UO.UsePrimaryAbility();
    return null;
}
```

### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Dans les exemples, UO.Wait spécifie uniquement une pause de script ; la fin de la pause ne prouve pas que le serveur a complété la requête.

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
        UO.UsePrimaryAbility();
        UO.Print(UO.GetActiveAbility());
        return null;
    }
}
```
