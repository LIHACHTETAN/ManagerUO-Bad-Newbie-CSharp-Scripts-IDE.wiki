[Українська](API-UO-WaitTargetTile) · [Русский](RU-API-UO-WaitTargetTile) · [English](EN-API-UO-WaitTargetTile) · [Deutsch](DE-API-UO-WaitTargetTile) · [Français](FR-API-UO-WaitTargetTile) · [Italiano](IT-API-UO-WaitTargetTile) · [Español](ES-API-UO-WaitTargetTile) · [繁體中文](ZH-TW-API-UO-WaitTargetTile) · [日本語](JA-API-UO-WaitTargetTile) · [한국어](KO-API-UO-WaitTargetTile)

# UO.WaitTargetTile

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.WaitTargetTile(object? arg0);
void UO.WaitTargetTile(object? arg0, object? arg1, object? arg2);
void UO.WaitTargetTile(object? arg0, object? arg1, object? arg2, object? arg3);
```

Prépare une cible de coordonnées avec des graphiques de tuiles facultatifs.

## Paramètres

- `selector` - Uniquement sous forme d'un seul argument : la chaîne "lasttile" répétant le point stocké.
- `type` - Tuile Graphique/type, 0..65535, pas serial. Zéro indique une cible de coordonnées sans graphiques spécifiés. Présenté sous forme de quatre arguments ; sous la forme x/y/z est égal à 0.
- `X` — Coordonnée du monde X sur la carte actuelle, 0..65535. Il ne s'agit pas d'un pixel d'écran ou d'une coordonnée Gump.
- `x` — Coordonnée du monde X sur la carte actuelle, 0..65535. Il ne s'agit pas d'un pixel d'écran ou d'une coordonnée Gump.
- `Y` — Coordonnée Y du monde sur la carte actuelle, 0..65535.
- `y` — Coordonnée Y du monde sur la carte actuelle, 0..65535.
- `Z` - Hauteur du point de jeu, pour une cible réseau, utilisez -128..127. Il ne s'agit pas d'un sol ou d'une couche d'équipement.
- `z` - Hauteur du point de jeu, pour une cible réseau, utilisez -128..127. Il ne s'agit pas d'un sol ou d'une couche d'équipement.

## Valeur de retour

void - aucune valeur de retour. Appelez sur une ligne séparée ; ne pas utiliser comme true/false, serial ou type. Métadonnées object ? pour les formulaires compatibles ne change pas le résultat réel void.

## Comportement

- L'équipe prépare uniquement une réponse : elle n'utilise pas l'objet, la compétence ou le sort lui-même. La cible serveur suivante reçoit la cible préparée lors du traitement de la trame client.
- Les appels consécutifs forment une file d'attente client commune. Les objets et les coordonnées cibles sont traités un par un ; les fenêtres de sélection locale ClientRequest*/Info/container ne le consomment pas.
- CancelWaitTarget efface la file d'attente. TerminateAll le nettoie entièrement ; l'arrêt d'une procédure en cours d'exécution invalide également ses propres réponses en attente. L'exécution d'une courte procédure n'annule normalement pas la cible préparée.
- L'envoi d'une réponse ne garantit pas une action sur le serveur : il vérifie la portée, l'accessibilité de l'objet, la visibilité et les règles d'action. Pour contrôler, utilisez le résultat du jeu et le journal.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Coordonnées sans graphic - script direct

**Paramètres et déroulement de l’exécution :**

- x=1445, y=1690, z=0 ; le type manquant est 0.
- C'est le but du monde. La commande ne déplace pas le personnage et ne place pas l'objet dans le gump.

```csharp
UO.CancelWaitTarget();
UO.WaitTargetTile(1445, 1690, 0);
```

### 2. Spécifiez explicitement la tuile graphic - fonction de script

**Paramètres et déroulement de l’exécution :**

- type=0x0CCA — exemples de graphiques ; utiliser le type réel de la tuile sélectionnée. x/y/z est sa position mondiale.
- Le graphique et les coordonnées doivent décrire l'objet cartographique souhaité ; le serveur vérifie la validité de la cible.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.CancelWaitTarget();
    UO.WaitTargetTile(0x0CCA, 1445, 1690, 0);
    return null;
}
```

### 3. Répéter le point enregistré de la dernière cible - classe de script

**Paramètres et déroulement de l’exécution :**

- le sélecteur autorise uniquement la chaîne lasttile, non sensible à la casse. Une autre chaîne ou un autre nombre sous forme d'un seul argument provoque une erreur.
- Les derniers champs de la tuile en TargetManager sont utilisés. Avant le premier choix, ils peuvent être nuls : sélectionnez d'abord le point souhaité dans le jeu. Trois ou quatre arguments vous permettent de le définir explicitement.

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
        UO.WaitTargetTile("lasttile");
        return null;
    }
}
```
