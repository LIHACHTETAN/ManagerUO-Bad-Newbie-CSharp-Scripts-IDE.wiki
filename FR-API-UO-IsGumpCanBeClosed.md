[Українська](API-UO-IsGumpCanBeClosed) · [Русский](RU-API-UO-IsGumpCanBeClosed) · [English](EN-API-UO-IsGumpCanBeClosed) · [Deutsch](DE-API-UO-IsGumpCanBeClosed) · [Français](FR-API-UO-IsGumpCanBeClosed) · [Italiano](IT-API-UO-IsGumpCanBeClosed) · [Español](ES-API-UO-IsGumpCanBeClosed) · [繁體中文](ZH-TW-API-UO-IsGumpCanBeClosed) · [日本語](JA-API-UO-IsGumpCanBeClosed) · [한국어](KO-API-UO-IsGumpCanBeClosed)

# UO.IsGumpCanBeClosed

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
int UO.IsGumpCanBeClosed(object? arg0);
```

Vérifie si la fermeture locale par clic droit du serveur Gump est autorisée.

## Paramètres

- `GumpIndex` — Obligatoire int — index du serveur Gump actif, de 0 à GetGumpsCount()-1. This is not GumpID/serial. Les nombres négatifs et les index en dehors de la liste ne sont pas valides. L'ouverture, la fermeture et la réorganisation des fenêtres peuvent modifier l'index ; check GetGumpID/GetGumpSerial before acting.

## Valeur de retour

int — 1, si la fenêtre existe et CanCloseWithRightClick est activée ; sinon 0. Ceci n’est pas dû à la fermeture ou à la présence d’un bouton Annuler.

## Comportement

- Fonctionne avec les Gumps de serveur actifs. Le sac à dos, la carte, les paramètres et autres fenêtres locales ne sont pas inclus dans cette liste. Un appel lit les données dans le fil de jeu ; différents appels peuvent voir différents états de la liste.
- NoClose interdit CloseSimpleGump ; la possibilité d'envoyer ButtonID au serveur est une action distincte.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Clôture conditionnelle - script direct

**Paramètres et déroulement de l’exécution :**

- 0 — index de la fenêtre. La vérification et la clôture sont des défis différents ; l'indice peut changer entre eux.

```csharp
if (Truth(UO.IsGumpCanBeClosed(0)))
{
    UO.CloseSimpleGump(0);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Afficher la désactivation de la fermeture - Fonction de script

**Paramètres et déroulement de l’exécution :**

- closesable=0 sur une fenêtre existante signifie que la fenêtre ne peut pas être fermée, pas l'absence de la fenêtre.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.GetGumpsCount() > 0))
    {
        var closable = UO.IsGumpCanBeClosed(0);
        UO.Print(Convert.ToString(closable));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Index non valide - classe de script

**Paramètres et déroulement de l’exécution :**

- -1 n'est pas valide pour cette commande d'index et donne 0 ; Ce n'est pas la dernière sélection de fenêtre.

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
        var result = UO.IsGumpCanBeClosed(-1);
        UO.Print(Convert.ToString(result));
        return null;
    }
}
```
