[Українська](API-UO-TargetToTile) · [Русский](RU-API-UO-TargetToTile) · [English](EN-API-UO-TargetToTile) · [Deutsch](DE-API-UO-TargetToTile) · [Français](FR-API-UO-TargetToTile) · [Italiano](IT-API-UO-TargetToTile) · [Español](ES-API-UO-TargetToTile) · [繁體中文](ZH-TW-API-UO-TargetToTile) · [日本語](JA-API-UO-TargetToTile) · [한국어](KO-API-UO-TargetToTile)

# UO.TargetToTile

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.TargetToTile(object? tile, object? x, object? y, object? z);
```

Répond immédiatement à une cible de serveur déjà active avec les coordonnées des tuiles.

## Paramètres

- `tile` - Tuile Graphique/type, 0..65535, pas serial. Zéro indique une cible de coordonnées sans graphiques spécifiés.
- `x` — Coordonnée du monde X sur la carte actuelle, 0..65535. Il ne s'agit pas d'un pixel d'écran ou d'une coordonnée Gump.
- `y` — Coordonnée Y du monde sur la carte actuelle, 0..65535.
- `z` - Hauteur du point de jeu, pour une cible réseau, utilisez -128..127. Il ne s'agit pas d'un sol ou d'une couche d'équipement.

## Valeur de retour

void - aucune valeur de retour. Appelez sur une ligne séparée ; ne pas utiliser comme true/false, serial ou type. Métadonnées object ? pour les formulaires compatibles ne change pas le résultat réel void.

## Comportement

- Sans curseur de serveur actif, il ne fait rien et ne crée pas de réponse différée. Pour une préparation préliminaire, utilisez WaitTargetObject/WaitTargetTile/WaitTargetXYZ.
- Les ClientRequest* locaux et autres vues de rappel ne sont pas traités par cette commande.
- Une cible avec graphic=0 nécessite un réticule ; Le viseur d'objet n'accepte pas le sol.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.TargetToTile");
UO.TargetToTile(0x0CCA, 1445, 1690, 0);
```

### 1. Répondre à open Sight - script direct

**Paramètres et déroulement de l’exécution :**

- Les paramètres donnent un exemple de point réel : remplacez les coordonnées et graphic par les valeurs souhaitées.
- Rien n’est ajouté à la future file d’attente des portées.

```csharp
if (Truth(UO.TargetPresent()))
{
    UO.TargetToTile(0x0CCA, 1445, 1690, 0);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Attendez d'abord la vue - fonction de script

**Paramètres et déroulement de l’exécution :**

- 3000 — attente maximale en millisecondes ; L'action qui a demandé la vue doit être effectuée préalablement.
- La commande n'est appelée qu'après l'apparition du viseur ; l'action du jeu peut alors se terminer par une panne du serveur.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.WaitForTarget(3000)))
    {
        UO.TargetToTile(0x0CCA, 1445, 1690, 0);
    }
    else
    {
        UO.Print("Target timeout");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Vérifier la réponse différée - classe de script

**Paramètres et déroulement de l’exécution :**

- CancelTarget ferme l'ancien viseur et efface la file d'attente.
- En l’absence d’un nouveau périmètre, le défi ne crée pas d’anticipation. La sortie de la file d'attente reste 0 à moins qu'un autre script ne la modifie.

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
        UO.CancelTarget();
        UO.TargetToTile(0x0CCA, 1445, 1690, 0);
        UO.Print("Queued: " + Convert.ToString(UO.IsWaitTargetActive()));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
## Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

### `UO.TargetToTile(tile, x, y, z)` — `UO.TargetToTile(Any,Any,Any,Any)`

**Paramètres:** `tile` (Any), `x` (Any), `y` (Any), `z` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-2#helper-24ad0fd53c70d6a9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TargetToTile`](FR-Runtime-Helpers-7#helper-78aa6e9faffa305f): `bridge.TargetToTile(Arg(0), Arg(1), Arg(2), Arg(3))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "targettotile":

                    bridge.TargetToTile(Arg(0), Arg(1), Arg(2), Arg(3)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
