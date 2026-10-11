[Українська](API-UO-GetGlobal) · [Русский](RU-API-UO-GetGlobal) · [English](EN-API-UO-GetGlobal) · [Deutsch](DE-API-UO-GetGlobal) · [Français](FR-API-UO-GetGlobal) · [Italiano](IT-API-UO-GetGlobal) · [Español](ES-API-UO-GetGlobal) · [繁體中文](ZH-TW-API-UO-GetGlobal) · [日本語](JA-API-UO-GetGlobal) · [한국어](KO-API-UO-GetGlobal)

# UO.GetGlobal

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
string UO.GetGlobal(object? arg0);
dynamic UO.GetGlobal(object? arg0, object? arg1);
```

## Paramètres

- `name` — Nom sous forme courte. La casse est importante : "Loot" et "loot" sont des clés différentes. Ce n'est pas un chemin de fichier.
- `GlobalRegion` - GlobalRegion - étiquette de zone personnalisée, VarName - nom à l'intérieur ; les deux sont convertis en chaînes. Sous cette forme, le cas des deux parties n’a pas d’importance. Les étiquettes 0 et 1 sont valides, mais n'activent PAS le partage entre profils et ne sélectionnent PAS le stockage sur le serveur. N'utilisez pas le délimiteur de contrôle U+001F dans ces noms.
- `VarName` - GlobalRegion - étiquette de zone personnalisée, VarName - nom à l'intérieur ; les deux sont convertis en chaînes. Sous cette forme, le cas des deux parties n’a pas d’importance. Les étiquettes 0 et 1 sont valides, mais n'activent PAS le partage entre profils et ne sélectionnent PAS le stockage sur le serveur. N'utilisez pas le délimiteur de contrôle U+001F dans ces noms.

## Valeur de retour

Toujours string : GetGlobal(name) renvoie la chaîne stockée ou "N/A" si la clé est manquante. GetGlobal(GlobalRegion, VarName) renvoie en fait une chaîne ou "" si elle est absente, bien qu'enregistrée sous le nom object?. Ce n'est pas bool ou un numéro récupéré automatiquement.

## Comportement

- Le formulaire court et le formulaire de région sont deux magasins indépendants dans l’état d’exécution actuel. SetGlobal("x", value) n'écrit pas dans GetGlobal(0, "x"). L'instantané inclut les deux magasins, mais l'appel lui-même ne sauvegarde pas le fichier : l'écriture sur le disque est effectuée par le mécanisme de sauvegarde du profil. L'autre profil ne reçoit pas automatiquement ces valeurs. La déclaration globale var/variable et GList sont des mécanismes distincts.
- Les « N/A » (forme courte) et « » (forme régionale) retenus ne se distinguent pas de l'absence d'un GetGlobal. Pour les paramètres, sélectionnez des valeurs valides autres que le marqueur d'absence, ou créez une clé de présence distincte. Vérifiez d'abord la chaîne, puis convertissez le nombre.
- [UO.GetGlobal](FR-API-UO-GetGlobal) · [UO.SetGlobal](FR-API-UO-SetGlobal) · [UO.GListGet](FR-API-UO-GListGet)

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. GetGlobal - 1 - script direct

**Paramètres et déroulement de l’exécution :**

- Délai : manuel.delay - nom ; 350/600 - millisecondes. GetGlobal lit la ligne, IsNumeric la vérifie avant Val. UO.Wait met uniquement ce script en pause. L'exemple ne modifie pas la vitesse du réseau.

```csharp
var text = UO.GetGlobal("manual.delay");
var delayMs = 350;
if (Truth(text != "N/A") && Truth(IsNumeric(text)))
{
    var parsed = Val(text);
    if (Truth(parsed >= 50) && Truth(parsed <= 5000))
    {
        delayMs = checked((int)parsed);
    }
}
await Delay(delayMs);

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool IsNumeric(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out _);
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
double Val(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out var number) ? number : 0;
```

### 2. GetGlobal — 2 — fonction de script

**Paramètres et déroulement de l’exécution :**

- Mode : manuel et collecte - différentes étiquettes de zone ; mode - clé. La lecture de MANUAL/MODE trouve le manuel/le mode. Seul le mode masquage déclenche la compétence Dissimulation ; SetGlobal lui-même ne fait rien dans le jeu.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetGlobal("manual", "mode", "hide");
    UO.SetGlobal("gather", "mode", "idle");
    var mode = UO.GetGlobal("MANUAL", "MODE");
    if (Truth(mode == "hide"))
    {
        UO.UseSkill("Hiding");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. GetGlobal - 3 - classe de scénario

**Paramètres et déroulement de l’exécution :**

- ReadDelay(nom, repli) est affiché dans son intégralité : renvoie 350 ms de rechange pour les paramètres manquants, non numériques ou en dehors de la plage 50–5000. Le cycle est limité à trois tentatives d'attente, non infinies.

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
        for (int attempt = (int)(1); attempt <= 3; attempt += (int)(1))
        {
            await Delay(ReadDelay("manual.delay", 350));
        }

        return null;
    }

    dynamic ReadDelay(dynamic name, dynamic fallback)
    {
        var text = UO.GetGlobal(name);
        if (Truth(text == "N/A"))
        {
            return fallback;
        }

        if (!(Truth(IsNumeric(text))))
        {
            return fallback;
        }

        var value = Val(text);
        if (Truth(value < 50) || Truth(value > 5000))
        {
            return fallback;
        }

        return value;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool IsNumeric(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out _);
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    double Val(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out var number) ? number : 0;
}
```
