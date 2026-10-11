[Українська](API-UO-MassPriceMove) · [Русский](RU-API-UO-MassPriceMove) · [English](EN-API-UO-MassPriceMove) · [Deutsch](DE-API-UO-MassPriceMove) · [Français](FR-API-UO-MassPriceMove) · [Italiano](IT-API-UO-MassPriceMove) · [Español](ES-API-UO-MassPriceMove) · [繁體中文](ZH-TW-API-UO-MassPriceMove) · [日本語](JA-API-UO-MassPriceMove) · [한국어](KO-API-UO-MassPriceMove)

# UO.MassPriceMove

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.MassPriceMove();
void UO.MassPriceMove(object? arg0, object? arg1, object? arg2, object? arg3);
void UO.MassPriceMove(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
void UO.MassPriceMove(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7);
```

Permet le transfert de masse d'articles d'un TYPE avec tarification automatique dans l'inventaire de votre fournisseur. La source est déterminée par le premier transfert manuel. Chaque pile est entièrement transférée et est considérée comme un élément ; après sa demande de prix, le client répond et continue ensuite la file d'attente.

## Paramètres

- `delay` — Le premier paramètre est le délai entre les demandes de transfert en millisecondes, un entier compris entre 0 et 2147483647. 350 signifie 0,35 secondes. Avec 0, pas plus d'un prochain report n'est envoyé par image de jeu. Aucun délai n'est ajouté à GrabDelay. Une valeur négative désactive le mode et efface la file d'attente ; pour l'extinction, une notation claire UO.MassPriceMove() est préférable.
- `quantity` - Le deuxième paramètre est la limite TOTALE des éléments individuels (éléments), y compris le premier transfert manuel. Une pile/pile est considérée comme un article, quelle que soit la quantité à l'intérieur. 50 signifie jusqu'à 50 piles entières ou 50 éléments uniques. La pile n'est PAS divisée à cette limite. 0 - tous les éléments appropriés. Les valeurs négatives ne sont pas autorisées.
- `type` - Le troisième paramètre est le code du type d'élément (Graphique/Type), l'entier 0..65535, par exemple 0x0EED ou la chaîne "0x0EED" pour l'or. Ce n'est PAS serial/ID et PAS le nom AddObject. 0 détermine le type par le premier transfert manuel. Avec un type explicite, faire glisser un autre type n'active pas la file d'attente ; Le mode continue d'attendre un élément approprié.
- `price` — Le quatrième paramètre requis est le prix total 0..2147483647 pour chaque article/pile complet affiché. 0 signifie gratuit, pas d'arrêt. Le prix négatif est rejeté.
- `destination` - Le cinquième paramètre facultatif est serial ou le nom enregistré du conteneur dans l'inventaire de votre fournisseur. En cas d'absence, il est prélevé lors de la remise à zéro manuelle. Un sac à dos ordinaire, un coffre au sol et destination=0 sont ici déviés : il est impossible de fixer un prix sur le terrain.
- `x` - Sixième paramètre - X à l'intérieur du conteneur du fournisseur : -1 ou 65535 pour le placement automatique, sinon 0..65535. Indiqué uniquement avec Y et Z.
- `y` - Septième paramètre - Y à l'intérieur du conteneur du fournisseur : -1/65535 pour le placement automatique, sinon 0..65535. Uniquement indiqué avec X et Z.
- `z` — Le huitième paramètre est la hauteur -128..127, à l'intérieur du conteneur généralement 0. Sans X/Y/Z explicite, avec une destination donnée, -1,-1,0 sont utilisés ; Lors de l'attribution manuelle, l'emplacement de réinitialisation est pris.

## Valeur de retour

void : aucune valeur. L'activation de MassPriceMove active l'attente manuelle de l'échantillon. Les messages de transfert et de prix indiquent les demandes soumises et ne constituent pas une garantie d'acceptation du serveur.

## Comportement

- Formulaires avec les arguments 0, 4, 5 ou 8. Commande exacte : délai, quantité, type, prix, destination, x, y, z. Les triples de coordonnées partielles ne sont pas pris en charge.
- Tout d’abord, appelez la commande, puis récupérez et faites glisser l’intégralité de l’élément approprié. Tapez 0 s'en souvient TYPE ; un type explicite ignore les retours à la ligne manuels des autres types. La source est toujours tirée du premier élément approprié.
- La quantité comprend le premier article manuel. 50 signifie 50 piles complètes de 100, et non 50 unités de la pile. 0 - tous les objets droits appropriés. La couleur n'est pas filtrée et les conteneurs imbriqués ne sont pas développés.
- Les règles de reconnaissance des demandes de prix AllPrice s'appliquent, notamment ASCII/Unicode et 10-seconde d'attente. Délai de pause - intervalle minimum : un serveur lent l'augmente pour ne pas confondre les prix.
- Le mode général AllPrice n'a pas besoin d'être activé. Le prix de cette opération est prioritaire sur AllPrice. Il n'est pas recommandé de modifier le prix AllPrice ou de transférer manuellement des articles supplémentaires pendant la file d'attente : une réponse inconnue ou une panne de serveur interrompt la file d'attente.
- MassPriceMove() désactive la file d'attente de transfert actuelle et annule la réponse de prix en attente ; le AllPrice général, s'il a été activé séparément, est conservé. TerminateAll() désactive les deux modes. Il s'agit d'une file d'attente commune avec MassMove : la nouvelle activation remplace l'ancienne.
- Si la demande de prix n'est pas reconnue, la commande quitte la boîte de dialogue pour la saisie manuelle et arrête les transferts ultérieurs. Les pannes de serveur, les décès, les changements de carte et les éléments/conteneurs indisponibles cessent également de fonctionner.
- Appeler correctement et à plusieurs reprises la même commande, alors que le mode attend toujours le premier glissement de la souris, désactive l'attente : Désactiver MassMove/MassPriceMove apparaît directement dans la fenêtre de jeu. L'appel suivant réactive le mode. Après le premier transfert, utilisez le formulaire sans argument pour arrêter la file d'attente restante. Les demandes déjà envoyées ne sont pas annulées.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Déplacez les piles 50 avec le prix, en déterminant le type avec la souris - script direct

**Paramètres et déroulement de l’exécution :**

- délai=350 ms ; quantité=50 d'articles individuels, y compris le premier manuel ; type=0 se souvient de l'échantillon TYPE ; price=125 pour chaque article entier.
- il manque la destination et les coordonnées : faites glisser l'échantillon directement dans l'inventaire de votre fournisseur.
- Si les piles d'origine sont 100, un maximum de 50 piles complètes sont transférées. Chacun reçoit un prix 125 suite aux requêtes du serveur.

```csharp
UO.MassPriceMove(350, 50, 0, 125);
UO.Print("Drag one complete stack into your vendor bag");
```

### 2. Tous les articles d'un type connu dans le sac du fournisseur sélectionné - fonction de script

**Paramètres et déroulement de l’exécution :**

- AddObject vous invite à sélectionner un sac de fournisseur et l'enregistre sous le nom supplier_bag. C'est la destination ID ; le type reste le code 0x0F7A.
- delay=500, quantité=0 sans limite, type=0x0F7A, prix=250, destination=vendor_bag.
- X/Y/Z manquant : -1,-1,0. Pour démarrer une file d'attente, faites glisser manuellement un élément du type approprié ; à partir de là, le sac d'origine est déterminé.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AddObject("vendor_bag");
    UO.MassPriceMove(500, 0, "0x0F7A", 250, "vendor_bag");
    UO.Print("Now drag one matching item from the source");
    return null;
}
```

### 3. Spécifiez les huit paramètres et l'emplacement à l'intérieur du sac - classe de scénario

**Paramètres et déroulement de l’exécution :**

- délai=350 ms ; quantité=10 articles complets ; type=itemType=0x0EED; price=1000 pour chaque pile complète.
- destination=vendorBag est le vrai ID des sacs de votre vendeur, remplacez l'exemple. C'est le cinquième paramètre, pas le quatrième.
- x=60, y=70 est l'endroit à l'intérieur de ce sac, z=0. Ce ne sont pas les coordonnées du personnage sur la carte.
- Une fois appelé, faites glisser et déposez manuellement l’échantillon approprié depuis la source. Si le serveur rejette le placement, les autres demandes sont arrêtées.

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
        var itemType = "0x0EED";
        var vendorBag = "0x40005678";
        UO.MassPriceMove(350, 10, itemType, 1000, vendorBag, 60, 70, 0);
        return null;
    }
}
```

### 4. Annulation de la file d'attente et réponse au prix en attente - script direct

**Paramètres et déroulement de l’exécution :**

- Sans argument, la commande désactive la file d'attente générale des transferts en masse et efface sa réponse de prix en attente.
- Les prix et transferts déjà acceptés par le serveur ne sont pas annulés. Pour arrêter d'autres procédures et activer séparément AllPrice, utilisez UO.TerminateAll().

## Listes Shop / Listes d'achat et de vente

[Listes Shop / Listes d'achat et de vente](FR-Shop-Lists)

```csharp
UO.MassPriceMove();
```
