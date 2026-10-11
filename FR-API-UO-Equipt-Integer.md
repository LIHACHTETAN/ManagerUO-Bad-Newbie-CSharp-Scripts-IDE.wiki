[Українська](API-UO-Equipt-Integer) · [Русский](RU-API-UO-Equipt-Integer) · [English](EN-API-UO-Equipt-Integer) · [Deutsch](DE-API-UO-Equipt-Integer) · [Français](FR-API-UO-Equipt-Integer) · [Italiano](IT-API-UO-Equipt-Integer) · [Español](ES-API-UO-Equipt-Integer) · [繁體中文](ZH-TW-API-UO-Equipt-Integer) · [日本語](JA-API-UO-Equipt-Integer) · [한국어](KO-API-UO-Equipt-Integer)

# UO.Equipt

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
int UO.Equipt(object? arg0, object? arg1);
```

## Paramètres

- `arg0` / couche - nombre entier de la couche d'équipement. Main droite - 1, gauche - 2. Choisissez un véritable emplacement d'objet.
- `arg1` / type - un graphic entier d'un objet, par exemple 0x0F51 pour un poignard. Ce n'est pas serial. Recherche tout hue dans le contenu chargé du sac à dos et des conteneurs imbriqués.

## Valeur de retour

Ce formulaire C# renvoie int : 1 si le client a accepté la demande de tenue, 0 sinon. Passez deux entiers (numéro de couche et graphic) ; les valeurs de chaîne sélectionnent un contrat d'exécution différent et ne conviennent pas à ce formulaire. L'appel n'attend pas la confirmation du serveur. Pour un nom de couche de chaînes, utilisez [UO.EquipT](FR-API-UO-EquipT), qui renvoie void.

## Comportement

- Les deux arguments sont requis. D'abord FindType recherche un article dans le sac à dos, puis Equip vérifie son adéquation. La recherche met à jour les résultats globaux FindItem/FindCount/GetFoundItems. S'il existe plusieurs correspondances, le premier élément adapté à la recherche est sélectionné ; Il n'y a pas de choix séparé pour la qualité, hue ou le nom.
- Le client vérifie le drapeau portable, la couche réelle de l'article (1..29) et la capacité de le soulever. L'élément doit être chargé. Le serveur décide en outre si son port est autorisé ; une demande locale acceptée ne prouve pas le succès.
- Si un élément est manquant, le formulaire null affiche le message Aucun élément trouvé ; la forme numérique renvoie 0. Si vous devez sélectionner un élément spécifique par couleur/serial, utilisez FindType et Equip séparés. [UO.Equip](FR-API-UO-Equip) prend ID de l'élément trouvé.
- En attendant une réponse, ne démarrez pas en même temps un autre transfert d’article. Vérifiez les changements de calque plutôt que de répéter l'action à l'infini.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Demander un équipement de dague par graphic - script direct

**Paramètres et déroulement de l’exécution :**

- Les deux arguments sont des entiers : couche 1 et graphic du poignard. La valeur 1 confirme que la requête a été acceptée par le client plutôt que par le serveur.

```csharp
int accepted = UO.Equipt(1, 0x0F51);
UO.Print(accepted != 0 ? "Equip request accepted locally" : "Equip request not accepted");
```

### 2. Vérifier l'emplacement après demande - fonction de script

**Paramètres et déroulement de l’exécution :**

- Attendre ne remplace pas la vérification : ce qui se trouve réellement sur le calque est lu. Le script ne répète pas le transfert à l'infini.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    int accepted = UO.Equipt(1, 0x0F51);
    if (accepted == 0)
        return false;
    await WaitAsync(300);
    int worn = UO.ObjAtLayer(1);
    return worn != 0 && UO.GetType(worn) == 0x0F51;
    return null;
}
```

### 3. À porter uniquement lorsque l'article requis n'est pas disponible - classe de scénario

**Paramètres et déroulement de l’exécution :**

- Tout d'abord, l'équipement actuel est vérifié ; Après une demande, la vérification est limitée à vingt tentatives.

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
        return await EnsureDagger();
        return null;
    }

    async Task<bool> EnsureDagger()
    {
        int current = UO.ObjAtLayer(1);
        if (current != 0 && UO.GetType(current) == 0x0F51)
            return true;
        if (UO.Equipt(1, 0x0F51) == 0)
            return false;
        for (int attempt = 0; attempt < 20; attempt++)
        {
            await WaitAsync(100);
            current = UO.ObjAtLayer(1);
            if (current != 0 && UO.GetType(current) == 0x0F51)
                return true;
        }

        return false;
    }
}
```
