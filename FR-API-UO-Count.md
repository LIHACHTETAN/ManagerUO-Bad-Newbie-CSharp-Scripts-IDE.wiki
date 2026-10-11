[Українська](API-UO-Count) · [Русский](RU-API-UO-Count) · [English](EN-API-UO-Count) · [Deutsch](DE-API-UO-Count) · [Français](FR-API-UO-Count) · [Italiano](IT-API-UO-Count) · [Español](ES-API-UO-Count) · [繁體中文](ZH-TW-API-UO-Count) · [日本語](JA-API-UO-Count) · [한국어](KO-API-UO-Count)

# UO.Count

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
int UO.Count(object? arg0);
int UO.Count(object? arg0, object? arg1);
int UO.Count(object? arg0, object? arg1, object? arg2);
```

Effectue une recherche et résume les unités des éléments trouvés.

## Paramètres

- `type` - Graphique/type d'un élément (par exemple 0x0EED), pas serial. -1 ou 0xFFFF - n'importe quel type.
- `ObjType` - Graphique/type d'un élément (par exemple 0x0EED), pas serial. -1 ou 0xFFFF - n'importe quel type.
- `color` — Teinte de l'élément ; -1 ou 0xFFFF - n'importe quelle couleur. Dans Count(type) et CountGround(type), la valeur par défaut est 1.
- `Color` — Teinte de l'élément ; -1 ou 0xFFFF - n'importe quelle couleur. Dans Count(type) et CountGround(type), la valeur par défaut est 1.
- `container` - Dans Count(type,color,container) : my ou numérique -1 - tous les éléments dont le propriétaire racine est self (y compris l'équipement et les sacs imbriqués) ; backpack/serial — le contenu du conteneur spécifié est récursif ; UO.Ground(), explicite 0/"0", ground ou 1 - objets et Mobile au sol. Dans CountEx, les numériques -1 et 0xFFFFFFFF signifient également le sol, mais le concret serial ne signifie que le contenu direct. CountEx prend backpack et nomme AddObject ; un nom inconnu provoque une erreur de script. Vérifiez le serial résultant avant d'appeler : un null explicite sélectionne le sol plutôt que le conteneur manquant.
- `Container` - Dans Count(type,color,container) : my ou numérique -1 - tous les éléments dont le propriétaire racine est self (y compris l'équipement et les sacs imbriqués) ; backpack/serial — le contenu du conteneur spécifié est récursif ; UO.Ground(), explicite 0/"0", ground ou 1 - objets et Mobile au sol. Dans CountEx, les numériques -1 et 0xFFFFFFFF signifient également le sol, mais le concret serial ne signifie que le contenu direct. CountEx prend backpack et nomme AddObject ; un nom inconnu provoque une erreur de script. Vérifiez le serial résultant avant d'appeler : un null explicite sélectionne le sol plutôt que le conteneur manquant.

## Valeur de retour

int — somme max(1, Montant) des éléments trouvés ; Chaque mobile ajoute 1. 0 aucune correspondance. Il s'agit du nombre d'unités et non du nombre de piles. FindItem, FindCount, FindFullQuantity et GetFoundItems sont mis à jour en même temps.

## Comportement

- Count, avec un ou deux arguments, recherche les éléments appartenant à self, y compris l'équipement et les sacs imbriqués. CountGround recherche toujours un terrain, y compris les mobiles correspondants, mais excluant self.
- Count(type,color,serial) contourne les sacs imbriqués, CountEx(type,color,serial) - uniquement le contenu direct. Les contraintes FindDistance/FindVertical s'appliquent au terrain ; Ignore s'applique aux objets trouvés.
- Le résultat dépend du contenu des conteneurs déjà reçus. Il n’y a pas d’ouverture automatique ni de demande de serveur pour un inventaire complet.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Calculer les unités d'or - script direct

**Paramètres et déroulement de l’exécution :**

- type=0x0EED, couleur=-1. Zone - sac à dos ; considérons la différence de récursivité Count/CountEx.
- Un pied de 1000 dast unités = 1000, pas 1.

```csharp
var units = UO.Count(0x0EED, -1, "backpack");
UO.Print("Units: " + Convert.ToString(units));
```

### 2. Afficher les unités et le nombre d'objets séparément - Fonction de script

**Paramètres et déroulement de l’exécution :**

- FindCount est lu immédiatement après Count, avant une autre recherche.
- Deux piles de 50 donnent des objets 2 et des unités 100.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var units = UO.Count(0x0EED, -1, "backpack");
    var items = UO.FindCount();
    UO.Print(Convert.ToString(items) + " items, " + Convert.ToString(units) + " units");
    return null;
}
```

### 3. Continuer seulement s'il y a suffisamment de quantité - classe de scénario

**Paramètres et déroulement de l’exécution :**

- 100 est le seuil d'unités dans cet exemple.
- Il s'agit d'une vérification instantanée et non d'une réservation d'articles. Les quantités peuvent changer entre la révision et le transfert.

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
        var units = UO.Count(0x0EED, -1, "backpack");
        if (Truth(units >= 100))
        {
            UO.Print("Enough units known to the client");
        }
        else
        {
            UO.Print("Not enough known units");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
