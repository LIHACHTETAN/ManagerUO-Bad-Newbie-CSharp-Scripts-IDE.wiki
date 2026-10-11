[Українська](API-UO-ClientHide) · [Русский](RU-API-UO-ClientHide) · [English](EN-API-UO-ClientHide) · [Deutsch](DE-API-UO-ClientHide) · [Français](FR-API-UO-ClientHide) · [Italiano](IT-API-UO-ClientHide) · [Español](ES-API-UO-ClientHide) · [繁體中文](ZH-TW-API-UO-ClientHide) · [日本語](JA-API-UO-ClientHide) · [한국어](KO-API-UO-ClientHide)

# UO.ClientHide

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
dynamic UO.ClientHide(object? arg0);
```

Masque serial un objet chargé ou un autre personnage dans l'affichage ClassicUO uniquement, y compris les conteneurs, les poupées en papier et les objets équipés.

## Paramètres

- `ObjID` — Série de l'objet chargé spécifique : int ou chaîne hexadécimale/décimale. Ce n'est pas graphic/type. Pour un nom enregistré, utilisez GetSerial(nom). Le paramètre est obligatoire ; la vue n'apparaît pas.

## Valeur de retour

int 1 après avoir transmis la commande du pont. Le résultat historique ne confirme pas la présence de l'objet : même pour un pont serial ou self inconnu génère un échec, et le runtime renvoie 1. N'utilisez pas cette valeur comme test de masquage réussi. Les métadonnées de compatibilité affichent object?.

## Comportement

- Exactement un argument est requis. Pour sélectionner avec la souris, utilisez UO.Hide().
- Hide(serial) agit immédiatement sur un objet chargé connu. Passez serial d'une pile/un élément spécifique plutôt que graphic/type. La pile sélectionnée est entièrement masquée, quel que soit le montant.
- L'article reste dans le conteneur : la quantité, le propriétaire, le contenu et l'état du serveur ne changent pas. FindType/GetContent peuvent toujours le trouver. Le masquage n'est pas un filtre de recherche, un report, une suppression, une compétence de masquage ou une invisibilité côté serveur.
- Le conteneur normal, la fenêtre d'échange et la grille de butin ne dessinent pas l'objet caché et n'acceptent pas les clics/glisser dessus. L'indicateur persiste lorsque la fenêtre est reconstruite et rouverte alors que le même objet chargé est en cours d'utilisation.
- L'objet équipé disparaît de la poupée en papier, de la petite fente et de l'image du personnage. Il reste équipé : le layer, l'armure et l'état sur le serveur ne changent pas. La robe cachée ne chevauche plus les sous-vêtements. L'image du personnage dans le gestionnaire est mise à jour en utilisant le même indicateur ; la liste des équipements actuels reste disponible.
- Hide ne cache pas son propre caractère, son terrain et sa statique. Le serial inexistant donne un message. Masquer le sac lui-même ne ferme pas la fenêtre de contenu déjà ouverte et ne masque pas automatiquement chaque élément inclus.
- Il n'y a pas de commande Afficher distincte dans le API actuel. Le masquage appartient à l'instance d'objet chargée : la supprimer du monde client et la charger à nouveau (par exemple, lors de la reconnexion) réinitialise l'indicateur. Le simple fait de fermer/ouvrir un coffre ne constitue pas un moyen garanti de retourner un article.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Masquer l'élément par ID connu - script direct

**Paramètres et déroulement de l’exécution :**

- ObjID est un élément spécifique, pas son type. Il disparaît de l'écran et reste dans son contenant.

```csharp
var item = 0x40001234;
if (Truth(UO.Exists(item)))
{
    UO.ClientHide(item);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Masquer la pile trouvée - Fonction de script

**Paramètres et déroulement de l’exécution :**

- FindType recherche graphic 0x0EED de n'importe quelle couleur dans backpack. Le serial renvoyé est transmis à ClientHide ; la pile entière est entièrement masquée.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var item = UO.FindType(0x0EED, -1, "backpack");
    if (Truth(item != ""))
    {
        UO.ClientHide(item);
        UO.Print("Amount is still: " + Convert.ToString(UO.GetQuantity(item)));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Utiliser un objet nommé - Classe de script

**Paramètres et déroulement de l’exécution :**

- GetSerial résout le nom de décoration précédemment enregistré. L'article doit d'abord être chargé, par exemple en ouvrant son conteneur.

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
            UO.ClientHide(item);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
