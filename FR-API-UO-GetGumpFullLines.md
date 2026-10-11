[Українська](API-UO-GetGumpFullLines) · [Русский](RU-API-UO-GetGumpFullLines) · [English](EN-API-UO-GetGumpFullLines) · [Deutsch](DE-API-UO-GetGumpFullLines) · [Français](FR-API-UO-GetGumpFullLines) · [Italiano](IT-API-UO-GetGumpFullLines) · [Español](ES-API-UO-GetGumpFullLines) · [繁體中文](ZH-TW-API-UO-GetGumpFullLines) · [日本語](JA-API-UO-GetGumpFullLines) · [한국어](KO-API-UO-GetGumpFullLines)

# UO.GetGumpFullLines

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
dynamic UO.GetGumpFullLines(object? arg0);
```

Renvoie les descriptions de tous les éléments vivants, y compris les gumps de serveur imbriqués.

## Paramètres

- `GumpIndex` — Obligatoire int — index du serveur Gump actif, de 0 à GetGumpsCount()-1. This is not GumpID/serial. Les nombres négatifs et les index en dehors de la liste ne sont pas valides. L'ouverture, la fermeture et la réorganisation des fenêtres peuvent modifier l'index ; check GetGumpID/GetGumpSerial before acting.

## Valeur de retour

Array<string> - descriptions de tous les éléments vivants, y compris ceux imbriqués. [] - index invalide ou aucun élément correspondant. L'index de ligne commence par 0 ; ce n'est pas un contrôle ID.

## Comportement

- Fonctionne avec les Gumps de serveur actifs. Le sac à dos, la carte, les paramètres et autres fenêtres locales ne sont pas inclus dans cette liste. Un appel lit les données dans le fil de jeu ; différents appels peuvent voir différents états de la liste.
- Descriptions de l'arborescence de contrôle actuelle : type, page, ID, X/Y, tailles et champs pris en charge. Il ne s'agit pas d'un package de balisage de serveur brut.
- Lorsque SilentMode=0 le résultat non vide est également ajouté à la fenêtre de texte et l'ouvre. SetSilentMode(1) ne renvoie que le tableau.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Lire la première ligne - script direct

**Paramètres et déroulement de l’exécution :**

- 0 — index de la fenêtre. ArrayLength vérifie la présence d'une ligne avant d'appeler des lignes[0].

```csharp
var lines = UO.GetGumpFullLines(0);
if (Truth(ArrayLength(lines) > 0))
{
    UO.Print(lines[0]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Parcourir toutes les lignes sans fenêtre automatique - fonction de script

**Paramètres et déroulement de l’exécution :**

- SetSilentMode(1) désactive la fenêtre de texte supplémentaire. Le Print explicite dans l'exemple imprime toujours les chaînes.
- i est l'index du tableau ; Prenez ID du bouton/interrupteur souhaité dans la description correspondante.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetSilentMode(1);
    var lines = UO.GetGumpFullLines(0);
    var i = 0;
    while (Truth(i < ArrayLength(lines)))
    {
        UO.Print(lines[i]);
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Lire les données de la dernière fenêtre de serveur ouverte - Classe de script

**Paramètres et déroulement de l’exécution :**

- Le nombre est converti en index de la dernière fenêtre. Les données sont lues à partir du serveur Gump chargé ; les fenêtres locales ne sont pas incluses ici.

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
        int count = UO.GetGumpsCount();
        if (count == 0)
            return null;
        int index = count - 1;
        var lines = UO.GetGumpFullLines(index);
        foreach (object? line in (object? [])lines)
            UO.Print(Convert.ToString(line) ?? "");
        return null;
    }
}
```
