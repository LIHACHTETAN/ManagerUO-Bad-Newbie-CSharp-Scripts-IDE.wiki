[Українська](API-UO-MFGI) · [Русский](RU-API-UO-MFGI) · [English](EN-API-UO-MFGI) · [Deutsch](DE-API-UO-MFGI) · [Français](FR-API-UO-MFGI) · [Italiano](IT-API-UO-MFGI) · [Español](ES-API-UO-MFGI) · [繁體中文](ZH-TW-API-UO-MFGI) · [日本語](JA-API-UO-MFGI) · [한국어](KO-API-UO-MFGI)

# UO.MFGI

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.MFGI();
```

Imprime la liste actuelle des résultats de recherche.

## Paramètres

Il n'y a pas de paramètres.

## Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- ExecuteLegacyManualAlias lit GetFoundItems, formate chaque serial en 0xXXXXXXXXX et concatène les lignes avec un "|" délimiteur. Aucune nouvelle recherche n'est effectuée ; une liste vide donne une chaîne vide.
- Modifie ou affiche uniquement les données locales spécifiées. Cette commande n'a pas de confirmation du serveur.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Imprime la liste actuelle des résultats de recherche.

```csharp
UO.MFGI();
```

### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- ExecuteLegacyManualAlias lit GetFoundItems, formate chaque serial en 0xXXXXXXXXX et concatène les lignes avec un "|" délimiteur. Aucune nouvelle recherche n'est effectuée ; une liste vide donne une chaîne vide.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.FindType("0x0E21");
    UO.MFGI();
    return null;
}
```

### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Modifie ou affiche uniquement les données locales spécifiées. Cette commande n'a pas de confirmation du serveur.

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
        UO.MFGI();
        UO.Print(UO.GetArrayLength(UO.GetFoundItems()));
        return null;
    }
}
```
