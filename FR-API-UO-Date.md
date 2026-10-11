[Українська](API-UO-Date) · [Русский](RU-API-UO-Date) · [English](EN-API-UO-Date) · [Deutsch](DE-API-UO-Date) · [Français](FR-API-UO-Date) · [Italiano](IT-API-UO-Date) · [Español](ES-API-UO-Date) · [繁體中文](ZH-TW-API-UO-Date) · [日本語](JA-API-UO-Date) · [한국어](KO-API-UO-Date)

# UO.Date

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
int UO.Date();
```

Lit la date du calendrier local de l'ordinateur avec le numéro YYMMDD. Utile pour nommer une série d’activités quotidiennes ou détecter des changements de date.

## Paramètres

Il n'y a pas de paramètres.

## Valeur de retour

int YYMMDD : 2026-09-30 -> 260930. Aucun délimiteur ni zéro non significatif n'est stocké. Ce n'est pas la durée, ce n'est pas l'heure Unix, et ce n'est pas true/false.

## Comportement

- Il n'y a pas de paramètres, pas de formulaires avec arguments. Les parenthèses vides ne lisent que l'heure : l'appel n'attend pas, ne démarre pas de chronomètre et n'envoie pas de paquets au jeu.
- RealTimeSource.Lit maintenant DateTime.Maintenant : la date/heure locale de l'ordinateur, pas UTC, ni l'heure du fragment, ni l'horloge du jeu. Le fuseau horaire, l’heure d’été et le changement manuel de l’horloge affectent les résultats. Chaque appel capture un moment différent.
- Seuls les deux derniers chiffres de l'année sont conservés : les deux 2000-01-01 et 2100-01-01 donnent 101. Les différents siècles ne sont pas différents. Les appels individuels Date et Time peuvent atterrir du côté opposé de minuit.
- Ne soustrayez pas les codes de calendrier pour calculer le retard. Utilisez Timer() et deux marques d'une exécution. L'horloge du calendrier peut revenir en arrière.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Nommez la série de collecte de ressources quotidiennes - script direct

**Paramètres et déroulement de l’exécution :**

- Le résultat de l'appel sans paramètres est enregistré une fois. sessionLabel est une chaîne comme Harvest-260930. Print affiche uniquement le nom : le fichier n'est pas créé, la collecte des ressources ne démarre pas.

```csharp
var dateStamp = UO.Date();
var sessionLabel = "harvest-" + Convert.ToString(dateStamp);
UO.Print(sessionLabel);
```

### 2. Terminer la série lorsque le jour local change - fonction script

**Paramètres et déroulement de l’exécution :**

- originalDate stocke la date d'origine. Timer limite l'observation à 60 secondes, UO.Wait(1000) vérifie environ une fois par seconde. Changer la date termine Main. L'exemple n'attend pas indéfiniment minuit et ne prétend pas que le jour a changé sur le serveur.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var originalDate = UO.Date();
    var started = Environment.TickCount;
    while (Truth(Environment.TickCount - started < 60.0))
    {
        if (Truth(UO.Date() != originalDate))
        {
            UO.Print("Local date changed; end this batch");
            return null;
        }

        await Delay(1000);
    }

    UO.Print("No date change observed within one minute");
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Sélectionnez l'année, le mois et le jour - classe de script

**Paramètres et déroulement de l’exécution :**

- MonthPart(timbre) est affiché dans son intégralité : division arrondie et MOD 100 extrait le mois. jour : les deux derniers chiffres ; shortYear—année incomplète. Pour 260930 nous obtenons 26, 9, 30.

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
        var stamp = UO.Date();
        var month = MonthPart(stamp);
        var day = stamp % 100;
        var shortYear = stamp / 10000;
        UO.Print(Convert.ToString(shortYear) + "/" + Convert.ToString(month) + "/" + Convert.ToString(day));
        return null;
    }

    dynamic MonthPart(dynamic stamp)
    {
        return stamp / 100 % 100;
    }
}
```
