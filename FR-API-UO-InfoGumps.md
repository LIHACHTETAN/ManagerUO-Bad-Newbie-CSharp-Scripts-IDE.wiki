[Українська](API-UO-InfoGumps) · [Русский](RU-API-UO-InfoGumps) · [English](EN-API-UO-InfoGumps) · [Deutsch](DE-API-UO-InfoGumps) · [Français](FR-API-UO-InfoGumps) · [Italiano](IT-API-UO-InfoGumps) · [Español](ES-API-UO-InfoGumps) · [繁體中文](ZH-TW-API-UO-InfoGumps) · [日本語](JA-API-UO-InfoGumps) · [한국어](KO-API-UO-InfoGumps)

# UO.InfoGumps

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.InfoGumps();
void UO.InfoGumps(object? arg0);
```

Sans argument, ouvre une liste de Gumps de serveur actifs ; avec un argument - un inspecteur détaillé du gump sélectionné.

## Paramètres

- `gump` - Sélecteur de fenêtre en option. int ou chaîne numérique : recherche d'abord une correspondance exacte GumpID/serial, puis l'index avec 0. -1 est le gump sélectionné par ce script, et s'il n'y est pas, le dernier de la liste courante. Les autres int négatifs conservent le bit 32 ID. Il s'agit d'un sélecteur, par opposition au strict GumpIndex dans NumGump*.

## Valeur de retour

void - ne renvoie rien. Le résultat ne doit pas être interprété comme une confirmation du serveur ou de bool.

## Comportement

- Fonctionne avec les Gumps de serveur actifs. Le sac à dos, la carte, les paramètres et autres fenêtres locales ne sont pas inclus dans cette liste. Un appel lit les données dans le fil de jeu ; différents appels peuvent voir différents états de la liste.
- L'inspecteur affiche serial/GumpID, la position, les dimensions, les pages, les boutons et leur ButtonID, les commutateurs, les champs de saisie et l'arborescence de contrôle. Le texte peut être sélectionné et copié.
- InfoGump sans arguments utilise la fenêtre sélectionnée/dernière. InfoGumps sans arguments affiche le tableau des indices et ID de toutes les fenêtres. L'argument des deux commandes ouvre un inspecteur détaillé d'une fenêtre.
- L'ouverture de l'inspecteur détaillé permet de sélectionner la gump examinée pour SendGumpSelect(buttonId). S'il n'y a pas de fenêtre, un message s'affiche ; cela ne renvoie pas bool.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Ouvrir l'inspecteur - script direct

**Paramètres et déroulement de l’exécution :**

- Il n'y a pas d'arguments : InfoGump affiche la fenêtre sélectionnée/dernière, InfoGumps affiche la liste des fenêtres.

```csharp
UO.InfoGumps();
```

### 2. Explorer un ID spécifique - fonction de script

**Paramètres et déroulement de l’exécution :**

- 0x87654321 est un exemple de ID avec le bit le plus significatif. Elle est comparée exactement et n'est pas remplacée par la dernière fenêtre.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.InfoGumps(0x87654321);
    return null;
}
```

### 3. Afficher la liste, puis une fenêtre spécifique - classe de script

**Paramètres et déroulement de l’exécution :**

- Le premier appel affiche la liste. Ensuite, le GumpID de la première fenêtre est lu et l'inspecteur détaillé est ouvert ; si ID sont identiques, la première correspondance sera sélectionnée.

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
        UO.InfoGumps();
        if (Truth(UO.GetGumpsCount() > 0))
        {
            var id = UO.GetGumpID(0);
            UO.InfoGump(id);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
