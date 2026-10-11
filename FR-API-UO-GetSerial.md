[Українська](API-UO-GetSerial) · [Русский](RU-API-UO-GetSerial) · [English](EN-API-UO-GetSerial) · [Deutsch](DE-API-UO-GetSerial) · [Français](FR-API-UO-GetSerial) · [Italiano](IT-API-UO-GetSerial) · [Español](ES-API-UO-GetSerial) · [繁體中文](ZH-TW-API-UO-GetSerial) · [日本語](JA-API-UO-GetSerial) · [한국어](KO-API-UO-GetSerial)

# UO.GetSerial

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
string UO.GetSerial();
string UO.GetSerial(object? arg0);
```

Résout le nom de l'objet en son serial et formate serial sous forme de chaîne hexadécimale.

## Paramètres

- `id` - Chaîne facultative : alias standard, nom AddObject ou texte numérique (décimal/hex). Sans argument, le serial du caractère actuel est utilisé.

## Valeur de retour

string de la forme "0x40001234" est un objet serial/ID unique, huit chiffres hexadécimaux après 0x. Le nom non résolu donne "0x00000000". Ce n'est pas type. Le texte numérique est formaté même si aucun objet de ce type n'est chargé ; GetSerial ne vérifie pas lui-même Exists.

## Comportement

- Les noms d'alias sont lus à partir de l'état actuel du script/client. La chaîne enregistrée serial ne change pas automatiquement si l'alias pointe ensuite vers un objet différent.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Obtenez ID de votre personnage - script direct

**Paramètres et déroulement de l’exécution :**

- Il n'y a aucun paramètre, self est sélectionné.
- serial — chaîne hexadécimale. La valeur 0x00000000 signifie aucun caractère serial.

```csharp
var serial = UO.GetSerial();
UO.Print(serial);
```

### 2. Utiliser en toute sécurité le nom de famille sélectionné - Fonction de script

**Paramètres et déroulement de l’exécution :**

- id="lasttarget" se résout en serial dernière cible.
- Exists vérifie l'existence d'un objet, GetName lit son nom connu du client.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var serial = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(serial)))
    {
        UO.Print(UO.GetName(serial));
    }
    else
    {
        UO.Print("Target is not loaded");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Comparer les représentations numériques - Classe de script

**Paramètres et déroulement de l’exécution :**

- id est une chaîne avec le nombre décimal serial 1073746484.
- Le résultat 0x40001234 montre le formatage. Ceci est un exemple de nombre, il ne crée pas d'objet et ne garantit pas son existence.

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
        var serial = UO.GetSerial("1073746484");
        UO.Print(serial);
        return null;
    }
}
```
