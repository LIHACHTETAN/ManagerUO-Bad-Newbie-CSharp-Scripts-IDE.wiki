[Українська](API-UO-StartScript) · [Русский](RU-API-UO-StartScript) · [English](EN-API-UO-StartScript) · [Deutsch](DE-API-UO-StartScript) · [Français](FR-API-UO-StartScript) · [Italiano](IT-API-UO-StartScript) · [Español](ES-API-UO-StartScript) · [繁體中文](ZH-TW-API-UO-StartScript) · [日本語](JA-API-UO-StartScript) · [한국어](KO-API-UO-StartScript)

# UO.StartScript

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
int UO.StartScript(object? arg0);
```

## Paramètres

## Valeur de retour

int : nombre de runs actifs après un run accepté ; 65535 (0xFFFF) = erreur de démarrage. Ce n'est pas l'index du nouveau script, ni bool, ni le résultat de l'achèvement.

## Comportement

- Les lancements en cours et en pause sont pris en compte ; ceux complétés et ayant reçu une demande d’annulation sont exclus. Un script en cours d'exécution prend généralement en compte lui-même. Le simple chargement de l'onglet IDE n'est pas considéré comme un lancement.
- Les index sont les positions actuelles dans l'ordre de démarrage. Le démarrage/arrêt des scripts peut changer de position. Différents appels ne forment pas un instantané atomique commun ; relisez la liste avant la prochaine commande de contrôle.
- GetScriptsList donne les indices, GetScriptsCount la quantité, GetScriptState le code à trois états. Ne remplacez pas l'un par l'autre et ne traitez pas tout résultat non nul comme la valeur de true.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Premier appel et résultat - script direct

**Paramètres et déroulement de l’exécution :**

- Exécutez le script C# donné. Le nombre 0, là où il est passé, désigne l'index ; les parenthèses vides signifient aucun argument. Le texte Print est uniquement un exemple de message.
- Avant les exemples, créez séparément les fichiers Worker.csx spécifiés. Un chemin invalide/inaccessible, un Main inapproprié, un C# désactivé ou une exécution parallèle désactivée entraînera un échec. Si l'exécution précédente est toujours arrêtée, une nouvelle tentative différée est possible ; accepter le début ne signifie pas l’achèvement. Un court script peut se terminer avant de lire la quantité retournée.
- int : nombre de runs actifs après un run accepté ; 65535 (0xFFFF) = erreur de démarrage. Ce n'est pas l'index du nouveau script, ni bool, ni le résultat de l'achèvement.
- Obligatoire ScriptPath est une chaîne. Le chemin relatif commence dans le dossier AutoLoad de ce client ; le chemin absolu est acceptable. Entourez les chemins avec des espaces entre guillemets. Vous avez besoin de .csx avec un code de niveau supérieur ou d'un .cs/.csproj régulier avec un point d'entrée pris en charge C#.

```csharp
var count = UO.StartScript("Scripts/Worker.csx");
if (Truth(count==65535))
{
    UO.Print("launch failed");
}
else
{
    UO.Print("Active executions: " + Convert.ToString(count));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Utilisation dans une boucle ou une condition - fonction script

**Paramètres et déroulement de l’exécution :**

- Il s'agit d'un exemple spécifique de partage de commandes. L'indexation des tableaux commence à zéro ; Veuillez vérifier la longueur avant manipulation. UO.Wait(250), là où il est utilisé, attend 250 millisecondes.
- Avant les exemples, créez séparément les fichiers Worker.csx spécifiés. Un chemin invalide/inaccessible, un Main inapproprié, un C# désactivé ou une exécution parallèle désactivée entraînera un échec. Si l'exécution précédente est toujours arrêtée, une nouvelle tentative différée est possible ; accepter le début ne signifie pas l’achèvement. Un court script peut se terminer avant de lire la quantité retournée.
- int : nombre de runs actifs après un run accepté ; 65535 (0xFFFF) = erreur de démarrage. Ce n'est pas l'index du nouveau script, ni bool, ni le résultat de l'achèvement.
- Obligatoire ScriptPath est une chaîne. Le chemin relatif commence dans le dossier AutoLoad de ce client ; le chemin absolu est acceptable. Entourez les chemins avec des espaces entre guillemets. Vous avez besoin de .csx avec un code de niveau supérieur ou d'un .cs/.csproj régulier avec un point d'entrée pris en charge C#.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var count = UO.StartScript("Scripts/My Worker.csx");
    if (Truth(count != 65535))
    {
        var indices = UO.GetScriptsList();
        foreach (var index in indices)
        {
            UO.Print(Convert.ToString(index) + ": " + UO.GetScriptPath(index));
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Sous Main se trouve la fonction entière. Ses paramètres et son résultat sont expliqués séparément de la commande API qu'il appelle.
- TryStartCSharp compare le résultat avec 65535 et renvoie true/false. Il n'attend pas l'achèvement et ne transforme pas la quantité en indice.
- int : nombre de runs actifs après un run accepté ; 65535 (0xFFFF) = erreur de démarrage. Ce n'est pas l'index du nouveau script, ni bool, ni le résultat de l'achèvement.
- Obligatoire ScriptPath est une chaîne. Le chemin relatif commence dans le dossier AutoLoad de ce client ; le chemin absolu est acceptable. Entourez les chemins avec des espaces entre guillemets. Vous avez besoin de .csx avec un code de niveau supérieur ou d'un .cs/.csproj régulier avec un point d'entrée pris en charge C#.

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
        if (Truth(TryStartCSharp("Scripts/Worker.csx")))
        {
            UO.Print("launch accepted");
        }
        else
        {
            UO.Print("check file, Main and execution settings");
        }

        return null;
    }

    dynamic TryStartCSharp(dynamic fileName)
    {
        var count = UO.StartScript(fileName);
        return Truth(count != 65535);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
