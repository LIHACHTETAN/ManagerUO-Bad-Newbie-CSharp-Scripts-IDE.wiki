[Українська](API-UO-GetGumpTextLines) · [Русский](RU-API-UO-GetGumpTextLines) · [English](EN-API-UO-GetGumpTextLines) · [Deutsch](DE-API-UO-GetGumpTextLines) · [Français](FR-API-UO-GetGumpTextLines) · [Italiano](IT-API-UO-GetGumpTextLines) · [Español](ES-API-UO-GetGumpTextLines) · [繁體中文](ZH-TW-API-UO-GetGumpTextLines) · [日本語](JA-API-UO-GetGumpTextLines) · [한국어](KO-API-UO-GetGumpTextLines)

# UO.GetGumpTextLines

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
dynamic UO.GetGumpTextLines(object? arg0);
```

Renvoie les textes non vides des étiquettes, HTML, les champs de saisie et les étiquettes des commutateurs Gump du serveur.

## Paramètres

- `GumpIndex` — Obligatoire int — index du serveur Gump actif, de 0 à GetGumpsCount()-1. This is not GumpID/serial. Les nombres négatifs et les index en dehors de la liste ne sont pas valides. L'ouverture, la fermeture et la réorganisation des fenêtres peuvent modifier l'index ; check GetGumpID/GetGumpSerial before acting.

## Valeur de retour

Array<string> — textes non vides des étiquettes, HTML, champs de saisie et étiquettes de commutateur. [] - index invalide ou aucun élément correspondant. L'index de ligne commence par 0 ; ce n'est pas un contrôle ID.

## Comportement

- Fonctionne avec les Gumps de serveur actifs. Le sac à dos, la carte, les paramètres et autres fenêtres locales ne sont pas inclus dans cette liste. Un appel lit les données dans le fil de jeu ; différents appels peuvent voir différents états de la liste.
- Texte uniquement ; ButtonID, les dimensions et la structure ne sont pas inclus. N'imprime rien de plus.
- GetGumpTextLines n'ouvre pas de fenêtre de texte.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Lire la première ligne - script direct

**Paramètres et déroulement de l’exécution :**

- 0 — index de la fenêtre. ArrayLength vérifie la présence d'une ligne avant d'appeler des lignes[0].

```csharp
var lines = UO.GetGumpTextLines(0);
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
    var lines = UO.GetGumpTextLines(0);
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
        var lines = UO.GetGumpTextLines(index);
        foreach (object? line in (object? [])lines)
            UO.Print(Convert.ToString(line) ?? "");
        return null;
    }
}
```
