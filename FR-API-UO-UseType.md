[Українська](API-UO-UseType) · [Русский](RU-API-UO-UseType) · [English](EN-API-UO-UseType) · [Deutsch](DE-API-UO-UseType) · [Français](FR-API-UO-UseType) · [Italiano](IT-API-UO-UseType) · [Español](ES-API-UO-UseType) · [繁體中文](ZH-TW-API-UO-UseType) · [日本語](JA-API-UO-UseType) · [한국어](KO-API-UO-UseType)

# UO.UseType

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
int UO.UseType(object? arg0);
int UO.UseType(object? arg0, object? arg1);
int UO.UseType(object? arg0, object? arg1, object? arg2);
int UO.UseType(object? arg0, object? arg1, object? arg2, object? arg3);
int UO.UseType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
int UO.UseType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

Trouve un élément du graphic/type souhaité et l'applique. Par exemple, buvez une potion dans un sac à dos, ouvrez un sac à dos à proximité ou utilisez un objet d'un conteneur sélectionné. Cette commande ne recherche ni ne déplace le personnage. Si un élément nécessite une portée, la cible doit être préparée séparément.

## Paramètres

- `type` — Graphique de l'élément : nombre ou chaîne hexadécimale ; par exemple, 0x0F0C est un type de potion de guérison, 0x0E75 est un sac à dos. Ce n'est pas un caractère serial ou body. Un nombre négatif ou 0xFFFF autorise tout type ; pour une action significative, un graphic précis est préférable.
- `ObjType` — Graphique de l'élément : nombre ou chaîne hexadécimale ; par exemple, 0x0F0C est un type de potion de guérison, 0x0E75 est un sac à dos. Ce n'est pas un caractère serial ou body. Un nombre négatif ou 0xFFFF autorise tout type ; pour une action significative, un graphic précis est préférable.
- `color` — Teinte de l'élément, par défaut - 1 (n'importe lequel). Tout nombre négatif ou 0xFFFF supprime le filtre ; 0 choisit l'élément non peint. Pas de notoriété et pas de couleur du texte.
- `Color` — Teinte de l'élément, par défaut - 1 (n'importe lequel). Tout nombre négatif ou 0xFFFF supprime le filtre ; 0 choisit l'élément non peint. Pas de notoriété et pas de couleur du texte.
- `container` — Par défaut -1 : votre sac à dos et les sous-conteneurs chargés. "my" signifie la même chose. "backpack" ou le serial explicite du conteneur spécifie la racine du parcours récursif. ground/"ground"/UO.Ground(), les numériques 0/1 désignent uniquement les objets du monde. Self n'est pas synonyme de backpack ; utilisez un sac à dos explicite. Un alias d'objet inconnu/null peut être résolu comme un sac à dos : vérifiez d'abord le conteneur transféré en utilisant Exists.
- `distance` — Plage géométrique maximale X/Y, pas la longueur du trajet. L'argument par défaut ou négatif est FindDistance. 0 signifie la même cellule. Pour les objets en conteneur, le client prend en compte la distance avec le propriétaire.
- `nearest` — Par défaut true : sélectionnez l'élément le plus proche, s'il est égal, le plus petit serial. false : Trouvé pour la première fois en parcours sans tri. Pas le nombre d'éléments ou le mode de fonctionnement.
- `maxZ` — Différence absolue maximale entre la hauteur du monde Z et le personnage. L'argument par défaut ou négatif est FindVertical. 0 nécessite le même Z. Pour l'article dans le sac, la hauteur du conteneur extérieur au sol ou le personnage du propriétaire est utilisé ; les coordonnées internes du Gump ne sont pas considérées comme des coordonnées mondiales. Il s'agit d'un filtre de hauteur, et non d'une vérification de l'accessibilité piétonnière ou de la ligne de vue.

## Valeur de retour

int - serial de l'item pour lequel UseObject est appelé ; 0 s'il n'y a pas de correspondance. Même l'inscription auprès de ReturnKind object ? renvoie en fait un nombre. Il ne s'agit pas de true/false ou de confirmation d'utilisation par le serveur : vérifiez used != 0 plutôt que used == true. Une vérification distincte de l'état, du contenu ou du journal est requise pour que l'effet réussisse.

## Comportement

- Des arguments 1 à 6. Pour définir la plage, spécifiez également la couleur et le conteneur. Pour spécifier maxZ, complétez les six positions. Tableau type, masque via | et les objectifs supplémentaires ne sont pas acceptés par cette commande.
- Les formulaires réguliers avec int/string et les formulaires étendus utilisent CompactUseType : éléments uniquement, Ignore, distance et hauteur ; les conteneurs sont parcourus de manière récursive sur le contenu déjà chargé. Le conteneur de chargement ne s'ouvre pas automatiquement. FindItem/FindCount/GetFoundItems ne sont pas mis à jour par cette branche.
- La hauteur des propriétaires partagés et des conteneurs est calculée une fois par appel pour éviter de répéter le parcours pour chaque pile. Une chaîne de conteneurs circulaire ou excessivement profonde (maillons 128 sans racine trouvée) n'est pas utilisée comme correspondance de hauteur.
- Maintien d'un enregistrement commun compatible de deux object? : il achemine un appel vers bridge.UseType en utilisant FindType sur le sac à dos, en mettant à jour Find* et en sélectionnant le premier résultat. Pour une forme compacte prévisible, utilisez int/string plutôt que des conversions implicites de types valeur inappropriés.
- UseObject envoie une action d'incantation, mais la commande n'attend pas la cible, la guérison, la boisson, l'ouverture d'une fenêtre ou la panne du serveur. La plage de recherche n'étend pas la plage d'utilisation autorisée par le serveur.
- S'il n'y a pas de correspondance, le formulaire compact imprime le message et renvoie 0. S’il n’y a pas de caractère/de lien, le résultat ne doit pas être considéré comme une autorisation d’agir. Pour un ID précis, utilisez [UO.UseObject](FR-API-UO-UseObject).

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Appliquer une potion de guérison depuis un sac à dos - script direct

**Paramètres et déroulement de l’exécution :**

- 0x0F0C est un exemple de type standard de potion de guérison. Le serveur peut rejeter l'action en raison de l'état du personnage, de la latence ou de ses propres règles. La couleur et la plage ne sont pas spécifiées séparément : les valeurs par défaut s'appliquent.

```csharp
if (!(Truth(UO.Connected())) || Truth(UO.Dead()))
{
    return null;
}
var used = UO.UseType(0x0F0C);
if (Truth(used == 0))
{
    UO.Print("No matching healing potion in the loaded backpack");
}
else
{
    UO.Print("Potion use requested; check health and the game message");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Ouvrez le sac à dos le plus proche au sol dans deux cellules - fonction script

**Paramètres et déroulement de l’exécution :**

- 0x0E75 — type d'un sac à dos, -1 — n'importe quel hue, ground — objets du monde. 2 - cellules X/Y, true - les plus proches, 4 - différence Z. Sac de retour — ID. L'accès au contenu est déterminé par le serveur ; l'équipe ne récupère pas le sac à dos.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var bag = UO.UseType(0x0E75, -1, "ground", 2, true, 4);
    if (Truth(bag != 0))
    {
        UO.AddObject("nearby_bag", bag);
    }
    else
    {
        UO.Print("No suitable ground backpack within the selected bounds");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Utiliser un élément d'un conteneur présélectionné - classe de scénario

**Paramètres et déroulement de l’exécution :**

- itemType — graphic choses, source — conteneur serial séparé. L'assistant renvoie serial/0 de la même manière que UseType. Même un élément trouvé peut être interdit par le serveur d'être utilisé à partir de quelqu'un d'autre ou d'un conteneur distant.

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
        var source = Asc(UO.GetSerial("lasttarget"), 0);
        if (Truth(source == 0) || !(Truth(UO.Exists(source))))
        {
            return null;
        }

        UO.AddObject("supply", source);
        var used = UseFromNamedSupply(0x0F0C);
        if (Truth(used == 0))
        {
            UO.Print("Supply item was not found with these filters");
        }

        return null;
    }

    dynamic UseFromNamedSupply(dynamic itemType)
    {
        var source = Asc(UO.GetSerial("supply"), 0);
        if (Truth(source == 0) || !(Truth(UO.Exists(source))))
        {
            return 0;
        }

        return UO.UseType(itemType, 0, source, 2, false, 16);
    }

    int Asc(object? value, int fallback = 0)
    {
        string text = Convert.ToString(value) ?? "";
        if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
            return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
        return int.TryParse(text, out int number) ? number : fallback;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
