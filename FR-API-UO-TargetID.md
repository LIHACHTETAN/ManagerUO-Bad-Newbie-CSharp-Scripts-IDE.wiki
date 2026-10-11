[Українська](API-UO-TargetID) · [Русский](RU-API-UO-TargetID) · [English](EN-API-UO-TargetID) · [Deutsch](DE-API-UO-TargetID) · [Français](FR-API-UO-TargetID) · [Italiano](IT-API-UO-TargetID) · [Español](ES-API-UO-TargetID) · [繁體中文](ZH-TW-API-UO-TargetID) · [日本語](JA-API-UO-TargetID) · [한국어](KO-API-UO-TargetID)

# UO.TargetID

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
dynamic UO.TargetID();
```

Lit l'ID du curseur cible actuel.

## Paramètres

Il n'y a pas de paramètres.

## Valeur de retour

int - 32 bit ID du curseur, pas serial du dernier objet. S'il n'y a pas de curseur, 0 est renvoyé. Si le bit de poids fort est activé, int est négatif ; Int2Hex sauvegarde ses bits. Le réel cursorID=0 et la portée locale peuvent également donner 0 : vérifiez TargetPresent pour l'activité. Dans ce client, la substitution spéciale non nulle du nul ID n'est pas utilisée.

## Comportement

- LastTarget/GetSerial("lasttarget") fait référence à l'objet sélectionné, TargetID fait référence à la requête cible. Ces valeurs ne peuvent pas être remplacées les unes par les autres.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Imprimer ID du curseur actif - script direct

**Paramètres et déroulement de l’exécution :**

- Il n'y a pas d'arguments.
- Int2Hex vous permet de voir tous les bits de ID, y compris le bit le plus significatif.

```csharp
if (Truth(UO.TargetPresent()))
{
    UO.Print(UO.Int2Hex(UO.TargetID()));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Distinguer deux types ID - fonction de script

**Paramètres et déroulement de l’exécution :**

- curseur — ID de la vue, object — serial de l'objet.
- Dans TargetToObject, object est passé, pas le curseur.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var cursor = UO.TargetID();
    var targetSerial = UO.GetSerial("lasttarget");
    UO.Print("Cursor: " + UO.Int2Hex(cursor));
    UO.Print("Object: " + targetSerial);
    return null;
}
```

### 3. Vérification après attente - Classe de script

**Paramètres et déroulement de l’exécution :**

- 1000 — délai d'attente en millisecondes.
- Le signe d'occurrence est le résultat WaitForTarget ; Le signe du curseur n'est pas vérifié pour cela.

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
        if (Truth(UO.WaitForTarget(1000)))
        {
            var cursor = UO.TargetID();
            UO.Print("Request: " + UO.Int2Hex(cursor));
        }
        else
        {
            UO.Print("No cursor arrived");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
