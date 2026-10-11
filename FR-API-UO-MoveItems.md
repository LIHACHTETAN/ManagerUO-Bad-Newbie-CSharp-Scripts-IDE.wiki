[Українська](API-UO-MoveItems) · [Русский](RU-API-UO-MoveItems) · [English](EN-API-UO-MoveItems) · [Deutsch](DE-API-UO-MoveItems) · [Français](FR-API-UO-MoveItems) · [Italiano](IT-API-UO-MoveItems) · [Español](ES-API-UO-MoveItems) · [繁體中文](ZH-TW-API-UO-MoveItems) · [日本語](JA-API-UO-MoveItems) · [한국어](KO-API-UO-MoveItems)

# UO.MoveItems

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
dynamic UO.MoveItems(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7);
```

Transfère tous les éléments appropriés directement d’un conteneur à un autre ou au sol. Les éléments sont sélectionnés par graphic et hue ; chaque pile est transférée entièrement. Il s'agit de transporter des objets, pas de marcher avec un personnage ou d'activer interactivement MassMove.

## Paramètres

- `Container` — Numéro de série du conteneur source, tel que backpack, "backpack", nom AddObject ou hex-ID. Le contenu doit déjà être téléchargé. 0 n'est pas une source valide ; ground ne sélectionne pas les éléments autour du personnage. Pour un sac à dos, utilisez backpack plutôt que self.
- `ItemsType` - Élément graphique, par exemple 0x0EED - or. Pas les choses ID ni le corps mobile. Nombre négatif ou 0xFFFF - tous types. Le masque de tableau/type n’est pas accepté.
- `ItemsColor` — Teinte les choses. -1 (ou autre nombre négatif) et 0xFFFF - n'importe lequel ; 0 - uniquement hue 0. Pas de serial et pas de notoriété.
- `MoveIntoID` — Série du conteneur de destination ou de l'alias de l'objet. Pour votre sac à dos - backpack. Pour les terrains - le numéro 0 (également ground/"ground"/UO.Ground()). La source et la destination doivent être différentes. -1 n'est pas l'abréviation de backpack dans cette commande. Self - serial mobile plutôt que de remplacer automatiquement son sac à dos.
- `X` — Pour un conteneur non nul, la position À L'INTÉRIEUR de sa gomme ; -1,-1 laisse le placement au serveur. Au sol - coordonnées mondiales 0..65535, les deux sont obligatoires et non négatives. Pas les pixels de l'écran du monde du jeu ni le point final du parcours.
- `Y` — Pour un conteneur non nul, la position À L'INTÉRIEUR de sa gomme ; -1,-1 laisse le placement au serveur. Au sol - coordonnées mondiales 0..65535, les deux sont obligatoires et non négatives. Pas les pixels de l'écran du monde du jeu ni le point final du parcours.
- `Z` — Hauteur du monde posé au sol ; utiliser l'altitude réelle du site (plage de protocole -128..127). Dans l'exemple du conteneur, indiquez 0. Il ne s’agit pas d’un index de couche d’équipement.
- `DelayMS` — Délai entre les requêtes acceptées en millisecondes. En réalité, max(GrabDelay, max(0, DelayMS)); il y a aussi une attente après le dernier transfert envoyé. 350 ne signifie pas les articles 350 et ne garantit pas la confirmation dans 350 ms.

## Valeur de retour

Inscription object ? renvoie en fait int 1/true si au moins une demande de transfert est acceptée, sinon 0/false. Il ne s’agit pas d’un nombre d’éléments ni d’une garantie que TOUS les matchs seront reportés. Vérifiez le contenu une fois que le serveur a répondu. Une annulation d'urgence annule la procédure et n'exige pas le retour du false.

## Comportement

- Les huit arguments sont requis. Une liste des enfants directs du conteneur d'origine est créée une seule fois ; Il n’y a pas de parcours récursif. Une fois qu'un sac est inclus dans la liste, il est déplacé comme un seul article avec son contenu, plutôt que d'être déballé.
- Prend la totalité de la pile actuelle de chaque match. La limite du nombre d'éléments ou d'unités n'est pas définie par cette commande ; pour de tels scénarios, voir [UO.MassMove](FR-API-UO-MassMove). Ignore n'est pas utilisé comme filtre supplémentaire pour cet échantillon.
- Avant chaque action, il revérifie que l'élément est toujours dans son contenant d'origine. L'interdiction d'imbriquer un conteneur dans lui-même/descendant et l'indisponibilité de l'article peuvent entraîner un saut. Une file d'attente n'est pas une transaction : les actions déjà soumises ne sont pas annulées.
- Si source=0, source/destination ou masse identique avec X/Y négatif, renvoie 0 et signale une erreur. Le serveur détermine la résolution, la portée, la capacité et le résultat final. N'effectuez pas d'autres opérations avec des objets soulevés en même temps.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Récupérez l'or d'un coffre sélectionné dans un sac à dos - script direct

**Paramètres et déroulement de l’exécution :**

- 0x0EED - type or ; -1 à ItemsColor - n'importe quel hue. -1,-1 après backpack est la position automatique dans la gump, pas dans le sol. 350 ms - le délai minimum souhaité, en tenant compte de GrabDelay. Toutes les piles d'or droites sont prises entières.

```csharp
var source = Asc(UO.GetSerial("lasttarget"), 0);
if (Truth(source == 0) || Truth(source == UO.Backpack()) || !(Truth(UO.Exists(source))))
{
    return null;
}
var sent = UO.MoveItems(source, 0x0EED, -1, "backpack", -1, -1, 0, 350);
if (Truth(Truth(sent) == false))
{
    UO.Print("No gold transfer request was accepted");
}

int Asc(object? value, int fallback = 0) { string text = Convert.ToString(value) ?? ""; if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase)) return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback; return int.TryParse(text, out int number) ? number : fallback; }
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Placer des bandages à l'emplacement spécifié de la gencive thoracique - fonction script

**Paramètres et déroulement de l’exécution :**

- 0x0E21 - des bandages, pas le corps humain. backpack est la source, la destination est serial du coffre. Tous les matchs sont dirigés vers un point 30,40 ; le serveur peut fusionner les piles ou ajuster la position.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var destination = Asc(UO.GetSerial("lasttarget"), 0);
    if (Truth(destination == 0) || Truth(destination == UO.Backpack()) || !(Truth(UO.Exists(destination))))
    {
        return null;
    }

    var sent = UO.MoveItems("backpack", 0x0E21, -1, destination, 30, 40, 0, 350);
    if (Truth(sent != 0))
    {
        UO.Print("Transfer requested; verify the destination contents");
    }

    return null;
}

int Asc(object? value, int fallback = 0)
{
    string text = Convert.ToString(value) ?? "";
    if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
        return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
    return int.TryParse(text, out int number) ? number : fallback;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Placer toutes les piles droites du type sélectionné côte à côte sur le sol - classe de scénario

**Paramètres et déroulement de l’exécution :**

- itemType spécifie le type, pas la quantité ; toutes ses piles droites sont transportées dans un sac à dos. X+1/Y/Z est un exemple de point adjacent à la même hauteur : pour une pente/un mur, sélectionnez la bonne coordonnée. L'affectation 0 est requise pour le mode monde. true indique uniquement une demande acceptée, pas un sac à dos libéré.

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
        if (!(Truth(DropTypeBesideMe(0x0EED))))
        {
            UO.Print("No ground drop request was accepted");
        }

        return null;
    }

    dynamic DropTypeBesideMe(dynamic itemType)
    {
        if (!(Truth(UO.Connected())) || Truth(UO.Dead()))
        {
            return false;
        }

        var x = UO.GetX() + 1;
        var y = UO.GetY();
        var z = UO.GetZ();
        return UO.MoveItems("backpack", itemType, -1, 0, x, y, z, 350);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
