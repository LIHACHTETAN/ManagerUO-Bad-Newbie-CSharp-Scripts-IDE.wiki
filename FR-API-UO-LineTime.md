[Українська](API-UO-LineTime) · [Русский](RU-API-UO-LineTime) · [English](EN-API-UO-LineTime) · [Deutsch](DE-API-UO-LineTime) · [Français](FR-API-UO-LineTime) · [Italiano](IT-API-UO-LineTime) · [Español](ES-API-UO-LineTime) · [繁體中文](ZH-TW-API-UO-LineTime) · [日本語](JA-API-UO-LineTime) · [한국어](KO-API-UO-LineTime)

# UO.LineTime

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
dynamic UO.LineTime();
```

Renvoie l'horodatage du calendrier de l'entrée de journal sélectionnée.

## Paramètres

Il n'y a pas de paramètres.

## Valeur de retour

double — OLE Date d'automatisation, nombre de jours à partir de 30.12.1899, la partie fractionnaire spécifie l'heure de la journée. Pas le choix 0. Ce n'est pas des millisecondes Now() ou un horodatage Unix complet. La différence entre deux de ces marques est multipliée par 86400000 pour les millisecondes.

## Comportement

- Recherche et Journal/GetJournal/LastJournalMessage enregistrent le texte et les champs d'une seule entrée dans le script actuel. Les nouveaux messages ne remplacent pas ces champs. Si un enregistrement est expulsé d'un journal limité, les champs conservés restent, mais LineIndex/GetFoundedTextIndex renvoie -1. La recherche ou la lecture suivante sélectionne une autre entrée ; une recherche infructueuse, un index invalide et un effacement via ce script réinitialisent la sélection.
- Getter n'exécute pas de recherche et ne sélectionne pas la ligne la plus récente. Les valeurs nulles/vides peuvent être des données valides ; considérez le résultat de la recherche.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Lire le champ après la recherche - script direct

**Paramètres et déroulement de l’exécution :**

- notice — un exemple du texte recherché. Getter est appelé sans paramètres uniquement après une recherche réussie.
- double — OLE Date d'automatisation, nombre de jours à partir de 30.12.1899, la partie fractionnaire spécifie l'heure de la journée. Pas le choix 0. Ce n'est pas des millisecondes Now() ou un horodatage Unix complet. La différence entre deux de ces marques est multipliée par 86400000 pour les millisecondes.

```csharp
if (Truth(UO.InJournal("notice") > 0))
{
    var value = UO.LineTime();
    UO.Print("OLE date: " + Convert.ToString(value));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Lire le champ d'une ligne spécifique - fonction de script

**Paramètres et déroulement de l’exécution :**

- Journal(0) sélectionne une nouvelle entrée. l'index et la valeur sont lus jusqu'à Print.
- La vérification d'index permet de faire la distinction entre l'absence d'enregistrement et un champ nul ou vide valide.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var text = UO.Journal(0);
    var index = UO.LineIndex();
    var value = UO.LineTime();
    if (Truth(index >= 0))
    {
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Enregistrer le champ avant la prochaine recherche - Classe de script

**Paramètres et déroulement de l’exécution :**

- La première recherche sélectionne le succès, la seconde remplace ou réinitialise la sélection. enregistré contient déjà une copie du champ obligatoire.
- Le var enregistré ne change pas avec une nouvelle recherche, un effacement ou une réception de messages.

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
        if (Truth(UO.InJournal("success") > 0))
        {
            var saved = UO.LineTime();
            var nextMatch = UO.InJournal("failed");
            UO.Print("Saved: " + Convert.ToString(saved));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
