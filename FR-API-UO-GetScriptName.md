[Українська](API-UO-GetScriptName) · [Русский](RU-API-UO-GetScriptName) · [English](EN-API-UO-GetScriptName) · [Deutsch](DE-API-UO-GetScriptName) · [Français](FR-API-UO-GetScriptName) · [Italiano](IT-API-UO-GetScriptName) · [Español](ES-API-UO-GetScriptName) · [繁體中文](ZH-TW-API-UO-GetScriptName) · [日本語](JA-API-UO-GetScriptName) · [한국어](KO-API-UO-GetScriptName)

# UO.GetScriptName

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
string UO.GetScriptName(object? arg0);
```

Lit le nom d’affichage de l’exécution active.

## Paramètres

- `ScriptIndex` - Obligatoire ScriptIndex - entier, index à partir de zéro à partir du nouveau GetScriptsList. Pour un index négatif ou manquant, le résultat vide/inconnu décrit est renvoyé. Ne passez pas le serial du sujet, le nom de la procédure, ou le ID du lancement depuis le IDE.

## Valeur de retour

string : nom d'affichage ou "" s'il n'y a pas d'index. Un lancement existant peut également avoir son nom explicitement défini sur une chaîne vide.

## Comportement

- Les lancements en cours et en pause sont pris en compte ; ceux complétés et ayant reçu une demande d’annulation sont exclus. Un script en cours d'exécution prend généralement en compte lui-même. Le simple chargement de l'onglet IDE n'est pas considéré comme un lancement.
- Les index sont les positions actuelles dans l'ordre de démarrage. Le démarrage/arrêt des scripts peut changer de position. Différents appels ne forment pas un instantané atomique commun ; relisez la liste avant la prochaine commande de contrôle.
- GetScriptsList donne les indices, GetScriptsCount la quantité, GetScriptState le code à trois états. Ne remplacez pas l'un par l'autre et ne traitez pas tout résultat non nul comme la valeur de true.
- ScriptIndex=0 - le premier lancement en cours, n'appelant pas nécessairement le script. SetScriptName modifie le nom d'affichage sans renommer le fichier.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Premier appel et résultat - script direct

**Paramètres et déroulement de l’exécution :**

- Exécutez le script C# donné. Le nombre 0, là où il est passé, désigne l'index ; les parenthèses vides signifient aucun argument. Le texte Print est uniquement un exemple de message.
- ScriptIndex=0 - le premier lancement en cours, n'appelant pas nécessairement le script. SetScriptName modifie le nom d'affichage sans renommer le fichier.
- string : nom d'affichage ou "" s'il n'y a pas d'index. Un lancement existant peut également avoir son nom explicitement défini sur une chaîne vide.
- Obligatoire ScriptIndex est un entier, index à partir de zéro à partir du nouveau GetScriptsList. Pour un index négatif ou manquant, le résultat vide/inconnu décrit est renvoyé. Ne passez pas le serial de la rubrique, le nom de la procédure, ni le ID du lancement depuis le IDE.

```csharp
var index = 0;
var name = UO.GetScriptName(index);
UO.Print(name);
```

### 2. Utilisation dans une boucle ou une condition - fonction script

**Paramètres et déroulement de l’exécution :**

- Il s'agit d'un exemple spécifique de partage de commandes. L'indexation des tableaux commence à zéro ; Veuillez vérifier la longueur avant manipulation. UO.Wait(250), là où il est utilisé, attend 250 millisecondes.
- ScriptIndex=0 - le premier lancement en cours, n'appelant pas nécessairement le script. SetScriptName modifie le nom d'affichage sans renommer le fichier.
- string : nom d'affichage ou "" s'il n'y a pas d'index. Un lancement existant peut également avoir son nom explicitement défini sur une chaîne vide.
- Obligatoire ScriptIndex est un entier, index à partir de zéro à partir du nouveau GetScriptsList. Pour un index négatif ou manquant, le résultat vide/inconnu décrit est renvoyé. Ne passez pas le serial de la rubrique, le nom de la procédure, ni le ID du lancement depuis le IDE.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var indices = UO.GetScriptsList();
    foreach (var index in indices)
    {
        var name = UO.GetScriptName(index);
        UO.Print(Convert.ToString(index) + " = " + name);
    }

    return null;
}
```

### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Sous Main se trouve la fonction entière. Ses paramètres et son résultat sont expliqués séparément de la commande API qu'il appelle.
- DescribeScript vérifie l'état et concatène le nom avec le chemin. Une pause entre les appels est possible ; "manquant" est la valeur de notre fonction, pas le résultat de GetScriptName.
- string : nom d'affichage ou "" s'il n'y a pas d'index. Un lancement existant peut également avoir son nom explicitement défini sur une chaîne vide.
- Obligatoire ScriptIndex est un entier, index à partir de zéro à partir du nouveau GetScriptsList. Pour un index négatif ou manquant, le résultat vide/inconnu décrit est renvoyé. Ne passez pas le serial de la rubrique, le nom de la procédure, ni le ID du lancement depuis le IDE.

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
        UO.Print(DescribeScript(0));
        return null;
    }

    dynamic DescribeScript(dynamic index)
    {
        if (Truth(UO.GetScriptState(index) == 0))
        {
            return "missing";
        }

        return UO.GetScriptName(index) + " | " + UO.GetScriptPath(index);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
