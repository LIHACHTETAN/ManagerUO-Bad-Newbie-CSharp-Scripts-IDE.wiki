[Українська](API-UO-GetPlayerStatusText) · [Русский](RU-API-UO-GetPlayerStatusText) · [English](EN-API-UO-GetPlayerStatusText) · [Deutsch](DE-API-UO-GetPlayerStatusText) · [Français](FR-API-UO-GetPlayerStatusText) · [Italiano](IT-API-UO-GetPlayerStatusText) · [Español](ES-API-UO-GetPlayerStatusText) · [繁體中文](ZH-TW-API-UO-GetPlayerStatusText) · [日本語](JA-API-UO-GetPlayerStatusText) · [한국어](KO-API-UO-GetPlayerStatusText)

# UO.GetPlayerStatusText

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
dynamic UO.GetPlayerStatusText(object? arg0);
```

Génère un court texte du nom et de la santé de l'objet.

## Paramètres

- `ObjID` — Série/ID d'un objet spécifique : int, chaîne décimale/hexadécimale ou alias défini self, backpack, lasttarget, lastobject ou nom AddObject. Ce n'est pas graphic/type.

## Valeur de retour

string au format « nom HP/MaxHP ». Par exemple "Corbeau 75/100". Pour un objet inconnu, généralement "0/0" avec un espace en tête. Il s'agit de texte, pas de structure, de bool ou d'un aperçu de statut ouvert.

## Comportement

- GetName/GetHP/GetMaxHP sont lus sans demander de mise à jour. N'analysez pas le texte par espace pour obtenir ID ou HP : le nom peut contenir des espaces, utilisez des commandes getter distinctes pour les nombres.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Montrez votre santé - script direct

**Paramètres et déroulement de l’exécution :**

- ObjID=self - caractère actuel.
- Print affiche le texte terminé dans le journal.

```csharp
UO.Print(UO.GetPlayerStatusText("self"));
```

### 2. Vérifiez la cible avant de l'afficher - fonction de script

**Paramètres et déroulement de l’exécution :**

- ObjID=serial de la dernière cible.
- Exists empêche la sortie d'un objet inconnu comme 0/0.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(target)))
    {
        UO.Print(UO.GetPlayerStatusText(target));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Enregistrer deux instantanés - Classe de script

**Paramètres et déroulement de l’exécution :**

- 500 - millisecondes entre les lectures.
- Le texte du nom/HP est comparé, pas toutes les caractéristiques du personnage.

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
        var before = UO.GetPlayerStatusText("self");
        await Delay(500);
        var after = UO.GetPlayerStatusText("self");
        if (Truth(before != after))
        {
            UO.Print(after);
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
