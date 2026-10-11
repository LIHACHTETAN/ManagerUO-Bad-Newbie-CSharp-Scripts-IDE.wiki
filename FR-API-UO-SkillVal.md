[Українська](API-UO-SkillVal) · [Русский](RU-API-UO-SkillVal) · [English](EN-API-UO-SkillVal) · [Deutsch](DE-API-UO-SkillVal) · [Français](FR-API-UO-SkillVal) · [Italiano](IT-API-UO-SkillVal) · [Español](ES-API-UO-SkillVal) · [繁體中文](ZH-TW-API-UO-SkillVal) · [日本語](JA-API-UO-SkillVal) · [한국어](KO-API-UO-SkillVal)

# UO.SkillVal

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
int UO.SkillVal(object? arg0);
int UO.SkillVal(object? arg0, object? arg1);
```

Lit la valeur héritée d'une compétence ou son mode/croissance.

## Paramètres

- `variant` - Facultatif int : 0 - valeur effective (par défaut), 1 - valeur de base, 2 - augmentation de la valeur de base à partir de la première lecture de cette compétence en exécution, 3 - mode blocage.
- `skillName` — Nom issu du dictionnaire d'exécution skillNameToSkillId, par exemple "Mining". La casse n'est pas importante, mais les espaces ne sont pas coupés et _ n'est pas remplacé. Le texte numérique de cette fonction héritée n'est pas un index ; un nom inconnu affiche un message et donne 0.
- `skill` — Nom issu du dictionnaire d'exécution skillNameToSkillId, par exemple "Mining". La casse n'est pas importante, mais les espaces ne sont pas coupés et _ n'est pas remplacé. Le texte numérique de cette fonction héritée n'est pas un index ; un nom inconnu affiche un message et donne 0.

## Valeur de retour

int : options 0/1/2 - dixièmes de points de compétence (951 = 95.1) ; option 3 - mode 0/1/2 ou -1 s'il n'y a pas de joueur/compétence. Le nom/variante inconnu donne 0. L'option 2 peut être négative si la base est inférieure au temps d'exécution de base enregistré, y compris en l'absence de Player et base=0. Ce n'est pas bool.

## Comportement

- Avant de choisir la variante, SkillBaseVal est pris et, si la compétence est lue pour la première fois, la ligne de base est enregistrée. Par conséquent, même la lecture de variant=0/1/3 définit le point de départ de la croissance future variant=2.
- Une variante incorrecte affiche un message et donne 0, mais la ligne de base a peut-être déjà été créée. Les valeurs GetSkillValue/GetSkillCurrentValue sont mesurées par des lunettes double et ont une échelle différente.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Lit la valeur héritée d'une compétence ou son mode/croissance.

```csharp
UO.Print(UO.SkillVal("Mining"));
UO.Print(UO.SkillVal("Mining", 1));
```

### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- Avant de choisir la variante, SkillBaseVal est pris et, si la compétence est lue pour la première fois, la ligne de base est enregistrée. Par conséquent, même la lecture de variant=0/1/3 définit le point de départ de la croissance future variant=2.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var baseline = UO.SkillVal("Mining", 2);
    UO.Wait(1000);
    UO.Print(UO.SkillVal("Mining", 2) - baseline);
    return null;
}
```

### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Une variante incorrecte affiche un message et donne 0, mais la ligne de base a peut-être déjà été créée. Les valeurs GetSkillValue/GetSkillCurrentValue sont mesurées par des lunettes double et ont une échelle différente.

## Compétences

[Compétences](FR-Skill-Catalog)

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
        var lockMode = UO.SkillVal("Mining", 3);
        if (Truth(lockMode == 2))
        {
            UO.Print("Skill locked");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
