[Українська](API-UO-GetGraphic) · [Русский](RU-API-UO-GetGraphic) · [English](EN-API-UO-GetGraphic) · [Deutsch](DE-API-UO-GetGraphic) · [Français](FR-API-UO-GetGraphic) · [Italiano](IT-API-UO-GetGraphic) · [Español](ES-API-UO-GetGraphic) · [繁體中文](ZH-TW-API-UO-GetGraphic) · [日本語](JA-API-UO-GetGraphic) · [한국어](KO-API-UO-GetGraphic)

# UO.GetGraphic

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
string UO.GetGraphic();
string UO.GetGraphic(object? arg0);
```

Lit le graphic d'un élément ou le body d'un caractère et le renvoie en texte hexadécimal.

## Paramètres

- `id` — Série d'un objet spécifique ou d'un alias résoluble, tel que "self", "backpack", "lasttarget" ou le nom stocké par AddObject. Le graphique/type n’est pas transmis ici. La forme sans argument utilise self.

## Valeur de retour

string de la forme "0x0EED" - objet graphique type/body. Ce n'est pas un ID/serial unique. Pour un objet inconnu, bridge renvoie graphic 0, qui est formaté comme "0x0000". La commande ne renvoie pas true/false.

## Comportement

- La commande lit les données locales du client. Il n'envoie pas de cible et ne modifie pas l'objet sur le serveur.
- Le nombre 0 peut être une valeur de données valide. Vérifiez l'absence d'un objet par Exists(serial), et pas seulement par la valeur de sa propriété.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Vérifiez le type d'élément trouvé - script direct

**Paramètres et déroulement de l’exécution :**

- FindType reçoit type d'or et renvoie serial.
- GetGraphic(serial) renvoie le texte "0x0EED" ; les variables item et graphic ont des significations différentes.

```csharp
var item = UO.FindType(0x0EED, -1, "backpack");
if (Truth(item != ""))
{
    var graphic = UO.GetGraphic(item);
    UO.Print("Graphic: " + graphic);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Lisez le body de votre personnage - fonction de script

**Paramètres et déroulement de l’exécution :**

- La forme sans argument utilise self.
- body est le code de l'apparence du personnage, pas son serial.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var body = UO.GetGraphic();
    UO.Print("Body graphic: " + body);
    return null;
}
```

### 3. Passer la lecture graphic à une nouvelle recherche - classe de script

**Paramètres et déroulement de l’exécution :**

- lastobject—échantillon ; graphic est une chaîne hexadécimale que FindType accepte comme type.
- -1 autorise n'importe quelle couleur, backpack précise la zone de recherche. sameType est à nouveau serial.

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
        var graphic = UO.GetGraphic("lastobject");
        var sameType = UO.FindType(graphic, -1, "backpack");
        if (Truth(sameType != ""))
        {
            UO.Print("Matching serial: " + sameType);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
