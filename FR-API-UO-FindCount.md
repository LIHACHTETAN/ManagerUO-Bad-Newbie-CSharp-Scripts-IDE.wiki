[Українська](API-UO-FindCount) · [Русский](RU-API-UO-FindCount) · [English](EN-API-UO-FindCount) · [Deutsch](DE-API-UO-FindCount) · [Français](FR-API-UO-FindCount) · [Italiano](IT-API-UO-FindCount) · [Español](ES-API-UO-FindCount) · [繁體中文](ZH-TW-API-UO-FindCount) · [日本語](JA-API-UO-FindCount) · [한국어](KO-API-UO-FindCount)

# UO.FindCount

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
int UO.FindCount();
int UO.FindCount(object? arg0);
```

Lit le nombre de un dans la pile spécifiée si ID est passé. La forme sans arguments conserve une signification particulière : le nombre d'objets de la dernière recherche.

## Paramètres

- `id` — Série/ID d'un objet spécifique : int, chaîne décimale/hexadécimale ou alias défini self, backpack, lasttarget, lastobject ou nom AddObject. Ce n'est pas graphic/type. Argument facultatif. Lorsque ID est passé, le montant actuel de cet élément particulier est lu. L'alias finditem sélectionne explicitement le premier résultat de la recherche. Sans argument, le nombre d'objets trouvés est renvoyé.

## Valeur de retour

int : FindCount(id) — nombre d'unités dans la pile spécifiée (Montant) ; un seul élément normal donne 1, un élément inconnu/supprimé, un alias erroné ou un mobile donne 0. FindCount() sans ID est le nombre d'objets dans la dernière recherche : une pile est considérée comme un objet quel que soit le montant. Par exemple, trois piles de 20, 50 et 100 : FindCount()=3, FindCount(ID de la deuxième pile)=50, FindFullQuantity()=170.

## Comportement

- FindCount(id) équivaut à lire GetQuantity(id), ne déclenche pas de recherche et ne modifie pas FindItem/FindCount()/FindFullQuantity/GetFoundItems.
- ID signifie serial d'un élément particulier, pas type. Le changement de quantité est reflété la prochaine fois que FindCount(id) est appelé. La quantité dans l'article supprimé est 0 ; il ne recherche pas automatiquement une autre pile.
- La compatibilité d'origine sans arguments est conservée : FindCount() compte les objets. FindQuantity() lit une pile trouvée, FindFullQuantity() additionne les unités de la dernière recherche.
- Les données appartiennent à la dernière recherche normale de ce script. FindType avec les arguments 1–5, FindTypeEx, Count/CountEx/CountGround remplacent les résultats. Les commandes avancées de caractères filtrés ne sont pas nécessaires pour modifier cet instantané.
- Une nouvelle recherche sans correspondance efface FindItem, FindCount et FindFullQuantity et efface GetFoundItems. La lecture d’un résultat ne déclenche pas à elle seule une nouvelle recherche.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Quantité dans une pile spécifique par ID - script direct

**Paramètres et déroulement de l’exécution :**

- id=0x40001234 est un exemple de pile serial. Remplacez le ID de l'élément par le vôtre.
- Une pile d'unités 50 renverra 50 ; élément unique - 1 ; inconnu ID - 0.

```csharp
var amount = UO.FindCount("0x40001234");
UO.Print("Units: " + Convert.ToString(amount));
```

### 2. Rechercher un article et lire sa quantité - fonction script

**Paramètres et déroulement de l’exécution :**

- FindType reçoit type or 0x0EED, n'importe quel hue=-1, zone backpack et renvoie serial.
- L'élément serial renvoyé est transmis à FindCount. type 0x0EED lui-même ne peut pas être transféré ici.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var item = UO.FindType(0x0EED, -1, "backpack");
    if (Truth(item != ""))
    {
        var units = UO.FindCount(item);
        UO.Print(Convert.ToString(units));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. La quantité dans la dernière cible et dans le nom enregistré est la classe du scénario

**Paramètres et déroulement de l’exécution :**

- lasttarget doit indiquer un objet. AddObject stocke ce serial sous le nom selected_stack.
- FindCount résout le nom en ID et lit le montant. Si une cible de caractère est sélectionnée, 0 est renvoyé.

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
        var item = UO.GetSerial("lasttarget");
        if (Truth(UO.Exists(item)))
        {
            UO.AddObject("selected_stack", item);
            UO.Print(Convert.ToString(UO.FindCount("selected_stack")));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

### 4. Mesurer les résultats de recherche d'or - script direct

**Paramètres et déroulement de l’exécution :**

- type=0x0EED – or ; color=-1 — n'importe quel hue ; backpack - uniquement le contenu direct du sac à dos sous cette forme FindType.
- int — nombre d'éléments/caractères trouvés, 0 sans correspondances. Une pile d'unités 1000 compte comme un objet. Il ne s'agit pas d'une somme d'unités ; cela nécessite FindFullQuantity.

```csharp
var found = UO.FindType(0x0EED, -1, "backpack");
var value = UO.FindCount();
UO.Print(Convert.ToString(value));
```

### 5. Comparer les éléments et les unités - Fonction de script

**Paramètres et déroulement de l’exécution :**

- Les quatre lectures appartiennent à une recherche jusqu'à ce qu'une autre recherche soit appelée entre les deux.
- Par exemple, deux piles de 50 : Items=2, First stack=50, All units=100 ; Le premier ID contient l'unique ID d'une pile.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var found = UO.FindType(0x0EED, -1, "backpack");
    UO.Print("Items: " + Convert.ToString(UO.FindCount()));
    UO.Print("First stack: " + Convert.ToString(UO.FindQuantity()));
    UO.Print("All units: " + Convert.ToString(UO.FindFullQuantity()));
    UO.Print("First ID: 0x" + Hex(UO.FindItem()));
    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

### 6. Enregistrer le résultat jusqu'à la prochaine recherche - classe de script

**Paramètres et déroulement de l’exécution :**

- Le premier type est de l'or, le second 0x0F7A est un type distinct de réactif. La nouvelle équipe change le plan global.
- enregistré reste le numéro de la première recherche. La deuxième lecture s'applique au réactif même s'il n'y a pas de correspondance.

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
        var found = UO.FindType(0x0EED, -1, "backpack");
        var saved = UO.FindCount();
        found = UO.FindType(0x0F7A, -1, "backpack");
        UO.Print("Saved: " + Convert.ToString(saved));
        UO.Print("Current: " + Convert.ToString(UO.FindCount()));
        return null;
    }
}
```
