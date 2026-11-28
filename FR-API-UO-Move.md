# UO.Move

[Українська](UO-Topic-movement#uo-move) · [Русский](RU-UO-Topic-movement#uo-move) · [English](EN-UO-Topic-movement#uo-move) · [Deutsch](DE-UO-Topic-movement#uo-move) · [Français](FR-UO-Topic-movement#uo-move) · [Italiano](IT-UO-Topic-movement#uo-move) · [Español](ES-UO-Topic-movement#uo-move) · [繁體中文](ZH-TW-UO-Topic-movement#uo-move) · [日本語](JA-UO-Topic-movement#uo-move) · [한국어](KO-UO-Topic-movement#uo-move)

<a name="uo-move-signatures-c"></a>
## Signatures C#

```csharp
int UO.Move();
```

Lit le déplacement actuel du personnage sur la carte du client.

<a name="uo-move-paramètres"></a>
## Paramètres

Il n'y a pas de paramètres.

<a name="uo-move-valeur-de-retour"></a>
## Valeur de retour

Renvoie un entier. `1` indique un pas vers une autre case. `0` indique un arrêt, une rotation sur place ou l’attente du calcul du trajet.

Dans l’éditeur de scripts, `UO.Move() == 1` et `UO.Move() == true` sont équivalents, tout comme `UO.Move() == 0` et `UO.Move() == false`.

Le résultat de la commande est un indicateur numérique : 1 signifie une condition remplie, 0 signifie une condition non remplie. Après var result = command(...) vérifiez si (result != 0) ou if (result == 0). Enregistrez le résultat d'un appel : un appel répété peut effectuer à nouveau l'action ou lire l'état qui a déjà changé.

<a name="uo-move-comportement"></a>
## Comportement

- La commande lit uniquement l'état. Si le résultat est différent de zéro, le timer compatible TicksAnim est mis à jour. Les étapes demandées par la souris/les touches sont également comptées tant qu'elles restent dans la file d'attente.
- Pour arrêter l'itinéraire automatique, utilisez MoverStop. MoveOff contrôle d'autres étapes du clavier.

<a name="uo-move-scripts-c-autonomes"></a>
## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-move-exemple-simple"></a>
### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.Move();
UO.Print("Move: " + Convert.ToString(result));
```

<a name="uo-move-1-afficher-létat---script-direct"></a>
### 1. Afficher l'état - script direct

**Paramètres et déroulement de l’exécution :**

- Il n'y a pas d'arguments.
- 0 ne prouve pas que l'objectif a été atteint : le parcours aurait pu être annulé.

```csharp
UO.Print("Movement active or queued: " + Convert.ToString(UO.Move()));
```

<a name="uo-move-2-attendre-larrêt-de-manière-illimitée---fonction-de-script"></a>
### 2. Attendre l'arrêt de manière illimitée - fonction de script

**Paramètres et déroulement de l’exécution :**

- 100 attend plus de 50 ms définit la limite approximative de 5 secondes.
- L'exécution de cette vérification ne démarre ni n'arrête le mouvement.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var attempts = 0;
    while (Truth(UO.Move()) && Truth(attempts < 100))
    {
        await Delay(50);
        attempts = attempts + 1;
    }

    UO.Print("Still moving: " + Convert.ToString(UO.Move()));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-move-3-arrêter-la-route-active---classe-de-script"></a>
### 3. Arrêter la route active - Classe de script

**Paramètres et déroulement de l’exécution :**

- Move() vérifie l'activité, MoverStop() supprime la route.
- Les paquets déjà envoyés peuvent toujours être confirmés par le serveur.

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
        if (Truth(UO.Move()))
        {
            UO.MoverStop();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-move-implémentation-de-la-commande"></a>
## Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-move-uomove--uomove"></a>
### `UO.Move()` — `UO.Move()`

**Paramètres:** Aucun paramètre.

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Move`](FR-Runtime-Helpers-1#helper-154b50b709d95991).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Move`](FR-Runtime-Helpers-5#helper-51e2f2df2f86bdb0): `bridge.Move()`.
- [`InjectionScript.Runtime.InjectionApiUO.Timer`](FR-Runtime-Helpers-D#helper-da88028ce0608a94): `Timer()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int Move()

        {

            int result = bridge.Move();

            if (result != 0)

                ticksAnim = Timer();

            return result;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-moveoff"></a>
