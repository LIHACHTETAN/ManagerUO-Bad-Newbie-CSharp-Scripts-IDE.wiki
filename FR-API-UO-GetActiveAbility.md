[Українська](API-UO-GetActiveAbility) · [Русский](RU-API-UO-GetActiveAbility) · [English](EN-API-UO-GetActiveAbility) · [Deutsch](DE-API-UO-GetActiveAbility) · [Français](FR-API-UO-GetActiveAbility) · [Italiano](IT-API-UO-GetActiveAbility) · [Español](ES-API-UO-GetActiveAbility) · [繁體中文](ZH-TW-API-UO-GetActiveAbility) · [日本語](JA-API-UO-GetActiveAbility) · [한국어](KO-API-UO-GetActiveAbility)

# UO.GetActiveAbility

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
dynamic UO.GetActiveAbility();
```

Lit le nom de la capacité de combat activée de votre personnage.

## Paramètres

Il n'y a pas de paramètres.

## Valeur de retour

string est le nom anglais de la capacité activée, par exemple Armor Ignore. Chaîne "0" si aucune capacité n'est activée ou si un personnage est manquant. Ce n'est pas un int 0, ni une capacité ID, ni une confirmation d'un coup réussi.

## Comportement

- Les drapeaux PrimaryAbility/SecondaryAbility du caractère courant sont lus. Si les deux sont actifs, la capacité principale est choisie. L'indicateur d'activité est supprimé du numéro avant la recherche du nom.
- Les données sont lues localement ; le getter lui-même n'active pas la capacité et ne consomme pas de mana. Après l'attaque, le serveur peut supprimer l'activation.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Montrer la capacité active - script direct

**Paramètres et déroulement de l’exécution :**

- Il n’y a pas d’arguments ; le caractère du client actuel est lu.
- S'il n'y a pas d'activation, la chaîne 0 est imprimée.

```csharp
var name = UO.GetActiveAbility();
UO.Print(name);
```

### 2. Activez une capacité principale uniquement s'il n'y en a pas - fonction de script

**Paramètres et déroulement de l’exécution :**

- La comparaison se fait avec la chaîne 0. UsePrimaryAbility est appelé séparément.
- Il s'agit d'une demande d'activation et non d'une preuve d'une frappe réussie. La disponibilité dépend des armes et des règles du serveur.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.GetActiveAbility() == "0"))
    {
        UO.UsePrimaryAbility();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Convertir le nom en capacités ID - Classe de script

**Paramètres et déroulement de l’exécution :**

- GetAbilityID reçoit le nom renvoyé par le getter.
- La capacité ID n'est pas l'arme ou le personnage serial. Premièrement, l’absence de capacité active est exclue.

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
        var name = UO.GetActiveAbility();
        if (Truth(name != "0"))
        {
            var id = UO.GetAbilityID(name);
            UO.Print("Ability ID: " + Convert.ToString(id));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
