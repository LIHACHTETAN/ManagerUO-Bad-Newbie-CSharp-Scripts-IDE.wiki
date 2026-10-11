[Українська](API-UO-SetBadLocation) · [Русский](RU-API-UO-SetBadLocation) · [English](EN-API-UO-SetBadLocation) · [Deutsch](DE-API-UO-SetBadLocation) · [Français](FR-API-UO-SetBadLocation) · [Italiano](IT-API-UO-SetBadLocation) · [Español](ES-API-UO-SetBadLocation) · [繁體中文](ZH-TW-API-UO-SetBadLocation) · [日本語](JA-API-UO-SetBadLocation) · [한국어](KO-API-UO-SetBadLocation)

# UO.SetBadLocation

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.SetBadLocation(object? arg0, object? arg1);
```

Ajoute X/Y à la liste des cellules interdites pour les itinéraires suivants MoveXY, NewMoveXY, MoveXYZ, PMove et requêtes GetPathArray/GetPathArray3D.

## Paramètres

- `X` — Monde X de la cellule exclue.
- `Y` — Monde Y de la cellule exclue.

## Valeur de retour

void - aucune valeur de retour. Appelez sur une ligne séparée ; ce n'est pas true/false ou le nombre d'étapes.

## Comportement

- La clé se compose de X/Y, pas de carte et Z. Les coordonnées doivent être des nombres entiers compris entre 0..65535 ; sortir de portée provoque une erreur de script.
- Les interdictions s'appliquent au moteur d'exécution du script appelant. La nouvelle route ou demande en reçoit un instantané. Un itinéraire déjà en cours d'exécution enregistre son instantané, y compris le recalcul interne. Après avoir modifié la liste, démarrez un nouvel itinéraire.
- Il ne s'agit pas d'un changement de carte : les mouvements manuels normaux et les autres itinéraires d'exécution ne reçoivent pas cette interdiction. Vous pouvez quitter la case d'origine, même si elle est marquée comme interdite.
- Dans un hôte client standard, ces données d'état sont extraites du gestionnaire GetPersistentState et sont communes aux scripts/chat/macros du même monde/profil, et n'appartiennent pas à un seul script. Un autre processus ou un InjectionRuntimeState apparemment séparé a un état différent. Charger/effacer un profil peut le remplacer ; Les serial enregistrés sont toujours comparés au monde chargé.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Exclure la cellule voisine du calcul - script direct

**Paramètres et déroulement de l’exécution :**

- X/Y - cellule à l'est du personnage.
- Si un parcours est possible, un autre chemin complet est renvoyé ; le personnage ne bouge pas.

```csharp
UO.SetBadLocation(UO.GetX() + 1, UO.GetY());
var path = UO.GetPathArray(UO.GetX() + 3, UO.GetY(), true, 0);
UO.Print(Convert.ToString(ArrayLength(path)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 2. Ajouter deux cellules - fonction de script

**Paramètres et déroulement de l’exécution :**

- Chaque appel ajoute une paire X/Y.
- La répétition d’une paire ne crée pas une seconde interdiction distincte ; Z n'est pas un paramètre.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetBadLocation(1445, 1690);
    UO.SetBadLocation(1445, 1691);
    return null;
}
```

### 3. Placer un obstacle connu dans une cellule adjacente - classe de scénario

**Paramètres et déroulement de l’exécution :**

- Remplacez les coordonnées par une cellule vraiment infranchissable. La commande configure les données d'itinéraire locales et ne crée pas d'objet dans le monde.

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
        int x = UO.GetX() + 1;
        int y = UO.GetY();
        UO.SetBadLocation(x, y);
        UO.Print($"Marked known blocked location: {x},{y}");
        return null;
    }
}
```
