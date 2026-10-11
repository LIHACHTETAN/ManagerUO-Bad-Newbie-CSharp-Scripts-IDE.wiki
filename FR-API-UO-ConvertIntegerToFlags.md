[Українська](API-UO-ConvertIntegerToFlags) · [Русский](RU-API-UO-ConvertIntegerToFlags) · [English](EN-API-UO-ConvertIntegerToFlags) · [Deutsch](DE-API-UO-ConvertIntegerToFlags) · [Français](FR-API-UO-ConvertIntegerToFlags) · [Italiano](IT-API-UO-ConvertIntegerToFlags) · [Español](ES-API-UO-ConvertIntegerToFlags) · [繁體中文](ZH-TW-API-UO-ConvertIntegerToFlags) · [日本語](JA-API-UO-ConvertIntegerToFlags) · [한국어](KO-API-UO-ConvertIntegerToFlags)

# UO.ConvertIntegerToFlags

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
dynamic UO.ConvertIntegerToFlags(object? arg0, object? arg1);
```

Analyse un masque numérique d'indicateurs de tuiles en un tableau de noms d'énumération TileFlag.

## Paramètres

- `Group` - int : seuls 1 ou 2 activent la conversion ; toute autre valeur donne un tableau vide.
- `Value` — Un masque qu'Arg convertit en un bit 32 signé int, puis le pont aboutit à ulong. Pour les indicateurs de bits 64 élevés, cette forme ne préserve pas le masque complet.

## Valeur de retour

Tableau de chaînes nommées non nulles TileFlag dont les bits sont entièrement présents dans le masque. Le masque 0 produit un tableau vide.

## Comportement

- Les groupes 1 et 2 utilisent le même Enum.GetValues<TileFlag> plutôt que des répertoires différents. Il s'agit d'une transformation de masque locale ; Les données de tuile ne sont pas demandées.
- L'enregistrement API utilise object?, mais le répartiteur Arg(1) envoie int. Le signe négatif int s'étend lorsqu'il est converti en ulong. GetTileFlags renvoie également uniquement les bits faibles 32 tels que signés int : cette paire compatible ne fournit pas le contrat complet de données de tuiles 64 bits.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Masque nul - script direct

**Paramètres et déroulement de l’exécution :**

- Aucun flag non nul n'est présent dans le masque 0.

```csharp
var flags = UO.ConvertIntegerToFlags(1,0);
UO.Print(Convert.ToString(ArrayLength(flags)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 2. Masque de bits bas - Fonction de script

**Paramètres et déroulement de l’exécution :**

- Le tableau contient les vrais noms TileFlag du masque sélectionné.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var flags = UO.ConvertIntegerToFlags(2, 1);
    for (int i = (int)(0); i <= ArrayLength(flags) - 1; i += (int)(1))
    {
        UO.Print(flags[i]);
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 3. Groupe invalide – Classe de script

**Paramètres et déroulement de l’exécution :**

- Le groupe 0 n'est pas accepté par cette commande et renvoie un tableau vide.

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
        var flags = UO.ConvertIntegerToFlags(0, 1);
        UO.Print(Convert.ToString(ArrayLength(flags)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```
