[Українська](API-UO-GetTooltipRec) · [Русский](RU-API-UO-GetTooltipRec) · [English](EN-API-UO-GetTooltipRec) · [Deutsch](DE-API-UO-GetTooltipRec) · [Français](FR-API-UO-GetTooltipRec) · [Italiano](IT-API-UO-GetTooltipRec) · [Español](ES-API-UO-GetTooltipRec) · [繁體中文](ZH-TW-API-UO-GetTooltipRec) · [日本語](JA-API-UO-GetTooltipRec) · [한국어](KO-API-UO-GetTooltipRec)

# UO.GetTooltipRec

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
dynamic UO.GetTooltipRec(object? arg0);
```

Lit les propriétés structurées : cliloc ID et les paramètres de chaque entrée OPL.

## Paramètres

- `ObjID` — Objet serial/ID requis, pas type et pas cliloc. Accepte int, chaîne décimale/hexadécimale, self, backpack, lasttarget, finditem ou nom AddObject. 0 signifie aucun objet.

## Valeur de retour

Array<Array> est un instantané unique de lignes de propriétés. Chaque ligne est égale à [clilocID:int, settings:Array<string>]. rows[i][0] est le numéro du message localisé, rows[i][1] est un tableau de paramètres. ArrayLength(lignes) — nombre de propriétés ; ArrayLength(paramètres) — le nombre de paramètres pour une propriété. Un tableau vide si ObjID=0 ou aucun enregistrement reçu. Ceci n'est pas une liste d'éléments ID ou un texte terminé.

## Comportement

- L'entrée du cache est renvoyée immédiatement. Si OPL est manquant, les propriétés sont interrogées avec une attente pouvant aller jusqu'à 120 ms ; l'annulation de la procédure interrompt l'attente. Le OPL vide connu ne provoque pas d'anticipation.
- Les onglets de service initiaux sont ignorés comme dans ClilocLoader. Les paramètres internes vides enregistrent les positions ; #Le numéro est enregistré sous forme de chaîne pour une localisation ultérieure. Les paramètres inconnus produisent un tableau vide.
- La modification du tableau renvoyé ne modifie pas le cache du client. Pour le texte, utilisez GetTooltip/GetCliloc ; pour traduire une ligne - GetClilocByID(clilocID, paramètres).

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Afficher tous les numéros de propriété - script direct

**Paramètres et déroulement de l’exécution :**

- ObjID=lasttarget — objet. les lignes contiennent des propriétés, i est l'index de 0. row[0] est cliloc, pas serial.
- La boucle échoue sur un tableau vide. Chaque enregistrement est traité une fois.

```csharp
var rows = UO.GetTooltipRec("lasttarget");
var i = 0;
while (Truth(i < ArrayLength(rows)))
{
    var row = rows[i];
    UO.Print("Cliloc: " + Convert.ToString(row[0]));
    i = i + 1;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Traduire chaque enregistrement avec ses paramètres - fonction script

**Paramètres et déroulement de l’exécution :**

- GetClilocByID reçoit clilocID=row[0] et un tableau de substitution=row[1].
- Les paramètres sont conservés dans l'ordre. Ne transmettez pas la ligne entière au lieu d’un tableau de paramètres.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var rows = UO.GetTooltipRec("lasttarget");
    var i = 0;
    while (Truth(i < ArrayLength(rows)))
    {
        var row = rows[i];
        var text = UO.GetClilocByID(row[0], row[1]);
        UO.Print(text);
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Récupère le paramètre numérique d'une propriété connue - classe de script

**Paramètres et déroulement de l’exécution :**

- recherché - exemple de propriété ID ; remplacez-le par le cliloc souhaité. args[0] est le premier paramètre, initialement string.
- Le nombre de paramètres et le format des nombres sont vérifiés avant Val. Le paramètre peut être du texte ou un lien #cliloc.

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
        var rows = UO.GetTooltipRec("lasttarget");
        var wanted = 1060401;
        var i = 0;
        while (Truth(i < ArrayLength(rows)))
        {
            var row = rows[i];
            var args = row[1];
            if (Truth(row[0] == wanted) && Truth(ArrayLength(args) > 0))
            {
                if (Truth(IsNumeric(args[0])))
                {
                    UO.Print("Value: " + Convert.ToString(Val(args[0])));
                }
            }

            i = i + 1;
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool IsNumeric(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out _);
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    double Val(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out var number) ? number : 0;
}
```
