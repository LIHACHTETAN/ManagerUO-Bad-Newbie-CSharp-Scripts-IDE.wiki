[Українська](API-UO-LastStatus) · [Русский](RU-API-UO-LastStatus) · [English](EN-API-UO-LastStatus) · [Deutsch](DE-API-UO-LastStatus) · [Français](FR-API-UO-LastStatus) · [Italiano](IT-API-UO-LastStatus) · [Español](ES-API-UO-LastStatus) · [繁體中文](ZH-TW-API-UO-LastStatus) · [日本語](JA-API-UO-LastStatus) · [한국어](KO-API-UO-LastStatus)

# UO.LastStatus

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
int UO.LastStatus();
```

Renvoie serial du dernier objet pour lequel le client a accepté le statut.

## Paramètres

Il n'y a pas de paramètres.

## Valeur de retour

int est 32 bit serial, pas type et pas le résultat logique. 0 : aucun statut accepté pour l'instant ou le monde a été effacé. Le bit de poids fort est conservé ; un nombre négatif peut également représenter serial. Vérifiez != 0, pas > 0 et non == true.

## Comportement

- Aucun paramètre. La lecture n'envoie pas de paquets, n'ouvre pas de fenêtre et n'attend pas de réponse. UO.GetStatus(id), RequestStats et UpdateObject demandent uniquement des données : l'envoi ne change pas LastStatus.
- Le package reçu 0x11 stocke serial et X/Y connus du client ensemble dans World pour tous les scripts. Un objet inconnu/détruit et un package de base incomplet ne remplacent pas l'entrée. Des packages ultérieurs d'autres objets peuvent le remplacer.
- X/Y est un instantané de l'entité au moment de la réception, pas la position actuelle. Pour mobile, ce sont des cellules mondiales ; pour un élément à l'intérieur d'un conteneur, il peut s'agir des coordonnées du contenu. Le package de statut lui-même ne transmet pas X/Y. Déplacer/retirer un objet après réception ne modifie pas l'image ; World.Clear le réinitialise. Pour les coordonnées actuelles d'une entité existante, utilisez GetX/GetY.
- Les appels individuels ne forment pas un instantané atomique ; le serveur peut mettre à jour l'enregistrement entre eux. L'égalité serial ne prouve pas une nouvelle réponse spécifiquement à votre requête. laststatus sans parenthèses est une valeur intégrée en direct si le script ne l'a pas remplacé par une variable ; UO.LastStatus() est une fonction enregistrée.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Lire la dernière valeur - script direct

**Paramètres et déroulement de l’exécution :**

- La valeur est lue une fois. Pour serial, HEX préserve une notation hexadécimale pratique ; pour la coordonnée Convert.ToString imprime le nombre. L'appel ne sélectionne pas d'objet.

```csharp
var value = UO.LastStatus();
UO.Print("Saved value: " + Hex(value));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

### 2. Statut de requête et lecture des données connues - fonction de script

**Paramètres et déroulement de l’exécution :**

- sujet — serial self. 500 est une pause en millisecondes, choisie par exemple uniquement. Cela ne garantit pas une réponse : l'enregistrement en cours est affiché, qui pourrait rester ancien ou appartenir à un autre objet.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var subject = UO.Self();
    if (Truth(subject != 0))
    {
        UO.GetStatus(subject);
        await Delay(500);
        var value = UO.LastStatus();
        UO.Print("Known value: " + Hex(value));
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Assistant complet ReadSavedStatus - Classe de script

**Paramètres et déroulement de l’exécution :**

- expectedId - serial, enregistré dans Main. L'assistant est entièrement défini ci-dessous ; -1 signifie que l'entrée sélectionnée n'existe plus et n'est pas le résultat de la commande elle-même. La vérification avant/après réduit le risque de mélange d'objets, mais ne garantit pas l'atomicité lors de la mise à jour du même serial.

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
        var expectedId = UO.LastStatus();
        if (Truth(expectedId != 0))
        {
            var value = ReadSavedStatus(expectedId);
            UO.Print("Checked value: " + Convert.ToString(value));
        }

        return null;
    }

    dynamic ReadSavedStatus(dynamic expectedId)
    {
        if (Truth(expectedId == 0) || Truth(UO.LastStatus() != expectedId))
        {
            return -1;
        }

        var value = UO.LastStatus();
        if (Truth(UO.LastStatus() != expectedId))
        {
            return -1;
        }

        return value;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
