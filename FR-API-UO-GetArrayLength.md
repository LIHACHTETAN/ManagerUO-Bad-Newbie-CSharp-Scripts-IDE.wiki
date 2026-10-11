[Українська](API-UO-GetArrayLength) · [Русский](RU-API-UO-GetArrayLength) · [English](EN-API-UO-GetArrayLength) · [Deutsch](DE-API-UO-GetArrayLength) · [Français](FR-API-UO-GetArrayLength) · [Italiano](IT-API-UO-GetArrayLength) · [Español](ES-API-UO-GetArrayLength) · [繁體中文](ZH-TW-API-UO-GetArrayLength) · [日本語](JA-API-UO-GetArrayLength) · [한국어](KO-API-UO-GetArrayLength)

# UO.GetArrayLength

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
dynamic UO.GetArrayLength(object? arg0);
```

Compte les cellules du tableau immédiat pour une itération limitée et une lecture d'index sécurisée.

## Paramètres

## Valeur de retour

int >= 0. Un Array vide et une valeur d'un autre type donnent 0 : le résultat seul ne peut pas vérifier le type. Il s'agit d'une quantité, pas de bool ni du dernier indice.

## Comportement

- Vérification locale : n'envoie pas de requête au serveur, ne déplace pas les éléments et ne modifie pas le tableau. Les exemples contiennent des données de formation, pas un inventaire en direct.
- Vérifie le type de valeur et lit Array.Length sans parcourir ni additionner. déclarer les valeurs des variables (2) crée trois cellules, index 0..2, y compris les vides.
- Les éléments imbriqués ne sont pas comptés de manière récursive. Pour une chaîne, il y a Len, pour List/Dictionary, il y a leur Count. UO.GetArrayLength est un nom compatible pour le même chèque local.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Ajouter des quantités à partir d'une liste limitée - script direct

**Paramètres et déroulement de l’exécution :**

- déclarer les montants variables (2) crée trois entrées. La boucle parcourt les indices 0..2 et renvoie 150. Les quantités sont ajoutées par cycle et non par ArrayLength.
- Vérification locale : n'envoie pas de requête au serveur, ne déplace pas les éléments et ne modifie pas le tableau. Les exemples contiennent des données de formation, pas un inventaire en direct.

```csharp
dynamic[] amounts = new dynamic[checked((int)(2) + 1)];
amounts[0] = 50;
amounts[1] = 75;
amounts[2] = 25;
var total = 0;
for (int index = (int)(0); index <= UO.GetArrayLength(amounts) - 1; index += (int)(1))
{
    total += amounts[index];
}
return total;
```

### 2. Compter séparément les points et les champs de coordonnées - fonction de script

**Paramètres et déroulement de l’exécution :**

- Il y a deux points du tableau sur l'itinéraire, chacun avec trois cellules de coordonnées. Le résultat est 2|3, pas six. Le personnage ne bouge pas.
- Vérification locale : n'envoie pas de requête au serveur, ne déplace pas les éléments et ne modifie pas le tableau. Les exemples contiennent des données de formation, pas un inventaire en direct.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    dynamic[] first = new dynamic[checked((int)(2) + 1)];
    first[0] = 100;
    first[1] = 200;
    first[2] = 0;
    dynamic[] second = new dynamic[checked((int)(2) + 1)];
    second[0] = 101;
    second[1] = 200;
    second[2] = 0;
    dynamic[] route = new dynamic[checked((int)(1) + 1)];
    route[0] = first;
    route[1] = second;
    return Convert.ToString(UO.GetArrayLength(route)) + "|" + Convert.ToString(UO.GetArrayLength(route[0]));
    return null;
}
```

### 3. Vérifier le premier index - Classe de script

**Paramètres et déroulement de l’exécution :**

- La ligne donne 0 ; Main ne renvoie aucune route avant d'accéder à l'index. La vérification convient également à un tableau vide, mais ne fait pas de distinction entre ces cas.
- Vérification locale : n'envoie pas de requête au serveur, ne déplace pas les éléments et ne modifie pas le tableau. Les exemples contiennent des données de formation, pas un inventaire en direct.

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
        var route = "not an array";
        if (Truth(UO.GetArrayLength(route) == 0))
        {
            return "no route";
        }

        return route[0];
        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
