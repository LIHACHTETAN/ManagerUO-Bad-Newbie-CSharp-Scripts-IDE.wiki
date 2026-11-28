[Українська](API-UO-DisconnectedTime) · [Русский](RU-API-UO-DisconnectedTime) · [English](EN-API-UO-DisconnectedTime) · [Deutsch](DE-API-UO-DisconnectedTime) · [Français](FR-API-UO-DisconnectedTime) · [Italiano](IT-API-UO-DisconnectedTime) · [Español](ES-API-UO-DisconnectedTime) · [繁體中文](ZH-TW-API-UO-DisconnectedTime) · [日本語](JA-API-UO-DisconnectedTime) · [한국어](KO-API-UO-DisconnectedTime)

# UO.DisconnectedTime

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
dynamic UO.DisconnectedTime();
```

Renvoie le tampon du calendrier de la dernière fois que la connexion au jeu a été perdue. Il est nécessaire pour diagnostiquer une rupture et estimer la durée d'une connexion terminée, et non pour déterminer le nombre de tentatives de connexion.

## Paramètres

Il n'y a pas de paramètres.

## Valeur de retour

double : nombre de jours de 1899-12-30 avec partie fractionnaire de jour. Après la pause - le moment où le client a remarqué la panne ; avant la première pause est le moment où le propriétaire de la session a été créé. Ce n'est pas un indicateur hors ligne ni des millisecondes.

## Comportement

- Il n'y a pas d'arguments. L'historique est commun aux scripts d'un même propriétaire de session : démarrage tardif, pause et fermeture IDE ne modifient pas les marques. Un nouveau processus de session commence une nouvelle histoire ; ce n'est pas un journal de toutes les connexions.
- Une tentative de connexion échouée sans que le personnage n'apparaisse dans le monde n'est pas considérée comme une connexion réussie. Les contrôles hors ligne répétés ne modifient pas l'heure d'arrêt. Pour l'état actuel, utilisez UO.Connected() plutôt qu'une date non nulle.
- Les horloges sont extraites de l'horloge locale de l'ordinateur. La différence multipliée par 86400 donne les secondes calendaires ; Changer l’horloge/le fuseau horaire peut fausser les résultats. Pour les délais d'attente, utilisez Timer() monotone. Les appels individuels ne forment pas un instantané atomique ; la même marque n'est pas une connexion ID unique.
- UO.Wait prend des millisecondes. La pause automatique en cas de perte de connexion et la pause manuelle retardent l'exécution des exemples : la vérification du délai d'attente ne se poursuivra qu'après la suppression de la pause. Ces commandes ne se réactivent pas et ne permettent pas la reconnexion automatique.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.DisconnectedTime();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

### 1. Estimer la durée d'une connexion terminée - script direct

**Paramètres et déroulement de l’exécution :**

- CompletedConnectionSeconds() renvoie les secondes ou -1 s'il n'y a pas de connexion terminée ou si l'entrée a changé entre les lectures. 86400 — secondes dans une journée. Seul le dernier couple entrée/rupture est recalculé ; La fonction ne résume pas l'historique de toutes les sessions.
- UO.Wait prend des millisecondes. La pause automatique en cas de perte de connexion et la pause manuelle retardent l'exécution des exemples : la vérification du délai d'attente ne se poursuivra qu'après la suppression de la pause. Ces commandes ne se réactivent pas et ne permettent pas la reconnexion automatique.

```csharp
var seconds = CompletedConnectionSeconds();
if (Truth(seconds >= 0))
{
    UO.AddToSystemJournal("Completed connection seconds: " + Convert.ToString(seconds));
}

dynamic CompletedConnectionSeconds()
{
    var login = UO.ConnectedTime();
    var loss = UO.DisconnectedTime();
    if (Truth(login == 0) || Truth(loss < login) || Truth(UO.Connected()))
    {
        return -1;
    }
    if (Truth(UO.ConnectedTime() != login))
    {
        return -1;
    }
    return (loss - login) * 86400.0;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Demander une connexion après une courte attente hors ligne - fonction de script

**Paramètres et déroulement de l’exécution :**

- Lorsque la pause automatique est activée, ce contrôleur se ferme immédiatement ; Pour travailler hors ligne, il doit être éteint au préalable. Après UO.Wait(1000) hors ligne et la marque de rupture précédente sont à nouveau vérifiées. Connect ne garantit pas le succès et ne remplace pas le paramètre de reconnexion automatique.
- UO.Wait prend des millisecondes. La pause automatique en cas de perte de connexion et la pause manuelle retardent l'exécution des exemples : la vérification du délai d'attente ne se poursuivra qu'après la suppression de la pause. Ces commandes ne se réactivent pas et ne permettent pas la reconnexion automatique.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.GetPauseScriptOnDisconnectStatus()))
    {
        return null;
    }

    if (Truth(UO.Connected()))
    {
        return null;
    }

    var loss = UO.DisconnectedTime();
    await Delay(1000);
    if (!(Truth(UO.Connected())) && Truth(UO.DisconnectedTime() == loss))
    {
        UO.Connect();
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Notez la pause entre les vérifications - classe de script

**Paramètres et déroulement de l’exécution :**

- La comparaison avec previousLoss remarque une pause même après la rentrée. 30 secondes limitent la surveillance pendant l'exécution du script, WaitAsync(250) libère le thread entre les vérifications. Plusieurs interruptions peuvent être combinées en une seule notification.
- UO.Wait prend des millisecondes. La pause automatique en cas de perte de connexion et la pause manuelle retardent l'exécution des exemples : la vérification du délai d'attente ne se poursuivra qu'après la suppression de la pause. Ces commandes ne se réactivent pas et ne permettent pas la reconnexion automatique.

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
        var previousLoss = UO.DisconnectedTime();
        var started = Environment.TickCount;
        while (Truth(Environment.TickCount - started < 30.0))
        {
            if (Truth(UO.DisconnectedTime() != previousLoss))
            {
                UO.AddToSystemJournal("A connection loss occurred; check the session");
                return null;
            }

            await Delay(250);
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
## Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

### `UO.DisconnectedTime()` — `UO.DisconnectedTime()`

**Paramètres:** Aucun paramètre.

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-F#helper-f230bc603d709397).
- [`InjectionScript.Runtime.InjectionApiUO.UpdateConnectionState`](FR-Runtime-Helpers-0#helper-08d0c1fed024f5dd): `UpdateConnectionState()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "disconnectedtime":

                    UpdateConnectionState();

                    return new InjectionValue(state.DisconnectedTime.ToOADate());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
