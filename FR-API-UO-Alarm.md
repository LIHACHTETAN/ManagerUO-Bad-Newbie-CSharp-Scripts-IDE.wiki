[Українська](API-UO-Alarm) · [Русский](RU-API-UO-Alarm) · [English](EN-API-UO-Alarm) · [Deutsch](DE-API-UO-Alarm) · [Français](FR-API-UO-Alarm) · [Italiano](IT-API-UO-Alarm) · [Español](ES-API-UO-Alarm) · [繁體中文](ZH-TW-API-UO-Alarm) · [日本語](JA-API-UO-Alarm) · [한국어](KO-API-UO-Alarm)

# UO.Alarm

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.Alarm();
```

Imprime le mot Alarm dans le syslog local ClassicUO. À utiliser comme note sur l'occurrence d'une condition dans le script.

## Paramètres

Il n'y a pas de paramètres.

## Valeur de retour

void - aucune valeur. Exécuter sur une ligne distincte. Il ne s'agit pas de bool ou d'une confirmation que l'utilisateur a vu le message.

## Comportement

- Seule la forme UO.Alarm() sans paramètres est enregistrée. Pour votre propre texte, utilisez UO.Print(text).
- La commande ne joue pas de son, ne fait pas clignoter une icône et n'active pas de fenêtre. Le message reste local : il n'est pas envoyé sur le chat du jeu.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Marquer le journal - script direct

**Paramètres et déroulement de l’exécution :**

- Il n'y a aucun paramètre ; Le mot Alarm apparaît dans le journal système.

```csharp
UO.Alarm();
```

### 2. Avertir lorsque la santé est faible - fonction de script

**Paramètres et déroulement de l’exécution :**

- Alarm n'a pas d'option de texte. Life renvoie le nombre HP ; Print ajoute une description claire de la raison.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Life() < 30))
    {
        UO.Alarm();
        UO.Print("Health is below 30");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Résultat de la recherche de marques - Classe de script

**Paramètres et déroulement de l’exécution :**

- 0x0EED - type or, -1 - n'importe quelle couleur, backpack - sac à dos. Alarm est appelé uniquement lorsque serial est trouvé ; Ne mettez pas un tel appel en boucle sans tarder.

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
        var item = UO.FindType(0x0EED, -1, "backpack");
        if (Truth(item != ""))
        {
            UO.Alarm();
            UO.Print("Gold stack found: " + Convert.ToString(item));
        }
        else
        {
            UO.Print("No gold stack in the loaded backpack");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
