[Українська](API-UO-GetClilocByID) · [Русский](RU-API-UO-GetClilocByID) · [English](EN-API-UO-GetClilocByID) · [Deutsch](DE-API-UO-GetClilocByID) · [Français](FR-API-UO-GetClilocByID) · [Italiano](IT-API-UO-GetClilocByID) · [Español](ES-API-UO-GetClilocByID) · [繁體中文](ZH-TW-API-UO-GetClilocByID) · [日本語](JA-API-UO-GetClilocByID) · [한국어](KO-API-UO-GetClilocByID)

# UO.GetClilocByID

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
dynamic UO.GetClilocByID(object? arg0, object? arg1);
```

Traduit le modèle cliloc à partir des fichiers de jeu et remplace les paramètres transmis.

## Paramètres

- `ClilocID` - Obligatoire int - ID d'un message localisé, pas serial d'un objet et non graphic. Par exemple, le numéro de la ligne[0] du résultat GetTooltipRec.
- `Params` — Tableau obligatoire<string> de substitutions dans l'ordre ~1_...~, ~2_...~. Une valeur scalaire est autorisée : elle devient un tableau d'une chaîne. Pour un modèle sans paramètres, vous pouvez passer une chaîne vide. L'élément #number fait référence à un autre cliloc. Les éléments sont convertis en chaînes ; Il est préférable de passer des chaînes explicitement.

## Valeur de retour

string — modèle traduit avec des substitutions de Params. S'il n'y a pas de chargeur cliloc, une chaîne vide est renvoyée. Si ID est inconnu, le ClilocLoader chargé renvoie le texte de diagnostic MegaCliloc : manquant avec ce numéro et les paramètres substitués. Ne renvoie pas le cliloc ID ni un signe de réussite.

## Comportement

- Pour les propriétés de l'objet, d'abord GetTooltipRec(ObjID) : le numéro de message et l'objet sont différents ID. Pour le texte prêt à l'emploi de toutes les propriétés, utilisez GetTooltip(ObjID).

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Modèle sans caractères génériques - script direct

**Paramètres et déroulement de l’exécution :**

- ClilocID=1042971 — numéro d'exemple ; remplacez par ce dont vous avez besoin. Params est une chaîne vide transmise sous forme d'une seule valeur vide.
- Pour un modèle sans marqueurs génériques, un paramètre vide ne modifie pas le texte. Si le modèle attend des données, transmettez un tableau comme dans l'exemple suivant.

```csharp
var text = UO.GetClilocByID(1042971, "");
UO.Print(text);
```

### 2. Passer deux valeurs - fonction de script

**Paramètres et déroulement de l’exécution :**

- ClilocID=1042971 est un exemple de modèle. args[0] et args[1] occupent les positions des premier et deuxième paramètres.
- La déclaration de variable d'index[1] crée deux éléments : 0 à 1. Utilisez le modèle ID, qui attend des paramètres correspondants.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    dynamic[] args = new dynamic[checked((int)(1) + 1)];
    args[0] = "iron";
    args[1] = "ingot";
    UO.Print(UO.GetClilocByID(1042971, args));
    return null;
}
```

### 3. Traduire le premier bien immobilier - classe de script

**Paramètres et déroulement de l’exécution :**

- Le premier argument est les propriétés clilocID ; le second est son tableau prêt à l'emploi de Params.
- La présence d'au moins un enregistrement est vérifiée. Tous les paramètres sont reçus du serveur et transmis avec leur ID.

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
        if (Truth(ArrayLength(rows) > 0))
        {
            var row = rows[0];
            UO.Print(UO.GetClilocByID(row[0], row[1]));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
