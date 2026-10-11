[Українська](API-UO-Hide) · [Русский](RU-API-UO-Hide) · [English](EN-API-UO-Hide) · [Deutsch](DE-API-UO-Hide) · [Français](FR-API-UO-Hide) · [Italiano](IT-API-UO-Hide) · [Español](ES-API-UO-Hide) · [繁體中文](ZH-TW-API-UO-Hide) · [日本語](JA-API-UO-Hide) · [한국어](KO-API-UO-Hide)

# UO.Hide

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.Hide();
void UO.Hide(object? arg0);
```

Supprime un élément chargé ou un autre personnage de l'écran ClassicUO. Aide à supprimer les objets interférents ; fonctionne avec des objets à l'intérieur des conteneurs et des échanges, des objets équipés sur la poupée de papier et dans ses petits emplacements d'équipement.

## Paramètres

- `serial` — Numérique serial ou sa chaîne hexadécimale/décimale. Ce n'est pas type. Pour un objet nommé, obtenez d'abord la chaîne numérique via GetSerial(name). Sans argument, une cible locale apparaît.

## Valeur de retour

void - aucune valeur de retour. Le résultat ne peut pas être attribué comme serial, graphic/type, quantité ou true/false. Les informations sont sorties vers l'interface/le journal plutôt que renvoyées au script.

## Comportement

- Hide() ouvre un réticule local et rend immédiatement le contrôle au script. Cliquez sur un élément de la poupée en papier, un élément dans un conteneur ouvert ou un objet dans le monde. Escape annule la sélection.
- Hide(serial) agit immédiatement sur un objet chargé connu. Passez serial d'une pile/un élément spécifique plutôt que graphic/type. La pile sélectionnée est entièrement masquée, quel que soit le montant.
- L'article reste dans le conteneur : la quantité, le propriétaire, le contenu et l'état du serveur ne changent pas. FindType/GetContent peuvent toujours le trouver. Le masquage n'est pas un filtre de recherche, un report, une suppression, une compétence de masquage ou une invisibilité côté serveur.
- Le conteneur normal, la fenêtre d'échange et la grille de butin ne dessinent pas l'objet caché et n'acceptent pas les clics/glisser dessus. L'indicateur persiste lorsque la fenêtre est reconstruite et rouverte alors que le même objet chargé est en cours d'utilisation.
- L'objet équipé disparaît de la poupée en papier, de la petite fente et de l'image du personnage. Il reste équipé : le layer, l'armure et l'état sur le serveur ne changent pas. La robe cachée ne chevauche plus les sous-vêtements. L'image du personnage dans le gestionnaire est mise à jour en utilisant le même indicateur ; la liste des équipements actuels reste disponible.
- Hide ne cache pas son propre caractère, son terrain et sa statique. Le serial inexistant donne un message. Masquer le sac lui-même ne ferme pas la fenêtre de contenu déjà ouverte et ne masque pas automatiquement chaque élément inclus.
- Il n'y a pas de commande Afficher distincte dans le API actuel. Le masquage appartient à l'instance d'objet chargée : la supprimer du monde client et la charger à nouveau (par exemple, lors de la reconnexion) réinitialise l'indicateur. Le simple fait de fermer/ouvrir un coffre ne constitue pas un moyen garanti de retourner un article.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Cacher un objet dans un coffre ouvert - script direct

**Paramètres et déroulement de l’exécution :**

- Il n'y a pas de paramètres. Après avoir cliqué, seul l'élément sélectionné disparaît ; Le contenu du coffre sur le serveur ne change pas.

```csharp
UO.Hide();
UO.Print("Select an item to hide locally");
```

### 2. Masquer la pile trouvée dans le sac à dos - fonction de script

**Paramètres et déroulement de l’exécution :**

- Hide reçoit ID du résultat de la recherche, pas 0x0EED. S'il n'y a aucun résultat, l'appel n'est pas exécuté. L'unité de Hide ne peut pas être comparée à true/false.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var item = UO.FindType(0x0EED, -1, "backpack");
    if (Truth(item == ""))
    {
        UO.Print("No loaded matching item");
        return null;
    }

    UO.Hide(item);
    UO.Print("Stack amount: " + Convert.ToString(UO.GetQuantity(item)));
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Masquer un élément spécifique d'un objet enregistré - classe de script

**Paramètres et déroulement de l’exécution :**

- L'objet nommé est d'abord résolu via GetSerial. Cocher Exists signifie une présence en mémoire, un masquage non réussi ou une disponibilité pour le transfert.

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
        var item = UO.GetSerial("decoration");
        if (Truth(UO.Exists(item)) && Truth(item != UO.GetSerial("self")))
        {
            UO.Hide(item);
        }
        else
        {
            UO.Print("Select a loaded object other than self");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

### 4. Retirez la robe de l'image et laissez-la en place - script direct

**Paramètres et déroulement de l’exécution :**

- 22 est le numéro de couche, pas serial ou type. D'abord ObjAtLayer reçoit serial, puis Hide cache l'image de cette chose particulière. L'enlèvement et le transfert de l'article ne sont pas effectués ; la réouverture de paperdoll ne l'affiche pas.

```csharp
var robe = UO.ObjAtLayer(22);
if (Truth(robe == 0))
{
    UO.Print("No robe equipped");
    return null;
}
UO.Hide(robe);

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```
