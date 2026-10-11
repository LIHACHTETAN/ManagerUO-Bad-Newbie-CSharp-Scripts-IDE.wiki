[Українська](API-UO-AllPrice) · [Русский](RU-API-UO-AllPrice) · [English](EN-API-UO-AllPrice) · [Deutsch](DE-API-UO-AllPrice) · [Français](FR-API-UO-AllPrice) · [Italiano](IT-API-UO-AllPrice) · [Español](ES-API-UO-AllPrice) · [繁體中文](ZH-TW-API-UO-AllPrice) · [日本語](JA-API-UO-AllPrice) · [한국어](KO-API-UO-AllPrice)

# UO.AllPrice

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.AllPrice();
void UO.AllPrice(object? arg0);
void UO.AllPrice(object? arg0, object? arg1);
```

Permet la saisie automatique du prix après avoir placé un article dans l'inventaire de votre fournisseur. L'équipe ne transporte pas elle-même d'objets. Activez d’abord le mode, puis faites glisser l’élément. Le prix n'est envoyé qu'après une demande correspondante du serveur. Le deuxième paramètre filtre le TYPE de l'élément.

## Paramètres

- `price` — Le premier paramètre est le prix total de l'ensemble de l'article/pile exposé, de 0 à 2147483647. 125 signifie prix 125. 0 - prix clairement nul (gratuit si autorisé par le serveur), pas d'arrêt. Une valeur négative désactive le mode ; UO.AllPrice() sans arguments est recommandé.
- `type` — Le deuxième paramètre facultatif est TYPE/Graphic de 0 à 65535, un nombre ou une chaîne hexadécimale, par exemple 0x0EED. 0 ou absence - tous types. Le numéro de série de l'article et le nom de l'objet ne sont pas appropriés. La couleur n'est pas filtrée.

## Valeur de retour

void : aucune valeur. Activez l'activation des rapports AllPrice. La ligne de prix envoyé indique que la réponse a été envoyée et non l'acceptation du prix confirmé par le serveur.

## Comportement

- Le mode s'applique aux transferts ultérieurs jusqu'à ce qu'il soit désactivé. Une demande de prix déjà en attente avant l'inclusion/le transfert n'est pas automatiquement remplie. Ne répond pas aux demandes de changement de nom du fournisseur/magasin.
- Nécessite que le conteneur appartienne à un autre personnage/NPC connu du client. Le droit de gérer le vendeur et l'acceptabilité du prix sont vérifiés par le serveur. Le sac à dos habituel du personnage, le coffre au sol et le terrain ne reçoivent pas de prix automatique.
- Pour un fournisseur standard, la demande de prix cliloc 1043303 est reconnue quelle que soit la langue du client. Les invites de texte système commençant par Saisissez un prix, Saisissez un prix, Saisissez le prix, Saisissez un prix ou Saisissez un prix sont également prises en charge. Une invitation inconnue est laissée pour réponse manuelle.
- Les requêtes du serveur ASCII et Unicode sont prises en charge. Si l'invitation n'arrive pas dans les 10 secondes, la réponse différée est annulée. Lors d'un transfert de masse, la file d'attente s'arrête également. Les réponses déjà envoyées ne seront pas rappelées.
- L'autre article TYPE ne reçoit pas de prix. Si MassMove est activé, la prochaine soumission attend que la demande de prix soit traitée ; une demande inconnue ou inappropriée arrête la file d'attente pour éviter de mélanger les éléments.
- AllPrice() efface les prix en attente et désactive le mode. TerminateAll(), quitter, mourir ou changer de carte réinitialise également le prix automatique. Cette commande ne modifie pas les prix des produits déjà répertoriés.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Un prix unique pour les articles suivants de tout type - script direct

**Paramètres et déroulement de l’exécution :**

- price=125 — le prix total de chaque article. type absent : tous les types conviennent.
- Après le lancement, ajoutez manuellement l'article à l'inventaire de votre fournisseur. Le client répondra à une demande de prix par 125. Chaque article suivant reçoit le même prix jusqu'à ce qu'il soit éteint.
- Print ne ressemble qu'à l'action ; Cette procédure en elle-même ne transfère rien.

```csharp
UO.AllPrice(125);
UO.Print("Drop goods into your vendor inventory");
```

### 2. Prix ​​automatique pour un type donné uniquement - fonction script

**Paramètres et déroulement de l’exécution :**

- salePrice est transmis sous la forme price=250. itemType est transmis comme type=0x0F7A, et non serial d'un produit séparé.
- Le prix 250 fait référence à la totalité de la pile affichée. La commande ne multiplie pas le prix par le nombre d'unités qu'il contient.
- Les autres types restent sans réponse automatique. Pour ceux-ci, saisissez le prix manuellement ou incluez AllPrice avec un filtre différent.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var itemType = "0x0F7A";
    var salePrice = 250;
    UO.AllPrice(salePrice, itemType);
    return null;
}
```

### 3. Exposer explicitement des éléments gratuitement - classe de script

**Paramètres et déroulement de l’exécution :**

- price=0 — envoie la chaîne 0 au serveur comme prix. Il ne s’agit pas d’annuler le dialogue ou de l’arrêter.
- type=0x0F7A limite le prix gratuit à ce type. Le comportement de la vente gratuite dépend des règles du serveur.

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
        UO.AllPrice(0, "0x0F7A");
        return null;
    }
}
```

### 4. Désactiver la tarification automatique - script direct

**Paramètres et déroulement de l’exécution :**

- Aucun argument : le mode est désactivé et les réponses en attente sont supprimées.
- Le prix déjà fixé par le serveur ne change pas. L'utilisateur remplit lui-même la prochaine demande de prix.

## Listes Shop / Listes d'achat et de vente

[Listes Shop / Listes d'achat et de vente](FR-Shop-Lists)

```csharp
UO.AllPrice();
```
