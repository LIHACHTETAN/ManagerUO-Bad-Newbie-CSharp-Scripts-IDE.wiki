# UO.AllPrice

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Permet la saisie automatique du prix après avoir placé un article dans l'inventaire de votre fournisseur. L'équipe ne transporte pas elle-même d'objets. Activez d’abord le mode, puis faites glisser l’élément. Le prix n'est envoyé qu'après une demande correspondante du serveur. Le deuxième paramètre filtre le TYPE de l'élément.

## Syntaxe exacte

```text
UO.AllPrice() -> Unit
UO.AllPrice(price:Any) -> Unit
UO.AllPrice(price:Any, type:Any) -> Unit
```

## Paramètres

- `price` — Le premier paramètre est le prix total de l'ensemble du item/pile exposé, de 0 à 2147483647. 125 signifie que le prix est 125. 0 - prix clairement nul (gratuit si autorisé par le serveur), pas d'arrêt. Une valeur négative désactive le mode ; UO.AllPrice() sans arguments est recommandé.
- `type` — Le deuxième paramètre facultatif est TYPE/Graphic de 0 à 65535, un nombre ou une chaîne hex, par exemple 0x0EED. 0 ou absence - tous types. Le Serial de l'élément et le nom de l'objet ne correspondent pas. La couleur n'est pas filtrée.

## Retour

Unit : aucune valeur. Activate AllPrice signale la mise sous tension. La ligne sent price rapporte la réponse envoyée, et non l'acceptation du prix confirmée par le serveur.

## Comportement

- Formes : UO.AllPrice(), UO.AllPrice(price), UO.AllPrice(price,type). En chat avec le préfixe standard : ,allprice 125 0x0EED. Pour la clé, utilisez Basic Command.
- Le mode s'applique aux transferts ultérieurs jusqu'à ce qu'il soit désactivé. Une demande de prix déjà en attente avant l'inclusion/le transfert n'est pas automatiquement remplie. Ne répond pas aux demandes de changement de nom du fournisseur/magasin.
- Nécessite que le conteneur appartienne à un autre personnage connu du client/NPC. Le droit de gérer le vendeur et l'acceptabilité du prix sont vérifiés par le serveur. Le sac à dos habituel du personnage, le coffre au sol et le terrain ne reçoivent pas de prix automatique.
- Pour un fournisseur standard, la demande de prix cliloc 1043303 est reconnue quelle que soit la langue du client. Les invites de texte système commençant par Type in a price, Enter a price, Enter the price, Entrer le prix ou Entrer le prix sont également prises en charge. Une invitation inconnue est laissée pour réponse manuelle.
- Les requêtes du serveur ASCII et Unicode sont prises en charge. Si l'invitation n'arrive pas dans les secondes 10, la réponse différée est annulée. Lors d'un transfert de masse, la file d'attente s'arrête également. Les réponses déjà envoyées ne seront pas rappelées.
- L'article d'un autre TYPE ne reçoit pas de prix. Si MassMove est activé, la prochaine soumission attend que la demande de prix soit traitée ; une demande inconnue ou inappropriée arrête la file d'attente pour éviter de mélanger les éléments.
- AllPrice() efface les prix en attente et désactive le mode. TerminateAll(), quitter, mourir ou changer de carte réinitialise également le prix automatique. Cette commande ne modifie pas les prix des produits déjà répertoriés.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. ExecuteLegacyManualAlias

Permet la saisie automatique du prix après avoir placé un article dans l'inventaire de votre fournisseur. L'équipe ne transporte pas elle-même d'objets. Activez d’abord le mode, puis faites glisser l’élément. Le prix n'est envoyé qu'après une demande correspondante du serveur. Le deuxième paramètre filtre le TYPE de l'élément. A ce stade, les `AllPrice` sont appelés. Formes : UO.AllPrice(), UO.AllPrice(price), UO.AllPrice(price,type). En chat avec le préfixe standard : ,allprice 125 0x0EED. Pour la clé, utilisez Basic Command. Le mode s'applique aux transferts ultérieurs jusqu'à ce qu'il soit désactivé. Une demande de prix déjà en attente avant l'inclusion/le transfert n'est pas automatiquement remplie. Ne répond pas aux demandes de changement de nom du fournisseur/magasin. Nécessite que le conteneur appartienne à un autre personnage connu du client/NPC. Le droit de gérer le vendeur et l'acceptabilité du prix sont vérifiés par le serveur. Le sac à dos habituel du personnage, le coffre au sol et le terrain ne reçoivent pas de prix automatique. Pour un fournisseur standard, la demande de prix cliloc 1043303 est reconnue quelle que soit la langue du client. Les invites de texte système commençant par Type in a price, Enter a price, Enter the price, Entrer le prix ou Entrer le prix sont également prises en charge. Une invitation inconnue est laissée pour réponse manuelle. Les requêtes des serveurs ASCII et Unicode sont prises en charge. Si l'invitation n'est pas arrivée dans les secondes 10, la réponse différée est annulée. Lors d'un transfert de masse, la file d'attente s'arrête également. Les réponses déjà envoyées ne seront pas rappelées. Un autre article TYPE ne reçoit pas de prix. Si MassMove est activé, la prochaine soumission attend que la demande de prix soit traitée ; une demande inconnue ou inappropriée arrête la file d'attente pour éviter de mélanger les éléments. AllPrice() efface les prix en attente et désactive le mode. TerminateAll(), quitter, mourir ou changer de carte réinitialise également le prix automatique. Cette commande ne modifie pas les prix des produits déjà répertoriés.

```csharp
case "allprice":
                    bridge.AllPrice(arguments.Length > 0 ? NumberConversions.ToInt(arguments[0]) : -1,
                        arguments.Length > 1 ? ResolveType(arguments[1]) : 0);
                    break;
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteLegacyManualAlias`.

#### 2. AllPrice

La méthode `AllPrice` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public void AllPrice(int price, int type)
            => Invoke(() => _manager.VendorPricer.Configure(price, type));
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `AllPrice`.

Résultat de la commande externe : Unit : aucune valeur. Activate AllPrice signale la mise sous tension. La ligne sent price rapporte la réponse envoyée, et non l'acceptation du prix confirmée par le serveur.


## Exemples

### Un prix unique pour les articles ultérieurs de tout type

```vb
# Un prix unique pour les articles ultérieurs de tout type
#
# Permet la saisie automatique du prix après avoir placé un article dans l'inventaire de votre
# fournisseur. L'équipe ne transporte pas elle-même d'objets. Activez d’abord le mode, puis
# faites glisser l’élément. Le prix n'est envoyé qu'après une demande correspondante du serveur.
# Le deuxième paramètre filtre le TYPE de l'élément.
#
# Unit : aucune valeur. Activate AllPrice signale la mise sous tension. La ligne sent price
# rapporte la réponse envoyée, et non l'acceptation du prix confirmée par le serveur.

# price=125 - le prix de chaque item dans son intégralité. Il manque type : n’importe quel type
# convient.
# Après le lancement, ajoutez manuellement l'article à l'inventaire de votre fournisseur. Le
# client répondra à une demande de prix avec 125. Chaque article suivant reçoit le même prix
# jusqu'à ce qu'il soit éteint.
# Print ne ressemble qu'à l'action ; Cette procédure en elle-même ne transfère rien.

SUB PriceNewGoods()
    UO.AllPrice(125)
    UO.Print('Drop goods into your vendor inventory')
END SUB
```

**Explication des paramètres et du déroulement:**

- price=125 - le prix de chaque item dans son intégralité. Il manque type : n’importe quel type convient.
- Après le lancement, ajoutez manuellement l'article à l'inventaire de votre fournisseur. Le client répondra à une demande de prix avec 125. Chaque article suivant reçoit le même prix jusqu'à ce qu'il soit éteint.
- Print ne ressemble qu'à l'action ; Cette procédure en elle-même ne transfère rien.

### Prix automatique uniquement pour un type donné

```vb
# Prix automatique uniquement pour un type donné
#
# Permet la saisie automatique du prix après avoir placé un article dans l'inventaire de votre
# fournisseur. L'équipe ne transporte pas elle-même d'objets. Activez d’abord le mode, puis
# faites glisser l’élément. Le prix n'est envoyé qu'après une demande correspondante du serveur.
# Le deuxième paramètre filtre le TYPE de l'élément.
#
# Unit : aucune valeur. Activate AllPrice signale la mise sous tension. La ligne sent price
# rapporte la réponse envoyée, et non l'acceptation du prix confirmée par le serveur.

# salePrice est transmis sous la forme price=250. itemType est transmis sous la forme
# type=0x0F7A, et non serial d'un produit distinct.
# Le prix 250 se réfère à l’ensemble de la pile exposée. La commande ne multiplie pas le prix
# par le nombre d'unités qu'il contient.
# Les autres types restent sans réponse automatique. Pour eux, saisissez le prix manuellement ou
# incluez AllPrice avec un filtre différent.

SUB PriceOnlyOneType()
    VAR itemType = '0x0F7A'
    VAR salePrice = 250
    UO.AllPrice(salePrice, itemType)
END SUB
```

**Explication des paramètres et du déroulement:**

- salePrice est transmis sous la forme price=250. itemType est transmis sous la forme type=0x0F7A, et non serial d'un produit distinct.
- Le prix 250 se réfère à l’ensemble de la pile exposée. La commande ne multiplie pas le prix par le nombre d'unités qu'il contient.
- Les autres types restent sans réponse automatique. Pour eux, saisissez le prix manuellement ou incluez AllPrice avec un filtre différent.

### Afficher explicitement les éléments gratuitement

```vb
# Afficher explicitement les éléments gratuitement
#
# Permet la saisie automatique du prix après avoir placé un article dans l'inventaire de votre
# fournisseur. L'équipe ne transporte pas elle-même d'objets. Activez d’abord le mode, puis
# faites glisser l’élément. Le prix n'est envoyé qu'après une demande correspondante du serveur.
# Le deuxième paramètre filtre le TYPE de l'élément.
#
# Unit : aucune valeur. Activate AllPrice signale la mise sous tension. La ligne sent price
# rapporte la réponse envoyée, et non l'acceptation du prix confirmée par le serveur.

# price=0 — envoie la chaîne 0 au serveur comme prix. Il ne s’agit pas d’annuler le dialogue ou
# de l’arrêter.
# type=0x0F7A limite le prix gratuit à ce type. Le comportement de la vente gratuite dépend des
# règles du serveur.

SUB FreeGoods()
    UO.AllPrice(0, '0x0F7A')
END SUB
```

**Explication des paramètres et du déroulement:**

- price=0 — envoie la chaîne 0 au serveur comme prix. Il ne s’agit pas d’annuler le dialogue ou de l’arrêter.
- type=0x0F7A limite le prix gratuit à ce type. Le comportement de la vente gratuite dépend des règles du serveur.

### Désactiver la tarification automatique

```vb
# Désactiver la tarification automatique
#
# Permet la saisie automatique du prix après avoir placé un article dans l'inventaire de votre
# fournisseur. L'équipe ne transporte pas elle-même d'objets. Activez d’abord le mode, puis
# faites glisser l’élément. Le prix n'est envoyé qu'après une demande correspondante du serveur.
# Le deuxième paramètre filtre le TYPE de l'élément.
#
# Unit : aucune valeur. Activate AllPrice signale la mise sous tension. La ligne sent price
# rapporte la réponse envoyée, et non l'acceptation du prix confirmée par le serveur.

# Aucun argument : le mode est désactivé et les réponses en attente sont supprimées.
# Le prix déjà fixé par le serveur ne change pas. L'utilisateur remplit lui-même la prochaine
# demande de prix.

SUB StopPricing()
    UO.AllPrice()
END SUB
```

**Explication des paramètres et du déroulement:**

- Aucun argument : le mode est désactivé et les réponses en attente sont supprimées.
- Le prix déjà fixé par le serveur ne change pas. L'utilisateur remplit lui-même la prochaine demande de prix.

## Shop lists / Списки покупки и продажи

[Shop lists / Списки покупки и продажи](Shop-Lists)

---

[ru](API-UO-AllPrice) · [en](API-UO-AllPrice-en) · [uk](API-UO-AllPrice-uk) · [de](API-UO-AllPrice-de) · [fr](API-UO-AllPrice-fr) · [it](API-UO-AllPrice-it) · [es](API-UO-AllPrice-es) · [zh-tw](API-UO-AllPrice-zh-tw) · [ja](API-UO-AllPrice-ja) · [ko](API-UO-AllPrice-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
