[Українська](API-UO-SetBadObject) · [Русский](RU-API-UO-SetBadObject) · [English](EN-API-UO-SetBadObject) · [Deutsch](DE-API-UO-SetBadObject) · [Français](FR-API-UO-SetBadObject) · [Italiano](IT-API-UO-SetBadObject) · [Español](ES-API-UO-SetBadObject) · [繁體中文](ZH-TW-API-UO-SetBadObject) · [日本語](JA-API-UO-SetBadObject) · [한국어](KO-API-UO-SetBadObject)

# UO.SetBadObject

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.SetBadObject(object? arg0, object? arg1, object? arg2);
```

Exclut des itinéraires et interroge les chemins des cellules autour des objets du monde chargés sélectionnés par graphic et hue.

## Paramètres

- `ObjType` - Graphique/type de l'article, 0..65535. 0xFFFF ou -1 autorise n'importe quel type. Il ne s'agit pas d'un cas spécifique serial.
- `Color` — Teinte de l'élément, 0..65535. 0xFFFF ou -1 autorise n'importe quelle couleur ; 0 signifie exactement hue 0.
- `Radius` — Rayon dans les cellules, 0..255 inclus. 0 exclut une cellule d'élément. R exclut le carré max(abs(dx),abs(dy)) <= R qui l'entoure, y compris les cellules diagonales.

## Valeur de retour

void - aucune valeur de retour. Appelez sur une ligne séparée ; ce n'est pas true/false ou le nombre d'étapes.

## Comportement

- Des paramètres sont requis. Une plage inappropriée provoque une erreur de script plutôt qu’une troncature silencieuse des numéros.
- Les règles sont accumulées dans le runtime actuel. Les règles de correspondance sont combinées : le plus grand rayon est appliqué à un élément. ClearBadObjectList supprime toutes ces règles.
- Les éléments dynamiques chargés avec Container=0 sont pris en compte, y compris les portes accessibles au client. Les éléments à l'intérieur des conteneurs, NPC et les statistiques de carte ne sont pas sélectionnés par ce filtre. Pour les caractères, utilisez avoidMobiles, pour les cellules individuelles, utilisez SetBadLocation.
- Lorsque vous démarrez MoveXY/NewMoveXY/MoveXYZ/PMove ou GetPathArray/GetPathArray3D, un instantané des règles et des positions des éléments est créé. D'autres modifications apportées au monde et à la liste ne modifient pas cet instantané ; un nouveau lancement reçoit de nouvelles données.
- Le filtre n'envoie rien au serveur, ne force pas le conteneur fermé à charger le contenu et ne modifie pas le mouvement manuel. Les règles X/Y n'ont pas de limite Z distincte.
- Dans un hôte client standard, ces données d'état sont extraites du gestionnaire GetPersistentState et sont communes aux scripts/chat/macros du même monde/profil, et n'appartiennent pas à un seul script. Un autre processus ou un InjectionRuntimeState apparemment séparé a un état différent. Charger/effacer un profil peut le remplacer ; Les serial enregistrés sont toujours comparés au monde chargé.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Contourner les objets d'un certain type - script direct

**Paramètres et déroulement de l’exécution :**

- ObjType=0x398C - exemple graphic : remplacez par le type d'obstacle sur votre serveur. Color=0xFFFF sélectionne n'importe quelle couleur ; Radius=1 élimine un carré 3×3 autour de chaque élément correspondant.
- NewMoveXY va cinq cellules vers l'est, avec X/Y exact, à pied, sans rappel et avec timeout=5000 ms. ok=1 signifie atteindre l'objectif ; 0 ne confirme pas le contournement.

```csharp
UO.SetBadObject(0x398C, 0xFFFF, 1);
var ok = UO.NewMoveXY(UO.GetX() + 5, UO.GetY(), true, 0, false, 0, 5000);
UO.Print(Convert.ToString(ok));
```

### 2. Vérifiez le chemin avec la couleur exacte sans mouvement - fonction de script

**Paramètres et déroulement de l’exécution :**

- Color=0x0044 sélectionne uniquement ce hue et Radius=0 exclut uniquement la cellule occupée par l'élément. ClearBadObjectList supprime les règles de type et de couleur précédentes.
- GetPathArray renvoie les entrées [x,y,z], y compris l'origine. Un tableau vide signifie qu'il n'y a pas de chemin complet compte tenu des contraintes actuelles. Le personnage reste en place.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ClearBadObjectList();
    UO.SetBadObject(0x398C, 0x0044, 0);
    var path = UO.GetPathArray(UO.GetX() + 4, UO.GetY(), true, 0);
    UO.Print("Path records: " + Convert.ToString(ArrayLength(path)));
    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 3. Exclure temporairement les cellules de tous les objets du monde - classe de script

**Paramètres et déroulement de l’exécution :**

- ObjType=-1 et Color=-1 sont tous deux des caractères génériques. Radius=0 exclut les cellules de tous les objets du monde chargés, mais pas NPC ni le contenu des sacs.
- Le nettoyage s’applique aux demandes futures. Le chemin déjà reçu est enregistré ; il s'agit d'un tableau de coordonnées, pas d'un itinéraire actif.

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
        UO.SetBadObject(-1, -1, 0);
        var path = UO.GetPathArray(UO.GetX() + 2, UO.GetY(), true, 0);
        UO.ClearBadObjectList();
        UO.Print(Convert.ToString(ArrayLength(path)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```
