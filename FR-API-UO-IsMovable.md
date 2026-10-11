[Українська](API-UO-IsMovable) · [Русский](RU-API-UO-IsMovable) · [English](EN-API-UO-IsMovable) · [Deutsch](DE-API-UO-IsMovable) · [Français](FR-API-UO-IsMovable) · [Italiano](IT-API-UO-IsMovable) · [Español](ES-API-UO-IsMovable) · [繁體中文](ZH-TW-API-UO-IsMovable) · [日本語](JA-API-UO-IsMovable) · [한국어](KO-API-UO-IsMovable)

# UO.IsMovable

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
int UO.IsMovable(object? arg0);
```

Vérifie les signes locaux de portabilité d'un élément connu à l'aide des règles de sélection Classic UO.

## Paramètres

- `ObjID` — Obligatoire serial/ID d'un objet spécifique : int, chaîne hexadécimale ou alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse ou nom AddObject. Ce n'est pas graphic/type. Le nom non spécifié se résout en 0 ; la commande n'ouvre aucune nouvelle cible.

## Valeur de retour

int 1 - l'article n'est pas retiré, ni multi, et n'est pas bloqué par la règle locale de poids/mobile pour les objets au sol. int 0 - mobile, multi, objet inconnu/supprimé ou objet bloqué au sol. 1 ne garantit pas un Drag/MoveItem réussi : la plage, l'accès, l'état du curseur et la décision finale du serveur sont vérifiés séparément.

Le résultat de la commande est un indicateur numérique : 1 signifie une condition remplie, 0 signifie une condition non remplie. Après var result = command(...) vérifiez si (result != 0) ou if (result == 0). Enregistrez le résultat d'un appel : un appel répété peut effectuer à nouveau l'action ou lire l'état qui a déjà changé.

## Comportement

- Le modèle client local est lu ; Il n'y a aucune requête au serveur, pas d'attente ni de déplacement.
- Le résultat fait référence au moment de la lecture. Après UO.Wait ou une autre action, l'objet et ses drapeaux peuvent changer.
- Au sol, un élément est considéré comme verrouillé lorsque le poids de sa saisie de données de tuile est supérieur à 90 et que le drapeau du serveur mobile est manquant. Les poids 90 et inférieurs ne nécessitent pas ce drapeau.
- A l’intérieur d’un conteneur, la règle du blocage d’un objet au sol ne s’applique pas. Le poids des données de tuile ici est un attribut de service, pas GetQuantity ni le poids actuel du caractère.
- D'autres documents client peuvent avoir des descriptions de poids différentes. Ceci décrit la règle réelle GameActions.PickUp de ce client.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Vérifiez le dernier élément sans bouger - script direct

**Paramètres et déroulement de l’exécution :**

- item — serial du dernier élément utilisé. Le nombre de biens meubles n'est pas leur quantité.
- L'exemple ne récupère rien et n'envoie rien au serveur.

```csharp
var item = UO.GetSerial("lastobject");
var movable = UO.IsMovable(item);
UO.Print("Locally movable 1/0: " + Convert.ToString(movable));
```

### 2. Estimez séparément le signe et la distance - fonction de script

**Paramètres et déroulement de l’exécution :**

- Pour un objet au sol, GetDistance indique la portée connue du client.
- Même avec moving=1, l'élément peut être trop éloigné. Un résultat positif n'indique pas l'autorisation du serveur de transférer.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var item = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(item)))
    {
        var movable = UO.IsMovable(item);
        var distance = UO.GetDistance(item);
        UO.Print("Movable: " + Convert.ToString(movable));
        UO.Print("Distance: " + Convert.ToString(distance));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Vérifiez toute la pile trouvée - classe de script

**Paramètres et déroulement de l’exécution :**

- FindType sélectionne un or serial de n'importe quelle couleur dans le sac à dos.
- IsMovable vérifie l'intégralité de l'élément. GetQuantity lit le nombre d'unités séparément ; le résultat IsMovable ne remplace pas ce compteur.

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
        var item = UO.FindType(0x0EED, -1, "backpack");
        if (Truth(item != ""))
        {
            if (Truth(UO.IsMovable(item)))
            {
                var units = UO.GetQuantity(item);
                UO.Print("Selected stack units: " + Convert.ToString(units));
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
