[Українська](API-UO-GumpExists) · [Русский](RU-API-UO-GumpExists) · [English](EN-API-UO-GumpExists) · [Deutsch](DE-API-UO-GumpExists) · [Français](FR-API-UO-GumpExists) · [Italiano](IT-API-UO-GumpExists) · [Español](ES-API-UO-GumpExists) · [繁體中文](ZH-TW-API-UO-GumpExists) · [日本語](JA-API-UO-GumpExists) · [한국어](KO-API-UO-GumpExists)

# UO.GumpExists

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
int UO.GumpExists(object? arg0);
int UO.GumpExists(object? arg0, object? arg1);
```

Vérifie la présence d'un serveur Gump à l'aide d'un sélecteur ou de la paire exacte serial/GumpID.

## Paramètres

- `id` — Forme à un argument : numérique serial, GumpID ou index avec 0. -1 ne sélectionne pas ici le dernier gump.
- `firstId` — Forme à deux arguments : numérique 32-bit serial, y compris négatif int avec le bit le plus significatif.
- `secondId` — Forme à deux arguments : GumpID exact de 32 bits. 0 est un nombre exact, pas un caractère générique. Seul -1 revient à la vérification à un argument de firstId comme serial/GumpID/index.

## Valeur de retour

int - 1, si la fenêtre correspondante existe maintenant ; 0 sinon. Ne renvoie pas l'index, serial ou le nombre de correspondances.

## Comportement

- Fonctionne avec les Gumps de serveur actifs. Le sac à dos, la carte, les paramètres et autres fenêtres locales ne sont pas inclus dans cette liste. Un appel lit les données dans le fil de jeu ; différents appels peuvent voir différents états de la liste.
- Le contrôle ne sélectionne pas de fenêtre et ne la réserve pas. Le couple ID est vérifié dans son ensemble ; ID avec le bit le plus significatif ne désactive pas le filtre.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Vérifiez ID connu - script direct

**Paramètres et déroulement de l’exécution :**

- 0x87654321 — le GumpID ou serial souhaité. Un argument ne fait pas de distinction entre ces espaces ID.

```csharp
var exists = UO.GumpExists(0x87654321);
UO.Print(Convert.ToString(exists));
```

### 2. Vérifier la paire exacte - fonction de script

**Paramètres et déroulement de l’exécution :**

- Le premier numéro est serial, le second est GumpID. Les deux sont négatifs dans le int signé, mais la comparaison préserve tous les bits 32.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var exists = UO.GumpExists(0x87654321, 0x98765432);
    if (Truth(exists))
    {
        UO.Print("Matching pair exists");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Vérifier les identifiants enregistrés - Classe de script

**Paramètres et déroulement de l’exécution :**

- info[0]/info[1] appartiennent à la même image. exist=1 signifie que la paire existe maintenant ; une fenêtre rouverte avec la même paire n'est pas différente de la précédente.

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
        var info = UO.GetGumpInfo(0);
        if (Truth(ArrayLength(info) == 5))
        {
            var exists = UO.GumpExists(info[0], info[1]);
            UO.Print(Convert.ToString(exists));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
