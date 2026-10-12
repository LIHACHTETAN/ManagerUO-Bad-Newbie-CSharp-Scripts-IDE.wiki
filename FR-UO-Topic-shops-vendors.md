[Українська](UO-Topic-shops-vendors) · [Русский](RU-UO-Topic-shops-vendors) · [English](EN-UO-Topic-shops-vendors) · [Deutsch](DE-UO-Topic-shops-vendors) · [Français](FR-UO-Topic-shops-vendors) · [Italiano](IT-UO-Topic-shops-vendors) · [Español](ES-UO-Topic-shops-vendors) · [繁體中文](ZH-TW-UO-Topic-shops-vendors) · [日本語](JA-UO-Topic-shops-vendors) · [한국어](KO-UO-Topic-shops-vendors)

# Boutiques et vendeurs

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

Achats, ventes, listes de magasins, retards et prix marchands personnels. AllPrice et MassPriceMove utilisent le type d'élément spécifié dans leurs paramètres.

## Achat et vente : procédure

[Ouvrir le catalogue complet et les exemples](FR-Shop-Lists)

## Sections

| Sujet | Commandes et explications |
| --- | --- |
| Buy | [UO.Buy](FR-UO-Topic-shops-vendors#uo-buy) |
| Sell | [UO.Sell](FR-UO-Topic-shops-vendors#uo-sell) |
| AutoBuy | [UO.AutoBuy](FR-UO-Topic-shops-vendors#uo-autobuy) |
| AutoSell | [UO.AutoSell](FR-UO-Topic-shops-vendors#uo-autosell) |
| Shop List | [UO.GetShopList](FR-UO-Topic-shops-vendors#uo-getshoplist) · [UO.ClearShopList](FR-UO-Topic-shops-vendors#uo-clearshoplist) · [UO.Shop](FR-UO-Topic-shops-vendors#uo-shop) |
| Prices | [UO.GetPrice](FR-UO-Topic-shops-vendors#uo-getprice) · [UO.AllPrice](FR-UO-Topic-shops-vendors#uo-allprice) · [UO.MassPriceMove](FR-UO-Topic-shops-vendors#uo-masspricemove) |
| VendorMenu | [UO.VendorMenu](FR-UO-Topic-shops-vendors#uo-vendormenu) |
| SendShopReply | [UO.SendShopReply](FR-UO-Topic-shops-vendors#uo-sendshopreply) |

<a id="все-команды-темы"></a>
## Toutes les commandes du thème

### Acheter / Vendre

[UO.Buy](FR-UO-Topic-shops-vendors#uo-buy) · [UO.Sell](FR-UO-Topic-shops-vendors#uo-sell) · [UO.AutoBuy](FR-UO-Topic-shops-vendors#uo-autobuy) · [UO.AutoBuyEx](FR-UO-Topic-shops-vendors#uo-autobuyex) · [UO.AutoSell](FR-UO-Topic-shops-vendors#uo-autosell) · [UO.Shop](FR-UO-Topic-shops-vendors#uo-shop) · [UO.GetShopList](FR-UO-Topic-shops-vendors#uo-getshoplist) · [UO.ClearShopList](FR-UO-Topic-shops-vendors#uo-clearshoplist) · [UO.VendorMenu](FR-UO-Topic-shops-vendors#uo-vendormenu) · [UO.SendShopReply](FR-UO-Topic-shops-vendors#uo-sendshopreply)

### Tarifs

[UO.GetPrice](FR-UO-Topic-shops-vendors#uo-getprice) · [UO.AllPrice](FR-UO-Topic-shops-vendors#uo-allprice) · [UO.MassPriceMove](FR-UO-Topic-shops-vendors#uo-masspricemove)

### Retards

[UO.GetAutoBuyDelay](FR-UO-Topic-shops-vendors#uo-getautobuydelay) · [UO.GetAutoSellDelay](FR-UO-Topic-shops-vendors#uo-getautoselldelay) · [UO.SetAutoBuyDelay](FR-UO-Topic-shops-vendors#uo-setautobuydelay) · [UO.SetAutoSellDelay](FR-UO-Topic-shops-vendors#uo-setautoselldelay)

## Exemples sur le sujet

Chaque carte de commande possède plusieurs scénarios indépendants : code direct, fonctions et classes. Vous trouverez ci-dessous une sélection de courts scénarios ; des restrictions et une analyse complète sont à prévoir.

### UO.AllPrice

[Paramètres, résultat et tous les scénarios](FR-UO-Topic-shops-vendors#uo-allprice)

```csharp
UO.AllPrice(125);
UO.Print("Drop goods into your vendor inventory");
```

### UO.MassPriceMove

[Paramètres, résultat et tous les scénarios](FR-UO-Topic-shops-vendors#uo-masspricemove)

```csharp
UO.MassPriceMove(350, 50, 0, 125);
UO.Print("Drag one complete stack into your vendor bag");
```

## Référence complète des commandes

---

<a name="uo-allprice"></a>
## UO.AllPrice

[Українська](UO-Topic-shops-vendors#uo-allprice) · [Русский](RU-UO-Topic-shops-vendors#uo-allprice) · [English](EN-UO-Topic-shops-vendors#uo-allprice) · [Deutsch](DE-UO-Topic-shops-vendors#uo-allprice) · [Français](FR-UO-Topic-shops-vendors#uo-allprice) · [Italiano](IT-UO-Topic-shops-vendors#uo-allprice) · [Español](ES-UO-Topic-shops-vendors#uo-allprice) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-allprice) · [日本語](JA-UO-Topic-shops-vendors#uo-allprice) · [한국어](KO-UO-Topic-shops-vendors#uo-allprice)

<a name="uo-allprice-signatures-c"></a>
### Signatures C#

```csharp
void UO.AllPrice();
void UO.AllPrice(object? price);
void UO.AllPrice(object? price, object? @type);
```

Permet la saisie automatique du prix après avoir placé un article dans l'inventaire de votre fournisseur. L'équipe ne transporte pas elle-même d'objets. Activez d’abord le mode, puis faites glisser l’élément. Le prix n'est envoyé qu'après une demande correspondante du serveur. Le deuxième paramètre filtre le TYPE de l'élément.

<a name="uo-allprice-paramètres"></a>
### Paramètres

- `price` — Le premier paramètre est le prix total de l'ensemble de l'article/pile exposé, de 0 à 2147483647. 125 signifie prix 125. 0 - prix clairement nul (gratuit si autorisé par le serveur), pas d'arrêt. Une valeur négative désactive le mode ; UO.AllPrice() sans arguments est recommandé.
- `type` — Le deuxième paramètre facultatif est TYPE/Graphic de 0 à 65535, un nombre ou une chaîne hexadécimale, par exemple 0x0EED. 0 ou absence - tous types. Le numéro de série de l'article et le nom de l'objet ne sont pas appropriés. La couleur n'est pas filtrée.

<a name="uo-allprice-valeur-de-retour"></a>
### Valeur de retour

void : aucune valeur. Activez l'activation des rapports AllPrice. La ligne de prix envoyé indique que la réponse a été envoyée et non l'acceptation du prix confirmé par le serveur.

<a name="uo-allprice-comportement"></a>
### Comportement

- Le mode s'applique aux transferts ultérieurs jusqu'à ce qu'il soit désactivé. Une demande de prix déjà en attente avant l'inclusion/le transfert n'est pas automatiquement remplie. Ne répond pas aux demandes de changement de nom du fournisseur/magasin.
- Nécessite que le conteneur appartienne à un autre personnage/NPC connu du client. Le droit de gérer le vendeur et l'acceptabilité du prix sont vérifiés par le serveur. Le sac à dos habituel du personnage, le coffre au sol et le terrain ne reçoivent pas de prix automatique.
- Pour un fournisseur standard, la demande de prix cliloc 1043303 est reconnue quelle que soit la langue du client. Les invites de texte système commençant par Saisissez un prix, Saisissez un prix, Saisissez le prix, Saisissez un prix ou Saisissez un prix sont également prises en charge. Une invitation inconnue est laissée pour réponse manuelle.
- Les requêtes du serveur ASCII et Unicode sont prises en charge. Si l'invitation n'arrive pas dans les 10 secondes, la réponse différée est annulée. Lors d'un transfert de masse, la file d'attente s'arrête également. Les réponses déjà envoyées ne seront pas rappelées.
- L'autre article TYPE ne reçoit pas de prix. Si MassMove est activé, la prochaine soumission attend que la demande de prix soit traitée ; une demande inconnue ou inappropriée arrête la file d'attente pour éviter de mélanger les éléments.
- AllPrice() efface les prix en attente et désactive le mode. TerminateAll(), quitter, mourir ou changer de carte réinitialise également le prix automatique. Cette commande ne modifie pas les prix des produits déjà répertoriés.

<a name="uo-allprice-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-allprice-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.AllPrice");
UO.AllPrice();
```

<a name="uo-allprice-1-un-prix-unique-pour-les-articles-suivants-de-tout-type---script-direct"></a>
#### 1. Un prix unique pour les articles suivants de tout type - script direct

**Paramètres et déroulement de l’exécution :**

- price=125 — le prix total de chaque article. type absent : tous les types conviennent.
- Après le lancement, ajoutez manuellement l'article à l'inventaire de votre fournisseur. Le client répondra à une demande de prix par 125. Chaque article suivant reçoit le même prix jusqu'à ce qu'il soit éteint.
- Print ne ressemble qu'à l'action ; Cette procédure en elle-même ne transfère rien.

```csharp
UO.AllPrice(125);
UO.Print("Drop goods into your vendor inventory");
```

<a name="uo-allprice-2-prix-automatique-pour-un-type-donné-uniquement---fonction-script"></a>
#### 2. Prix ​​automatique pour un type donné uniquement - fonction script

**Paramètres et déroulement de l’exécution :**

- salePrice est transmis sous la forme price=250. itemType est transmis comme type=0x0F7A, et non serial d'un produit séparé.
- Le prix 250 fait référence à la totalité de la pile affichée. La commande ne multiplie pas le prix par le nombre d'unités qu'il contient.
- Les autres types restent sans réponse automatique. Pour ceux-ci, saisissez le prix manuellement ou incluez AllPrice avec un filtre différent.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var itemType = "0x0F7A";
    var salePrice = 250;
    UO.AllPrice(salePrice, itemType);
    return null;
}
```

<a name="uo-allprice-3-exposer-explicitement-des-éléments-gratuitement---classe-de-script"></a>
#### 3. Exposer explicitement des éléments gratuitement - classe de script

**Paramètres et déroulement de l’exécution :**

- price=0 — envoie la chaîne 0 au serveur comme prix. Il ne s’agit pas d’annuler le dialogue ou de l’arrêter.
- type=0x0F7A limite le prix gratuit à ce type. Le comportement de la vente gratuite dépend des règles du serveur.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.AllPrice(0, "0x0F7A");
        return null;
    }
}
```

<a name="uo-allprice-4-désactiver-la-tarification-automatique---script-direct"></a>
#### 4. Désactiver la tarification automatique - script direct

**Paramètres et déroulement de l’exécution :**

- Aucun argument : le mode est désactivé et les réponses en attente sont supprimées.
- Le prix déjà fixé par le serveur ne change pas. L'utilisateur remplit lui-même la prochaine demande de prix.

<a name="uo-allprice-listes-shop--listes-dachat-et-de-vente"></a>
### Listes Shop / Listes d'achat et de vente

[Listes Shop / Listes d'achat et de vente](FR-Shop-Lists)

```csharp
UO.AllPrice();
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-allprice-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-allprice-uoallprice--uoallprice"></a>
#### `UO.AllPrice()` — `UO.AllPrice()`

**Paramètres:** Aucun paramètre.

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](FR-Runtime-Helpers-A#helper-aed77d8ac966e6e8).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AllPrice`](FR-Runtime-Helpers-5#helper-5b9f824779189978): `bridge.AllPrice(arguments.Length > 0 ? NumberConversions.ToInt(arguments[0]) : -1, arguments.Length > 1 ? ResolveType(arguments[1]) : 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](FR-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[1])`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "allprice":

                    bridge.AllPrice(arguments.Length > 0 ? NumberConversions.ToInt(arguments[0]) : -1,

                        arguments.Length > 1 ? ResolveType(arguments[1]) : 0);

                    break;
```

<a name="uo-allprice-uoallpriceprice--uoallpriceany"></a>
#### `UO.AllPrice(price)` — `UO.AllPrice(Any)`

**Paramètres:** `price` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](FR-Runtime-Helpers-A#helper-aed77d8ac966e6e8).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AllPrice`](FR-Runtime-Helpers-5#helper-5b9f824779189978): `bridge.AllPrice(arguments.Length > 0 ? NumberConversions.ToInt(arguments[0]) : -1, arguments.Length > 1 ? ResolveType(arguments[1]) : 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](FR-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[1])`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "allprice":

                    bridge.AllPrice(arguments.Length > 0 ? NumberConversions.ToInt(arguments[0]) : -1,

                        arguments.Length > 1 ? ResolveType(arguments[1]) : 0);

                    break;
```

<a name="uo-allprice-uoallpriceprice-type--uoallpriceanyany"></a>
#### `UO.AllPrice(price, type)` — `UO.AllPrice(Any,Any)`

**Paramètres:** `price` (Any), `type` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](FR-Runtime-Helpers-A#helper-aed77d8ac966e6e8).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AllPrice`](FR-Runtime-Helpers-5#helper-5b9f824779189978): `bridge.AllPrice(arguments.Length > 0 ? NumberConversions.ToInt(arguments[0]) : -1, arguments.Length > 1 ? ResolveType(arguments[1]) : 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](FR-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[1])`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "allprice":

                    bridge.AllPrice(arguments.Length > 0 ? NumberConversions.ToInt(arguments[0]) : -1,

                        arguments.Length > 1 ? ResolveType(arguments[1]) : 0);

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-autobuy"></a>
## UO.AutoBuy

[Українська](UO-Topic-shops-vendors#uo-autobuy) · [Русский](RU-UO-Topic-shops-vendors#uo-autobuy) · [English](EN-UO-Topic-shops-vendors#uo-autobuy) · [Deutsch](DE-UO-Topic-shops-vendors#uo-autobuy) · [Français](FR-UO-Topic-shops-vendors#uo-autobuy) · [Italiano](IT-UO-Topic-shops-vendors#uo-autobuy) · [Español](ES-UO-Topic-shops-vendors#uo-autobuy) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-autobuy) · [日本語](JA-UO-Topic-shops-vendors#uo-autobuy) · [한국어](KO-UO-Topic-shops-vendors#uo-autobuy)

<a name="uo-autobuy-signatures-c"></a>
### Signatures C#

```csharp
void UO.AutoBuy(object? itemType, object? itemColor, object? quantity);
```

Crée, met à jour ou supprime une règle d'achat automatique dans la liste principale par défaut du profil Bad Newbie actuel. La commande configure le traitement futur de l'offre du vendeur NPC ; ne dit pas acheter/vendre, n'ouvre pas de magasin et ne confirme pas la transaction. Procédure complète : [listes des magasins](FR-Shop-Lists).

<a name="uo-autobuy-paramètres"></a>
### Paramètres

- `itemType` - Produit graphique 0..65535 : par exemple 0x0F7A - Black Pearl, 0x0F51 - poignard. Ce n'est pas le serial du vendeur/objet ni le body du personnage. Un nombre négatif ou un nombre supérieur à 65535 est rejeté. Ici, 0xFFFF est un graphic spécifique, pas un masque de tous les biens.
- `itemColor` — Teinte du produit : nombre négatif ou 0xFFFF — n'importe lequel ; 0 - uniquement les articles non peints. Pour un hue précis, utilisez 0..65534. N'utilisez pas de couleurs en dehors de cette plage : une valeur positive est convertie en ushort. Requis.
- `quantity` — Le nombre d'UNITÉS de marchandises par offre de magasin reçue, pas le nombre de piles ni le solde souhaité dans le sac à dos. Le positif est limité à 65535. 0/negative supprime la règle de correspondance type+couleur de la valeur par défaut ; il ne s’agit pas de « la quantité totale ». Requis.

<a name="uo-autobuy-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur. Appel sur une ligne séparée, sans résultat var = et sans if. La fin de l'appel signifie la fin de la configuration et non une transaction réussie. S'il n'y a pas de profil ou graphic invalide, la règle n'est pas créée ; Il n’y a pas de résultat numérique de l’erreur. Vérifiez la transaction réelle par le contenu du sac à dos, l'or et la réponse du serveur.

<a name="uo-autobuy-comportement"></a>
### Comportement

- Tous les arguments 3 sont requis. Il s'agit d'un paramètre de règle, pas d'une fonction d'attente.
- La clé de règle est graphic et le masque hue par défaut. L'appel répété remplace la quantité et les autres champs de cette règle ; il n’ajoute pas de limite supplémentaire à la précédente. Sans prix/nom, les restrictions précédentes sur ces champs sont supprimées.
- Règle nouvelle/mise à jour Enabled=true. Le commutateur général d'achat/vente est défini en fonction de la présence de règles et le profil est enregistré. La liste par défaut désactivée elle-même n'est pas automatiquement activée : le mode général et la liste doivent être activés dans les paramètres. Les autres listes nommées ne sont pas modifiées.
- Le traitement commence lorsqu'une liste de marchandises arrive. La limite est dépensée au total sur les lignes correspondant à une règle. Pour chaque position, la première règle activée correspondante est utilisée. La réouverture du magasin donne une nouvelle offre et une nouvelle limite tant que la règle est active.
- Fonctionne pleinement avec Bad Newbie ; dans Classic, cette automatisation est désactivée. Ne remplacez pas le nom NPC ou le nom de la liste enregistrée dans les paramètres. [AutoBuyEx](FR-UO-Topic-shops-vendors#uo-autobuyex) ajoute des filtres prix/nom lors de l'achat ; [ClearShopList](FR-UO-Topic-shops-vendors#uo-clearshoplist) réinitialise entièrement les deux automatisations.

<a name="uo-autobuy-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-autobuy-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.AutoBuy");
UO.AutoBuy(0x0F7A, -1, 1);
```

<a name="uo-autobuy-1-préparer-lachat-dune-unité-de-réactif---script-direct"></a>
#### 1. Préparer l'achat d'une unité de réactif - script direct

**Paramètres et déroulement de l’exécution :**

- Réactif 0x0F7A - graphic, pas ID NPC. Quantité - 1 ; couleur - n'importe laquelle. Aucun prix plafond n’est spécifié dans ce formulaire. Le script lui-même ne dit rien et n'ouvre pas la boutique. La règle continue de s'appliquer aux phrases suivantes jusqu'à ce que vous la modifiiez/désactiviez.

```csharp
UO.AutoBuy(0x0F7A, -1, 1);
```

<a name="uo-autobuy-2-configurer-un-approvisionnement-en-réactifs-pour-une-offre-de-magasin---fonction-de-script"></a>
#### 2. Configurer un approvisionnement en réactifs pour une offre de magasin - fonction de script

**Paramètres et déroulement de l’exécution :**

- 20 - dans un maximum d'une réponse du magasin, et non « amener la quantité à 20 ». AutoBuy n'a aucun argument de prix et de nom. S'ils sont nécessaires, utilisez AutoBuyEx ; son exemple complet est disponible sur le lien ci-dessous. Le manque de biens, d'argent et les règles du serveur déterminent le résultat.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AutoBuy(0x0F7A, 0, 20);
    return null;
}
```

<a name="uo-autobuy-3-supprimer-les-règles-sélectionnées-sans-réinitialiser-les-autres-listes---classe-de-script"></a>
#### 3. Supprimer les règles sélectionnées sans réinitialiser les autres listes - classe de script

**Paramètres et déroulement de l’exécution :**

- L'assistant accepte graphic. Seules les règles par défaut avec AnyHue sont supprimées ; les règles individuelles hue=0 sont conservées. Cela n'annule pas une transaction déjà envoyée au serveur. Pour supprimer une couleur exacte, transmettez le même hue avec lequel la règle a été créée.

<a name="uo-autobuy-listes-shop--listes-dachat-et-de-vente"></a>
### Listes Shop / Listes d'achat et de vente

[Listes Shop / Listes d'achat et de vente](FR-Shop-Lists)

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        DisableReagentRule(0x0F7A);
        DisableReagentRule(0x0F84);
        return null;
    }

    void DisableReagentRule(dynamic itemType)
    {
        UO.AutoBuy(itemType, -1, 0);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-autobuy-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-autobuy-uoautobuyitemtype-itemcolor-quantity--uoautobuyanyanyany"></a>
#### `UO.AutoBuy(itemType, itemColor, quantity)` — `UO.AutoBuy(Any,Any,Any)`

**Paramètres:** `itemType` (Any), `itemColor` (Any), `quantity` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-9#helper-93e8a14e717f019c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoBuyRule`](FR-Runtime-Helpers-7#helper-726bf434367a64c1): `bridge.SetAutoBuyRule(Arg(0), Arg(1), Arg(2), 0, string.Empty)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "autobuy":

                    bridge.SetAutoBuyRule(Arg(0), Arg(1), Arg(2), 0, string.Empty); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-autobuyex"></a>
## UO.AutoBuyEx

[Українська](UO-Topic-shops-vendors#uo-autobuyex) · [Русский](RU-UO-Topic-shops-vendors#uo-autobuyex) · [English](EN-UO-Topic-shops-vendors#uo-autobuyex) · [Deutsch](DE-UO-Topic-shops-vendors#uo-autobuyex) · [Français](FR-UO-Topic-shops-vendors#uo-autobuyex) · [Italiano](IT-UO-Topic-shops-vendors#uo-autobuyex) · [Español](ES-UO-Topic-shops-vendors#uo-autobuyex) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-autobuyex) · [日本語](JA-UO-Topic-shops-vendors#uo-autobuyex) · [한국어](KO-UO-Topic-shops-vendors#uo-autobuyex)

<a name="uo-autobuyex-signatures-c"></a>
### Signatures C#

```csharp
void UO.AutoBuyEx(object? itemType, object? itemColor, object? quantity, object? price, object? name);
```

Crée, met à jour ou supprime une règle d'achat automatique dans la liste principale par défaut du profil Bad Newbie actuel. La commande configure le traitement futur de l'offre du vendeur NPC ; ne dit pas acheter/vendre, n'ouvre pas de magasin et ne confirme pas la transaction. Procédure complète : [listes des magasins](FR-Shop-Lists).

<a name="uo-autobuyex-paramètres"></a>
### Paramètres

- `itemType` - Produit graphique 0..65535 : par exemple 0x0F7A - Black Pearl, 0x0F51 - poignard. Ce n'est pas le serial du vendeur/objet ni le body du personnage. Un nombre négatif ou un nombre supérieur à 65535 est rejeté. Ici, 0xFFFF est un graphic spécifique, pas un masque de tous les biens.
- `itemColor` — Teinte du produit : nombre négatif ou 0xFFFF — n'importe lequel ; 0 - uniquement les articles non peints. Pour un hue précis, utilisez 0..65534. N'utilisez pas de couleurs en dehors de cette plage : une valeur positive est convertie en ushort. Requis.
- `quantity` — Le nombre d'UNITÉS de marchandises par offre de magasin reçue, pas le nombre de piles ni le solde souhaité dans le sac à dos. Le positif est limité à 65535. 0/negative supprime la règle de correspondance type+couleur de la valeur par défaut ; il ne s’agit pas de « la quantité totale ». Requis.
- `price` — Prix maximum d'UNE unité, pas de la totalité de la transaction. 0/négatif – pas de prix plafond. Les produits dont le prix dépasse la limite positive sont autorisés. Le prix n'est ni échangé ni modifié sur le serveur. Requis.
- `name` — Sous-chaîne du nom du PRODUIT, insensible à la casse ; les espaces de bord sont supprimés, ligne vide - pas de filtre. Il ne s'agit pas du nom du vendeur ni du nom de l'annonce. Par exemple, "Black Pearl" vérifie le texte de l'emplacement du magasin si le serveur a envoyé exactement ce nom. Requis.

<a name="uo-autobuyex-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur. Appel sur une ligne séparée, sans résultat var = et sans if. La fin de l'appel signifie la fin de la configuration et non une transaction réussie. S'il n'y a pas de profil ou graphic invalide, la règle n'est pas créée ; Il n’y a pas de résultat numérique de l’erreur. Vérifiez la transaction réelle par le contenu du sac à dos, l'or et la réponse du serveur.

<a name="uo-autobuyex-comportement"></a>
### Comportement

- Tous les arguments 5 sont requis. Il s'agit d'un paramètre de règle, pas d'une fonction d'attente.
- La clé de règle est graphic et le masque hue par défaut. L'appel répété remplace la quantité et les autres champs de cette règle ; il n’ajoute pas de limite supplémentaire à la précédente. Sans prix/nom, les restrictions précédentes sur ces champs sont supprimées.
- Règle nouvelle/mise à jour Enabled=true. Le commutateur général d'achat/vente est défini en fonction de la présence de règles et le profil est enregistré. La liste par défaut désactivée elle-même n'est pas automatiquement activée : le mode général et la liste doivent être activés dans les paramètres. Les autres listes nommées ne sont pas modifiées.
- Le traitement commence lorsqu'une liste de marchandises arrive. La limite est dépensée au total sur les lignes correspondant à une règle. Pour chaque position, la première règle activée correspondante est utilisée. La réouverture du magasin donne une nouvelle offre et une nouvelle limite tant que la règle est active.
- Fonctionne pleinement avec Bad Newbie ; dans Classic, cette automatisation est désactivée. Ne remplacez pas le nom NPC ou le nom de la liste enregistrée dans les paramètres. [AutoBuyEx](FR-UO-Topic-shops-vendors#uo-autobuyex) ajoute des filtres prix/nom lors de l'achat ; [ClearShopList](FR-UO-Topic-shops-vendors#uo-clearshoplist) réinitialise entièrement les deux automatisations.

<a name="uo-autobuyex-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-autobuyex-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.AutoBuyEx");
UO.AutoBuyEx(0x0F7A, -1, 1, 5, "");
```

<a name="uo-autobuyex-1-préparer-lachat-dune-unité-de-réactif---script-direct"></a>
#### 1. Préparer l'achat d'une unité de réactif - script direct

**Paramètres et déroulement de l’exécution :**

- Réactif 0x0F7A - graphic, pas ID NPC. Quantité - 1 ; couleur - n'importe laquelle. Prix ​​plafond 5 par unité. Le script lui-même ne dit rien et n'ouvre pas la boutique. La règle continue de s'appliquer aux phrases suivantes jusqu'à ce que vous la modifiiez/désactiviez.

```csharp
UO.AutoBuyEx(0x0F7A, -1, 1, 5, "");
```

<a name="uo-autobuyex-2-configurer-un-approvisionnement-en-réactifs-pour-une-offre-de-magasin---fonction-de-script"></a>
#### 2. Configurer un approvisionnement en réactifs pour une offre de magasin - fonction de script

**Paramètres et déroulement de l’exécution :**

- 20 - réponse maximale dans un magasin, et non « amener la quantité à 20 ». 5 — prix unitaire, « Black Pearl » — sous-chaîne du nom du produit. Si le serveur appelle le réactif différemment, changez le filtre ou passez "". Le manque de biens, d'argent et les règles du serveur déterminent le résultat.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AutoBuyEx(0x0F7A, 0, 20, 5, "Black Pearl");
    return null;
}
```

<a name="uo-autobuyex-3-supprimer-les-règles-sélectionnées-sans-réinitialiser-les-autres-listes---classe-de-script"></a>
#### 3. Supprimer les règles sélectionnées sans réinitialiser les autres listes - classe de script

**Paramètres et déroulement de l’exécution :**

- L'assistant accepte graphic. Seules les règles par défaut avec AnyHue sont supprimées ; les règles individuelles hue=0 sont conservées. Cela n'annule pas une transaction déjà envoyée au serveur. Pour supprimer une couleur exacte, transmettez le même hue avec lequel la règle a été créée.

<a name="uo-autobuyex-listes-shop--listes-dachat-et-de-vente"></a>
### Listes Shop / Listes d'achat et de vente

[Listes Shop / Listes d'achat et de vente](FR-Shop-Lists)

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        DisableReagentRule(0x0F7A);
        DisableReagentRule(0x0F84);
        return null;
    }

    void DisableReagentRule(dynamic itemType)
    {
        UO.AutoBuyEx(itemType, -1, 0, 0, "");
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-autobuyex-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-autobuyex-uoautobuyexitemtype-itemcolor-quantity-price-name--uoautobuyexanyanyanyanyany"></a>
#### `UO.AutoBuyEx(itemType, itemColor, quantity, price, name)` — `UO.AutoBuyEx(Any,Any,Any,Any,Any)`

**Paramètres:** `itemType` (Any), `itemColor` (Any), `quantity` (Any), `price` (Any), `name` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-6#helper-66e07c7a9ac06227).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoBuyRule`](FR-Runtime-Helpers-7#helper-726bf434367a64c1): `bridge.SetAutoBuyRule(Arg(0), Arg(1), Arg(2), Arg(3), Text(4))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](FR-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(4)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "autobuyex":

                    bridge.SetAutoBuyRule(Arg(0), Arg(1), Arg(2), Arg(3), Text(4)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-autosell"></a>
## UO.AutoSell

[Українська](UO-Topic-shops-vendors#uo-autosell) · [Русский](RU-UO-Topic-shops-vendors#uo-autosell) · [English](EN-UO-Topic-shops-vendors#uo-autosell) · [Deutsch](DE-UO-Topic-shops-vendors#uo-autosell) · [Français](FR-UO-Topic-shops-vendors#uo-autosell) · [Italiano](IT-UO-Topic-shops-vendors#uo-autosell) · [Español](ES-UO-Topic-shops-vendors#uo-autosell) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-autosell) · [日本語](JA-UO-Topic-shops-vendors#uo-autosell) · [한국어](KO-UO-Topic-shops-vendors#uo-autosell)

<a name="uo-autosell-signatures-c"></a>
### Signatures C#

```csharp
void UO.AutoSell(object? itemType, object? itemColor, object? quantity);
```

Crée, met à jour ou supprime une règle de vente automatique dans la liste principale par défaut du profil Bad Newbie actuel. La commande configure le traitement futur de l'offre du vendeur NPC ; ne dit pas acheter/vendre, n'ouvre pas de magasin et ne confirme pas la transaction. Procédure complète : [listes des magasins](FR-Shop-Lists).

<a name="uo-autosell-paramètres"></a>
### Paramètres

- `itemType` - Produit graphique 0..65535 : par exemple 0x0F7A - Black Pearl, 0x0F51 - poignard. Ce n'est pas le serial du vendeur/objet ni le body du personnage. Un nombre négatif ou un nombre supérieur à 65535 est rejeté. Ici, 0xFFFF est un graphic spécifique, pas un masque de tous les biens.
- `itemColor` — Teinte du produit : nombre négatif ou 0xFFFF — n'importe lequel ; 0 - uniquement les articles non peints. Pour un hue précis, utilisez 0..65534. N'utilisez pas de couleurs en dehors de cette plage : une valeur positive est convertie en ushort. Requis.
- `quantity` — Le nombre d'UNITÉS de marchandises par offre de magasin reçue, pas le nombre de piles ni le solde souhaité dans le sac à dos. Le positif est limité à 65535. 0/negative supprime la règle de correspondance type+couleur de la valeur par défaut ; il ne s’agit pas de « la quantité totale ». Requis.

<a name="uo-autosell-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur. Appel sur une ligne séparée, sans résultat var = et sans if. La fin de l'appel signifie la fin de la configuration et non une transaction réussie. S'il n'y a pas de profil ou graphic invalide, la règle n'est pas créée ; Il n’y a pas de résultat numérique de l’erreur. Vérifiez la transaction réelle par le contenu du sac à dos, l'or et la réponse du serveur.

<a name="uo-autosell-comportement"></a>
### Comportement

- Tous les arguments 3 sont requis. Il s'agit d'un paramètre de règle, pas d'une fonction d'attente.
- La clé de règle est graphic et le masque hue par défaut. L'appel répété remplace la quantité et les autres champs de cette règle ; il n’ajoute pas de limite supplémentaire à la précédente. Sans prix/nom, les restrictions précédentes sur ces champs sont supprimées.
- Règle nouvelle/mise à jour Enabled=true. Le commutateur général d'achat/vente est défini en fonction de la présence de règles et le profil est enregistré. La liste par défaut désactivée elle-même n'est pas automatiquement activée : le mode général et la liste doivent être activés dans les paramètres. Les autres listes nommées ne sont pas modifiées.
- Le traitement commence lorsqu'une liste de marchandises arrive. La limite est dépensée au total sur les lignes correspondant à une règle. Pour chaque position, la première règle activée correspondante est utilisée. La réouverture du magasin donne une nouvelle offre et une nouvelle limite tant que la règle est active.
- Fonctionne pleinement avec Bad Newbie ; dans Classic, cette automatisation est désactivée. Ne remplacez pas le nom NPC ou le nom de la liste enregistrée dans les paramètres. [AutoBuyEx](FR-UO-Topic-shops-vendors#uo-autobuyex) ajoute des filtres prix/nom lors de l'achat ; [ClearShopList](FR-UO-Topic-shops-vendors#uo-clearshoplist) réinitialise entièrement les deux automatisations.

<a name="uo-autosell-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-autosell-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.AutoSell");
UO.AutoSell(0x0F51, -1, 1);
```

<a name="uo-autosell-1-autoriser-la-vente-dun-poignard---script-direct"></a>
#### 1. Autoriser la vente d'un poignard - script direct

**Paramètres et déroulement de l’exécution :**

- 0x0F51 - graphic dague, n'importe quel hue, 1 - un par phrase. L'équipe ne sélectionne pas un serial spécifique et ne teste pas l'utilité/valeur de l'élément. Sélectionnez le type/couleur exact de votre article.

```csharp
UO.AutoSell(0x0F51, -1, 1);
```

<a name="uo-autosell-2-vendre-uniquement-une-robe-dune-certaine-couleur-est-fonction-du-scénario"></a>
#### 2. Vendre uniquement une robe d'une certaine couleur est fonction du scénario

**Paramètres et déroulement de l’exécution :**

- 0x1F03 est un exemple de robe graphic standard, 0x0044 est un exemple de hue. Remplacez les deux par votre produit. 5 — unités, pas prix ; les paramètres de prix minimum et de nom Sell/AutoSell ne sont pas acceptés. Le serveur doit inclure l'article dans l'offre de vente.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AutoSell(0x1F03, 0x0044, 5);
    return null;
}
```

<a name="uo-autosell-3-désactivez-deux-types-de-ventes-avant-daccéder-à-npc---classe-de-script"></a>
#### 3. Désactivez deux types de ventes avant d'accéder à NPC - classe de script

**Paramètres et déroulement de l’exécution :**

- Le nom de la procédure est arbitraire ; itemType et hue sont ses paramètres. Les autres règles, achats et listes nommées personnalisées sont conservées. Si une autre liste activée vend également ces articles, désactivez la règle correspondante via les paramètres.

<a name="uo-autosell-listes-shop--listes-dachat-et-de-vente"></a>
### Listes Shop / Listes d'achat et de vente

[Listes Shop / Listes d'achat et de vente](FR-Shop-Lists)

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        RemoveSaleRule(0x0F51, -1);
        RemoveSaleRule(0x1F03, 0x0044);
        return null;
    }

    void RemoveSaleRule(dynamic itemType, dynamic hue)
    {
        UO.AutoSell(itemType, hue, 0);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-autosell-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-autosell-uoautosellitemtype-itemcolor-quantity--uoautosellanyanyany"></a>
#### `UO.AutoSell(itemType, itemColor, quantity)` — `UO.AutoSell(Any,Any,Any)`

**Paramètres:** `itemType` (Any), `itemColor` (Any), `quantity` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-F#helper-fc46178a6c1a60e3).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoSellRule`](FR-Runtime-Helpers-D#helper-d55f5268ccb2cbd3): `bridge.SetAutoSellRule(Arg(0), Arg(1), Arg(2))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "autosell":

                    bridge.SetAutoSellRule(Arg(0), Arg(1), Arg(2)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-buy"></a>
## UO.Buy

[Українська](UO-Topic-shops-vendors#uo-buy) · [Русский](RU-UO-Topic-shops-vendors#uo-buy) · [English](EN-UO-Topic-shops-vendors#uo-buy) · [Deutsch](DE-UO-Topic-shops-vendors#uo-buy) · [Français](FR-UO-Topic-shops-vendors#uo-buy) · [Italiano](IT-UO-Topic-shops-vendors#uo-buy) · [Español](ES-UO-Topic-shops-vendors#uo-buy) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-buy) · [日本語](JA-UO-Topic-shops-vendors#uo-buy) · [한국어](KO-UO-Topic-shops-vendors#uo-buy)

<a name="uo-buy-signatures-c"></a>
### Signatures C#

```csharp
void UO.Buy(object? @type);
void UO.Buy(object? @type, object? color);
void UO.Buy(object? @type, object? color, object? quantity);
void UO.Buy(object? @type, object? color, object? quantity, object? maxPrice);
void UO.Buy(object? @type, object? color, object? quantity, object? maxPrice, object? name);
```

Crée, met à jour ou supprime une règle d'achat automatique dans la liste principale par défaut du profil Bad Newbie actuel. La commande configure le traitement futur de l'offre du vendeur NPC ; ne dit pas acheter/vendre, n'ouvre pas de magasin et ne confirme pas la transaction. Procédure complète : [listes des magasins](FR-Shop-Lists).

<a name="uo-buy-paramètres"></a>
### Paramètres

- `type` - Produit graphique 0..65535 : par exemple 0x0F7A - Black Pearl, 0x0F51 - poignard. Ce n'est pas le serial du vendeur/objet ni le body du personnage. Un nombre négatif ou un nombre supérieur à 65535 est rejeté. Ici, 0xFFFF est un graphic spécifique, pas un masque de tous les biens.
- `color` — Teinte du produit : nombre négatif ou 0xFFFF — n'importe lequel ; 0 - uniquement les articles non peints. Pour un hue précis, utilisez 0..65534. N'utilisez pas de couleurs en dehors de cette plage : une valeur positive est convertie en ushort. La valeur par défaut est 1.
- `quantity` — Le nombre d'UNITÉS de marchandises par offre de magasin reçue, pas le nombre de piles ni le solde souhaité dans le sac à dos. Le positif est limité à 65535. 0/negative supprime la règle de correspondance type+couleur de la valeur par défaut ; il ne s’agit pas de « la quantité totale ». La valeur par défaut est 1.
- `maxPrice` — Prix maximum d'UNE unité, pas de la totalité de la transaction. 0/négatif – pas de prix plafond. Les produits dont le prix dépasse la limite positive sont autorisés. Le prix n'est ni échangé ni modifié sur le serveur. La valeur par défaut est 0.
- `name` — Sous-chaîne du nom du PRODUIT, insensible à la casse ; les espaces de bord sont supprimés, ligne vide - pas de filtre. Il ne s'agit pas du nom du vendeur ni du nom de l'annonce. Par exemple, "Black Pearl" vérifie le texte de l'emplacement du magasin si le serveur a envoyé exactement ce nom. La valeur par défaut est une chaîne vide.

<a name="uo-buy-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur. Appel sur une ligne séparée, sans résultat var = et sans if. La fin de l'appel signifie la fin de la configuration et non une transaction réussie. S'il n'y a pas de profil ou graphic invalide, la règle n'est pas créée ; Il n’y a pas de résultat numérique de l’erreur. Vérifiez la transaction réelle par le contenu du sac à dos, l'or et la réponse du serveur.

<a name="uo-buy-comportement"></a>
### Comportement

- Buy accepte les arguments 1 à 5 ; manquant à droite color=-1, quantité=1, maxPrice=0, name="".
- La clé de règle est graphic et le masque hue par défaut. L'appel répété remplace la quantité et les autres champs de cette règle ; il n’ajoute pas de limite supplémentaire à la précédente. Sans prix/nom, les restrictions précédentes sur ces champs sont supprimées.
- Règle nouvelle/mise à jour Enabled=true. Le commutateur général d'achat/vente est défini en fonction de la présence de règles et le profil est enregistré. La liste par défaut désactivée elle-même n'est pas automatiquement activée : le mode général et la liste doivent être activés dans les paramètres. Les autres listes nommées ne sont pas modifiées.
- Le traitement commence lorsqu'une liste de marchandises arrive. La limite est dépensée au total sur les lignes correspondant à une règle. Pour chaque position, la première règle activée correspondante est utilisée. La réouverture du magasin donne une nouvelle offre et une nouvelle limite tant que la règle est active.
- Fonctionne pleinement avec Bad Newbie ; dans Classic, cette automatisation est désactivée. Ne remplacez pas le nom NPC ou le nom de la liste enregistrée dans les paramètres. [AutoBuyEx](FR-UO-Topic-shops-vendors#uo-autobuyex) ajoute des filtres prix/nom lors de l'achat ; [ClearShopList](FR-UO-Topic-shops-vendors#uo-clearshoplist) réinitialise entièrement les deux automatisations.

<a name="uo-buy-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-buy-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.Buy");
UO.Buy(0x0F7A);
```

<a name="uo-buy-1-préparer-lachat-dune-unité-de-réactif---script-direct"></a>
#### 1. Préparer l'achat d'une unité de réactif - script direct

**Paramètres et déroulement de l’exécution :**

- Réactif 0x0F7A - graphic, pas ID NPC. Quantité - 1 ; couleur - n'importe laquelle. Aucun prix plafond n’est spécifié dans ce formulaire. Le script lui-même ne dit rien et n'ouvre pas la boutique. La règle continue de s'appliquer aux phrases suivantes jusqu'à ce que vous la modifiiez/désactiviez.

```csharp
UO.Buy(0x0F7A);
```

<a name="uo-buy-2-configurer-un-approvisionnement-en-réactifs-pour-une-offre-de-magasin---fonction-de-script"></a>
#### 2. Configurer un approvisionnement en réactifs pour une offre de magasin - fonction de script

**Paramètres et déroulement de l’exécution :**

- 20 - réponse maximale dans un magasin, et non « amener la quantité à 20 ». 5 — prix unitaire, « Black Pearl » — sous-chaîne du nom du produit. Si le serveur appelle le réactif différemment, changez le filtre ou passez "". Le manque de biens, d'argent et les règles du serveur déterminent le résultat.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Buy(0x0F7A, 0, 20, 5, "Black Pearl");
    return null;
}
```

<a name="uo-buy-3-supprimer-les-règles-sélectionnées-sans-réinitialiser-les-autres-listes---classe-de-script"></a>
#### 3. Supprimer les règles sélectionnées sans réinitialiser les autres listes - classe de script

**Paramètres et déroulement de l’exécution :**

- L'assistant accepte graphic. Seules les règles par défaut avec AnyHue sont supprimées ; les règles individuelles hue=0 sont conservées. Cela n'annule pas une transaction déjà envoyée au serveur. Pour supprimer une couleur exacte, transmettez le même hue avec lequel la règle a été créée.

<a name="uo-buy-listes-shop--listes-dachat-et-de-vente"></a>
### Listes Shop / Listes d'achat et de vente

[Listes Shop / Listes d'achat et de vente](FR-Shop-Lists)

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        DisableReagentRule(0x0F7A);
        DisableReagentRule(0x0F84);
        return null;
    }

    void DisableReagentRule(dynamic itemType)
    {
        UO.Buy(itemType, -1, 0);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-buy-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-buy-uobuytype--uobuyany"></a>
#### `UO.Buy(type)` — `UO.Buy(Any)`

**Paramètres:** `type` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](FR-Runtime-Helpers-0#helper-0a3dd67c724297a1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoBuyRule`](FR-Runtime-Helpers-7#helper-726bf434367a64c1): `bridge.SetAutoBuyRule(Arg(0), arguments.Length > 1 ? Arg(1) : -1, arguments.Length > 2 ? Arg(2) : 1, arguments.Length > 3 ? Arg(3) : 0, arguments.Length > 4 ? Text(4) : string.Empty)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](FR-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](FR-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(4)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "buy":

                    bridge.SetAutoBuyRule(Arg(0), arguments.Length > 1 ? Arg(1) : -1, arguments.Length > 2 ? Arg(2) : 1, arguments.Length > 3 ? Arg(3) : 0, arguments.Length > 4 ? Text(4) : string.Empty);

                    break;
```

<a name="uo-buy-uobuytype-color--uobuyanyany"></a>
#### `UO.Buy(type, color)` — `UO.Buy(Any,Any)`

**Paramètres:** `type` (Any), `color` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](FR-Runtime-Helpers-0#helper-0a3dd67c724297a1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoBuyRule`](FR-Runtime-Helpers-7#helper-726bf434367a64c1): `bridge.SetAutoBuyRule(Arg(0), arguments.Length > 1 ? Arg(1) : -1, arguments.Length > 2 ? Arg(2) : 1, arguments.Length > 3 ? Arg(3) : 0, arguments.Length > 4 ? Text(4) : string.Empty)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](FR-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](FR-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(4)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "buy":

                    bridge.SetAutoBuyRule(Arg(0), arguments.Length > 1 ? Arg(1) : -1, arguments.Length > 2 ? Arg(2) : 1, arguments.Length > 3 ? Arg(3) : 0, arguments.Length > 4 ? Text(4) : string.Empty);

                    break;
```

<a name="uo-buy-uobuytype-color-quantity--uobuyanyanyany"></a>
#### `UO.Buy(type, color, quantity)` — `UO.Buy(Any,Any,Any)`

**Paramètres:** `type` (Any), `color` (Any), `quantity` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](FR-Runtime-Helpers-0#helper-0a3dd67c724297a1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoBuyRule`](FR-Runtime-Helpers-7#helper-726bf434367a64c1): `bridge.SetAutoBuyRule(Arg(0), arguments.Length > 1 ? Arg(1) : -1, arguments.Length > 2 ? Arg(2) : 1, arguments.Length > 3 ? Arg(3) : 0, arguments.Length > 4 ? Text(4) : string.Empty)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](FR-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](FR-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(4)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "buy":

                    bridge.SetAutoBuyRule(Arg(0), arguments.Length > 1 ? Arg(1) : -1, arguments.Length > 2 ? Arg(2) : 1, arguments.Length > 3 ? Arg(3) : 0, arguments.Length > 4 ? Text(4) : string.Empty);

                    break;
```

<a name="uo-buy-uobuytype-color-quantity-maxprice--uobuyanyanyanyany"></a>
#### `UO.Buy(type, color, quantity, maxPrice)` — `UO.Buy(Any,Any,Any,Any)`

**Paramètres:** `type` (Any), `color` (Any), `quantity` (Any), `maxPrice` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](FR-Runtime-Helpers-0#helper-0a3dd67c724297a1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoBuyRule`](FR-Runtime-Helpers-7#helper-726bf434367a64c1): `bridge.SetAutoBuyRule(Arg(0), arguments.Length > 1 ? Arg(1) : -1, arguments.Length > 2 ? Arg(2) : 1, arguments.Length > 3 ? Arg(3) : 0, arguments.Length > 4 ? Text(4) : string.Empty)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](FR-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](FR-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(4)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "buy":

                    bridge.SetAutoBuyRule(Arg(0), arguments.Length > 1 ? Arg(1) : -1, arguments.Length > 2 ? Arg(2) : 1, arguments.Length > 3 ? Arg(3) : 0, arguments.Length > 4 ? Text(4) : string.Empty);

                    break;
```

<a name="uo-buy-uobuytype-color-quantity-maxprice-name--uobuyanyanyanyanyany"></a>
#### `UO.Buy(type, color, quantity, maxPrice, name)` — `UO.Buy(Any,Any,Any,Any,Any)`

**Paramètres:** `type` (Any), `color` (Any), `quantity` (Any), `maxPrice` (Any), `name` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](FR-Runtime-Helpers-0#helper-0a3dd67c724297a1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoBuyRule`](FR-Runtime-Helpers-7#helper-726bf434367a64c1): `bridge.SetAutoBuyRule(Arg(0), arguments.Length > 1 ? Arg(1) : -1, arguments.Length > 2 ? Arg(2) : 1, arguments.Length > 3 ? Arg(3) : 0, arguments.Length > 4 ? Text(4) : string.Empty)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](FR-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](FR-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(4)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "buy":

                    bridge.SetAutoBuyRule(Arg(0), arguments.Length > 1 ? Arg(1) : -1, arguments.Length > 2 ? Arg(2) : 1, arguments.Length > 3 ? Arg(3) : 0, arguments.Length > 4 ? Text(4) : string.Empty);

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-clearshoplist"></a>
## UO.ClearShopList

[Українська](UO-Topic-shops-vendors#uo-clearshoplist) · [Русский](RU-UO-Topic-shops-vendors#uo-clearshoplist) · [English](EN-UO-Topic-shops-vendors#uo-clearshoplist) · [Deutsch](DE-UO-Topic-shops-vendors#uo-clearshoplist) · [Français](FR-UO-Topic-shops-vendors#uo-clearshoplist) · [Italiano](IT-UO-Topic-shops-vendors#uo-clearshoplist) · [Español](ES-UO-Topic-shops-vendors#uo-clearshoplist) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-clearshoplist) · [日本語](JA-UO-Topic-shops-vendors#uo-clearshoplist) · [한국어](KO-UO-Topic-shops-vendors#uo-clearshoplist)

<a name="uo-clearshoplist-signatures-c"></a>
### Signatures C#

```csharp
void UO.ClearShopList();
```

Supprime les règles d'achat et de vente automatiques du profil actif.

<a name="uo-clearshoplist-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-clearshoplist-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur de retour.

<a name="uo-clearshoplist-comportement"></a>
### Comportement

- Efface BackNewbieAutoBuyRules et BackNewbieAutoSellRules, désactive les AutoBuy/AutoSell partagés, met à jour OptionsGump et enregistre le profil. La liste du butin ne change pas ; l'absence de profil donne une action vide.

<a name="uo-clearshoplist-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-clearshoplist-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.ClearShopList");
UO.ClearShopList();
```

<a name="uo-clearshoplist-1-état-clair---script-direct"></a>
#### 1. État clair - script direct

**Paramètres et déroulement de l’exécution :**

- Supprime les règles d'achat et de vente automatiques du profil actif.

```csharp
UO.ClearShopList();
```

<a name="uo-clearshoplist-2-effacer-après-linstallation---fonction-de-script"></a>
#### 2. Effacer après l'installation - fonction de script

**Paramètres et déroulement de l’exécution :**

- Supprimez la règle d'achat de bandages ainsi que le reste des règles commerciales.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AutoBuy(0x0E21, -1, 10);
    UO.ClearShopList();
    return null;
}
```

<a name="uo-clearshoplist-3-re-purge---classe-de-script"></a>
#### 3. Re-Purge - Classe de script

**Paramètres et déroulement de l’exécution :**

- Effacer un ensemble vide est acceptable et ne crée pas de nouveau paramètre.

<a name="uo-clearshoplist-listes-shop--listes-dachat-et-de-vente"></a>
### Listes Shop / Listes d'achat et de vente

[Listes Shop / Listes d'achat et de vente](FR-Shop-Lists)

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.ClearShopList();
        UO.ClearShopList();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-clearshoplist-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-clearshoplist-uoclearshoplist--uoclearshoplist"></a>
#### `UO.ClearShopList()` — `UO.ClearShopList()`

**Paramètres:** Aucun paramètre.

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-8#helper-87168b9cbcf46ef5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearAutoShopRules`](FR-Runtime-Helpers-C#helper-c1920a4db418e1d5): `bridge.ClearAutoShopRules()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "clearshoplist":

                    bridge.ClearAutoShopRules(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getautobuydelay"></a>
## UO.GetAutoBuyDelay

[Українська](UO-Topic-shops-vendors#uo-getautobuydelay) · [Русский](RU-UO-Topic-shops-vendors#uo-getautobuydelay) · [English](EN-UO-Topic-shops-vendors#uo-getautobuydelay) · [Deutsch](DE-UO-Topic-shops-vendors#uo-getautobuydelay) · [Français](FR-UO-Topic-shops-vendors#uo-getautobuydelay) · [Italiano](IT-UO-Topic-shops-vendors#uo-getautobuydelay) · [Español](ES-UO-Topic-shops-vendors#uo-getautobuydelay) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-getautobuydelay) · [日本語](JA-UO-Topic-shops-vendors#uo-getautobuydelay) · [한국어](KO-UO-Topic-shops-vendors#uo-getautobuydelay)

<a name="uo-getautobuydelay-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.GetAutoBuyDelay();
```

Lit le délai d'achat automatique actuel à partir du profil client.

<a name="uo-getautobuydelay-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-getautobuydelay-valeur-de-retour"></a>
### Valeur de retour

int — délai actuel en millisecondes. Les valeurs écrites par le setter sont limitées à 0…65535. 0 signifie aucun délai supplémentaire ; ce n'est pas une erreur. S'il n'y a pas de profil chargé, 3 est renvoyé. La lecture ne renvoie pas la quantité d'article ni ne confirme la transaction.

<a name="uo-getautobuydelay-comportement"></a>
### Comportement

- Le paramétrage est général pour le profil actuel : les modifications dans un autre script ou UI sont visibles la prochaine fois que vous le lirez. Zéro est un paramètre valide, ce n'est pas un signe de données manquantes et ce n'est pas une raison pour renvoyer l'ancien cache de script.
- La valeur par défaut est 3 ms. Après l'envoi d'une opération automatique, le gestionnaire fixe l'heure de la prochaine opération autorisée. Les listes de fournisseurs arrivées plus tôt ne sont pas traitées par ce passe ; getter ne déclenche pas d'attente et n'envoie pas lui-même d'achat/vente.
- Il ne s'agit pas d'un délai de MassMove, Drag/Drop ou d'un trading manuel. La nouvelle valeur est appliquée lors de la planification du prochain délai ; le moment déjà attribué n'est pas recalculé.

<a name="uo-getautobuydelay-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getautobuydelay-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.GetAutoBuyDelay();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getautobuydelay-1-afficher-le-délai-actuel---script-direct"></a>
#### 1. Afficher le délai actuel - script direct

**Paramètres et déroulement de l’exécution :**

- Il n'y a pas d'arguments. délai — temps en millisecondes.
- La valeur reflète le profil au moment de l'appel. Le var enregistré ne sera pas mis à jour ultérieurement.

```csharp
var delay = UO.GetAutoBuyDelay();
UO.Print("Delay ms: " + Convert.ToString(delay));
```

<a name="uo-getautobuydelay-2-modifier-le-paramètre-et-lire-la-valeur-limitée---fonction-de-script"></a>
#### 2. Modifier le paramètre et lire la valeur limitée - fonction de script

**Paramètres et déroulement de l’exécution :**

- le passeur obtient 70000 ms ; le maximum autorisé est 65535. L'exemple modifie le paramètre de profil.
- actual doit contenir 65535 lorsque le profil est chargé. Getter renvoie la valeur contrainte réelle plutôt que l'argument d'origine 70000.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetAutoBuyDelay(70000);
    var actual = UO.GetAutoBuyDelay();
    UO.Print(Convert.ToString(actual));
    return null;
}
```

<a name="uo-getautobuydelay-3-distinguer-les-délais-nuls-et-non-nuls---classe-de-scénario"></a>
#### 3. Distinguer les délais nuls et non nuls - classe de scénario

**Paramètres et déroulement de l’exécution :**

- Zéro est coché explicitement. Cet exemple ne modifie pas le profil.
- Une latence nulle ne signifie pas que l’opération est terminée. Pour le résultat de la transaction, vérifiez les objets du jeu.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var current = UO.GetAutoBuyDelay();
        if (Truth(current == 0))
        {
            UO.Print("No additional delay");
        }
        else
        {
            UO.Print("Delay: " + Convert.ToString(current) + " ms");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getautobuydelay-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-getautobuydelay-uogetautobuydelay--uogetautobuydelay"></a>
#### `UO.GetAutoBuyDelay()` — `UO.GetAutoBuyDelay()`

**Paramètres:** Aucun paramètre.

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-E#helper-e39f6889d8a752f2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetAutoBuyDelay`](FR-Runtime-Helpers-2#helper-2218d689dd4a99fb): `bridge.GetAutoBuyDelay()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "getautobuydelay":

                    return new InjectionValue(bridge.GetAutoBuyDelay());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getautoselldelay"></a>
## UO.GetAutoSellDelay

[Українська](UO-Topic-shops-vendors#uo-getautoselldelay) · [Русский](RU-UO-Topic-shops-vendors#uo-getautoselldelay) · [English](EN-UO-Topic-shops-vendors#uo-getautoselldelay) · [Deutsch](DE-UO-Topic-shops-vendors#uo-getautoselldelay) · [Français](FR-UO-Topic-shops-vendors#uo-getautoselldelay) · [Italiano](IT-UO-Topic-shops-vendors#uo-getautoselldelay) · [Español](ES-UO-Topic-shops-vendors#uo-getautoselldelay) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-getautoselldelay) · [日本語](JA-UO-Topic-shops-vendors#uo-getautoselldelay) · [한국어](KO-UO-Topic-shops-vendors#uo-getautoselldelay)

<a name="uo-getautoselldelay-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.GetAutoSellDelay();
```

Lit le délai de vente automatique actuel à partir du profil client.

<a name="uo-getautoselldelay-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-getautoselldelay-valeur-de-retour"></a>
### Valeur de retour

int — délai actuel en millisecondes. Les valeurs écrites par le setter sont limitées à 0…65535. 0 signifie aucun délai supplémentaire ; ce n'est pas une erreur. S'il n'y a pas de profil chargé, 3 est renvoyé. La lecture ne renvoie pas la quantité d'article ni ne confirme la transaction.

<a name="uo-getautoselldelay-comportement"></a>
### Comportement

- Le paramétrage est général pour le profil actuel : les modifications dans un autre script ou UI sont visibles la prochaine fois que vous le lirez. Zéro est un paramètre valide, ce n'est pas un signe de données manquantes et ce n'est pas une raison pour renvoyer l'ancien cache de script.
- La valeur par défaut est 3 ms. Après l'envoi d'une opération automatique, le gestionnaire fixe l'heure de la prochaine opération autorisée. Les listes de fournisseurs arrivées plus tôt ne sont pas traitées par ce passe ; getter ne déclenche pas d'attente et n'envoie pas lui-même d'achat/vente.
- Il ne s'agit pas d'un délai de MassMove, Drag/Drop ou d'un trading manuel. La nouvelle valeur est appliquée lors de la planification du prochain délai ; le moment déjà attribué n'est pas recalculé.

<a name="uo-getautoselldelay-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getautoselldelay-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.GetAutoSellDelay();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getautoselldelay-1-afficher-le-délai-actuel---script-direct"></a>
#### 1. Afficher le délai actuel - script direct

**Paramètres et déroulement de l’exécution :**

- Il n'y a pas d'arguments. délai — temps en millisecondes.
- La valeur reflète le profil au moment de l'appel. Le var enregistré ne sera pas mis à jour ultérieurement.

```csharp
var delay = UO.GetAutoSellDelay();
UO.Print("Delay ms: " + Convert.ToString(delay));
```

<a name="uo-getautoselldelay-2-modifier-le-paramètre-et-lire-la-valeur-limitée---fonction-de-script"></a>
#### 2. Modifier le paramètre et lire la valeur limitée - fonction de script

**Paramètres et déroulement de l’exécution :**

- le passeur obtient 70000 ms ; le maximum autorisé est 65535. L'exemple modifie le paramètre de profil.
- actual doit contenir 65535 lorsque le profil est chargé. Getter renvoie la valeur contrainte réelle plutôt que l'argument d'origine 70000.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetAutoSellDelay(70000);
    var actual = UO.GetAutoSellDelay();
    UO.Print(Convert.ToString(actual));
    return null;
}
```

<a name="uo-getautoselldelay-3-distinguer-les-délais-nuls-et-non-nuls---classe-de-scénario"></a>
#### 3. Distinguer les délais nuls et non nuls - classe de scénario

**Paramètres et déroulement de l’exécution :**

- Zéro est coché explicitement. Cet exemple ne modifie pas le profil.
- Une latence nulle ne signifie pas que l’opération est terminée. Pour le résultat de la transaction, vérifiez les objets du jeu.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var current = UO.GetAutoSellDelay();
        if (Truth(current == 0))
        {
            UO.Print("No additional delay");
        }
        else
        {
            UO.Print("Delay: " + Convert.ToString(current) + " ms");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getautoselldelay-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-getautoselldelay-uogetautoselldelay--uogetautoselldelay"></a>
#### `UO.GetAutoSellDelay()` — `UO.GetAutoSellDelay()`

**Paramètres:** Aucun paramètre.

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-2#helper-2098720bb3eed1b3).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetAutoSellDelay`](FR-Runtime-Helpers-3#helper-317a2f2f2d849370): `bridge.GetAutoSellDelay()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "getautoselldelay":

                    return new InjectionValue(bridge.GetAutoSellDelay());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getprice"></a>
## UO.GetPrice

[Українська](UO-Topic-shops-vendors#uo-getprice) · [Русский](RU-UO-Topic-shops-vendors#uo-getprice) · [English](EN-UO-Topic-shops-vendors#uo-getprice) · [Deutsch](DE-UO-Topic-shops-vendors#uo-getprice) · [Français](FR-UO-Topic-shops-vendors#uo-getprice) · [Italiano](IT-UO-Topic-shops-vendors#uo-getprice) · [Español](ES-UO-Topic-shops-vendors#uo-getprice) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-getprice) · [日本語](JA-UO-Topic-shops-vendors#uo-getprice) · [한국어](KO-UO-Topic-shops-vendors#uo-getprice)

<a name="uo-getprice-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.GetPrice(object? objID);
```

Lit le Item.Price connu du client pour l'article serial.

<a name="uo-getprice-paramètres"></a>
### Paramètres

- `objID` — Numéro de série de l'objet ou nom pris en charge de l'objet self/backpack/lasttarget/saved ; les chaînes numériques et les chaînes 0x sont résolues par l'exécution.

<a name="uo-getprice-valeur-de-retour"></a>
### Valeur de retour

int — conversion non vérifiée de uint Item.Price en int. Un élément manquant donne 0 ; les prix supérieurs à 2147483647 sont affichés comme négatifs int.

<a name="uo-getprice-comportement"></a>
### Comportement

- L'équipe ne demande pas de proposition de fournisseur. La valeur dépend des données précédemment reçues par le client. Zéro peut indiquer un prix inconnu/zéro ou l'absence d'un article ; pour vérifier un objet, utilisez Exists.

<a name="uo-getprice-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getprice-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.GetPrice(UO.LastTarget());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getprice-1-prix-de-larticle-sélectionné---script-direct"></a>
#### 1. Prix ​​de l'article sélectionné - script direct

**Paramètres et déroulement de l’exécution :**

- Le résultat est un Item.Price mis en cache.

```csharp
var item = UO.LastTarget();
if (Truth(UO.Exists(item)))
{
    var price = UO.GetPrice(item);
    UO.Print(Convert.ToString(price));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getprice-2-zéro-serial--fonction-de-script"></a>
#### 2. Zéro serial – fonction de script

**Paramètres et déroulement de l’exécution :**

- Un élément manquant donne 0.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var price = UO.GetPrice(0);
    UO.Print(Convert.ToString(price));
    return null;
}
```

<a name="uo-getprice-3-aperçu-des-prix--classe-de-script"></a>
#### 3. Aperçu des prix – Classe de script

**Paramètres et déroulement de l’exécution :**

- Seul un nouvel appel relit le modèle ; la pause elle-même ne demande pas de prix.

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
        var item = UO.LastTarget();
        var before = UO.GetPrice(item);
        await Delay(500);
        var after = UO.GetPrice(item);
        UO.Print(Convert.ToString(before) + " " + Convert.ToString(after));
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getprice-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-getprice-uogetpriceobjid--uogetpriceany"></a>
#### `UO.GetPrice(objID)` — `UO.GetPrice(Any)`

**Paramètres:** `objID` (Any)

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-E#helper-e2ce8e4784b7520d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetPrice`](FR-Runtime-Helpers-E#helper-e858867fe568fe87): `bridge.GetPrice(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "getprice":

                    return new InjectionValue(bridge.GetPrice(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getshoplist"></a>
## UO.GetShopList

[Українська](UO-Topic-shops-vendors#uo-getshoplist) · [Русский](RU-UO-Topic-shops-vendors#uo-getshoplist) · [English](EN-UO-Topic-shops-vendors#uo-getshoplist) · [Deutsch](DE-UO-Topic-shops-vendors#uo-getshoplist) · [Français](FR-UO-Topic-shops-vendors#uo-getshoplist) · [Italiano](IT-UO-Topic-shops-vendors#uo-getshoplist) · [Español](ES-UO-Topic-shops-vendors#uo-getshoplist) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-getshoplist) · [日本語](JA-UO-Topic-shops-vendors#uo-getshoplist) · [한국어](KO-UO-Topic-shops-vendors#uo-getshoplist)

<a name="uo-getshoplist-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.GetShopList();
```

Lit les produits de la dernière offre active du vendeur NPC. Vous permet de vérifier le type, la quantité et le prix avant d'acheter ou de vendre.

<a name="uo-getshoplist-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-getshoplist-valeur-de-retour"></a>
### Valeur de retour

Tableau de string — tableau de chaînes, indices de 0. Chaque ligne : serial|graphic|hue|montant|prix|nom. Série - ID position spécifique, graphic - type, hue - couleur ; les trois premiers champs sont écrits au format 0x. Montant — unités disponibles moins la traite dans la fenêtre, prix — prix d'une unité, nom — nom. Ce n'est pas une liste serial ni une liste bool. S'il n'y a pas d'offre, le tableau est vide. Le nom peut contenir | : les cinq premiers délimiteurs définissent les champs, le reste est le nom.

<a name="uo-getshoplist-comportement"></a>
### Comportement

- Tout d'abord, comme une action de jeu normale, ouvrez un achat ou une vente à partir du NPC souhaité et attendez que le serveur propose. Ces équipes elles-mêmes ne recherchent pas de vendeur, n'ouvrent pas de commerce, ne fixent pas de prix pour un vendeur personnel et ne transfèrent pas d'objets entre les coffres. ID du vendeur n'est pas passé en paramètre : en cas de plusieurs offres, la dernière est utilisée.
- Dans le manager, l'offre est stockée dans la session de jeu. La fermeture du client graphique enregistre la proposition et le brouillon, son ouverture restaure la fenêtre. Fermer le magasin lui-même, répondre, fermer le serveur ou déconnecter la connexion supprime l'offre. Autobuy/autosell Bad Newbie peut le traiter avant le script.
- La lecture n'envoie pas de requêtes au serveur. Il s'agit d'un instantané de l'approvisionnement déjà reçu, et non d'une garantie du stock actuel de NPC. Le champ de quantité reflète les unités, pas le nombre de lignes/piles. ArrayLength(lignes) compte les positions. Les prix ici se lisent GetShopList ; SendShopReply n'accepte pas le prix.
- La liste explicite remplace le brouillon et n'y est pas ajoutée. Répéter un serial additionne la quantité ; le total est limité par la quantité totale de l'article dans l'offre. Inconnu serial, quantité incorrecte ou non positive rejette l'intégralité de la réponse avant de la soumettre, enregistrant l'offre. S'il n'y a pas de phrase, SendShopReply signale une erreur. La ligne "0" n'est pas une commande d'annulation ; utiliser "".

<a name="uo-getshoplist-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getshoplist-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.GetShopList();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getshoplist-1-analyser-la-première-position---script-direct"></a>
#### 1. Analyser la première position - script direct

**Paramètres et déroulement de l’exécution :**

- GetWord utilise l'index de 0 : 0 - serial, 1 - graphic, 2 - hue, 3 - quantité, 4 - prix. Avant les lignes[0], la longueur du tableau est vérifiée.

```csharp
var rows = UO.GetShopList();
if (Truth(ArrayLength(rows) == 0))
{
    return null;
}
var serial = ReadField(rows[0], 0, "|");
var itemType = ReadField(rows[0], 1, "|");
var amount = Convert.ToInt32(ReadField(rows[0], 3, "|"));
var price = Convert.ToDouble(ReadField(rows[0], 4, "|"));
UO.Print(serial + " / " + itemType + " / " + Convert.ToString(amount) + " / " + Convert.ToString(price));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;

string ReadField(object? row, int index, string separator) { string[] fields = (Convert.ToString(row) ?? "").Split(new[] { separator }, StringSplitOptions.None); return index >= 0 && index < fields.Length ? fields[index] : ""; }
```

<a name="uo-getshoplist-2-achetez-jusquà-dix-bandages-à-un-prix-limité---fonction-script"></a>
#### 2. Achetez jusqu'à dix bandages à un prix limité - fonction script

**Paramètres et déroulement de l’exécution :**

- Pour l'offre d'ACHAT pré-ouverte uniquement. 0x0E21 — bandages, 5 — prix unitaire maximum, 10 — quantité requise. La première position appropriée est prise ; exact serial est lu à partir de la phrase. Le code ne démarre pas l'achat lui-même.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var rows = UO.GetShopList();
    for (int i = (int)(0); i <= ArrayLength(rows) - 1; i += (int)(1))
    {
        var row = rows[i];
        if (Truth(ReadField(row, 1, "|") == "0x0E21"))
        {
            var price = Convert.ToDouble(ReadField(row, 4, "|"));
            var amount = Convert.ToInt32(ReadField(row, 3, "|"));
            if (Truth(price > 0) && Truth(price <= 5) && Truth(amount > 0))
            {
                if (Truth(amount > 10))
                {
                    amount = 10;
                }

                UO.SendShopReply(ReadField(row, 0, "|") + ":" + Convert.ToString(amount));
                return null;
            }
        }
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
string ReadField(object? row, int index, string separator)
{
    string[] fields = (Convert.ToString(row) ?? "").Split(new[] { separator }, StringSplitOptions.None);
    return index >= 0 && index < fields.Length ? fields[index] : "";
}
```

<a name="uo-getshoplist-3-calculer-le-stock-disponible-du-type-sélectionné---classe-de-scénario"></a>
#### 3. Calculer le stock disponible du type sélectionné - classe de scénario

**Paramètres et déroulement de l’exécution :**

- La fonction auxiliaire est donnée dans son intégralité : elle additionne le champ montant de toutes les positions du type spécifié. Si la clause est vide, renvoie 0 ; il s'agit du nombre d'unités disponibles, et non du nombre d'animaux ou d'objets sur le personnage.

<a name="uo-getshoplist-listes-shop--listes-dachat-et-de-vente"></a>
### Listes Shop / Listes d'achat et de vente

[Listes Shop / Listes d'achat et de vente](FR-Shop-Lists)

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var available = CountOfferedType("0x0E21");
        if (Truth(available < 10))
        {
            UO.Print("Bandage stock below 10: " + Convert.ToString(available));
        }

        return null;
    }

    dynamic CountOfferedType(dynamic itemType)
    {
        var total = 0;
        var rows = UO.GetShopList();
        for (int i = (int)(0); i <= ArrayLength(rows) - 1; i += (int)(1))
        {
            if (Truth(ReadField(rows[i], 1, "|") == itemType))
            {
                total = total + Convert.ToInt32(ReadField(rows[i], 3, "|"));
            }
        }

        return total;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    string ReadField(object? row, int index, string separator)
    {
        string[] fields = (Convert.ToString(row) ?? "").Split(new[] { separator }, StringSplitOptions.None);
        return index >= 0 && index < fields.Length ? fields[index] : "";
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getshoplist-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-getshoplist-uogetshoplist--uogetshoplist"></a>
#### `UO.GetShopList()` — `UO.GetShopList()`

**Paramètres:** Aucun paramètre.

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.GetShopList`](FR-Runtime-Helpers-3#helper-379443e621178acc).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetShopList`](FR-Runtime-Helpers-B#helper-b861abcc841afd40): `bridge.GetShopList()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetShopList()

            => new InjectionValue((bridge.GetShopList() ?? Array.Empty<string>()).Select(item => new InjectionValue(item)).ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-masspricemove"></a>
## UO.MassPriceMove

[Українська](UO-Topic-shops-vendors#uo-masspricemove) · [Русский](RU-UO-Topic-shops-vendors#uo-masspricemove) · [English](EN-UO-Topic-shops-vendors#uo-masspricemove) · [Deutsch](DE-UO-Topic-shops-vendors#uo-masspricemove) · [Français](FR-UO-Topic-shops-vendors#uo-masspricemove) · [Italiano](IT-UO-Topic-shops-vendors#uo-masspricemove) · [Español](ES-UO-Topic-shops-vendors#uo-masspricemove) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-masspricemove) · [日本語](JA-UO-Topic-shops-vendors#uo-masspricemove) · [한국어](KO-UO-Topic-shops-vendors#uo-masspricemove)

<a name="uo-masspricemove-signatures-c"></a>
### Signatures C#

```csharp
void UO.MassPriceMove();
void UO.MassPriceMove(object? delay, object? quantity, object? @type, object? price);
void UO.MassPriceMove(object? delay, object? quantity, object? @type, object? price, object? destination);
void UO.MassPriceMove(object? delay, object? quantity, object? @type, object? price, object? destination, object? x, object? y, object? z);
```

Permet le transfert de masse d'articles d'un TYPE avec tarification automatique dans l'inventaire de votre fournisseur. La source est déterminée par le premier transfert manuel. Chaque pile est entièrement transférée et est considérée comme un élément ; après sa demande de prix, le client répond et continue ensuite la file d'attente.

<a name="uo-masspricemove-paramètres"></a>
### Paramètres

- `delay` — Le premier paramètre est le délai entre les demandes de transfert en millisecondes, un entier compris entre 0 et 2147483647. 350 signifie 0,35 secondes. Avec 0, pas plus d'un prochain report n'est envoyé par image de jeu. Aucun délai n'est ajouté à GrabDelay. Une valeur négative désactive le mode et efface la file d'attente ; pour l'extinction, une notation claire UO.MassPriceMove() est préférable.
- `quantity` - Le deuxième paramètre est la limite TOTALE des éléments individuels (éléments), y compris le premier transfert manuel. Une pile/pile est considérée comme un article, quelle que soit la quantité à l'intérieur. 50 signifie jusqu'à 50 piles entières ou 50 éléments uniques. La pile n'est PAS divisée à cette limite. 0 - tous les éléments appropriés. Les valeurs négatives ne sont pas autorisées.
- `type` - Le troisième paramètre est le code du type d'élément (Graphique/Type), l'entier 0..65535, par exemple 0x0EED ou la chaîne "0x0EED" pour l'or. Ce n'est PAS serial/ID et PAS le nom AddObject. 0 détermine le type par le premier transfert manuel. Avec un type explicite, faire glisser un autre type n'active pas la file d'attente ; Le mode continue d'attendre un élément approprié.
- `price` — Le quatrième paramètre requis est le prix total 0..2147483647 pour chaque article/pile complet affiché. 0 signifie gratuit, pas d'arrêt. Le prix négatif est rejeté.
- `destination` - Le cinquième paramètre facultatif est serial ou le nom enregistré du conteneur dans l'inventaire de votre fournisseur. En cas d'absence, il est prélevé lors de la remise à zéro manuelle. Un sac à dos ordinaire, un coffre au sol et destination=0 sont ici déviés : il est impossible de fixer un prix sur le terrain.
- `x` - Sixième paramètre - X à l'intérieur du conteneur du fournisseur : -1 ou 65535 pour le placement automatique, sinon 0..65535. Indiqué uniquement avec Y et Z.
- `y` - Septième paramètre - Y à l'intérieur du conteneur du fournisseur : -1/65535 pour le placement automatique, sinon 0..65535. Uniquement indiqué avec X et Z.
- `z` — Le huitième paramètre est la hauteur -128..127, à l'intérieur du conteneur généralement 0. Sans X/Y/Z explicite, avec une destination donnée, -1,-1,0 sont utilisés ; Lors de l'attribution manuelle, l'emplacement de réinitialisation est pris.

<a name="uo-masspricemove-valeur-de-retour"></a>
### Valeur de retour

void : aucune valeur. L'activation de MassPriceMove active l'attente manuelle de l'échantillon. Les messages de transfert et de prix indiquent les demandes soumises et ne constituent pas une garantie d'acceptation du serveur.

<a name="uo-masspricemove-comportement"></a>
### Comportement

- Formulaires avec les arguments 0, 4, 5 ou 8. Commande exacte : délai, quantité, type, prix, destination, x, y, z. Les triples de coordonnées partielles ne sont pas pris en charge.
- Tout d’abord, appelez la commande, puis récupérez et faites glisser l’intégralité de l’élément approprié. Tapez 0 s'en souvient TYPE ; un type explicite ignore les retours à la ligne manuels des autres types. La source est toujours tirée du premier élément approprié.
- La quantité comprend le premier article manuel. 50 signifie 50 piles complètes de 100, et non 50 unités de la pile. 0 - tous les objets droits appropriés. La couleur n'est pas filtrée et les conteneurs imbriqués ne sont pas développés.
- Les règles de reconnaissance des demandes de prix AllPrice s'appliquent, notamment ASCII/Unicode et 10-seconde d'attente. Délai de pause - intervalle minimum : un serveur lent l'augmente pour ne pas confondre les prix.
- Le mode général AllPrice n'a pas besoin d'être activé. Le prix de cette opération est prioritaire sur AllPrice. Il n'est pas recommandé de modifier le prix AllPrice ou de transférer manuellement des articles supplémentaires pendant la file d'attente : une réponse inconnue ou une panne de serveur interrompt la file d'attente.
- MassPriceMove() désactive la file d'attente de transfert actuelle et annule la réponse de prix en attente ; le AllPrice général, s'il a été activé séparément, est conservé. TerminateAll() désactive les deux modes. Il s'agit d'une file d'attente commune avec MassMove : la nouvelle activation remplace l'ancienne.
- Si la demande de prix n'est pas reconnue, la commande quitte la boîte de dialogue pour la saisie manuelle et arrête les transferts ultérieurs. Les pannes de serveur, les décès, les changements de carte et les éléments/conteneurs indisponibles cessent également de fonctionner.
- Appeler correctement et à plusieurs reprises la même commande, alors que le mode attend toujours le premier glissement de la souris, désactive l'attente : Désactiver MassMove/MassPriceMove apparaît directement dans la fenêtre de jeu. L'appel suivant réactive le mode. Après le premier transfert, utilisez le formulaire sans argument pour arrêter la file d'attente restante. Les demandes déjà envoyées ne sont pas annulées.

<a name="uo-masspricemove-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-masspricemove-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.MassPriceMove");
UO.MassPriceMove();
```

<a name="uo-masspricemove-1-déplacez-les-piles-50-avec-le-prix-en-déterminant-le-type-avec-la-souris---script-direct"></a>
#### 1. Déplacez les piles 50 avec le prix, en déterminant le type avec la souris - script direct

**Paramètres et déroulement de l’exécution :**

- délai=350 ms ; quantité=50 d'articles individuels, y compris le premier manuel ; type=0 se souvient de l'échantillon TYPE ; price=125 pour chaque article entier.
- il manque la destination et les coordonnées : faites glisser l'échantillon directement dans l'inventaire de votre fournisseur.
- Si les piles d'origine sont 100, un maximum de 50 piles complètes sont transférées. Chacun reçoit un prix 125 suite aux requêtes du serveur.

```csharp
UO.MassPriceMove(350, 50, 0, 125);
UO.Print("Drag one complete stack into your vendor bag");
```

<a name="uo-masspricemove-2-tous-les-articles-dun-type-connu-dans-le-sac-du-fournisseur-sélectionné---fonction-de-script"></a>
#### 2. Tous les articles d'un type connu dans le sac du fournisseur sélectionné - fonction de script

**Paramètres et déroulement de l’exécution :**

- AddObject vous invite à sélectionner un sac de fournisseur et l'enregistre sous le nom supplier_bag. C'est la destination ID ; le type reste le code 0x0F7A.
- delay=500, quantité=0 sans limite, type=0x0F7A, prix=250, destination=vendor_bag.
- X/Y/Z manquant : -1,-1,0. Pour démarrer une file d'attente, faites glisser manuellement un élément du type approprié ; à partir de là, le sac d'origine est déterminé.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AddObject("vendor_bag");
    UO.MassPriceMove(500, 0, "0x0F7A", 250, "vendor_bag");
    UO.Print("Now drag one matching item from the source");
    return null;
}
```

<a name="uo-masspricemove-3-spécifiez-les-huit-paramètres-et-lemplacement-à-lintérieur-du-sac---classe-de-scénario"></a>
#### 3. Spécifiez les huit paramètres et l'emplacement à l'intérieur du sac - classe de scénario

**Paramètres et déroulement de l’exécution :**

- délai=350 ms ; quantité=10 articles complets ; type=itemType=0x0EED; price=1000 pour chaque pile complète.
- destination=vendorBag est le vrai ID des sacs de votre vendeur, remplacez l'exemple. C'est le cinquième paramètre, pas le quatrième.
- x=60, y=70 est l'endroit à l'intérieur de ce sac, z=0. Ce ne sont pas les coordonnées du personnage sur la carte.
- Une fois appelé, faites glisser et déposez manuellement l’échantillon approprié depuis la source. Si le serveur rejette le placement, les autres demandes sont arrêtées.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var itemType = "0x0EED";
        var vendorBag = "0x40005678";
        UO.MassPriceMove(350, 10, itemType, 1000, vendorBag, 60, 70, 0);
        return null;
    }
}
```

<a name="uo-masspricemove-4-annulation-de-la-file-dattente-et-réponse-au-prix-en-attente---script-direct"></a>
#### 4. Annulation de la file d'attente et réponse au prix en attente - script direct

**Paramètres et déroulement de l’exécution :**

- Sans argument, la commande désactive la file d'attente générale des transferts en masse et efface sa réponse de prix en attente.
- Les prix et transferts déjà acceptés par le serveur ne sont pas annulés. Pour arrêter d'autres procédures et activer séparément AllPrice, utilisez UO.TerminateAll().

<a name="uo-masspricemove-listes-shop--listes-dachat-et-de-vente"></a>
### Listes Shop / Listes d'achat et de vente

[Listes Shop / Listes d'achat et de vente](FR-Shop-Lists)

```csharp
UO.MassPriceMove();
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-masspricemove-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-masspricemove-uomasspricemove--uomasspricemove"></a>
#### `UO.MassPriceMove()` — `UO.MassPriceMove()`

**Paramètres:** Aucun paramètre.

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](FR-Runtime-Helpers-6#helper-67208c850e822939).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassPriceMove`](FR-Runtime-Helpers-3#helper-3e5bed6dcd51e7e1): `bridge.MassPriceMove(-1, 0, 0, 0, -1, -1, -1, 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](FR-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[2])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`](FR-Runtime-Helpers-2#helper-2fdb8b9792e2fa57): `ResolveTransferDestination(arguments[4], true)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "masspricemove":

                    if (arguments.Length == 0) bridge.MassPriceMove(-1, 0, 0, 0, -1, -1, -1, 0);

                    else bridge.MassPriceMove(NumberConversions.ToInt(arguments[0]),

                        NumberConversions.ToInt(arguments[1]), ResolveType(arguments[2]),

                        NumberConversions.ToInt(arguments[3]),

                        arguments.Length > 4 ? ResolveTransferDestination(arguments[4], true) : -1,

                        arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1,

                        arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : -1,

                        arguments.Length > 7 ? NumberConversions.ToInt(arguments[7]) : 0);

                    break;
```

<a name="uo-masspricemove-uomasspricemovedelay-quantity-type-price--uomasspricemoveanyanyanyany"></a>
#### `UO.MassPriceMove(delay, quantity, type, price)` — `UO.MassPriceMove(Any,Any,Any,Any)`

**Paramètres:** `delay` (Any), `quantity` (Any), `type` (Any), `price` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](FR-Runtime-Helpers-6#helper-67208c850e822939).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassPriceMove`](FR-Runtime-Helpers-3#helper-3e5bed6dcd51e7e1): `bridge.MassPriceMove(-1, 0, 0, 0, -1, -1, -1, 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](FR-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[2])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`](FR-Runtime-Helpers-2#helper-2fdb8b9792e2fa57): `ResolveTransferDestination(arguments[4], true)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "masspricemove":

                    if (arguments.Length == 0) bridge.MassPriceMove(-1, 0, 0, 0, -1, -1, -1, 0);

                    else bridge.MassPriceMove(NumberConversions.ToInt(arguments[0]),

                        NumberConversions.ToInt(arguments[1]), ResolveType(arguments[2]),

                        NumberConversions.ToInt(arguments[3]),

                        arguments.Length > 4 ? ResolveTransferDestination(arguments[4], true) : -1,

                        arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1,

                        arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : -1,

                        arguments.Length > 7 ? NumberConversions.ToInt(arguments[7]) : 0);

                    break;
```

<a name="uo-masspricemove-uomasspricemovedelay-quantity-type-price-destination--uomasspricemoveanyanyanyanyany"></a>
#### `UO.MassPriceMove(delay, quantity, type, price, destination)` — `UO.MassPriceMove(Any,Any,Any,Any,Any)`

**Paramètres:** `delay` (Any), `quantity` (Any), `type` (Any), `price` (Any), `destination` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](FR-Runtime-Helpers-6#helper-67208c850e822939).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassPriceMove`](FR-Runtime-Helpers-3#helper-3e5bed6dcd51e7e1): `bridge.MassPriceMove(-1, 0, 0, 0, -1, -1, -1, 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](FR-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[2])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`](FR-Runtime-Helpers-2#helper-2fdb8b9792e2fa57): `ResolveTransferDestination(arguments[4], true)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "masspricemove":

                    if (arguments.Length == 0) bridge.MassPriceMove(-1, 0, 0, 0, -1, -1, -1, 0);

                    else bridge.MassPriceMove(NumberConversions.ToInt(arguments[0]),

                        NumberConversions.ToInt(arguments[1]), ResolveType(arguments[2]),

                        NumberConversions.ToInt(arguments[3]),

                        arguments.Length > 4 ? ResolveTransferDestination(arguments[4], true) : -1,

                        arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1,

                        arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : -1,

                        arguments.Length > 7 ? NumberConversions.ToInt(arguments[7]) : 0);

                    break;
```

<a name="uo-masspricemove-uomasspricemovedelay-quantity-type-price-destination-x-y-z--uomasspricemoveanyanyanyanyanyanyanyany"></a>
#### `UO.MassPriceMove(delay, quantity, type, price, destination, x, y, z)` — `UO.MassPriceMove(Any,Any,Any,Any,Any,Any,Any,Any)`

**Paramètres:** `delay` (Any), `quantity` (Any), `type` (Any), `price` (Any), `destination` (Any), `x` (Any), `y` (Any), `z` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](FR-Runtime-Helpers-6#helper-67208c850e822939).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassPriceMove`](FR-Runtime-Helpers-3#helper-3e5bed6dcd51e7e1): `bridge.MassPriceMove(-1, 0, 0, 0, -1, -1, -1, 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](FR-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[2])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`](FR-Runtime-Helpers-2#helper-2fdb8b9792e2fa57): `ResolveTransferDestination(arguments[4], true)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "masspricemove":

                    if (arguments.Length == 0) bridge.MassPriceMove(-1, 0, 0, 0, -1, -1, -1, 0);

                    else bridge.MassPriceMove(NumberConversions.ToInt(arguments[0]),

                        NumberConversions.ToInt(arguments[1]), ResolveType(arguments[2]),

                        NumberConversions.ToInt(arguments[3]),

                        arguments.Length > 4 ? ResolveTransferDestination(arguments[4], true) : -1,

                        arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1,

                        arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : -1,

                        arguments.Length > 7 ? NumberConversions.ToInt(arguments[7]) : 0);

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-sell"></a>
## UO.Sell

[Українська](UO-Topic-shops-vendors#uo-sell) · [Русский](RU-UO-Topic-shops-vendors#uo-sell) · [English](EN-UO-Topic-shops-vendors#uo-sell) · [Deutsch](DE-UO-Topic-shops-vendors#uo-sell) · [Français](FR-UO-Topic-shops-vendors#uo-sell) · [Italiano](IT-UO-Topic-shops-vendors#uo-sell) · [Español](ES-UO-Topic-shops-vendors#uo-sell) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-sell) · [日本語](JA-UO-Topic-shops-vendors#uo-sell) · [한국어](KO-UO-Topic-shops-vendors#uo-sell)

<a name="uo-sell-signatures-c"></a>
### Signatures C#

```csharp
void UO.Sell(object? @type);
void UO.Sell(object? @type, object? color);
void UO.Sell(object? @type, object? color, object? quantity);
```

Crée, met à jour ou supprime une règle de vente automatique dans la liste principale par défaut du profil Bad Newbie actuel. La commande configure le traitement futur de l'offre du vendeur NPC ; ne dit pas acheter/vendre, n'ouvre pas de magasin et ne confirme pas la transaction. Procédure complète : [listes des magasins](FR-Shop-Lists).

<a name="uo-sell-paramètres"></a>
### Paramètres

- `type` - Produit graphique 0..65535 : par exemple 0x0F7A - Black Pearl, 0x0F51 - poignard. Ce n'est pas le serial du vendeur/objet ni le body du personnage. Un nombre négatif ou un nombre supérieur à 65535 est rejeté. Ici, 0xFFFF est un graphic spécifique, pas un masque de tous les biens.
- `color` — Teinte du produit : nombre négatif ou 0xFFFF — n'importe lequel ; 0 - uniquement les articles non peints. Pour un hue précis, utilisez 0..65534. N'utilisez pas de couleurs en dehors de cette plage : une valeur positive est convertie en ushort. La valeur par défaut est 1.
- `quantity` — Le nombre d'UNITÉS de marchandises par offre de magasin reçue, pas le nombre de piles ni le solde souhaité dans le sac à dos. Le positif est limité à 65535. 0/negative supprime la règle de correspondance type+couleur de la valeur par défaut ; il ne s’agit pas de « la quantité totale ». La valeur par défaut est 1.

<a name="uo-sell-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur. Appel sur une ligne séparée, sans résultat var = et sans if. La fin de l'appel signifie la fin de la configuration et non une transaction réussie. S'il n'y a pas de profil ou graphic invalide, la règle n'est pas créée ; Il n’y a pas de résultat numérique de l’erreur. Vérifiez la transaction réelle par le contenu du sac à dos, l'or et la réponse du serveur.

<a name="uo-sell-comportement"></a>
### Comportement

- Sell ​​​​prend des arguments 1 à 3 ; manque sur la droite couleur=-1, quantité=1.
- La clé de règle est graphic et le masque hue par défaut. L'appel répété remplace la quantité et les autres champs de cette règle ; il n’ajoute pas de limite supplémentaire à la précédente. Sans prix/nom, les restrictions précédentes sur ces champs sont supprimées.
- Règle nouvelle/mise à jour Enabled=true. Le commutateur général d'achat/vente est défini en fonction de la présence de règles et le profil est enregistré. La liste par défaut désactivée elle-même n'est pas automatiquement activée : le mode général et la liste doivent être activés dans les paramètres. Les autres listes nommées ne sont pas modifiées.
- Le traitement commence lorsqu'une liste de marchandises arrive. La limite est dépensée au total sur les lignes correspondant à une règle. Pour chaque position, la première règle activée correspondante est utilisée. La réouverture du magasin donne une nouvelle offre et une nouvelle limite tant que la règle est active.
- Fonctionne pleinement avec Bad Newbie ; dans Classic, cette automatisation est désactivée. Ne remplacez pas le nom NPC ou le nom de la liste enregistrée dans les paramètres. [AutoBuyEx](FR-UO-Topic-shops-vendors#uo-autobuyex) ajoute des filtres prix/nom lors de l'achat ; [ClearShopList](FR-UO-Topic-shops-vendors#uo-clearshoplist) réinitialise entièrement les deux automatisations.

<a name="uo-sell-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-sell-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.Sell");
UO.Sell(0x0F51);
```

<a name="uo-sell-1-autoriser-la-vente-dun-poignard---script-direct"></a>
#### 1. Autoriser la vente d'un poignard - script direct

**Paramètres et déroulement de l’exécution :**

- 0x0F51 - graphic dague, n'importe quel hue, 1 - un par phrase. L'équipe ne sélectionne pas un serial spécifique et ne teste pas l'utilité/valeur de l'élément. Sélectionnez le type/couleur exact de votre article.

```csharp
UO.Sell(0x0F51);
```

<a name="uo-sell-2-vendre-uniquement-une-robe-dune-certaine-couleur-est-fonction-du-scénario"></a>
#### 2. Vendre uniquement une robe d'une certaine couleur est fonction du scénario

**Paramètres et déroulement de l’exécution :**

- 0x1F03 est un exemple de robe graphic standard, 0x0044 est un exemple de hue. Remplacez les deux par votre produit. 5 — unités, pas prix ; les paramètres de prix minimum et de nom Sell/AutoSell ne sont pas acceptés. Le serveur doit inclure l'article dans l'offre de vente.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Sell(0x1F03, 0x0044, 5);
    return null;
}
```

<a name="uo-sell-3-désactivez-deux-types-de-ventes-avant-daccéder-à-npc---classe-de-script"></a>
#### 3. Désactivez deux types de ventes avant d'accéder à NPC - classe de script

**Paramètres et déroulement de l’exécution :**

- Le nom de la procédure est arbitraire ; itemType et hue sont ses paramètres. Les autres règles, achats et listes nommées personnalisées sont conservées. Si une autre liste activée vend également ces articles, désactivez la règle correspondante via les paramètres.

<a name="uo-sell-listes-shop--listes-dachat-et-de-vente"></a>
### Listes Shop / Listes d'achat et de vente

[Listes Shop / Listes d'achat et de vente](FR-Shop-Lists)

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        RemoveSaleRule(0x0F51, -1);
        RemoveSaleRule(0x1F03, 0x0044);
        return null;
    }

    void RemoveSaleRule(dynamic itemType, dynamic hue)
    {
        UO.Sell(itemType, hue, 0);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-sell-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-sell-uoselltype--uosellany"></a>
#### `UO.Sell(type)` — `UO.Sell(Any)`

**Paramètres:** `type` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](FR-Runtime-Helpers-A#helper-a6a019538844062c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoSellRule`](FR-Runtime-Helpers-D#helper-d55f5268ccb2cbd3): `bridge.SetAutoSellRule(Arg(0), arguments.Length > 1 ? Arg(1) : -1, arguments.Length > 2 ? Arg(2) : 1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](FR-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "sell":

                    bridge.SetAutoSellRule(Arg(0), arguments.Length > 1 ? Arg(1) : -1, arguments.Length > 2 ? Arg(2) : 1);

                    break;
```

<a name="uo-sell-uoselltype-color--uosellanyany"></a>
#### `UO.Sell(type, color)` — `UO.Sell(Any,Any)`

**Paramètres:** `type` (Any), `color` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](FR-Runtime-Helpers-A#helper-a6a019538844062c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoSellRule`](FR-Runtime-Helpers-D#helper-d55f5268ccb2cbd3): `bridge.SetAutoSellRule(Arg(0), arguments.Length > 1 ? Arg(1) : -1, arguments.Length > 2 ? Arg(2) : 1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](FR-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "sell":

                    bridge.SetAutoSellRule(Arg(0), arguments.Length > 1 ? Arg(1) : -1, arguments.Length > 2 ? Arg(2) : 1);

                    break;
```

<a name="uo-sell-uoselltype-color-quantity--uosellanyanyany"></a>
#### `UO.Sell(type, color, quantity)` — `UO.Sell(Any,Any,Any)`

**Paramètres:** `type` (Any), `color` (Any), `quantity` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](FR-Runtime-Helpers-A#helper-a6a019538844062c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoSellRule`](FR-Runtime-Helpers-D#helper-d55f5268ccb2cbd3): `bridge.SetAutoSellRule(Arg(0), arguments.Length > 1 ? Arg(1) : -1, arguments.Length > 2 ? Arg(2) : 1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](FR-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "sell":

                    bridge.SetAutoSellRule(Arg(0), arguments.Length > 1 ? Arg(1) : -1, arguments.Length > 2 ? Arg(2) : 1);

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-sendshopreply"></a>
## UO.SendShopReply

[Українська](UO-Topic-shops-vendors#uo-sendshopreply) · [Русский](RU-UO-Topic-shops-vendors#uo-sendshopreply) · [English](EN-UO-Topic-shops-vendors#uo-sendshopreply) · [Deutsch](DE-UO-Topic-shops-vendors#uo-sendshopreply) · [Français](FR-UO-Topic-shops-vendors#uo-sendshopreply) · [Italiano](IT-UO-Topic-shops-vendors#uo-sendshopreply) · [Español](ES-UO-Topic-shops-vendors#uo-sendshopreply) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-sendshopreply) · [日本語](JA-UO-Topic-shops-vendors#uo-sendshopreply) · [한국어](KO-UO-Topic-shops-vendors#uo-sendshopreply)

<a name="uo-sendshopreply-signatures-c"></a>
### Signatures C#

```csharp
void UO.SendShopReply(object? reply);
```

Envoie la sélection de produits à la dernière offre active du vendeur NPC. Le sens de la transaction est déterminé par l'offre : acheter à NPC ou lui vendre.

<a name="uo-sendshopreply-paramètres"></a>
### Paramètres

- `reply` — Chaîne : "serial:quantité" ; plusieurs positions sont séparées par |, ; ou virgule. Au lieu de : disons =. Série - positions ID de GetShopList, décimal ou 0x, pas graphic et non ID vendeur. La quantité est un nombre entier positif de un, et non le nombre de piles ; sans cela, 1 est pris. "accepter" n'est pas sensible à la casse ou "1" confirme la fenêtre de brouillon ; une ligne vide annule la transaction avec une réponse vide.

<a name="uo-sendshopreply-valeur-de-retour"></a>
### Valeur de retour

void - Il n'y a pas de valeur de retour : ni true/false, ni le montant, ni la confirmation d'achat. Le serveur décide si la transaction est valide. Après la soumission, vérifiez les éléments mis à jour, l'or ou le message du serveur.

<a name="uo-sendshopreply-comportement"></a>
### Comportement

- Tout d'abord, comme une action de jeu normale, ouvrez un achat ou une vente à partir du NPC souhaité et attendez que le serveur propose. Ces équipes elles-mêmes ne recherchent pas de vendeur, n'ouvrent pas de commerce, ne fixent pas de prix pour un vendeur personnel et ne transfèrent pas d'objets entre les coffres. ID du vendeur n'est pas passé en paramètre : en cas de plusieurs offres, la dernière est utilisée.
- Dans le manager, l'offre est stockée dans la session de jeu. La fermeture du client graphique enregistre la proposition et le brouillon, son ouverture restaure la fenêtre. Fermer le magasin lui-même, répondre, fermer le serveur ou déconnecter la connexion supprime l'offre. Autobuy/autosell Bad Newbie peut le traiter avant le script.
- La lecture n'envoie pas de requêtes au serveur. Il s'agit d'un instantané de l'approvisionnement déjà reçu, et non d'une garantie du stock actuel de NPC. Le champ de quantité reflète les unités, pas le nombre de lignes/piles. ArrayLength(lignes) compte les positions. Les prix ici se lisent GetShopList ; SendShopReply n'accepte pas le prix.
- La liste explicite remplace le brouillon et n'y est pas ajoutée. Répéter un serial additionne la quantité ; le total est limité par la quantité totale de l'article dans l'offre. Inconnu serial, quantité incorrecte ou non positive rejette l'intégralité de la réponse avant de la soumettre, enregistrant l'offre. S'il n'y a pas de phrase, SendShopReply signale une erreur. La ligne "0" n'est pas une commande d'annulation ; utiliser "".

<a name="uo-sendshopreply-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-sendshopreply-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.SendShopReply");
UO.SendShopReply("");
```

<a name="uo-sendshopreply-1-sélectionnez-jusquà-trois-unités-de-la-première-position---script-direct"></a>
#### 1. Sélectionnez jusqu'à trois unités de la première position - script direct

**Paramètres et déroulement de l’exécution :**

- Jusqu'à 3 les unités de première position sont sélectionnées ; serial n'a pas la peau dure. Pour une offre d’achat c’est un achat, pour une offre de vente c’est une vente. Vérifiez quelle offre vous avez ouverte.

```csharp
var rows = UO.GetShopList();
if (Truth(ArrayLength(rows) == 0))
{
    return null;
}
var amount = Convert.ToInt32(ReadField(rows[0], 3, "|"));
if (Truth(amount > 3))
{
    amount = 3;
}
if (Truth(amount > 0))
{
    UO.SendShopReply(ReadField(rows[0], 0, "|") + ":" + Convert.ToString(amount));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;

string ReadField(object? row, int index, string separator) { string[] fields = (Convert.ToString(row) ?? "").Split(new[] { separator }, StringSplitOptions.None); return index >= 0 && index < fields.Length ? fields[index] : ""; }
```

<a name="uo-sendshopreply-2-sélectionnez-un-élément-à-la-fois-dans-le-budget---fonction-de-script"></a>
#### 2. Sélectionnez un élément à la fois dans le budget - fonction de script

**Paramètres et déroulement de l’exécution :**

- Uniquement pour l'offre ACHETER : budget 30, tapez 0x0E21. Une unité est sélectionnée parmi chaque article éligible si le prix est positif et dans les limites du budget restant. La chaîne est concaténée à l'aide de |; un SendShopReply envoie la totalité de la sélection.

```csharp
return  RunScenario();
 object? RunScenario()
{
    double budget = 30;
    var reply = "";
    var rows = UO.GetShopList();
    for (int i = (int)(0); i <= ArrayLength(rows) - 1; i += (int)(1))
    {
        var row = rows[i];
        if (Truth(ReadField(row, 1, "|") == "0x0E21"))
        {
            var price = Convert.ToDouble(ReadField(row, 4, "|"));
            var amount = Convert.ToInt32(ReadField(row, 3, "|"));
            if (Truth(price > 0) && Truth(price <= budget) && Truth(amount > 0))
            {
                if (Truth(reply != ""))
                {
                    reply = reply + "|";
                }

                reply = reply + ReadField(row, 0, "|") + ":1";
                budget = budget - price;
            }
        }
    }

    if (Truth(reply != ""))
    {
        UO.SendShopReply(reply);
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
string ReadField(object? row, int index, string separator)
{
    string[] fields = (Convert.ToString(row) ?? "").Split(new[] { separator }, StringSplitOptions.None);
    return index >= 0 && index < fields.Length ? fields[index] : "";
}
```

<a name="uo-sendshopreply-3-confirmer-le-brouillon-de-la-fenêtre---classe-de-script"></a>
#### 3. Confirmer le brouillon de la fenêtre - Classe de script

**Paramètres et déroulement de l’exécution :**

- Présélectionnez les quantités dans la vitrine du magasin. "accepter" envoie exactement ce brouillon ; Après avoir fermé la fenêtre de jeu, il est enregistré. Si rien n’est sélectionné, une réponse vide sera envoyée. "1" est un synonyme de confirmation, pas de sujet serial.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.SendShopReply("accept");
        return null;
    }
}
```

<a name="uo-sendshopreply-4-annuler-loffre---script-direct"></a>
#### 4. Annuler l'offre - script direct

**Paramètres et déroulement de l’exécution :**

- Une ligne vide envoie une réponse vide et ferme l'offre active. Le contrôle GetShopList évite d'être appelé lorsqu'il n'y a pas de marchandise, mais il ne fait pas la distinction entre une phrase vide et une phrase absente.

<a name="uo-sendshopreply-listes-shop--listes-dachat-et-de-vente"></a>
### Listes Shop / Listes d'achat et de vente

[Listes Shop / Listes d'achat et de vente](FR-Shop-Lists)

```csharp
if (Truth(ArrayLength(UO.GetShopList()) > 0))
{
    UO.SendShopReply("");
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-sendshopreply-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-sendshopreply-uosendshopreplyreply--uosendshopreplyany"></a>
#### `UO.SendShopReply(reply)` — `UO.SendShopReply(Any)`

**Paramètres:** `reply` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.SendShopReply`](FR-Runtime-Helpers-A#helper-ac096816286b3ce8).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SendShopReply`](FR-Runtime-Helpers-F#helper-f2ddd7d7cdb30875): `bridge.SendShopReply(reply.ToString())`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](FR-Runtime-Helpers-6#helper-62aab63838058ca3): `reply.ToString()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void SendShopReply(InjectionValue reply) => bridge.SendShopReply(reply.ToString());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-setautobuydelay"></a>
## UO.SetAutoBuyDelay

[Українська](UO-Topic-shops-vendors#uo-setautobuydelay) · [Русский](RU-UO-Topic-shops-vendors#uo-setautobuydelay) · [English](EN-UO-Topic-shops-vendors#uo-setautobuydelay) · [Deutsch](DE-UO-Topic-shops-vendors#uo-setautobuydelay) · [Français](FR-UO-Topic-shops-vendors#uo-setautobuydelay) · [Italiano](IT-UO-Topic-shops-vendors#uo-setautobuydelay) · [Español](ES-UO-Topic-shops-vendors#uo-setautobuydelay) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-setautobuydelay) · [日本語](JA-UO-Topic-shops-vendors#uo-setautobuydelay) · [한국어](KO-UO-Topic-shops-vendors#uo-setautobuydelay)

<a name="uo-setautobuydelay-signatures-c"></a>
### Signatures C#

```csharp
void UO.SetAutoBuyDelay(object? value);
```

Définit le délai d'achat automatique et enregistre le profil actuel.

<a name="uo-setautobuydelay-paramètres"></a>
### Paramètres

- `value` — Nombre requis de millisecondes. Une valeur négative est limitée à 0, une valeur supérieure à 65535 est limitée au nombre 65535. 0 désactive le délai supplémentaire, mais ne désactive pas le trading automatique lui-même.

<a name="uo-setautobuydelay-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur de retour. Appelez sur une ligne distincte, puis utilisez GetAutoBuyDelay() pour lire le paramètre effectif. S'il n'y a pas de profil, le passeur ne sauvegarde rien ; le getter dans cet état donne la norme 3 ms.

<a name="uo-setautobuydelay-comportement"></a>
### Comportement

- Le paramétrage est général pour le profil actuel : les modifications dans un autre script ou UI sont visibles la prochaine fois que vous le lirez. Zéro est un paramètre valide, ce n'est pas un signe de données manquantes et ce n'est pas une raison pour renvoyer l'ancien cache de script.
- La valeur par défaut est 3 ms. Après l'envoi d'une opération automatique, le gestionnaire fixe l'heure de la prochaine opération autorisée. Les listes de fournisseurs arrivées plus tôt ne sont pas traitées par ce passe ; getter ne déclenche pas d'attente et n'envoie pas lui-même d'achat/vente.
- Il ne s'agit pas d'un délai de MassMove, Drag/Drop ou d'un trading manuel. La nouvelle valeur est appliquée lors de la planification du prochain délai ; le moment déjà attribué n'est pas recalculé.
- Dans un hôte client standard, ces données d'état sont extraites du gestionnaire GetPersistentState et sont communes aux scripts/chat/macros du même monde/profil, et n'appartiennent pas à un seul script. Un autre processus ou un InjectionRuntimeState apparemment séparé a un état différent. Charger/effacer un profil peut le remplacer ; Les serial enregistrés sont toujours comparés au monde chargé.

<a name="uo-setautobuydelay-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-setautobuydelay-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.SetAutoBuyDelay");
UO.SetAutoBuyDelay(350);
```

<a name="uo-setautobuydelay-1-définir-lintervalle-350-ms---script-direct"></a>
#### 1. Définir l'intervalle 350 ms - script direct

**Paramètres et déroulement de l’exécution :**

- Value=350 — millisecondes entre les opérations automatiques autorisées.
- Le paramètre est enregistré dans le profil actuel et est visible par les autres scripts.

```csharp
UO.SetAutoBuyDelay(350);
UO.Print(Convert.ToString(UO.GetAutoBuyDelay()));
```

<a name="uo-setautobuydelay-2-supprimer-le-délai-supplémentaire---fonction-de-script"></a>
#### 2. Supprimer le délai supplémentaire - fonction de script

**Paramètres et déroulement de l’exécution :**

- Value=0 a une signification indépendante ; n'est pas remplacé par la valeur non nulle précédente.
- Seul le délai change. Les règles, les listes et un commutateur de trading automatique général sont définis séparément.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetAutoBuyDelay(0);
    var actual = UO.GetAutoBuyDelay();
    if (Truth(actual == 0))
    {
        UO.Print("Delay disabled");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-setautobuydelay-3-appliquer-la-valeur-calculée---classe-de-script"></a>
#### 3. Appliquer la valeur calculée - Classe de script

**Paramètres et déroulement de l’exécution :**

- request=70000 dépasse le maximum. appliqué lit le profil après les restrictions du setter.
- Lorsque le profil est chargé, le résultat sera 65535. Pour revenir au délai standard, appelez explicitement le setter avec 3.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var requested = 70000;
        UO.SetAutoBuyDelay(requested);
        var applied = UO.GetAutoBuyDelay();
        UO.Print("Requested: " + Convert.ToString(requested));
        UO.Print("Applied: " + Convert.ToString(applied));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-setautobuydelay-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-setautobuydelay-uosetautobuydelayvalue--uosetautobuydelayany"></a>
#### `UO.SetAutoBuyDelay(value)` — `UO.SetAutoBuyDelay(Any)`

**Paramètres:** `value` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-F#helper-f164857b005353fc).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoBuyDelay`](FR-Runtime-Helpers-9#helper-96e0e556261c7083): `bridge.SetAutoBuyDelay(state.AutoBuyDelay)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "setautobuydelay":

                    state.AutoBuyDelay = Math.Max(0, Arg(0));

                    bridge.SetAutoBuyDelay(state.AutoBuyDelay);

                    return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-setautoselldelay"></a>
## UO.SetAutoSellDelay

[Українська](UO-Topic-shops-vendors#uo-setautoselldelay) · [Русский](RU-UO-Topic-shops-vendors#uo-setautoselldelay) · [English](EN-UO-Topic-shops-vendors#uo-setautoselldelay) · [Deutsch](DE-UO-Topic-shops-vendors#uo-setautoselldelay) · [Français](FR-UO-Topic-shops-vendors#uo-setautoselldelay) · [Italiano](IT-UO-Topic-shops-vendors#uo-setautoselldelay) · [Español](ES-UO-Topic-shops-vendors#uo-setautoselldelay) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-setautoselldelay) · [日本語](JA-UO-Topic-shops-vendors#uo-setautoselldelay) · [한국어](KO-UO-Topic-shops-vendors#uo-setautoselldelay)

<a name="uo-setautoselldelay-signatures-c"></a>
### Signatures C#

```csharp
void UO.SetAutoSellDelay(object? value);
```

Définit le délai de vente automatique et enregistre le profil actuel.

<a name="uo-setautoselldelay-paramètres"></a>
### Paramètres

- `value` — Nombre requis de millisecondes. Une valeur négative est limitée à 0, une valeur supérieure à 65535 est limitée au nombre 65535. 0 désactive le délai supplémentaire, mais ne désactive pas le trading automatique lui-même.

<a name="uo-setautoselldelay-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur de retour. Appelez sur une ligne distincte, puis utilisez GetAutoSellDelay() pour lire le paramètre effectif. S'il n'y a pas de profil, le passeur ne sauvegarde rien ; le getter dans cet état donne la norme 3 ms.

<a name="uo-setautoselldelay-comportement"></a>
### Comportement

- Le paramétrage est général pour le profil actuel : les modifications dans un autre script ou UI sont visibles la prochaine fois que vous le lirez. Zéro est un paramètre valide, ce n'est pas un signe de données manquantes et ce n'est pas une raison pour renvoyer l'ancien cache de script.
- La valeur par défaut est 3 ms. Après l'envoi d'une opération automatique, le gestionnaire fixe l'heure de la prochaine opération autorisée. Les listes de fournisseurs arrivées plus tôt ne sont pas traitées par ce passe ; getter ne déclenche pas d'attente et n'envoie pas lui-même d'achat/vente.
- Il ne s'agit pas d'un délai de MassMove, Drag/Drop ou d'un trading manuel. La nouvelle valeur est appliquée lors de la planification du prochain délai ; le moment déjà attribué n'est pas recalculé.
- Dans un hôte client standard, ces données d'état sont extraites du gestionnaire GetPersistentState et sont communes aux scripts/chat/macros du même monde/profil, et n'appartiennent pas à un seul script. Un autre processus ou un InjectionRuntimeState apparemment séparé a un état différent. Charger/effacer un profil peut le remplacer ; Les serial enregistrés sont toujours comparés au monde chargé.

<a name="uo-setautoselldelay-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-setautoselldelay-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.SetAutoSellDelay");
UO.SetAutoSellDelay(350);
```

<a name="uo-setautoselldelay-1-définir-lintervalle-350-ms---script-direct"></a>
#### 1. Définir l'intervalle 350 ms - script direct

**Paramètres et déroulement de l’exécution :**

- Value=350 — millisecondes entre les opérations automatiques autorisées.
- Le paramètre est enregistré dans le profil actuel et est visible par les autres scripts.

```csharp
UO.SetAutoSellDelay(350);
UO.Print(Convert.ToString(UO.GetAutoSellDelay()));
```

<a name="uo-setautoselldelay-2-supprimer-le-délai-supplémentaire---fonction-de-script"></a>
#### 2. Supprimer le délai supplémentaire - fonction de script

**Paramètres et déroulement de l’exécution :**

- Value=0 a une signification indépendante ; n'est pas remplacé par la valeur non nulle précédente.
- Seul le délai change. Les règles, les listes et un commutateur de trading automatique général sont définis séparément.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetAutoSellDelay(0);
    var actual = UO.GetAutoSellDelay();
    if (Truth(actual == 0))
    {
        UO.Print("Delay disabled");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-setautoselldelay-3-appliquer-la-valeur-calculée---classe-de-script"></a>
#### 3. Appliquer la valeur calculée - Classe de script

**Paramètres et déroulement de l’exécution :**

- request=70000 dépasse le maximum. appliqué lit le profil après les restrictions du setter.
- Lorsque le profil est chargé, le résultat sera 65535. Pour revenir au délai standard, appelez explicitement le setter avec 3.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var requested = 70000;
        UO.SetAutoSellDelay(requested);
        var applied = UO.GetAutoSellDelay();
        UO.Print("Requested: " + Convert.ToString(requested));
        UO.Print("Applied: " + Convert.ToString(applied));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-setautoselldelay-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-setautoselldelay-uosetautoselldelayvalue--uosetautoselldelayany"></a>
#### `UO.SetAutoSellDelay(value)` — `UO.SetAutoSellDelay(Any)`

**Paramètres:** `value` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](FR-Runtime-Helpers-E#helper-e262adfdf2cca49b).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoSellDelay`](FR-Runtime-Helpers-3#helper-37b931df20630f69): `bridge.SetAutoSellDelay(state.AutoSellDelay)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "setautoselldelay":

                    state.AutoSellDelay = Math.Max(0, Arg(0));

                    bridge.SetAutoSellDelay(state.AutoSellDelay);

                    return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-shop"></a>
## UO.Shop

[Українська](UO-Topic-shops-vendors#uo-shop) · [Русский](RU-UO-Topic-shops-vendors#uo-shop) · [English](EN-UO-Topic-shops-vendors#uo-shop) · [Deutsch](DE-UO-Topic-shops-vendors#uo-shop) · [Français](FR-UO-Topic-shops-vendors#uo-shop) · [Italiano](IT-UO-Topic-shops-vendors#uo-shop) · [Español](ES-UO-Topic-shops-vendors#uo-shop) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-shop) · [日本語](JA-UO-Topic-shops-vendors#uo-shop) · [한국어](KO-UO-Topic-shops-vendors#uo-shop)

<a name="uo-shop-signatures-c"></a>
### Signatures C#

```csharp
void UO.Shop();
```

Imprime une liste locale des lignes commerciales.

<a name="uo-shop-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-shop-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

<a name="uo-shop-comportement"></a>
### Comportement

- ExecuteLegacyManualAlias lit bridge.GetShopList et concatène les lignes via "|" pour SystemMessage. Le menu vendeur ne s'ouvre pas, l'achat/vente ne s'effectue pas.
- Modifie ou affiche uniquement les données locales spécifiées. Cette commande n'a pas de confirmation du serveur.

<a name="uo-shop-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-shop-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.Shop");
UO.Shop();
```

<a name="uo-shop-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Imprime une liste locale des lignes commerciales.

```csharp
UO.Shop();
```

<a name="uo-shop-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- ExecuteLegacyManualAlias lit bridge.GetShopList et concatène les lignes via "|" pour SystemMessage. Le menu vendeur ne s'ouvre pas, l'achat/vente ne s'effectue pas.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Shop();
    UO.Print(UO.GetArrayLength(UO.GetShopList()));
    return null;
}
```

<a name="uo-shop-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Modifie ou affiche uniquement les données locales spécifiées. Cette commande n'a pas de confirmation du serveur.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.Shop();
        UO.TextOpen();
        UO.TextPrint("Shop list was printed in the journal");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-shop-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-shop-uoshop--uoshop"></a>
#### `UO.Shop()` — `UO.Shop()`

**Paramètres:** Aucun paramètre.

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](FR-Runtime-Helpers-4#helper-4d33b58c3cd2975f).
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](FR-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(string.Join(" | ", bridge.GetShopList()))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetShopList`](FR-Runtime-Helpers-B#helper-b861abcc841afd40): `bridge.GetShopList()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "shop": SystemMessage(string.Join(" | ", bridge.GetShopList())); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-vendormenu"></a>
## UO.VendorMenu

[Українська](UO-Topic-shops-vendors#uo-vendormenu) · [Русский](RU-UO-Topic-shops-vendors#uo-vendormenu) · [English](EN-UO-Topic-shops-vendors#uo-vendormenu) · [Deutsch](DE-UO-Topic-shops-vendors#uo-vendormenu) · [Français](FR-UO-Topic-shops-vendors#uo-vendormenu) · [Italiano](IT-UO-Topic-shops-vendors#uo-vendormenu) · [Español](ES-UO-Topic-shops-vendors#uo-vendormenu) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-vendormenu) · [日本語](JA-UO-Topic-shops-vendors#uo-vendormenu) · [한국어](KO-UO-Topic-shops-vendors#uo-vendormenu)

<a name="uo-vendormenu-signatures-c"></a>
### Signatures C#

```csharp
void UO.VendorMenu(object? vendor);
void UO.VendorMenu(object? menu, object? choice);
```

Utilise un vendeur ou enregistre un crochet de menu permanent.

<a name="uo-vendormenu-paramètres"></a>
### Paramètres

- `vendor` — Formulaire avec un argument : serial/alias de l'objet vendeur.
- `menu` — Un formulaire avec deux arguments : un titre et un élément de menu, tous deux sous forme de texte. Il s'agit d'une opération différente ; le premier argument n'est pas serial.
- `choice` — Un formulaire avec deux arguments : un titre et un élément de menu, tous deux sous forme de texte. Il s'agit d'une opération différente ; le premier argument n'est pas serial.

<a name="uo-vendormenu-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

<a name="uo-vendormenu-comportement"></a>
### Comportement

- Un argument appelle bridge.UseObject. Les deux arguments appellent bridge.AddMenuHook(menu,choice,true), où true signifie un hook répétable.
- N'achète ni ne vend automatiquement. L'ouverture et la sélection des menus sont déterminées par le serveur ; le hook enregistré agit sur les prochains menus correspondants jusqu'à son annulation.
- Pour les formulaires de menu/choix, le responsable sélectionne le premier menu dont le titre contient une invite, insensible à la casse ; SessionMenu sélectionne le premier élément dont le nom contient le choix, également insensible à la casse. Le texte vierge convient à tout le monde ; le texte numérique est un fragment du nom, pas un index. Une sélection réussie envoie une réponse et ferme le menu local. Un hook unique n'est supprimé qu'après une sélection réussie ; il reste un crochet permanent.

<a name="uo-vendormenu-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-vendormenu-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.VendorMenu");
UO.VendorMenu("lasttarget");
```

<a name="uo-vendormenu-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Utilise un vendeur ou enregistre un crochet de menu permanent.

```csharp
if (Truth(UO.Exists("lasttarget")))
{
    UO.VendorMenu("lasttarget");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-vendormenu-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- Un argument appelle bridge.UseObject. Les deux arguments appellent bridge.AddMenuHook(menu,choice,true), où true signifie un hook répétable.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.VendorMenu("Vendor", "Buy");
    return null;
}
```

<a name="uo-vendormenu-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- N'achète ni ne vend automatiquement. L'ouverture et la sélection des menus sont déterminées par le serveur ; le hook enregistré agit sur les prochains menus correspondants jusqu'à son annulation.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.VendorMenu("Vendor", "Buy");
        UO.Print(UO.MenuHookPresent());
        UO.CancelMenu();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-vendormenu-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-vendormenu-uovendormenuvendor--uovendormenuany"></a>
#### `UO.VendorMenu(vendor)` — `UO.VendorMenu(Any)`

**Paramètres:** `vendor` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](FR-Runtime-Helpers-3#helper-33895f859f1c4a3d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AddMenuHook`](FR-Runtime-Helpers-6#helper-62800ff204dc86e1): `bridge.AddMenuHook(Text(0), Text(1), true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](FR-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](FR-Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(Arg(0, bridge.LastTarget))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](FR-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0, bridge.LastTarget)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](FR-Runtime-Helpers-6#helper-66c382322d6c1cea): `bridge.LastTarget`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "vendormenu":

                    if (arguments.Length >= 2) bridge.AddMenuHook(Text(0), Text(1), true);

                    else bridge.UseObject(Arg(0, bridge.LastTarget));

                    break;
```

<a name="uo-vendormenu-uovendormenumenu-choice--uovendormenuanyany"></a>
#### `UO.VendorMenu(menu, choice)` — `UO.VendorMenu(Any,Any)`

**Paramètres:** `menu` (Any), `choice` (Any)

**Résultat:** `void` / `Unit`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](FR-Runtime-Helpers-3#helper-33895f859f1c4a3d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AddMenuHook`](FR-Runtime-Helpers-6#helper-62800ff204dc86e1): `bridge.AddMenuHook(Text(0), Text(1), true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](FR-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](FR-Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(Arg(0, bridge.LastTarget))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](FR-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0, bridge.LastTarget)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](FR-Runtime-Helpers-6#helper-66c382322d6c1cea): `bridge.LastTarget`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "vendormenu":

                    if (arguments.Length >= 2) bridge.AddMenuHook(Text(0), Text(1), true);

                    else bridge.UseObject(Arg(0, bridge.LastTarget));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
