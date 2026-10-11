[Українська](API-UO-UseVirtue) · [Русский](RU-API-UO-UseVirtue) · [English](EN-API-UO-UseVirtue) · [Deutsch](DE-API-UO-UseVirtue) · [Français](FR-API-UO-UseVirtue) · [Italiano](IT-API-UO-UseVirtue) · [Español](ES-API-UO-UseVirtue) · [繁體中文](ZH-TW-API-UO-UseVirtue) · [日本語](JA-API-UO-UseVirtue) · [한국어](KO-API-UO-UseVirtue)

# UO.UseVirtue

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
dynamic UO.UseVirtue(object? arg0);
```

Demande l’application de la vertu.

## Paramètres

- `VirtueName` — Nom honneur/sacrifice/valeur/compassion/honnêteté/humilité/justice/spiritualité insensible à la casse, avec les espaces extérieurs supprimés, ou double-texte ID 1..8.

## Valeur de retour

Indicateur numérique int : 1 - valide ID 1..8 envoyé via Send_InvokeVirtueRequest ; 0 - nom inconnu/ID invalide. Ceci n’est pas une confirmation de l’effet serveur.

## Comportement

- Les noms correspondent à ID : Honneur=1, Sacrifice=2, Valor=3, Compassion=4, Honnêteté=5, Humilité=6, Justice=7, Spiritualité=8. L'analyse numérique de cette fonction utilise int.TryParse, pas la conversion 0x.
- L'équipe elle-même ne fixe pas d'objectif de suivi ni ne vérifie les points de vertu/disponibilité ; ceci est déterminé par le serveur.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Demande l’application de la vertu.

```csharp
UO.Print(UO.UseVirtue("Honor"));
```

### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- Les noms correspondent à ID : Honneur=1, Sacrifice=2, Valor=3, Compassion=4, Honnêteté=5, Humilité=6, Justice=7, Spiritualité=8. L'analyse numérique de cette fonction utilise int.TryParse, pas la conversion 0x.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.UseVirtue("1"));
    return null;
}
```

### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- L'équipe elle-même ne fixe pas d'objectif de suivi ni ne vérifie les points de vertu/disponibilité ; ceci est déterminé par le serveur.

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
        var accepted = UO.UseVirtue("Honor");
        if (Truth(accepted))
        {
            UO.Print("Virtue request sent");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
