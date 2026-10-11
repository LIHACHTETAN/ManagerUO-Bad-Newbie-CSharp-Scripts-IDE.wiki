[Українська](API-UO-GetType) · [Русский](RU-API-UO-GetType) · [English](EN-API-UO-GetType) · [Deutsch](DE-API-UO-GetType) · [Français](FR-API-UO-GetType) · [Italiano](IT-API-UO-GetType) · [Español](ES-API-UO-GetType) · [繁體中文](ZH-TW-API-UO-GetType) · [日本語](JA-API-UO-GetType) · [한국어](KO-API-UO-GetType)

# UO.GetType

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
dynamic UO.GetType(object? arg0);
```

Lit le numérique graphic d'un élément ou body d'un caractère.

## Paramètres

## Valeur de retour

int - graphic/type d'un objet ou body d'un personnage, par exemple 0x0EED (3821) pour l'or. La valeur 0 est renvoyée si l'objet n'est pas trouvé. GetType ne renvoie pas serial ni le texte "0x..." ; la forme de chaîne est donnée par GetGraphic.

## Comportement

- La commande lit les données locales du client. Il n'envoie pas de cible et ne modifie pas l'objet sur le serveur.
- Le nombre 0 peut être une valeur de données valide. Vérifiez l'absence d'un objet par Exists(serial), et pas seulement par la valeur de sa propriété.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Comparez le type numérique avec une constante - script direct

**Paramètres et déroulement de l’exécution :**

- ObjID="lastobject" - alias d'un objet spécifique.
- 0x0EED est le nombre de graphic ; La comparaison ne recherche pas d'objet avec un tel serial.

```csharp
var graphic = UO.GetType("lastobject");
if (Truth(graphic == 0x0EED))
{
    UO.Print("Gold graphic");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Obtenez le type de votre propre sac à dos - fonction de script

**Paramètres et déroulement de l’exécution :**

- ObjID="backpack" - sac à dos actuel.
- Convert.ToString formate le nombre renvoyé pour la sortie.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var graphic = UO.GetType("backpack");
    UO.Print("Backpack type: " + Convert.ToString(graphic));
    return null;
}
```

### 3. Vérifier l'existence d'un objet avant de lire le type - classe de script

**Paramètres et déroulement de l’exécution :**

- La chaîne vide FindType est vérifiée avant Exists.
- Exists renvoie le booléen 1/0 ; GetType renvoie le nombre graphic.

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
        var item = UO.FindType(0x0EED, -1, "backpack");
        if (Truth(item != ""))
        {
            if (Truth(UO.Exists(item)))
            {
                UO.Print("Type: " + Convert.ToString(UO.GetType(item)));
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
