[Українська](API-UO-WaitMenu) · [Русский](RU-API-UO-WaitMenu) · [English](EN-API-UO-WaitMenu) · [Deutsch](DE-API-UO-WaitMenu) · [Français](FR-API-UO-WaitMenu) · [Italiano](IT-API-UO-WaitMenu) · [Español](ES-API-UO-WaitMenu) · [繁體中文](ZH-TW-API-UO-WaitMenu) · [日本語](JA-API-UO-WaitMenu) · [한국어](KO-API-UO-WaitMenu)

# UO.WaitMenu

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.WaitMenu(object? arg0, object? arg1);
void UO.WaitMenu(object? arg0, object? arg1, object? arg2, object? arg3);
void UO.WaitMenu(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

Enregistre jusqu'à trois crochets de menu uniques.

## Paramètres

- `prompt` — Chaîne de modèle de titre de menu du serveur. Les paires sont transmises dans l'ordre en-tête, élément.
- `MenuCaption` — Chaîne de modèle de titre de menu du serveur. Les paires sont transmises dans l'ordre en-tête, élément.
- `prompt1` — Chaîne de modèle de titre de menu du serveur. Les paires sont transmises dans l'ordre en-tête, élément.
- `prompt2` — Chaîne de modèle de titre de menu du serveur. Les paires sont transmises dans l'ordre en-tête, élément.
- `prompt3` — Chaîne de modèle de titre de menu du serveur. Les paires sont transmises dans l'ordre en-tête, élément.
- `choice` — Ligne de sélection d'un élément pour l'en-tête correspondant. Pas le bouton gump habituel ID.
- `ElementCaption` — Ligne de sélection d'un élément pour l'en-tête correspondant. Pas le bouton gump habituel ID.
- `choice1` — Ligne de sélection d'un élément pour l'en-tête correspondant. Pas le bouton gump habituel ID.
- `choice2` — Ligne de sélection d'un élément pour l'en-tête correspondant. Pas le bouton gump habituel ID.
- `choice3` — Ligne de sélection d'un élément pour l'en-tête correspondant. Pas le bouton gump habituel ID.

## Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- Chaque paire est transmise à _manager.AddMenuHook(invite, choix, false). Les formulaires enregistrés sont des arguments 2/4/6. false désigne un crochet jetable ; AutoMenu/deux arguments VendorMenu utilisent un hook constant.
- Ne bloque pas le script jusqu'à ce que le menu apparaisse. Hook est consommé par le manager lorsque le menu est adapté ; le résultat de l'exécution par le serveur n'est pas renvoyé. Pour un menu, utilisez WaitingMenu, pour les hooks - MenuHookPresent.
- Pour les formulaires de menu/choix, le responsable sélectionne le premier menu dont le titre contient une invite, insensible à la casse ; SessionMenu sélectionne le premier élément dont le nom contient le choix, également insensible à la casse. Le texte vierge convient à tout le monde ; le texte numérique est un fragment du nom, pas un index. Une sélection réussie envoie une réponse et ferme le menu local. Un hook unique n'est supprimé qu'après une sélection réussie ; il reste un crochet permanent.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Enregistre jusqu'à trois crochets de menu uniques.

```csharp
UO.WaitMenu("Craft", "Tools");
```

### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- Chaque paire est transmise à _manager.AddMenuHook(invite, choix, false). Les formulaires enregistrés sont des arguments 2/4/6. false désigne un crochet jetable ; AutoMenu/deux arguments VendorMenu utilisent un hook constant.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.WaitMenu("Craft", "Tools", "Tools", "Shovel");
    return null;
}
```

### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Ne bloque pas le script jusqu'à ce que le menu apparaisse. Hook est consommé par le manager lorsque le menu est adapté ; le résultat de l'exécution par le serveur n'est pas renvoyé. Pour un menu, utilisez WaitingMenu, pour les hooks - MenuHookPresent.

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
        UO.WaitMenu("Craft", "Tools", "Tools", "Shovel", "Amount", "One");
        UO.Print(UO.MenuHookPresent());
        return null;
    }
}
```
