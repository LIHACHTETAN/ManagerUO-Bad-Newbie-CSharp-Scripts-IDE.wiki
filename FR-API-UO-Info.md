[Українська](API-UO-Info) · [Русский](RU-API-UO-Info) · [English](EN-API-UO-Info) · [Deutsch](DE-API-UO-Info) · [Français](FR-API-UO-Info) · [Italiano](IT-API-UO-Info) · [Español](ES-API-UO-Info) · [繁體中文](ZH-TW-API-UO-Info) · [日本語](JA-API-UO-Info) · [한국어](KO-API-UO-Info)

# UO.Info

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.Info();
void UO.Info(object? arg0);
```

Affiche des informations sur l'élément ou le personnage chargé : serial, graphic/type, couleur, coordonnées et propriétés de l'objet.

## Paramètres

- `object` — Série d'un élément/caractère spécifique : numéro, chaîne hexadécimale/décimale, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus ou nom enregistré AddObject. Ce n'est pas type. L'objet doit être chargé ; vérifiez Exists avant d'agir. Sous forme sans argument, la procédure normale utilise lasttarget ; La commande interactive vous invite à sélectionner un objet avec la souris.

## Valeur de retour

void - aucune valeur de retour. Le résultat ne peut pas être attribué comme serial, graphic/type, quantité ou true/false. Les informations sont sorties vers l'interface/le journal plutôt que renvoyées au script.

## Comportement

- Le type d'objet détermine des champs supplémentaires : l'élément a Conteneur, Couche, Montant ; le personnage a HP/Mana/Stamina, une notoriété et d'autres états. Un objet inaccessible donne un message, pas des informations sur un autre objet.
- Info fait référence aux objets ; InfoGump/InfoGumps - vers les fenêtres du serveur, InfoTile - vers la terre/statique.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Informations vous concernant à partir du script - script direct

**Paramètres et déroulement de l’exécution :**

- object=self - propre personnage.
- Le texte est publié dans le journal. Info n'a pas de chaîne de retour.

```csharp
UO.Info("self");
```

### 2. Vérifier l'objet nommé - Fonction de script

**Paramètres et déroulement de l’exécution :**

- le coffre doit être spécifié via AddObject ; C'est serial de la poitrine.
- Exists empêche de demander des informations sur un objet manquant.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Exists("chest")))
    {
        UO.Info("chest");
    }
    else
    {
        UO.Print("Chest is not loaded");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. La dernière cible et type de lecture distinct est la classe de script

**Paramètres et déroulement de l’exécution :**

- Info() dans cette procédure sélectionne lasttarget.
- GetGraphic renvoie séparément le numérique graphic/type. Info lui-même ne renvoie rien.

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
        if (Truth(UO.Exists("lasttarget")))
        {
            UO.Info();
            var graphic = UO.GetGraphic("lasttarget");
            UO.Print(UO.Int2Hex(graphic));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
