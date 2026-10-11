[Українська](API-UO-UseAbility) · [Русский](RU-API-UO-UseAbility) · [English](EN-API-UO-UseAbility) · [Deutsch](DE-API-UO-UseAbility) · [Français](FR-API-UO-UseAbility) · [Italiano](IT-API-UO-UseAbility) · [Español](ES-API-UO-UseAbility) · [繁體中文](ZH-TW-API-UO-UseAbility) · [日本語](JA-API-UO-UseAbility) · [한국어](KO-API-UO-UseAbility)

# UO.UseAbility

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
int UO.UseAbility(object? arg0);
```

Demande la capacité disponible pour l’arme actuelle.

## Paramètres

- `abilityName` - Le nom de la capacité ou int ID 1..AbilityData.Abilities.Length. Les noms sont normalisés : seuls les lettres/chiffres sont stockés et comparés en majuscules. Le texte numérique signifie ID.
- `abilityId` - Le nom de la capacité ou int ID 1..AbilityData.Abilities.Length. Les noms sont normalisés : seuls les lettres/chiffres sont stockés et comparés en majuscules. Le texte numérique signifie ID.

## Valeur de retour

Indicateur numérique int : 1 - ID correspond à la capacité primaire/secondaire du joueur actuel et le GameActions correspondant est appelé ; 0 - aucun joueur, inconnu ID/nom ou capacité n'appartient pas à l'arme actuelle.

## Comportement

- La forme chaîne utilise ResolveAbility ; pont numérique immédiatement.UseAbility. Bridge masque 0x80 de deux capacités actuelles et correspond à ID, puis appelle UsePrimaryAbility ou UseSecondaryAbility.
- Il s'agit d'une acceptation d'une demande locale, et non d'une confirmation d'un succès, d'une dépense de mana ou d'une activation par le serveur. Les ID disponibles sont lus GetWeaponAbilities, le nom actif est GetActiveAbility.
- GameActions bascule le bit de sélection de capacité 0x80. Une capacité déjà sélectionnée envoie ID 0 et la désélectionne ; sinon, les deux bits de sélection sont effacés, le ID sélectionné est envoyé, puis son bit est défini localement. Par conséquent, l’appeler à nouveau peut désactiver cette capacité. Un changement local ne signifie pas un hit réussi ou une confirmation du serveur.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Demande la capacité disponible pour l’arme actuelle.

```csharp
UO.Print(UO.UseAbility("Armor Ignore"));
```

### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- La forme chaîne utilise ResolveAbility ; pont numérique immédiatement.UseAbility. Bridge masque 0x80 de deux capacités actuelles et correspond à ID, puis appelle UsePrimaryAbility ou UseSecondaryAbility.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var abilities = UO.GetWeaponAbilities();
    if (Truth(UO.GetArrayLength(abilities) > 0))
    {
        UO.Print(UO.UseAbility(abilities[0]));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Il s'agit d'une acceptation d'une demande locale, et non d'une confirmation d'un succès, d'une dépense de mana ou d'une activation par le serveur. Les ID disponibles sont lus GetWeaponAbilities, le nom actif est GetActiveAbility.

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
        var id = UO.GetAbilityID("Armor Ignore");
        if (Truth(id > 0))
        {
            var accepted = UO.UseAbility(id);
            UO.Print(accepted);
            UO.Print(UO.GetActiveAbility());
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
