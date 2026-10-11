[Українська](API-UO-WaitGumpEntry) · [Русский](RU-API-UO-WaitGumpEntry) · [English](EN-API-UO-WaitGumpEntry) · [Deutsch](DE-API-UO-WaitGumpEntry) · [Français](FR-API-UO-WaitGumpEntry) · [Italiano](IT-API-UO-WaitGumpEntry) · [Español](ES-API-UO-WaitGumpEntry) · [繁體中文](ZH-TW-API-UO-WaitGumpEntry) · [日本語](JA-API-UO-WaitGumpEntry) · [한국어](KO-API-UO-WaitGumpEntry)

# UO.WaitGumpEntry

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.WaitGumpEntry(object? arg0, object? arg1);
void UO.WaitGumpEntry(object? arg0, object? arg1, object? arg2, object? arg3);
void UO.WaitGumpEntry(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

Modifie jusqu'à trois champs de saisie de texte du Gump actuel.

## Paramètres

- `index` — élément int ID ou indice zéro, comme SetGump. Les arguments viennent par paires : sélecteur, valeur.
- `index2` — élément int ID ou indice zéro, comme SetGump. Les arguments viennent par paires : sélecteur, valeur.
- `index3` — élément int ID ou indice zéro, comme SetGump. Les arguments viennent par paires : sélecteur, valeur.
- `state` — Valeur du champ via ToString. La case à cocher inclut « coché »/"true"/un nombre non nul ; textentry accepte le texte.
- `text` — Valeur du champ via ToString. La case à cocher inclut « coché »/"true"/un nombre non nul ; textentry accepte le texte.
- `state2` — Valeur du champ via ToString. La case à cocher inclut « coché »/"true"/un nombre non nul ; textentry accepte le texte.
- `text2` — Valeur du champ via ToString. La case à cocher inclut « coché »/"true"/un nombre non nul ; textentry accepte le texte.
- `state3` — Valeur du champ via ToString. La case à cocher inclut « coché »/"true"/un nombre non nul ; textentry accepte le texte.
- `text3` — Valeur du champ via ToString. La case à cocher inclut « coché »/"true"/un nombre non nul ; textentry accepte le texte.

## Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- ExecuteLegacyManualAlias parcourt les arguments par paires et appelle SetGumpValue(-1, "textentry", sélecteur, valeur) pour chacun. Tous les formulaires enregistrés sont des arguments 2, 4 ou 6.
- Le nom UO.Wait ne signifie pas attendre : il n'y a pas de blocage ni de file d'attente pour un futur gump. Si le champ est manquant, une erreur s'affiche. La réponse du bouton n'est pas envoyée.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Modifie jusqu'à trois champs de saisie de texte du Gump actuel.

```csharp
if (Truth(UO.GetGumpsCount() > 0))
{
    UO.WaitGumpEntry(0, "Example");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- ExecuteLegacyManualAlias parcourt les arguments par paires et appelle SetGumpValue(-1, "textentry", sélecteur, valeur) pour chacun. Tous les formulaires enregistrés sont des arguments 2, 4 ou 6.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.GetGumpsCount() > 0))
    {
        UO.WaitGumpEntry(0, "First", 1, "Second");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Le nom UO.Wait ne signifie pas attendre : il n'y a pas de blocage ni de file d'attente pour un futur gump. Si le champ est manquant, une erreur s'affiche. La réponse du bouton n'est pas envoyée.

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
        if (Truth(UO.GetGumpsCount() > 0))
        {
            UO.WaitGumpEntry(0, "First", 1, "Second", 2, "Third");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
