[Українська](API-UO-Drag) · [Русский](RU-API-UO-Drag) · [English](EN-API-UO-Drag) · [Deutsch](DE-API-UO-Drag) · [Français](FR-API-UO-Drag) · [Italiano](IT-API-UO-Drag) · [Español](ES-API-UO-Drag) · [繁體中文](ZH-TW-API-UO-Drag) · [日本語](JA-API-UO-Drag) · [한국어](KO-API-UO-Drag)

# UO.Drag

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
int UO.Drag(object? arg0);
int UO.Drag(object? arg0, object? arg1);
int UO.Drag(object? arg0, object? arg1, object? arg2);
void UO.Drag(object? arg0, object? arg1, object? arg2, object? arg3);
```

Élève un élément spécifique au curseur ; un formulaire distinct à quatre arguments fait glisser la souris dans une fenêtre Windows.

## Paramètres

- `id` — Série d'un élément/caractère spécifique : numéro, chaîne hexadécimale/décimale, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus ou nom enregistré AddObject. Ce n'est pas type. L'objet doit être chargé ; vérifiez Exists avant d'agir.
- `amount` — Nombre d'unités dans une pile. 0 ou une valeur négative signifie la pile entière ; le positif est limité par la quantité disponible. Ce n'est PAS le nombre de stacks qui limite MassMove. S'il est absent, est égal à 0.
- `timeout` - Troisième argument facultatif : attendez le Picking observé jusqu'au nombre de millisecondes spécifié ; la valeur par défaut est 0. Une valeur négative équivaut à 0.
- `fromX` — Quatre formulaires int uniquement : le X initial de la souris en pixels de la fenêtre client.
- `fromY` — Souris initiale Y en pixels de la fenêtre client.
- `toX` — La fin X de la souris en pixels.
- `toY` — La fin Y de la souris en pixels.

## Valeur de retour

Avec les arguments 1..3 int : 1 — la demande de levage a été acceptée par le client (avec timeout>0 un curseur occupé a également été observé) ; 0 — levée rejetée ou délai d'attente expiré. Avec quatre arguments null : aucune valeur de retour. Ce n'est pas un élément ID.

## Comportement

- Pour le transfert de jeu, la forme préférée est id[,amount[,timeout]] suivi de DropItem ou d'un simple MoveItem.
- Le formulaire fromX/fromY/toX/toY utilise les événements de la souris Windows : déplacer, appuyer, déplacer, relâcher. Il n'y a pas de confirmation du serveur et dépend du contenu/focus réel de la fenêtre.
- Un curseur occupé n'équivaut pas à un transfert réussi vers la destination. La capture et la libération sont des actions distinctes.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Ramassez la pile entière et mettez-la dans votre sac à dos - script direct

**Paramètres et déroulement de l’exécution :**

- butin - serial à AddObject. montant=0 signifie la pile entière ; -1/-1 définit la place automatique dans le gump.
- DropItem termine la capture du même runtime. La première signifie que la demande a été envoyée, pas la confirmation du serveur.

```csharp
if (Truth(UO.Drag("loot", 0)))
{
    var dropped = UO.DropItem("backpack", -1, -1, 0);
    UO.Print("Drop request: " + Convert.ToString(dropped));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Participez à la pile avec une attente limitée - fonction de script

**Paramètres et déroulement de l’exécution :**

- montant=10 — jusqu'à dix unités d'une pile ; timeout=500 ms.
- 44/55 - coordonnées à l'intérieur du sac à dos, pas sur la carte. Si l'élément ne peut pas être pris, DropItem n'est pas appelé.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Drag("loot", 10, 500)))
    {
        var dropped = UO.DropItem("backpack", 44, 55, 0);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Vérifiez les mains occupées avant de saisir - cours de script

**Paramètres et déroulement de l’exécution :**

- Un argument Drag signifie la pile entière et timeout=0.
- Picking vérifie le curseur partagé du client. N'exécutez pas deux migrations indépendantes en même temps.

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
        if (Truth(UO.Picking() == 0))
        {
            if (Truth(UO.Drag("loot")))
            {
                var dropped = UO.DropItem("backpack", -1, -1, 0);
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

### 4. Quatre coordonnées de souris - script direct

**Paramètres et déroulement de l’exécution :**

- Ce sont les pixels de la fenêtre : début (100,120), fin (260,180). Il n'y a pas de serial, de montant ou de délai d'attente.
- À utiliser uniquement lorsque les éléments requis se trouvent à ces endroits ; Pour les objets, l'adressage par serial est plus fiable.

```csharp
UO.Drag(100, 120, 260, 180);
```
