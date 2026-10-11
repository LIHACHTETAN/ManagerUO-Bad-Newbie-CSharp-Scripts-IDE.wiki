[Українська](API-UO-MakeFakeItem) · [Русский](RU-API-UO-MakeFakeItem) · [English](EN-API-UO-MakeFakeItem) · [Deutsch](DE-API-UO-MakeFakeItem) · [Français](FR-API-UO-MakeFakeItem) · [Italiano](IT-API-UO-MakeFakeItem) · [Español](ES-API-UO-MakeFakeItem) · [繁體中文](ZH-TW-API-UO-MakeFakeItem) · [日本語](JA-API-UO-MakeFakeItem) · [한국어](KO-API-UO-MakeFakeItem)

# UO.MakeFakeItem

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.MakeFakeItem(object? arg0);
void UO.MakeFakeItem(object? arg0, object? arg1);
void UO.MakeFakeItem(object? arg0, object? arg1, object? arg2);
void UO.MakeFakeItem(object? arg0, object? arg1, object? arg2, object? arg3);
void UO.MakeFakeItem(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
void UO.MakeFakeItem(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

Crée ou modifie uniquement un élément client local.

## Paramètres

- `type` - Obligatoire graphic 1..65535 ; sans nom type à ResolveType : cette branche héritée utilise Arg/int.
- `serial` - Élément serial facultatif. 0 (par défaut) alloue un ID libre à partir de la plage locale autour de 0x7FFEFFFF ; un élément explicite serial peut correspondre à un élément déjà chargé et changer son modèle local.
- `count` - Quantité facultative, par défaut 1. Le non positif devient 1 ; maximum 65535.
- `color` - Facultatif hue, par défaut 0 ; limité à 0..65535.
- `x` — Coordonnées mondiales facultatives, par défaut self ; les négatifs utilisent self, puis se limitent à 0..65535. Z est toujours le joueur actuel.Z.
- `y` — Coordonnées mondiales facultatives, par défaut self ; les négatifs utilisent self, puis se limitent à 0..65535. Z est toujours le joueur actuel.Z.

## Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- CreateFakeItem nécessite un joueur et un graphic/élément serial valide. GetOrCreateItem renvoie le modèle local ; s'il se trouve dans un conteneur, supprime la connexion. Attribue ground conteneur 0xFFFFFFFF, graphic/amount/hue/X/Y/Z, Layer.Invalid, AllowedToDraw=true, IsDamageable=false et IsMulti=false.
- La commande Legacy ignore le serial renvoyé. Lorsque 0 affiche un message d'erreur. Le serveur ne crée pas l'objet : l'action ne fournit pas d'objet réel, de butin ou de droits de transfert. Par exemple, laissez serial=0.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Crée ou modifie uniquement un élément client local.

```csharp
UO.MakeFakeItem(0x0E21);
```

### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- CreateFakeItem nécessite un joueur et un graphic/élément serial valide. GetOrCreateItem renvoie le modèle local ; s'il se trouve dans un conteneur, supprime la connexion. Attribue ground conteneur 0xFFFFFFFF, graphic/amount/hue/X/Y/Z, Layer.Invalid, AllowedToDraw=true, IsDamageable=false et IsMulti=false.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.MakeFakeItem(0x0E21, 0, 5, 0);
    return null;
}
```

### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- La commande Legacy ignore le serial renvoyé. Lorsque 0 affiche un message d'erreur. Le serveur ne crée pas l'objet : l'action ne fournit pas d'objet réel, de butin ou de droits de transfert. Par exemple, laissez serial=0.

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
        UO.MakeFakeItem(0x0E21, 0, 1, 0, UO.GetX(), UO.GetY());
        return null;
    }
}
```
