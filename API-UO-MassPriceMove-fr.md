# UO.MassPriceMove

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Permet le transfert en masse d'articles à partir d'un TYPE avec tarification automatique dans l'inventaire de son fournisseur. La source est déterminée par le premier transfert manuel. Chaque pile est transférée dans son ensemble et est considérée comme un item ; après sa demande de prix, le client répond et continue ensuite la file d'attente.

## Syntaxe exacte

```text
UO.MassPriceMove() -> Unit
UO.MassPriceMove(delay:Any, quantity:Any, type:Any, price:Any) -> Unit
UO.MassPriceMove(delay:Any, quantity:Any, type:Any, price:Any, destination:Any) -> Unit
UO.MassPriceMove(delay:Any, quantity:Any, type:Any, price:Any, destination:Any, x:Any, y:Any, z:Any) -> Unit
```

## Paramètres

- `delay` — Le premier paramètre est le délai entre les demandes de transfert en millisecondes, un nombre entier allant de 0 à 2147483647. 350 signifie 0, 35 secondes. Avec 0, pas plus d’un prochain transfert n’est envoyé par image de jeu. Aucun délai n'est ajouté à GrabDelay. Une valeur négative désactive le mode et efface la file d'attente ; pour l'arrêt, la notation claire UO.MassPriceMove() est préférée.
- `quantity` — Le deuxième paramètre est la limite TOTALE des éléments d'objet individuels (items), y compris le premier transfert manuel. Une pile/pile compte pour un item, quelle que soit la quantité à l'intérieur. 50 signifie jusqu'à 50 des piles entières ou des éléments uniques 50. La pile n'est PAS divisée à cette limite. 0 - tous adaptés items. Les valeurs négatives ne sont pas autorisées.
- `type` — Le troisième paramètre est le code du type d'article (Graphic/Type), un entier 0..65535, par exemple 0x0EED ou la chaîne "0x0EED" pour l'or. Il ne s'agit PAS de serial/ID ni du nom AddObject. 0 détermine le type par le premier transfert manuel. Avec un type explicite, faire glisser un autre type n'active pas la file d'attente ; Le mode continue d'attendre un élément approprié.
- `price` — Le quatrième paramètre requis est le prix total 0..2147483647 pour chaque item/pile entièrement exposé. 0 signifie gratuit, pas d'arrêt. Le prix négatif est rejeté.
- `destination` — Le cinquième paramètre facultatif est serial ou le nom enregistré du conteneur dans l'inventaire de votre fournisseur. En cas d'absence, il est prélevé lors de la remise à zéro manuelle. Un sac à dos ordinaire, un coffre au sol et destination=0 sont ici déviés : il est impossible de fixer un prix sur le terrain.
- `x` — Le sixième paramètre est X à l'intérieur du conteneur du fournisseur : -1 ou 65535 pour le placement automatique, sinon 0..65535. Indiqué uniquement avec Y et Z.
- `y` — Le septième paramètre est Y à l'intérieur du conteneur du fournisseur : -1/65535 pour le placement automatique, sinon 0..65535. Indiqué uniquement avec X et Z.
- `z` — Le huitième paramètre est la hauteur -128..127, généralement 0 à l'intérieur du conteneur. Sans X/Y/Z explicite, avec un destination donné, -1, -1, 0 sont utilisés ; Lors de l'attribution manuelle, l'emplacement de réinitialisation est pris.

## Retour

Unit : aucune valeur. Activate MassPriceMove inclut l’attente d’un échantillon manuel. Les messages de transfert et de prix indiquent les demandes soumises et ne constituent pas une garantie d'acceptation du serveur.

## Comportement

- Formulaires avec des arguments 0, 4, 5 ou 8. Commande exacte : delay, quantity, type, price, destination, x, y, z. Les triples de coordonnées partielles ne sont pas pris en charge.
- Tout d’abord, appelez la commande, puis récupérez et faites glisser l’intégralité de l’élément approprié. Le type 0 se souvient de TYPE ; un type explicite ignore les retours à la ligne manuels des autres types. La source est toujours tirée du premier élément approprié.
- La quantité comprend le premier manuel item. 50 signifie des piles complètes 50 de 100, et non des unités 50 de la pile. 0 - tous les objets droits appropriés. La couleur n'est pas filtrée et les conteneurs imbriqués ne sont pas développés.
- Les règles de reconnaissance des demandes de prix AllPrice s'appliquent, notamment les secondes d'attente ASCII/Unicode et 10. Pause delay - intervalle minimum : un serveur lent l'augmente pour ne pas confondre les prix.
- Le mode général AllPrice n'a pas besoin d'être activé. Le prix de cette opération est prioritaire sur AllPrice. Il n'est pas recommandé de modifier le prix du AllPrice ou de transférer manuellement des articles supplémentaires pendant la file d'attente : une réponse inconnue ou une panne de serveur interrompt la file d'attente.
- MassPriceMove() désactive la file d'attente de transfert actuelle et annule la réponse de prix en attente ; le AllPrice général, s'il a été activé séparément, est conservé. TerminateAll() désactive les deux modes. C'est la même file d'attente avec MassMove : la nouvelle activation remplace l'ancienne.
- Si la demande de prix n'est pas reconnue, la commande quitte la boîte de dialogue pour la saisie manuelle et arrête les transferts ultérieurs. Les pannes de serveur, les décès, les changements de carte et les éléments/conteneurs indisponibles cessent également de fonctionner.
- Appeler correctement et à plusieurs reprises la même commande, alors que le mode attend toujours le premier glissement de la souris, désactive l'attente : Deactivate MassMove/MassPriceMove apparaît directement dans la fenêtre de jeu. L'appel suivant réactive le mode. Après le premier transfert, utilisez le formulaire sans argument pour arrêter la file d'attente restante. Les demandes déjà envoyées ne sont pas annulées.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteLegacyManualAlias

Permet le transfert de masse d'articles à partir d'un TYPE avec tarification automatique dans l'inventaire de votre fournisseur. La source est déterminée par le premier transfert manuel. Chaque pile est transférée dans son ensemble et est considérée comme un item ; après sa demande de prix, le client répond et continue ensuite la file d'attente.

Formulaires enregistrés :
```text
UO.MassPriceMove() -> Unit
UO.MassPriceMove(delay:Any, quantity:Any, type:Any, price:Any) -> Unit
UO.MassPriceMove(delay:Any, quantity:Any, type:Any, price:Any, destination:Any) -> Unit
UO.MassPriceMove(delay:Any, quantity:Any, type:Any, price:Any, destination:Any, x:Any, y:Any, z:Any) -> Unit
```

Formulaires avec des arguments 0, 4, 5 ou 8. Ordre exact : delay, quantity, type, price, destination, x, y, z. Les triples de coordonnées partielles ne sont pas pris en charge.

Fragment vérifié C# :
```csharp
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

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteLegacyManualAlias`.

#### 2. MassPriceMove

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Tout d’abord, appelez la commande, puis récupérez et faites glisser l’intégralité de l’élément approprié. Le type 0 se souvient de TYPE ; un type explicite ignore les retours à la ligne manuels des autres types. La source est toujours tirée du premier élément approprié.

Fragment testé C# :
```csharp
public void MassPriceMove(int delayMs, int quantity, int type, int price, int destination, int x, int y, int z)
            => Invoke(() =>
            {
                _manager.CancelVendorPrices();
                _manager.MassMover.Configure(delayMs, quantity, type, destination, x, y, z, price);
            });
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `MassPriceMove`.

Unit : aucune valeur. Activate MassPriceMove inclut l’attente d’un échantillon manuel. Les messages de transfert et de prix indiquent les demandes soumises et ne constituent pas une garantie d'acceptation du serveur.


## Exemples

### Déplacez les piles 50 avec le prix, en déterminant le type avec la souris

```vb
# Déplacez les piles 50 avec le prix, en déterminant le type avec la souris
#
# Permet le transfert en masse d'articles d'un TYPE avec tarification automatique en inventaire
# votre vendeur. La source est déterminée par le premier transfert manuel. Chaque pile est transférée entièrement
# et est considéré comme un item ; après avoir demandé un prix, le client répond et continue ensuite
# file d'attente.
#
# Unit : aucune valeur. Activate MassPriceMove inclut l’attente d’un échantillon manuel. Messages sur
# le transfert et le prix désignent les demandes envoyées et ne constituent pas une garantie d'acceptation par le serveur.

# delay=350 ms ; quantity=50 individuel items, y compris le premier manuel ; type=0 se souvient de TYPE
# échantillon ; price=125 pour chaque item dans son intégralité.
# Il manque destination et les coordonnées : faites glisser l'échantillon directement dans l'inventaire de votre fournisseur.
# Si les piles d'origine sont des 100, un maximum de piles complètes 50 sont transférées. Chacun reçoit un prix de 125
# après la demande du serveur.

SUB StockVendor()
    UO.MassPriceMove(350, 50, 0, 125)
    UO.Print('Drag one complete stack into your vendor bag')
END SUB
```

**Explication des paramètres et du déroulement:**

- delay=350 ms ; quantity=50 individuel items, y compris le premier manuel ; type=0 mémorise l'échantillon TYPE ; price=125 pour chaque item dans son intégralité.
- Il manque destination et les coordonnées : faites glisser l'échantillon directement dans l'inventaire de votre fournisseur.
- Si les piles d'origine sont des 100, un maximum de piles complètes 50 sont transférées. Chacun reçoit un prix de 125 après une requête du serveur.

### Tous les articles de type connu dans le sac du fournisseur sélectionné

```vb
# Tous les articles de type connu dans le sac du fournisseur sélectionné
#
# Permet le transfert en masse d'articles d'un TYPE avec tarification automatique en inventaire
# votre vendeur. La source est déterminée par le premier transfert manuel. Chaque pile est transférée entièrement
# et est considéré comme un item ; après avoir demandé un prix, le client répond et continue ensuite
# file d'attente.
#
# Unit : aucune valeur. Activate MassPriceMove inclut l’attente d’un échantillon manuel. Messages sur
# le transfert et le prix désignent les demandes envoyées et ne constituent pas une garantie d'acceptation par le serveur.

# AddObject vous invite à sélectionner un sac de fournisseur et l'enregistre sous le nom vendor_bag. Il s'agit de la destination ID ;
# type reste le code 0x0F7A.
# delay=500, quantity=0 aucune limite, type=0x0F7A, price=250, destination=vendor_bag.
# X/Y/Z manquant : -1,-1,0. Pour démarrer la file d'attente manuellement, faites glisser un élément
# type approprié ; à partir de là, le sac d'origine est déterminé.

SUB StockKnownType()
    UO.AddObject('vendor_bag')
    UO.MassPriceMove(500, 0, '0x0F7A', 250, 'vendor_bag')
    UO.Print('Now drag one matching item from the source')
END SUB
```

**Explication des paramètres et du déroulement:**

- AddObject vous invite à sélectionner un sac de fournisseur et l'enregistre sous le nom vendor_bag. Il s'agit de la destination ID ; type reste le code 0x0F7A.
- delay=500, quantity=0 aucune limite, type=0x0F7A, price=250, destination=vendor_bag.
- X/Y/Z manquant : -1,-1,0. Pour démarrer une file d'attente, faites glisser manuellement un élément du type approprié ; à partir de là, le sac d'origine est déterminé.

### Spécifiez les huit paramètres et placez-les dans le sac

```vb
# Spécifiez les huit paramètres et placez-les dans le sac
#
# Permet le transfert en masse d'articles d'un TYPE avec tarification automatique en inventaire
# votre vendeur. La source est déterminée par le premier transfert manuel. Chaque pile est transférée entièrement
# et est considéré comme un item ; après avoir demandé un prix, le client répond et continue ensuite
# file d'attente.
#
# Unit : aucune valeur. Activate MassPriceMove inclut l’attente d’un échantillon manuel. Messages sur
# le transfert et le prix désignent les demandes envoyées et ne constituent pas une garantie d'acceptation par le serveur.

# delay=350 ms ; quantity = 10 complet items ; type=itemType=0x0EED; price=1000 pour chaque plein
# pile
# destination=vendorBag - de vrais sacs ID de votre fournisseur, remplacez l'exemple. C'est le cinquième paramètre
# pas le quatrième.
# x=60, y=70 - espace à l'intérieur de ce sac, z=0. Ce ne sont pas les coordonnées du personnage sur la carte.
# Une fois appelé, faites glisser et déposez manuellement l’échantillon approprié depuis la source. Si le serveur refuse
# placement, les demandes ultérieures seront interrompues.

SUB StockAtPosition()
    VAR itemType = '0x0EED'
    VAR vendorBag = '0x40005678'
    UO.MassPriceMove(350, 10, itemType, 1000, vendorBag, 60, 70, 0)
END SUB
```

**Explication des paramètres et du déroulement:**

- delay=350 ms ; quantity = 10 complet items ; type=itemType=0x0EED; price=1000 pour chaque pile complète.
- destination=vendorBag - de vrais sacs ID de votre fournisseur, remplacez l'exemple. C'est le cinquième paramètre, pas le quatrième.
- x=60, y=70 - espace à l'intérieur de ce sac, z=0. Ce ne sont pas les coordonnées du personnage sur la carte.
- Une fois appelé, faites glisser et déposez manuellement l’échantillon approprié depuis la source. Si le serveur rejette le placement, les autres demandes sont arrêtées.

### Annuler la file d'attente et en attente de réponse sur les prix

```vb
# Annuler la file d'attente et en attente de réponse sur les prix
#
# Permet le transfert en masse d'articles d'un TYPE avec tarification automatique en inventaire
# votre vendeur. La source est déterminée par le premier transfert manuel. Chaque pile est transférée entièrement
# et est considéré comme un item ; après avoir demandé un prix, le client répond et continue ensuite
# file d'attente.
#
# Unit : aucune valeur. Activate MassPriceMove inclut l’attente d’un échantillon manuel. Messages sur
# le transfert et le prix désignent les demandes envoyées et ne constituent pas une garantie d'acceptation par le serveur.

# Sans argument, la commande désactive la file d’attente de transfert en masse partagée et efface sa file d’attente en attente.
# réponse aux prix.
# Les prix et transferts déjà acceptés par le serveur ne sont pas annulés. Pour arrêter d'autres procédures et
# AllPrice inclus séparément, utilisez UO.TerminateAll().

SUB StopVendorTransfer()
    UO.MassPriceMove()
END SUB
```

**Explication des paramètres et du déroulement:**

- Sans argument, la commande désactive la file d'attente générale des transferts en masse et efface sa réponse de prix en attente.
- Les prix et transferts déjà acceptés par le serveur ne sont pas annulés. Pour arrêter d'autres procédures et activer séparément AllPrice, utilisez UO.TerminateAll().

## Shop lists / Списки покупки и продажи

[Shop lists / Списки покупки и продажи](Shop-Lists)

---

[ru](API-UO-MassPriceMove) · [en](API-UO-MassPriceMove-en) · [uk](API-UO-MassPriceMove-uk) · [de](API-UO-MassPriceMove-de) · [fr](API-UO-MassPriceMove-fr) · [it](API-UO-MassPriceMove-it) · [es](API-UO-MassPriceMove-es) · [zh-tw](API-UO-MassPriceMove-zh-tw) · [ja](API-UO-MassPriceMove-ja) · [ko](API-UO-MassPriceMove-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
