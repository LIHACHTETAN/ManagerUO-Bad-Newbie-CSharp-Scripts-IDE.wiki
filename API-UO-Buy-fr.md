# UO.Buy

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Crée, met à jour ou supprime une règle d'achat automatique dans la liste principale Default du profil actuel Bad Newbie. La commande configure le traitement futur de l'offre NPC-seller ; elle-même ne prononce pas buy/sell, n'ouvre pas le magasin et ne confirme pas la transaction. Procédure complète : [listes des magasins](Shop-Lists).

## Syntaxe exacte

```text
UO.Buy(type:Any) -> Unit
UO.Buy(type:Any, color:Any) -> Unit
UO.Buy(type:Any, color:Any, quantity:Any) -> Unit
UO.Buy(type:Any, color:Any, quantity:Any, maxPrice:Any) -> Unit
UO.Buy(type:Any, color:Any, quantity:Any, maxPrice:Any, name:Any) -> Unit
```

## Paramètres

- `type` — Produit Graphic 0..65535 : par exemple 0x0F7A - Black Pearl, 0x0F51 - poignard. Il ne s'agit pas d'un fournisseur/article serial ou d'un personnage body. Un nombre négatif ou un nombre supérieur à 65535 est rejeté. Ici, le 0xFFFF est un graphic spécifique, pas un masque de tous les produits.
- `color` — Hue du produit : nombre négatif ou 0xFFFF - n'importe lequel ; 0 - uniquement les articles non peints. Pour un hue exact, utilisez 0..65534. N'utilisez pas de couleurs en dehors de cette plage : une valeur positive est convertie en ushort. -1 par défaut.
- `quantity` — Le nombre d'UNITÉS de marchandises par offre de magasin reçue, et non le nombre de piles ni le solde souhaité dans le sac à dos. Le positif se limite à 65535. 0/negative supprime la règle de correspondance type+color de Default ; il ne s’agit pas de « la quantité totale ». 1 par défaut.
- `maxPrice` — Prix maximum d’UNE unité, et non de la totalité de la transaction. 0/négatif – pas de prix plafond. Les produits dont le prix dépasse la limite positive sont autorisés. Le prix n'est ni échangé ni modifié sur le serveur. La valeur par défaut est 0.
- `name` — Sous-chaîne du nom PRODUIT, insensible à la casse ; les espaces de bord sont supprimés, ligne vide - pas de filtre. Il ne s'agit pas du nom du vendeur ni du nom de l'annonce. Par exemple, "Black Pearl" vérifie le texte de la position du magasin si le serveur a envoyé exactement ce nom. La valeur par défaut est une chaîne vide.

## Retour

Unit - aucune valeur. Appelez sur une ligne distincte, sans VAR result = et sans IF. La fin de l'appel signifie la fin de la configuration et non une transaction réussie. S'il n'y a pas de profil ou un graphic invalide, la règle n'est pas créée ; Il n’y a pas de résultat numérique de l’erreur. Vérifiez la transaction réelle par le contenu du sac à dos, l'or et la réponse du serveur.

## Comportement

- Buy accepte les arguments 1 à 5 ; manquant à droite color=-1, quantity=1, maxPrice=0, name="".
- La clé de règle est graphic et le masque hue dans Default. L'appel répété remplace la quantité et les autres champs de cette règle ; il n’ajoute pas de limite supplémentaire à la précédente. Sans prix/nom, les restrictions précédentes sur ces champs sont supprimées.
- Règle nouvelle/mise à jour Enabled=true. Le commutateur général d'achat/vente est défini en fonction de la présence de règles et le profil est enregistré. La liste Default désactivée elle-même n'est pas automatiquement activée : le mode général et la liste doivent être activés dans les paramètres. Les autres listes nommées ne sont pas modifiées.
- Le traitement commence lorsqu'une liste de marchandises arrive. La limite est dépensée au total sur les lignes correspondant à une règle. Pour chaque position, la première règle activée correspondante est utilisée. La réouverture du magasin donne une nouvelle offre et une nouvelle limite tant que la règle est active.
- Fonctionne dans Full avec Bad Newbie ; dans Classic, cette automatisation est désactivée. Ne remplacez pas le nom NPC ou le nom de la liste enregistrée dans les paramètres. [AutoBuyEx](API-UO-AutoBuyEx-fr) ajoute des filtres prix/nom lors de l'achat ; [ClearShopList](API-UO-ClearShopList-fr) réinitialise entièrement les deux automatisations.

### Fonctions internes : séquence d'exécution

La mise en œuvre de ce moteur est décrite ci-dessous. Les noms de méthodes internes ne sont pas des commandes BASIC supplémentaires.

#### 1. ExecuteLegacyManualAlias

Lit les arguments de position et les transmet à SetAutoBuyRule ou SetAutoSellRule.

Le script renvoie Unit ; la parole et l’anticipation ne sont pas évoquées.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 2. SetAutoShopRule

Trouve la règle correspondante Default, la met à jour/supprime, enregistre le profil.

La quantité <=0 supprime, >0 inclut la règle.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `SetAutoShopRule`.

#### 3. SelectVendorItems

Plus tard, les chaînes reçues de NPC correspondent aux règles activées par rapport à la limite totale par règle.

Sélectionne serial et la quantité à demander ; le résultat de la transaction est déterminé par le serveur.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/BackNewbieAutomationManager.cs`; функция `SelectVendorItems`.

La configuration et la transaction ultérieure sont des étapes différentes. Le script ci-dessous n'attend pas le résultat factice Buy/Sell.


## Exemples

### Préparer l'achat d'une unité de réactif

```vb
SUB Main()
    # Norme type Black Pearl ; l'équipe maintient la règle.
    UO.Buy(0x0F7A)
    # Allez maintenant sur NPC et ouvrez Buy via son menu/discours.
    # La fin du script ne supprime pas la règle du profil.
END SUB
```

**Explication des paramètres et du déroulement:**

- 0x0F7A - Réactif graphic, pas ID NPC. Quantité - 1 ; couleur - n'importe laquelle. Aucun prix plafond n’est spécifié dans ce formulaire. Le script lui-même ne dit rien et n'ouvre pas la boutique. La règle continue de s'appliquer aux phrases suivantes jusqu'à ce que vous la modifiiez/désactiviez.

### Configurer un approvisionnement en réactifs pour une offre de magasin

```vb
SUB Main()
    # Exactement hue 0, limitez les unités 20 au total pour les lignes appropriées.
    UO.Buy(0x0F7A, 0, 20, 5, "Black Pearl")
    # Pour échanger, ouvrez Buy ; puis vérifiez l'or et le sac à dos.
END SUB
```

**Explication des paramètres et du déroulement:**

- 20 - maximum en une seule réponse du magasin, et non « apporter la quantité à 20 ». 5 est le prix unitaire, "Black Pearl" est une sous-chaîne du nom du produit. Si le serveur appelle le réactif différemment, modifiez le filtre ou transmettez "". Le manque de biens, d'argent et les règles du serveur déterminent le résultat.

### Supprimer les règles sélectionnées sans réinitialiser les listes restantes

```vb
SUB DisableReagentRule(itemType)
    # 0 — supprimez la règle de ce type avec un masque de n'importe quel hue.
    UO.Buy(itemType, -1, 0)
END SUB

SUB Main()
    DisableReagentRule(0x0F7A) # Black Pearl.
    DisableReagentRule(0x0F84) # Garlic.
END SUB
```

**Explication des paramètres et du déroulement:**

- L'assistant accepte graphic. Seules les règles Default avec AnyHue sont supprimées ; les règles individuelles hue=0 sont conservées. Cela n'annule pas une transaction déjà envoyée au serveur. Pour supprimer une couleur exacte, transmettez le même hue avec lequel vous avez créé la règle.

## Shop lists / Списки покупки и продажи

[Shop lists / Списки покупки и продажи](Shop-Lists)

---

[ru](API-UO-Buy) · [en](API-UO-Buy-en) · [uk](API-UO-Buy-uk) · [de](API-UO-Buy-de) · [fr](API-UO-Buy-fr) · [it](API-UO-Buy-it) · [es](API-UO-Buy-es) · [zh-tw](API-UO-Buy-zh-tw) · [ja](API-UO-Buy-ja) · [ko](API-UO-Buy-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
