[Українська](API-UO-AddType) · [Русский](RU-API-UO-AddType) · [English](EN-API-UO-AddType) · [Deutsch](DE-API-UO-AddType) · [Français](FR-API-UO-AddType) · [Italiano](IT-API-UO-AddType) · [Español](ES-API-UO-AddType) · [繁體中文](ZH-TW-API-UO-AddType) · [日本語](JA-API-UO-AddType) · [한국어](KO-API-UO-AddType)

# UO.AddType

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.AddType(object? arg0);
void UO.AddType(object? arg0, object? arg1);
```

Stocke un nom convivial pour l'élément ou le type de graphique de corps mobile. Par exemple, après UO.AddType("bandage", 0x0E21), vous pouvez rechercher ou utiliser des bandages via le nom « bandage » sans répéter le chiffre type sur chaque ligne. Il s'agit de définir un nom → Cartographie graphique, de ne pas créer d'élément ni de mémoriser un ID spécifique.

## Paramètres

- `name` - Chaîne obligatoire entre guillemets - votre nom de type. Les espaces de bord sont supprimés, la casse n'a pas d'importance : "Bandage" et "bandage" forment une seule entrée. Chaîne vide, nom numérique, mot quelconque, caractère | et les caractères de contrôle sont interdits. Il s'agit de la valeur du paramètre, pas d'une nouvelle variable ou d'une commande UO : les appels ultérieurs nécessitent également des guillemets.
- `type` - Facultatif int 0..65535 : Graphique/type, tel que 0x0E21 ou 3617. Une chaîne avec un nombre décimal/hexadécimal ou le nom d'un type déjà enregistré est acceptable ; ce dernier copie son numéro actuel, ne crée pas de lien entre les noms. ID de la forme 0x40001001, nombre négatif, fraction et nom inconnu ne sont pas acceptés. S'il n'y a pas d'argument, un curseur de sélection apparaît : cliquez sur l'élément chargé, y compris à l'intérieur du conteneur, ou mobile. Le graphique de l'objet sélectionné est enregistré ; la surface au sol et les carreaux statiques ne conviennent pas.

## Valeur de retour

void - aucune valeur de retour. Écrivez sur une ligne séparée, sans résultat var = et sans comparaison avec true/1. La commande ne renvoie pas l'indicateur type, serial ou de réussite sélectionné. Lors de l'annulation avec la souris, l'ancienne entrée est conservée ; s'il n'y avait pas de nom auparavant, il reste indéfini. La ligne suivante du script s'exécute après une annulation normale, donc ne déclenchez pas automatiquement l'action en supposant que l'utilisateur a définitivement sélectionné un nouvel élément.

## Comportement

- La forme AddType(nom, type) stocke le numéro immédiatement, sans curseur et sans action réseau. Une répétition du même nom remplace son type. Une valeur erronée ne détruit pas l'entrée précédente. Le formulaire AddType(nom) est en attente de sélection ; Echap, le remplacement du curseur par une autre action ou une cible inappropriée laisse l'entrée inchangée. L'arrêt forcé du script interrompt l'attente et libère uniquement le curseur qui lui appartient.
- Les noms de types sont séparés de AddObject : le même mot pourrait représenter type dans FindType et serial dans UseObject. AddType("supply", 0x0E21) ne rend pas en soi UseObject("supply") valide. For a specific item, use AddObject/GetSerial; pour une famille d'items - AddType et paramètre type.
- Les noms sont résolus dans les paramètres de type FindType (toutes les formes), FindTypeEx, FindTypesArrayEx, FindList, FindNotoriety, GetWorldItems, UseType, UseFromGround, Count, CountGround, CountEx, EquipT, WaitTargetType, WaitTargetGround et WaitTargetObjectType. Dans les masques de types GetMobiles/FindAnyType/WaitTarget vous pouvez combiner des noms via | ou tableau ; les règles de notoriété restent distinctes. Les mots humain/proche et autres filtres FindMobile ne sont pas remplacés.
- Seul le graphique est enregistré, sans couleur, quantité, conteneur, nom d'élément, calque ou propriétés. Deux éléments du même type de couleurs différentes nécessitent une couleur distincte dans la recherche. L'entrée ne confirme pas que l'élément existe actuellement, qu'il est disponible ou que le serveur autorisera l'action.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Récupérez une pile d'or trouvée - script direct

**Paramètres et déroulement de l’exécution :**

- gold_stack - nom ; 0x0EED – Or graphique. FindType : -1 - n'importe quelle couleur, ground - terre, 2 - rayon de recherche. La chaîne serial ou une chaîne vide est renvoyée.
- MoveItem reçoit les serial trouvés, 0 pour la pile entière et backpack comme destination. Il s'agit d'une pile, pas de toutes les piles du rayon. La disponibilité du transfert et le résultat réel dépendent du serveur ; la définition de type elle-même ne contient rien.

```csharp
UO.AddType("gold_stack", 0x0EED);
var item = UO.FindType("gold_stack", -1, "ground", 2);
if (Truth(item == ""))
{
    UO.Print("No loaded gold stack within 2 tiles");
    return null;
}
var moved = UO.MoveItem(item, 0, "backpack");
if (Truth(moved == 0))
{
    UO.Print("Move request failed");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Utilisez un bandage uniquement lorsque votre santé est faible - fonction de script

**Paramètres et déroulement de l’exécution :**

- Le numéro de chaîne 0x0E21 est stocké sous int Graphic. Life/MaxHP compare le caractère HP. FindType recherche récursivement n'importe quelle couleur dans le sac à dos ; -1 à distance utilise un comportement de recherche standard.
- self est le but de l'application, le bandage après FindType est une variable avec serial. La file d'attente de la cible est préparée avant d'utiliser l'élément. Le script envoie l'utilisation et n'affirme pas que le traitement est déjà terminé ; Le minuteur/les règles de traitement dépendent du serveur.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AddType("bandage", "0x0E21");
    if (Truth(UO.Life() >= UO.MaxHP()))
    {
        return null;
    }

    var bandage = UO.FindType("bandage", -1, "backpack", -1, true);
    if (Truth(bandage == ""))
    {
        UO.Print("No loaded bandages in backpack");
        return null;
    }

    UO.WaitTargetObject("self");
    UO.UseObject(bandage);
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Attribuez votre outil à la souris, appliquez-le en tant que procédure distincte - classe de script

**Paramètres et déroulement de l’exécution :**

- Main ne contient que le nom, donc le curseur s'ouvre. Le type d'outil est enregistré, pas son ID ni sa couleur. UseSavedTool est une procédure autonome normale C#, pas une commande intégrée.
- UseType recherche une instance d'un type enregistré de n'importe quelle couleur dans le sac à dos et l'utilise ; renvoie int serial ou 0 s'il est manquant. Si le nom n'a jamais été défini, c'est une erreur d'argument, pas le résultat de 0. Après la désaffectation, Main n'appelle pas UseSavedTool.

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
        UO.AddType("my_tool");
        return null;
    }

    void UseSavedTool()
    {
        var used = UO.UseType("my_tool", -1, "backpack");
        if (Truth(used == 0))
        {
            UO.Print("No matching loaded tool in backpack");
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
