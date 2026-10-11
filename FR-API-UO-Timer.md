[Українська](API-UO-Timer) · [Русский](RU-API-UO-Timer) · [English](EN-API-UO-Timer) · [Deutsch](DE-API-UO-Timer) · [Français](FR-API-UO-Timer) · [Italiano](IT-API-UO-Timer) · [Español](ES-API-UO-Timer) · [繁體中文](ZH-TW-API-UO-Timer) · [日本語](JA-API-UO-Timer) · [한국어](KO-API-UO-Timer)

# UO.Timer

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
int UO.Timer();
```

Lit la durée d'exécution de l'exécution actuelle en dixièmes de seconde. Convient à vos propres retards et marques d'action.

## Paramètres

Il n'y a pas de paramètres.

## Valeur de retour

int 0..2147483647; l'unité est 100 ms. À 399 ms 3 sera renvoyée. Il s'agit de l'indication de l'horloge, pas de true/false ni de la recharge restante.

## Comportement

- Il n'y a pas de paramètres, pas de formulaires avec arguments. Les parenthèses vides ne lisent que l'heure : l'appel n'attend pas, ne démarre pas de chronomètre et n'envoie pas de paquets au jeu.
- L'origine appartient à cette instance d'exécution. Une nouvelle procédure en cours d'exécution peut recevoir une nouvelle horloge ; Vous ne pouvez pas comparer les valeurs de différentes exécutions ni les stocker sous forme de date absolue. Pendant UO.Wait et une pause du script, le temps réel continue de s'écouler.
- La partie fractionnaire des dixièmes est écartée. Après environ 2485.5 jours, le nombre atteint 2147483647 et y reste sans déborder.
- Il s'agit de votre retard, pas d'un temps de recharge du serveur pour une compétence/sort ou d'une confirmation de succès. La commande ne vous permet pas de contourner les restrictions du serveur sur les mouvements, les sorts ou les scripts.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Mesurer la durée d'une opération - script direct

**Paramètres et déroulement de l’exécution :**

- WaitAsync(250) demande 250 ms ; le délai réel peut être plus long. La différence entre les deux marques est divisée par 10.0 pour obtenir les secondes. Étape d'indication UO.Timer - 100 ms.

```csharp
var started = UO.Timer();
await Delay(250);
var elapsed = UO.Timer() - started;
var seconds = elapsed / 10.0;
UO.Print("Elapsed seconds: " + Convert.ToString(seconds));

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

### 2. Limiter l'attente d'un réticule déjà demandé à trois secondes - fonction script

**Paramètres et déroulement de l’exécution :**

- La limite 30 est donnée en unités de cette fonction. UO.Wait(50) libère l'exécution entre les contrôles. UO.Targeting lit la présence d'un viseur ; l'exemple ne lance ni ne cible. Si la vue n'apparaît pas, le cycle se termine.
- Un contrôle supplémentaire de la limite supérieure met fin à l'attente même si le compteur s'est arrêté à la limite int. L'état de l'oscilloscope est lu à plusieurs reprises et peut changer entre les lectures.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var started = UO.Timer();
    while (Truth(UO.Timer() - started < 30) && !(Truth(UO.Targeting())))
    {
        if (Truth(UO.Timer() >= 2147483647))
        {
            break;
        }

        await Delay(50);
    }

    if (Truth(UO.Targeting()))
    {
        UO.Print("Target cursor available");
    }
    else
    {
        UO.Print("Target wait ended");
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Fonction d'intervalle de nouvelle tentative personnalisée - Classe de script

**Paramètres et déroulement de l’exécution :**

- IntervalPassed(démarré, courant, intervalle) est entièrement défini sous Principal. interval=5 — une demi-seconde en unités de cette horloge. L'intervalle négatif, l'inversion et int sur la borne supérieure donnent false ; atteindre l'intervalle donne exactement true.
- Il s'agit de votre retard, pas d'un temps de recharge du serveur pour une compétence/sort ou d'une confirmation de succès. La commande ne vous permet pas de contourner les restrictions du serveur sur les mouvements, les sorts ou les scripts.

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
        var started = UO.Timer();
        await Delay(500);
        var ready = IntervalPassed(started, UO.Timer(), 5);
        if (Truth(ready))
        {
            UO.Print("Local retry interval passed");
        }

        return null;
    }

    dynamic IntervalPassed(dynamic started, dynamic current, dynamic interval)
    {
        if (Truth(interval < 0) || Truth(current < started))
        {
            return false;
        }

        if (Truth(current >= 2147483647))
        {
            return false;
        }

        return current - started >= interval;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
