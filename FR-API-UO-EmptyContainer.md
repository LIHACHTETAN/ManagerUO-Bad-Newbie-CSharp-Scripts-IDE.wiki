[Українська](API-UO-EmptyContainer) · [Русский](RU-API-UO-EmptyContainer) · [English](EN-API-UO-EmptyContainer) · [Deutsch](DE-API-UO-EmptyContainer) · [Français](FR-API-UO-EmptyContainer) · [Italiano](IT-API-UO-EmptyContainer) · [Español](ES-API-UO-EmptyContainer) · [繁體中文](ZH-TW-API-UO-EmptyContainer) · [日本語](JA-API-UO-EmptyContainer) · [한국어](KO-API-UO-EmptyContainer)

# UO.EmptyContainer

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
int UO.EmptyContainer(object? arg0);
int UO.EmptyContainer(object? arg0, object? arg1);
int UO.EmptyContainer(object? arg0, object? arg1, object? arg2);
```

Transfère tout le contenu direct d'un coffre, d'un sac ou d'un cadavre vers le conteneur spécifié. Le premier paramètre est toujours le délai en millisecondes. Si aucune source n'est spécifiée, une portée locale apparaît : sélectionnez le conteneur source. La destination par défaut est le sac à dos du personnage actuel.

## Paramètres

- `delay` — Premier paramètre obligatoire : délai entre les transferts, en millisecondes. Par exemple 350 - 0,35 secondes. Des valeurs entières sont utilisées ; les négatifs sont réduits à 0. GrabDelay n'est pas ajouté séparément à ce délai. La dernière pause est enregistrée afin que la ligne suivante ne dépasse pas la dernière requête.
- `source` — Deuxième paramètre facultatif : serial du conteneur source, une chaîne numérique/hexadécimale ou un nom d'objet enregistré. lastobject, lastcontainer, lasttarget, lastcorpse, backpack/my sont pris en charge. Si le paramètre est manquant ou égal à 0, un réticule apparaît. Sélectionnez un objet conteneur ou un cadavre ; Esc annule l'action.
- `destination` - Le troisième paramètre facultatif est serial ou le nom enregistré du conteneur de destination. backpack/self/my sélectionnez le sac à dos du personnage. receiving/catchbag sélectionnez le conteneur SetCatchBag installé (ou le sac à dos s'il n'est pas installé). lastcontainer/lastobject/lasttarget/lastcorpse/finditem/laststatus sont valides s'ils se résolvent en un conteneur accessible. Un alias inconnu ou non défini génère une erreur. Si le paramètre n'est pas précisé, le sac à dos est utilisé ; le paramètre du conteneur receiving ne modifie pas ce choix. La destination doit exister et être différente de la source. Ground/0 n'est pas un conteneur de destination valide ici.

## Valeur de retour

int : 1 si la source n'était pas vide et qu'une demande de transfert pouvait être envoyée pour chaque élément direct sélectionné ; 0 lorsque la source est vide, la portée annulée, la destination est incorrecte, le délai de téléchargement ou l'échec d'envoi partiel/complet. Ceci est le résultat des demandes des clients et non une garantie de vidage confirmé par le serveur.

## Comportement

- Formes exactes : EmptyContainer(délai), EmptyContainer(délai, source), EmptyContainer(délai, source, destination). Dans le chat en jeu avec le préfixe standard : ,emptycontainer 350 ; du script : UO.EmptyContainer(350).
- Lors de la visée, la commande attend la sélection, l'annulation ou l'arrêt d'urgence. Le client continue de mettre à jour l'image et le réseau. Esc n'envoie aucun report, n'utilise pas l'ancien objet et renvoie 0. Si un autre viseur remplace cette sélection, l'action est également annulée.
- Si le contenu n'a pas encore été téléchargé, le client ouvre la source et attend 3000 ms pour que le serveur réponde. Le contenu masqué au client ne peut pas être transféré sans obtenir les données du serveur. Un coffre inaccessible/trop éloigné ou un bannissement de serveur entraînera un échec plutôt que de sélectionner un autre conteneur.
- Après réception des données, une liste d'éléments directs est créée. Chaque pile est migrée dans son intégralité, avec une demande de capture et de réinitialisation à la fois. Le sac ci-joint est transporté entièrement ; son contenu n'est pas recherché séparément. Les nouveaux éléments ajoutés ultérieurement ne sont pas inclus dans la liste actuelle.
- Avant chaque demande, il est revérifié que l'article est toujours dans le contenant d'origine. Vous ne pouvez pas imbriquer un conteneur dans lui-même ou dans son propre enfant. Si le curseur est occupé par un autre élément, la commande ne le réinitialise pas en votre nom.
- Un conteneur de destination manquant n'est pas remplacé par un sac à dos. Un résultat de 1 ne signifie pas que le serveur a accepté toutes les actions : si nécessaire, vérifiez le contenu après la mise à jour du serveur. Un arrêt d'urgence interrompt l'attente ; Les actions déjà envoyées ne sont pas annulées.
- Un nom stocké inconnu ou un format d'argument invalide provoque une erreur API plutôt qu'un retour 0. Distinguez-le d'un objet manquant serial valide : pour cela, l'opération renvoie 0.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Sélectionnez un coffre ou un cadavre avec un viseur et transférez-le dans le sac à dos - script direct

**Paramètres et déroulement de l’exécution :**

- Le seul paramètre delay=350 spécifie l'intervalle 350 ms. la source est manquante, donc le réticule apparaît.
- la destination manque également : le contenu va dans le sac à dos du personnage. Choisissez le conteneur/cadavre lui-même, pas seulement un élément à l'intérieur.
- envoyé reçoit 1 ou 0. Le sens de 0 combine annulation, vide et échec ; Voir aussi le magazine pour plus de détails.

```csharp
UO.Print("Select a chest or corpse");
var sent = UO.EmptyContainer(350);
if (Truth(sent == 0))
{
    UO.Print("Cancelled, empty, unavailable, or a transfer failed");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. D'un coffre célèbre à un sac à dos sans lunette - fonction script

**Paramètres et déroulement de l’exécution :**

- délai=350 ; la source est le vrai serial du coffre, remplacez le ID approximatif par le vôtre. La vue n'apparaît pas.
- Le troisième paramètre n'est pas spécifié, donc destination=backpack. Tous les types d’articles directs et les piles complètes sont inclus dans le report.
- Print affiche le résultat de la soumission du client, pas le nombre d'éléments ou la confirmation du serveur.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var source = "0x40001234";
    var sent = UO.EmptyContainer(350, source);
    UO.Print("Client request result: " + Convert.ToString(sent));
    return null;
}
```

### 3. Entre deux conteneurs sélectionnés - classe de script

**Paramètres et déroulement de l’exécution :**

- AddObject avec un paramètre vous invite à sélectionner un objet et enregistre son nom. Les deux sélections sont effectuées successivement.
- U EmptyContainer delay=350; source=source_bag; destination=destination_bag. Le troisième paramètre spécifie un sac spécifique au lieu d'un sac à dos.
- Les noms doivent faire référence à des conteneurs différents. Le AddObject annulé supprime la signification précédente de son nom, de sorte que l'ancien sac n'est pas utilisé accidentellement.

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
        UO.Print("Select source");
        UO.AddObject("source_bag");
        UO.Print("Select destination");
        UO.AddObject("destination_bag");
        var sent = UO.EmptyContainer(350, "source_bag", "destination_bag");
        UO.Print("Client request result: " + Convert.ToString(sent));
        return null;
    }
}
```

### 4. Du dernier conteneur ouvert à un coffre donné - script direct

**Paramètres et déroulement de l’exécution :**

- delay=500 — intervalle d'une demi-seconde. source=lastcontainer - le dernier conteneur ouvert par le serveur dans ce client.
- destination - ID explicite de votre poitrine ; remplacer l'exemple. lastcontainer et lastobject ont des significations différentes : le dernier conteneur ouvert et le dernier objet utilisé.
- Avant de commencer, assurez-vous que la dernière source que vous avez ouverte est celle dont vous avez besoin. Le carry n'ouvre pas ses sacs imbriqués de manière récursive.

```csharp
var destination = "0x40005678";
UO.EmptyContainer(500, "lastcontainer", destination);
```

### 5. Sélectionnez une source à vue, précisez la destination à l'avance - fonction script

**Paramètres et déroulement de l’exécution :**

- délai=350 ; source=0 appelle spécifiquement la portée, tout en conservant la possibilité de passer un troisième paramètre.
- destination=storage pointe vers un coffre précédemment enregistré. Une fois que vous avez sélectionné une source, le contenu y est transféré.
- Esc renvoie sent=0 sans emballage. Si le stockage est inconnu ou n'existe pas, un autre conteneur n'est pas automatiquement sélectionné.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AddObject("storage", "0x40005678");
    var sent = UO.EmptyContainer(350, 0, "storage");
    return null;
}
```
