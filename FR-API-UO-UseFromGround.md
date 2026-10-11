[Українська](API-UO-UseFromGround) · [Русский](RU-API-UO-UseFromGround) · [English](EN-API-UO-UseFromGround) · [Deutsch](DE-API-UO-UseFromGround) · [Français](FR-API-UO-UseFromGround) · [Italiano](IT-API-UO-UseFromGround) · [Español](ES-API-UO-UseFromGround) · [繁體中文](ZH-TW-API-UO-UseFromGround) · [日本語](JA-API-UO-UseFromGround) · [한국어](KO-API-UO-UseFromGround)

# UO.UseFromGround

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
int UO.UseFromGround(object? arg0);
int UO.UseFromGround(object? arg0, object? arg1);
```

Recherche un objet du graphic donné sur le terrain/dans le monde et appelle immédiatement son application. Généralement utilisé pour les objets à proximité, comme l'ouverture d'un sac à dos. Une fonctionnalité importante de ce runtime : la recherche est basée sur FindType et peut également trouver mobile avec le même body ; Il ne s’agit pas strictement d’une sélection d’éléments uniquement. Pour les éléments avec un rayon explicite et une sélection la plus proche, utilisez UseType(..., ground, ...).

## Paramètres

- `type` - Obligatoire graphic. Par exemple, 0x0E75 est un sac à dos. Nombre ou chaîne hexadécimale numérique ; nombre négatif/0xFFFF — n'importe quel graphic. Les valeurs corporelles telles que 0x0190 (homme) et 0x0191 (femme) peuvent sélectionner mobile ; ne les remplacez pas par l'élément type. Deux types ne sont pas transmis en même temps par ce formulaire.
- `color` - Facultatif hue, par défaut - 1 (n'importe lequel). Nombre négatif/0xFFFF - n'importe lequel, 0 - uniquement hue 0. Il n'y a pas d'autres paramètres : conteneur, distance, plus proche et maxZ ne sont pas ajoutés à cette commande.

## Valeur de retour

int - serial du premier objet trouvé, passé à UseObject, ou 0. Ce n'est pas le nombre d'objets, ni graphic ni true/false. L'objet peut être trouvé, mais le serveur peut ne pas autoriser son utilisation. Vérifiez id != 0 et l'effet de jeu attendu séparément.

## Comportement

- Utilise les courants FindDistance et FindVertical, prend en compte Ignore. Le conteneur de recherche est corrigé comme ground, le contenu imbriqué n'est pas parcouru. Les mobiles excluent self ; il n’y a pas de restriction distincte sur la vie/visibilité/notoriété.
- Met à jour FindItem/FindCount/GetFoundItems avec toutes les correspondances de recherche, mais n'applique que le premier résultat. Le plus proche n’est pas garanti ; les objets du monde sont vérifiés avant les mobiles.
- Ne ramasse pas un objet dans le sac à dos, ne déplace pas le personnage, n'attend pas la réponse du serveur ni la fin de la cible. S'il n'y a pas de correspondance, imprime un message. Pour rechercher sans action, utilisez [UO.FindType](FR-API-UO-FindType).

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Ouvrir un sac à dos couché d'un type standard - script direct

**Paramètres et déroulement de l’exécution :**

- type uniquement ; n'importe quel hue. Les FindDistance/FindVertical actuels sont utilisés. bag - ID du premier résultat, pas forcément le plus proche. Le contenu ne s'ouvrira que si le serveur le permet.

```csharp
var bag = UO.UseFromGround(0x0E75);
if (Truth(bag != 0))
{
    UO.AddObject("ground_bag", bag);
}
else
{
    UO.Print("No loaded ground backpack matches the search settings");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Appliquer un sac à dos de la couleur souhaitée à proximité à la même hauteur - fonction script

**Paramètres et déroulement de l’exécution :**

- La recherche est limitée à deux cellules et au même Z. La couleur 0x0044 est donnée à titre d'exemple : remplacez-la par hue de votre article. Les paramètres sont restaurés même en cas d'erreur.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var oldDistance = UO.FindDistance();
    var oldZ = UO.FindVertical();
    try
    {
        UO.FindDistance(2);
        UO.FindVertical(0);
        var bag = UO.UseFromGround(0x0E75, 0x0044);
        if (Truth(bag != 0))
        {
            UO.AddObject("colored_ground_bag", bag);
        }
    }
    finally
    {
        UO.FindDistance(oldDistance);
        UO.FindVertical(oldZ);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Fonction complète avec rayon de recherche explicite - Classe de script

**Paramètres et déroulement de l’exécution :**

- radius spécifie FindDistance plutôt que le troisième argument UseFromGround. 3000 ms — temps de visualisation de l'exemple, pas de confirmation d'ouverture ; type de fenêtre 3 - conteneur. Les résultats de cette recherche restent dans Rechercher*.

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
        var selected = OpenGroundBagWithin(2);
        if (Truth(selected != 0))
        {
            await Delay(3000);
            UO.CloseClientUIWindow(3, selected);
        }

        return null;
    }

    dynamic OpenGroundBagWithin(dynamic radius)
    {
        var previous = UO.FindDistance();
        try
        {
            UO.FindDistance(radius);
            return UO.UseFromGround(0x0E75, -1);
        }
        finally
        {
            UO.FindDistance(previous);
        }
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
