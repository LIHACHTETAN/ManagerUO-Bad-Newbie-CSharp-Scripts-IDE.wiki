[Українська](API-UO-GetSkillValue) · [Русский](RU-API-UO-GetSkillValue) · [English](EN-API-UO-GetSkillValue) · [Deutsch](DE-API-UO-GetSkillValue) · [Français](FR-API-UO-GetSkillValue) · [Italiano](IT-API-UO-GetSkillValue) · [Español](ES-API-UO-GetSkillValue) · [繁體中文](ZH-TW-API-UO-GetSkillValue) · [日本語](JA-API-UO-GetSkillValue) · [한국어](KO-API-UO-GetSkillValue)

# UO.GetSkillValue

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
double UO.GetSkillValue(object? arg0);
```

Lit la valeur de base de la compétence sans modificateurs.

## Paramètres

- `SkillName` - Compétence requise : un nom issu des données client, tel que "Mining" ou "Animal Lore", ou un index décimal de 0 à Skills.Length−1, un nombre ou une chaîne. La casse du nom n'a pas d'importance, les espaces de fin sont supprimés, _ est remplacé par un espace. L'index n'est pas le ID du sujet ou l'index de 1. Une chaîne numérique signifie toujours un index.

## Valeur de retour

double (Double) - points de compétence par incréments de 0,1, par exemple 95,1, pas 951. Le champ BaseFixed est divisé par 10 directement en Double. 0 signifie zéro compétence ou aucun personnage/compétence. Le résultat n'est pas bool. Les legs SkillVal/BaseVal ont une échelle différente – ne mélangez pas ces familles.

## Comportement

- La lecture s'effectue via Invoke sur le thread de jeu en fonction des données déjà reçues ; les paquets réseau ne sont pas envoyés. La compétence n'est ni utilisée ni entraînée. Deux requêtes - deux instantanés distincts.
- Compétence requise : un nom issu des données client, tel que "Mining" ou "Animal Lore", ou un index décimal de 0 à Skills.Length−1, un nombre ou une chaîne. La casse du nom n'a pas d'importance, les espaces de fin sont supprimés, _ est remplacé par un espace. L'index n'est pas le ID du sujet ou l'index de 1. Une chaîne numérique signifie toujours un index.
- ExecuteClientApiCompatibility sélectionne la branche de commande. Text lit le sélecteur de compétences, Arg lit les nombres numériques et les modes. Un argument non convertible peut faire échouer l'appel avec une erreur de conversion.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Lecture et sortie - script direct

**Paramètres et déroulement de l’exécution :**

- Dans l'exemple, le sélecteur et, lors de l'enregistrement, le mode sont explicitement spécifiés. La première ligne sélectionne une compétence par nom ou une caractéristique par numéro. Print affiche uniquement le résultat.

```csharp
var selector = "Mining";
var value = UO.GetSkillValue(selector);
UO.Print(Convert.ToString(value));
```

### 2. Appliquer en condition ou en comparaison - fonction script

**Paramètres et déroulement de l’exécution :**

- Le seuil 95.1 et les modes 0/1/2 sont donnés à titre d'exemple. −1 est vérifié avant de changer de mode. Après l'écriture, seule la copie locale est lue ; il n'attend pas la réponse du serveur.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.GetSkillLockState("Mining") >= 0))
    {
        var value = UO.GetSkillValue("Mining");
        if (Truth(value >= 95.1))
        {
            UO.Print("Value >= 95.1: " + Convert.ToString(value));
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Tout le code d’assistance est donné ci-dessous Main. Le sélecteur sélectionne une compétence/caractéristique, le mode définit le mode d'enregistrement. ReadValue/ReadMode renvoie le numéro d'origine ; ApplyMode vérifie les arguments, exécute l'action et ne renvoie aucune valeur. UO.Wait(1000) dans l'exemple de lecture sépare deux images.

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
        var before = ReadValue("Animal_Lore");
        await Delay(1000);
        var after = ReadValue("Animal Lore");
        UO.Print(Convert.ToString(after - before));
        return null;
    }

    dynamic ReadValue(dynamic selector)
    {
        return UO.GetSkillValue(selector);
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```
