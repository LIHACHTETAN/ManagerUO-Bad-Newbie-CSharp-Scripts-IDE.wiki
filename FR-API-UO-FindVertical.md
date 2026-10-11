[Українська](API-UO-FindVertical) · [Русский](RU-API-UO-FindVertical) · [English](EN-API-UO-FindVertical) · [Deutsch](DE-API-UO-FindVertical) · [Français](FR-API-UO-FindVertical) · [Italiano](IT-API-UO-FindVertical) · [Español](ES-API-UO-FindVertical) · [繁體中文](ZH-TW-API-UO-FindVertical) · [日本語](JA-API-UO-FindVertical) · [한국어](KO-API-UO-FindVertical)

# UO.FindVertical

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
int UO.FindVertical();
void UO.FindVertical(object? arg0);
```

Lit ou modifie la différence de hauteur autorisée dans la recherche par défaut.

## Paramètres

- `value` - Facultatif int. Sans argument - lecture ; valeur — réglage. La valeur est limitée à la plage 0..120 ; le négatif devient 0 plutôt que no-limit. Dans le nouveau runtime : 2 ; l'état restauré peut contenir une valeur différente. Le nombre fractionnaire est tronqué à zéro ; les chaînes numériques double/0x sont également acceptables. Utilisez int pour éviter la conversion implicite.

## Valeur de retour

Sans arguments : int - limite actuelle (différence en unités mondiales Z), introuvable ID, nombre d'objets ou bool. 0 signifie limite zéro, pas échec. Avec valeur : void - aucune valeur ; ce n'est pas true/false ou l'ancien paramètre. Une fois installé, lisez FindVertical() pour connaître la valeur stockée.

## Comportement

- Hauteur : abs(object.Z - player.Z), dans les deux sens, y compris la bordure. Pour 0 seul le même Z convient. Il ne s'agit pas du numéro d'étage ni du nombre de cellules horizontales.
- Le paramètre est stocké dans le runtime du script actuel ; ses procédures utilisent une valeur unique. Les environnements d'exécution indépendants ont des paramètres distincts. La lecture et l'écriture ne déclenchent pas de recherche, n'effacent pas FindItem/FindCount/GetFoundItems, n'envoient pas de paquet, ne déplacent pas de caractère ou ne chargent pas d'objets distants.
- FindTypeEx et FindTypesArrayEx utilisent ces limites lors de recherches au sol, mais pas à l'intérieur du conteneur. Les filtres restants sont type, hue, Ignore et la présence d'un objet chargé. FindAtCoord ignore les deux limites. Dans les commandes étendues, la distance explicite/maxZ peut remplacer les paramètres ; -1 dans de tels paramètres signifie prendre le réglage, par opposition à définir le réglage lui-même sur -1. FindList filtre également Z lors de la recherche de conteneurs ; l'exception de conteneur spécifiée ne s'applique pas à celui-ci.
- Avant de rechercher temporairement, enregistrez la valeur et restaurez-la dans Enfin. L'installation n'est pas automatiquement annulée. Fonctionne enfin avec une achèvement normale et une erreur de script détectée ; L'arrêt d'urgence ne peut pas être utilisé comme mécanisme de nettoyage.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Lecture, définition et limite de plage - Script direct

**Paramètres et déroulement de l’exécution :**

- précédent enregistre le réglage actuel. value:=10 définit la limite normale ; 1000 montre la limite à 120. Print lit le résultat comme un appel séparé sans argument. Restaure enfin le précédent.

```csharp
var previous = UO.FindVertical();
try
{
    UO.FindVertical(10);
    UO.Print(Convert.ToString(UO.FindVertical()));
    UO.FindVertical(1000);
    UO.Print(Convert.ToString(UO.FindVertical()));
}
finally
{
    UO.FindVertical(previous);
}
```

### 2. Recherche au sol temporaire - Fonction de script

**Paramètres et déroulement de l’exécution :**

- précédent enregistre le paramètre du code d'appel. 10 modifie uniquement FindVertical ; la deuxième limite reste la même. 0x0EED - graphiques dorés, -1 - n'importe quel hue, Container=-1 - monde, false - sans récursion de conteneur. identifiant - un serial ; != 0 vérifie la disponibilité. FindCount compte les objets/piles entiers. Restaure enfin le paramètre, pas la liste des résultats.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var previous = UO.FindVertical();
    try
    {
        UO.FindVertical(10);
        var id = UO.FindTypeEx(0x0EED, -1, -1, false);
        if (Truth(id != 0))
        {
            UO.Print(Hex(id) + ":" + Convert.ToString(UO.FindCount()));
        }
        else
        {
            UO.Print("0");
        }
    }
    finally
    {
        UO.FindVertical(previous);
    }

    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Fonction complète CountGroundInRange - classe de script

**Paramètres et déroulement de l’exécution :**

- CountGroundInRange(graphic, radius, height) stocke les deux limites, définit radius=5 et height=10, recherche graphic=0x0EED et renvoie FindCount(). Une pile est considérée comme un objet. La fonction complète est donnée après Main. Restaure enfin les deux limites même en sortant via return ; le résultat de la recherche reste disponible.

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
        var count = CountGroundInRange(0x0EED, 5, 10);
        UO.Print(Convert.ToString(count));
        return null;
    }

    dynamic CountGroundInRange(dynamic graphic, dynamic radius, dynamic height)
    {
        var oldDistance = UO.FindDistance();
        var oldVertical = UO.FindVertical();
        try
        {
            UO.FindDistance(radius);
            UO.FindVertical(height);
            UO.FindTypeEx(graphic, -1, -1, false);
            return UO.FindCount();
        }
        finally
        {
            UO.FindDistance(oldDistance);
            UO.FindVertical(oldVertical);
        }
    }
}
```
