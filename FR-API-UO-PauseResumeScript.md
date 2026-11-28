[Українська](API-UO-PauseResumeScript) · [Русский](RU-API-UO-PauseResumeScript) · [English](EN-API-UO-PauseResumeScript) · [Deutsch](DE-API-UO-PauseResumeScript) · [Français](FR-API-UO-PauseResumeScript) · [Italiano](IT-API-UO-PauseResumeScript) · [Español](ES-API-UO-PauseResumeScript) · [繁體中文](ZH-TW-API-UO-PauseResumeScript) · [日本語](JA-API-UO-PauseResumeScript) · [한국어](KO-API-UO-PauseResumeScript)

# UO.PauseResumeScript

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.PauseResumeScript(object? scriptIndex);
```

Active/désactive la pause manuelle d'une exécution active. Utilisez-le pour arrêter temporairement l'exploitation minière ou une autre procédure sans perdre sa progression actuelle.

## Paramètres

- `scriptIndex` - Obligatoire ScriptIndex - index de lancement actuel : 0 signifie le premier, puis 1, 2... Faites-le passer par GetScriptsList ; ce n'est pas serial, le nom du fichier, ni le résultat de StartScript. Un index négatif/manquant ne change rien.

## Valeur de retour

void - aucune valeur de retour. Ne comparez pas l'appel à true/1. Vérifiez l'état en lisant séparément GetScriptState ; le résultat d'une telle lecture est 0 (pas de démarrage), 1 (en cours d'exécution), 2 (pause).

## Comportement

- Fonctionne uniquement avec les exécutions de la session en cours. Un onglet ouvert sans exécution n'est pas un lancement actif. L'arrêt ne supprime pas le fichier d'origine et ne déconnecte pas la connexion au serveur.
- Les indices sont dynamiques : les positions peuvent changer après la fin d'une autre exécution. Plusieurs appels API ne sont pas une opération atomique. Les exemples sont conçus pour l'absence de modifications parallèles dans la liste ; recherchez à nouveau le lancement souhaité avant l'action et ne stockez pas l'index via UO.Wait.
- Il s'agit d'un commutateur et non d'une commande « toujours continuer ». Les pauses manuelles et automatiques sont indépendantes : le passage en manuel ne supprime pas la pause de rupture de connexion. Le code 2 n'explique pas la raison de la pause. Si vous arrêtez votre propre lancement de cette manière, il ne pourra pas passer le prochain appel pour le continuer ; reprendre depuis IDE/manager ou un autre script.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

```csharp
for (int index = 0; index < UO.GetScriptsCount(); index++)
    if (UO.GetScriptName(index) == "Worker")
    { UO.PauseResumeScript(index); break; }
```

### 1. Basculer la pause par nom - script direct

**Paramètres et déroulement de l’exécution :**

- MineOre est un exemple du nom d'affichage d'une procédure déjà en cours d'exécution. FindNamedRun renvoie le premier index correspondant ou -1. Appel depuis un autre contrôleur ; appeler à nouveau modifie la pause manuelle.
- Les indices sont dynamiques : les positions peuvent changer après la fin d'une autre exécution. Plusieurs appels API ne sont pas une opération atomique. Les exemples sont conçus pour l'absence de modifications parallèles dans la liste ; recherchez à nouveau le lancement souhaité avant l'action et ne stockez pas l'index via UO.Wait.

```csharp
var index = FindNamedRun("MineOre");
if (Truth(index >= 0))
{
    UO.PauseResumeScript(index);
}

dynamic FindNamedRun(dynamic wanted)
{
    var indices = UO.GetScriptsList();
    foreach (var index in indices)
    {
        if (Truth(UO.GetScriptName(index) == wanted))
        {
            return index;
        }
    }
    return -1;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Suspendre un démarrage en cours - fonction de script

**Paramètres et déroulement de l’exécution :**

- Check == 1 limite l'action à un déclencheur en cours d'exécution. La valeur 2 n'est pas utilisée comme indication de « pause manuelle claire » car elle peut indiquer une absence de communication.
- Les indices sont dynamiques : les positions peuvent changer après la fin d'une autre exécution. Plusieurs appels API ne sont pas une opération atomique. Les exemples sont conçus pour l'absence de modifications parallèles dans la liste ; recherchez à nouveau le lancement souhaité avant l'action et ne stockez pas l'index via UO.Wait.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var index = FindNamedRun("MineOre");
    if (Truth(index >= 0))
    {
        if (Truth(UO.GetScriptState(index) == 1))
        {
            UO.PauseResumeScript(index);
        }
    }

    return null;
}

dynamic FindNamedRun(dynamic wanted)
{
    var indices = UO.GetScriptsList();
    foreach (var index in indices)
    {
        if (Truth(UO.GetScriptName(index) == wanted))
        {
            return index;
        }
    }

    return -1;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Sélectionnez exécuter par fichier - classe de script

**Paramètres et déroulement de l’exécution :**

- Remplacez le chemin absolu par le vôtre. FindFileRun compare les chemins sans tenir compte de la casse et renvoie la première exécution de ce fichier ; Plusieurs procédures peuvent être exécutées dans un seul fichier.
- Les indices sont dynamiques : les positions peuvent changer après la fin d'une autre exécution. Plusieurs appels API ne sont pas une opération atomique. Les exemples sont conçus pour l'absence de modifications parallèles dans la liste ; recherchez à nouveau le lancement souhaité avant l'action et ne stockez pas l'index via UO.Wait.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var wantedPath = "D:/Game/AutoLoad/Scripts/Worker.csx";
        var index = FindFileRun(wantedPath);
        if (Truth(index >= 0))
        {
            UO.PauseResumeScript(index);
        }

        return null;
    }

    dynamic FindFileRun(dynamic wantedPath)
    {
        var indices = UO.GetScriptsList();
        foreach (var index in indices)
        {
            if (Truth(Convert.ToString(ReplaceText(UO.GetScriptPath(index), Chr(92), "/")) == Convert.ToString(ReplaceText(wantedPath, Chr(92), "/"))))
            {
                return index;
            }
        }

        return -1;
    }

    string Chr(object? value) => ((char)Convert.ToInt32(value)).ToString();
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    string ReplaceText(object? value, object? oldValue, object? newValue) => (Convert.ToString(value) ?? "").Replace(Convert.ToString(oldValue) ?? "", Convert.ToString(newValue) ?? "");
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
## Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

### `UO.PauseResumeScript(scriptIndex)` — `UO.PauseResumeScript(Any)`

**Paramètres:** `scriptIndex` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-E#helper-ee0180e0a4ce62fc).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PauseResumeScript`](FR-Runtime-Helpers-E#helper-eb45b6d1694177c2): `bridge.PauseResumeScript(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "pauseresumescript": bridge.PauseResumeScript(Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
