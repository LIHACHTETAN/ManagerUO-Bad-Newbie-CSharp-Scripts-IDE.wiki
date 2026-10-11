[Українська](API-UO-GetAutoBuyDelay) · [Русский](RU-API-UO-GetAutoBuyDelay) · [English](EN-API-UO-GetAutoBuyDelay) · [Deutsch](DE-API-UO-GetAutoBuyDelay) · [Français](FR-API-UO-GetAutoBuyDelay) · [Italiano](IT-API-UO-GetAutoBuyDelay) · [Español](ES-API-UO-GetAutoBuyDelay) · [繁體中文](ZH-TW-API-UO-GetAutoBuyDelay) · [日本語](JA-API-UO-GetAutoBuyDelay) · [한국어](KO-API-UO-GetAutoBuyDelay)

# UO.GetAutoBuyDelay

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
dynamic UO.GetAutoBuyDelay();
```

Lit le délai d'achat automatique actuel à partir du profil client.

## Paramètres

Il n'y a pas de paramètres.

## Valeur de retour

int — délai actuel en millisecondes. Les valeurs écrites par le setter sont limitées à 0…65535. 0 signifie aucun délai supplémentaire ; ce n'est pas une erreur. S'il n'y a pas de profil chargé, 3 est renvoyé. La lecture ne renvoie pas la quantité d'article ni ne confirme la transaction.

## Comportement

- Le paramétrage est général pour le profil actuel : les modifications dans un autre script ou UI sont visibles la prochaine fois que vous le lirez. Zéro est un paramètre valide, ce n'est pas un signe de données manquantes et ce n'est pas une raison pour renvoyer l'ancien cache de script.
- La valeur par défaut est 3 ms. Après l'envoi d'une opération automatique, le gestionnaire fixe l'heure de la prochaine opération autorisée. Les listes de fournisseurs arrivées plus tôt ne sont pas traitées par ce passe ; getter ne déclenche pas d'attente et n'envoie pas lui-même d'achat/vente.
- Il ne s'agit pas d'un délai de MassMove, Drag/Drop ou d'un trading manuel. La nouvelle valeur est appliquée lors de la planification du prochain délai ; le moment déjà attribué n'est pas recalculé.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Afficher le délai actuel - script direct

**Paramètres et déroulement de l’exécution :**

- Il n'y a pas d'arguments. délai — temps en millisecondes.
- La valeur reflète le profil au moment de l'appel. Le var enregistré ne sera pas mis à jour ultérieurement.

```csharp
var delay = UO.GetAutoBuyDelay();
UO.Print("Delay ms: " + Convert.ToString(delay));
```

### 2. Modifier le paramètre et lire la valeur limitée - fonction de script

**Paramètres et déroulement de l’exécution :**

- le passeur obtient 70000 ms ; le maximum autorisé est 65535. L'exemple modifie le paramètre de profil.
- actual doit contenir 65535 lorsque le profil est chargé. Getter renvoie la valeur contrainte réelle plutôt que l'argument d'origine 70000.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetAutoBuyDelay(70000);
    var actual = UO.GetAutoBuyDelay();
    UO.Print(Convert.ToString(actual));
    return null;
}
```

### 3. Distinguer les délais nuls et non nuls - classe de scénario

**Paramètres et déroulement de l’exécution :**

- Zéro est coché explicitement. Cet exemple ne modifie pas le profil.
- Une latence nulle ne signifie pas que l’opération est terminée. Pour le résultat de la transaction, vérifiez les objets du jeu.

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
        var current = UO.GetAutoBuyDelay();
        if (Truth(current == 0))
        {
            UO.Print("No additional delay");
        }
        else
        {
            UO.Print("Delay: " + Convert.ToString(current) + " ms");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
