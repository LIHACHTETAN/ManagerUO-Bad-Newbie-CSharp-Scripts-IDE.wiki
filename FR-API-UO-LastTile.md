[Українська](API-UO-LastTile) · [Русский](RU-API-UO-LastTile) · [English](EN-API-UO-LastTile) · [Deutsch](DE-API-UO-LastTile) · [Français](FR-API-UO-LastTile) · [Italiano](IT-API-UO-LastTile) · [Español](ES-API-UO-LastTile) · [繁體中文](ZH-TW-API-UO-LastTile) · [日本語](JA-API-UO-LastTile) · [한국어](KO-API-UO-LastTile)

# UO.LastTile

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
string UO.LastTile();
int UO.LastTile(object? arg0);
```

Lit la dernière cible de tuile enregistrée.

## Paramètres

- `index` - Facultatif int 0..3 : 0=graphic, 1=X, 2=Y, 3=Z. Hors de portée - 0. Sans index, la ligne de l'enregistrement entier est renvoyée.

## Valeur de retour

Sans arguments string "graphic X Y Z" avec champs décimaux ; avec index - int d'un champ. L'entrée manquante/courte est complétée par des zéros.

## Comportement

- NormalizeLastTile complète les champs manquants à quatre. La ligne ne contient pas map/hue/serial. La valeur 0 peut signifier un vrai graphic/coordonnée ou aucun champ.
- La commande lit uniquement la cible de tuile enregistrée ; ne crée pas de cible et ne sélectionne pas de nouvelle cellule. WaitTargetTile("lasttile") utilise une vérification de présence d'enregistrement distincte.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Lit la dernière cible de tuile enregistrée.

```csharp
UO.Print(UO.LastTile());
```

### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- NormalizeLastTile complète les champs manquants à quatre. La ligne ne contient pas map/hue/serial. La valeur 0 peut signifier un vrai graphic/coordonnée ou aucun champ.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.LastTile(1));
    UO.Print(UO.LastTile(2));
    UO.Print(UO.LastTile(3));
    return null;
}
```

### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- La commande lit uniquement la cible de tuile enregistrée ; ne crée pas de cible et ne sélectionne pas de nouvelle cellule. WaitTargetTile("lasttile") utilise une vérification de présence d'enregistrement distincte.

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
        var graphic = UO.LastTile(0);
        var x = UO.LastTile(1);
        var y = UO.LastTile(2);
        var z = UO.LastTile(3);
        UO.Print(Convert.ToString(graphic) + " " + Convert.ToString(x) + " " + Convert.ToString(y) + " " + Convert.ToString(z));
        return null;
    }
}
```
