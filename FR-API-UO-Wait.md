[Українська](API-UO-Wait) · [Русский](RU-API-UO-Wait) · [English](EN-API-UO-Wait) · [Deutsch](DE-API-UO-Wait) · [Français](FR-API-UO-Wait) · [Italiano](IT-API-UO-Wait) · [Español](ES-API-UO-Wait) · [繁體中文](ZH-TW-API-UO-Wait) · [日本語](JA-API-UO-Wait) · [한국어](KO-API-UO-Wait)

# UO.Wait

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.Wait(object? waitTimeMS);
```

Met en pause le script en cours pendant le nombre de millisecondes spécifié. Utile entre les vérifications d'état répétées pour empêcher le script de s'exécuter en boucle continue.

## Paramètres

- `waitTimeMS` — Temps entier en millisecondes : 1000 = une seconde. Utilisez 0..2147483647. Il ne s'agit pas du nombre d'étapes, ni des secondes, ni du délai d'attente de confirmation du serveur.

## Valeur de retour

void - aucun résultat. Appelez sur une ligne séparée. La fin du délai ne signifie pas que l'objet a bougé, que le sort est terminé ou que la connexion est établie : vérifiez séparément l'état souhaité.

## Comportement

- Zero ne crée aucun réel retard et ne convient pas comme pause dans une boucle rapide. Un temps négatif ne signifie pas l'infini : UO.Wait le réduit à 0 ; UO.Wait/sleep peut le rejeter avec des rappels actifs, et dans le pont client sans eux, il n'attendra pas. Pour un script portable, utilisez uniquement des heures non négatives.

## Exemple .csx

```csharp
UO.Wait(100);
// For an asynchronous script, use the host helper:
await WaitAsync(100);
```

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.Wait");
UO.Wait(250);
```

### 1. UO.Wait - 1 - script direct

**Paramètres et déroulement de l’exécution :**

- 250 - quart de seconde. La ligne suivante est exécutée après avoir attendu ; Le message Delay complete est le texte de l’exemple, pas le résultat renvoyé.

```csharp
UO.Wait(250);
UO.Print("Delay complete");
```

### 2. UO.Wait — 2 — fonction de script

**Paramètres et déroulement de l’exécution :**

- WaitForOnline est entièrement déclaré dans ce script. L'argument 20 signifie un maximum de vingt pauses de 250 ms. La connexion est vérifiée avant les pauses et à nouveau après la dernière. L'assistant renvoie l'état Connected (1/0) ; La commande wait elle-même ne renvoie rien et ne se connecte pas au serveur.

```csharp
return  RunScenario();
 object? RunScenario()
{
    return WaitForOnline(20);
    return null;
}

dynamic WaitForOnline(dynamic checks)
{
    while (Truth(checks > 0))
    {
        if (Truth(UO.Connected()))
        {
            return 1;
        }

        UO.Wait(250);
        checks = checks - 1;
    }

    return UO.Connected();
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. UO.Wait - 3 - classe de scénario

**Paramètres et déroulement de l’exécution :**

- La boucle effectue exactement trois lectures de poids. Entre les lectures, il y a deux pauses de 500 ms, après la dernière il n'y a pas de pause. Un message est imprimé lors de la première lecture et lorsque le poids change. La variable précédente stocke la valeur à comparer, plutôt que d'ajuster le poids du jeu.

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
        var previous = -1;
        var checks = 0;
        while (Truth(checks < 3))
        {
            var weight = UO.Weight();
            if (Truth(weight != previous))
            {
                UO.Print("Weight: " + Convert.ToString(weight));
                previous = weight;
            }

            checks = checks + 1;
            if (Truth(checks < 3))
            {
                UO.Wait(500);
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
## Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

### `UO.Wait(waitTimeMS)` — `UO.Wait(Any)`

**Paramètres:** `waitTimeMS` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`ClassicUO.CSharp.CSharpScriptGlobals.WaitAsync`](FR-Runtime-Helpers-9#helper-9c101b0f584344bd).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-C#helper-cdc8797b38537800).
- [`InjectionScript.Runtime.InjectionApiUO.WaitWithEvents`](FR-Runtime-Helpers-0#helper-0b888612bd2babbf): `WaitWithEvents(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public async Task WaitAsync(int milliseconds)
    {
        ArgumentOutOfRangeException.ThrowIfNegative(milliseconds);
        Checkpoint();
        // Short slices allow Pause to suspend further script progress promptly.
        int remaining = milliseconds;
        while (remaining > 0)
        {
            int slice = Math.Min(remaining, 25);
            await Task.Delay(slice, Cancellation).ConfigureAwait(false);
            Checkpoint(); remaining -= slice;
        }
    }
```

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "wait": WaitWithEvents(Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
