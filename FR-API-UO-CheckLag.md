[Українська](API-UO-CheckLag) · [Русский](RU-API-UO-CheckLag) · [English](EN-API-UO-CheckLag) · [Deutsch](DE-API-UO-CheckLag) · [Français](FR-API-UO-CheckLag) · [Italiano](IT-API-UO-CheckLag) · [Español](ES-API-UO-CheckLag) · [繁體中文](ZH-TW-API-UO-CheckLag) · [日本語](JA-API-UO-CheckLag) · [한국어](KO-API-UO-CheckLag)

# UO.CheckLag

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
int UO.CheckLag();
dynamic UO.CheckLag(object? arg0);
int UO.CheckLag(object? arg0, object? arg1);
```

Vérifie si une nouvelle réponse du serveur de jeu a été reçue dans le délai imparti. Pratique avant de poursuivre le script après un délai réseau.

## Paramètres

- `timeout` — timeout / timeoutMS — temps d'attente pour une tentative en millisecondes, converti en int. Une valeur négative est limitée à zéro. Avec 0 la requête peut être envoyée, mais il n'y a aucune attente de réponse ; Ce n'est pas un délai d'attente infini.
- `timeoutMS` — timeout / timeoutMS — temps d'attente pour une tentative en millisecondes, converti en int. Une valeur négative est limitée à zéro. Avec 0 la requête peut être envoyée, mais il n'y a aucune attente de réponse ; Ce n'est pas un délai d'attente infini.
- `retries` - tentatives - nombre TOTAL de tentatives, pas le nombre de répétitions supplémentaires. Se convertit en int et est limité de bas en haut à un. Par exemple, (250, 3) - jusqu'à trois tentatives à 250 ms ; une réponse réussie termine la vérification plus tôt.

## Valeur de retour

Indicateur numérique int : 1 (condition remplie) - nouvelle réponse reçue ; 0 (condition non remplie) - la demande est impossible ou le délai est expiré. Single parameter registration object? actually returns this int. Il ne s'agit pas de la valeur du ping ni du nombre de tentatives.

## Comportement

- CheckLag() fait une tentative, en attendant jusqu'à 10000 ms. CheckLag(timeoutMS) - une tentative avec l'attente spécifiée. CheckLag(timeout, retries) répète la vérification jusqu'à ce que le succès ou le nombre total de tentatives soit épuisé.
- L'attente retarde le script d'appel plutôt que de confirmer l'action du jeu. La commande ne se reconnecte pas et ne modifie pas les paramètres réseau. Le serveur peut ne pas répondre à l'écho : un échec en soi ne prouve pas que la connexion est rompue. Le timing dépend également de la programmation des flux ; N'appelez pas une vérification active sur chaque image. L'arrêt du script interrompt l'attente.
- [UO.GetPing](FR-API-UO-GetPing) · [UO.CheckLag](FR-API-UO-CheckLag) · [UO.IsOnline](FR-API-UO-IsOnline)

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. CheckLag - 1 - script direct

**Paramètres et déroulement de l’exécution :**

- Un formulaire sans paramètres peut attendre jusqu'à 10 secondes. true signifie une nouvelle réponse d'écho. Le masquage est appelé par une commande distincte et peut être remplacé par les mécanismes du jeu.

```csharp
if (Truth(Truth(UO.CheckLag()) == true))
{
    UO.UseSkill("Hiding");
}
else
{
    UO.Print("No fresh server response");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. CheckLag — 2 — fonction de script

**Paramètres et déroulement de l’exécution :**

- 250 — attente d'une tentative, 3 — nombre total de tentatives. En cas de succès, aucune autre tentative n'est effectuée ; avec 0 le script ne continue pas. Il ne s'agit pas d'une mesure de ping 250 ms ou de trois répétitions supplémentaires.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var responsive = UO.CheckLag(250, 3);
    if (Truth(responsive == 0))
    {
        UO.Print("No response after the allowed attempts");
        return null;
    }

    UO.Print("Fresh response received; the script can continue");
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. CheckLag - 3 - classe de scénario

**Paramètres et déroulement de l’exécution :**

- CanContinue(timeoutMs, tentatives) vérifie d'abord UO.IsOnline, puis la dernière réponse. false et 0 sont équivalents pour ce prédicat. Les tentatives 500 ms et 2 sont spécifiées séparément ; La fonction ne déclenche pas de reconnexion automatique.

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
        if (!(Truth(CanContinue(500, 2))))
        {
            return null;
        }

        UO.UseSkill("Hiding");
        return null;
    }

    dynamic CanContinue(dynamic timeoutMs, dynamic attempts)
    {
        if (Truth(Truth(UO.IsOnline()) == false))
        {
            return false;
        }

        return Truth(Truth(UO.CheckLag(timeoutMs, attempts)) == true);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
