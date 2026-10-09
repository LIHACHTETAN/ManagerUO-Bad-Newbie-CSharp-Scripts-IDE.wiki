# UO.AutoSell

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Crée, met à jour ou supprime une règle de vente automatique dans la liste principale Default du profil actuel Bad Newbie. La commande configure le traitement futur de l'offre NPC-seller ; elle-même ne prononce pas buy/sell, n'ouvre pas le magasin et ne confirme pas la transaction. Procédure complète : [listes des magasins](Shop-Lists).

## Syntaxe exacte

```text
UO.AutoSell(ItemType:Any, ItemColor:Any, Quantity:Any) -> Unit
```

## Paramètres

- `ItemType` — Produit Graphic 0..65535 : par exemple 0x0F7A - Black Pearl, 0x0F51 - poignard. Il ne s'agit pas d'un fournisseur/article serial ou d'un personnage body. Un nombre négatif ou un nombre supérieur à 65535 est rejeté. Ici, le 0xFFFF est un graphic spécifique, pas un masque de tous les produits.
- `ItemColor` — Hue du produit : nombre négatif ou 0xFFFF - n'importe lequel ; 0 - uniquement les articles non peints. Pour un hue exact, utilisez 0..65534. N'utilisez pas de couleurs en dehors de cette plage : une valeur positive est convertie en ushort. Requis.
- `Quantity` — Le nombre d'UNITÉS de marchandises par offre de magasin reçue, et non le nombre de piles ni le solde souhaité dans le sac à dos. Le positif se limite à 65535. 0/negative supprime la règle de correspondance type+color de Default ; il ne s’agit pas de « la quantité totale ». Requis.

## Retour

Unit - aucune valeur. Appelez sur une ligne distincte, sans VAR result = et sans IF. La fin de l'appel signifie la fin de la configuration et non une transaction réussie. S'il n'y a pas de profil ou un graphic invalide, la règle n'est pas créée ; Il n’y a pas de résultat numérique de l’erreur. Vérifiez la transaction réelle par le contenu du sac à dos, l'or et la réponse du serveur.

## Comportement

- Tous les arguments 3 sont obligatoires. Il s'agit d'un paramètre de règle, pas d'une fonction d'attente.
- La clé de règle est graphic et le masque hue dans Default. L'appel répété remplace la quantité et les autres champs de cette règle ; il n’ajoute pas de limite supplémentaire à la précédente. Sans prix/nom, les restrictions précédentes sur ces champs sont supprimées.
- Règle nouvelle/mise à jour Enabled=true. Le commutateur général d'achat/vente est défini en fonction de la présence de règles et le profil est enregistré. La liste Default désactivée elle-même n'est pas automatiquement activée : le mode général et la liste doivent être activés dans les paramètres. Les autres listes nommées ne sont pas modifiées.
- Le traitement commence lorsqu'une liste de marchandises arrive. La limite est dépensée au total sur les lignes correspondant à une règle. Pour chaque position, la première règle activée correspondante est utilisée. La réouverture du magasin donne une nouvelle offre et une nouvelle limite tant que la règle est active.
- Fonctionne dans Full avec Bad Newbie ; dans Classic, cette automatisation est désactivée. Ne remplacez pas le nom NPC ou le nom de la liste enregistrée dans les paramètres. [AutoBuyEx](API-UO-AutoBuyEx-fr) ajoute des filtres prix/nom lors de l'achat ; [ClearShopList](API-UO-ClearShopList-fr) réinitialise entièrement les deux automatisations.

### Fonctions internes : séquence d'exécution

La mise en œuvre de ce moteur est décrite ci-dessous. Les noms de méthodes internes ne sont pas des commandes BASIC supplémentaires.

#### 1. ExecuteClientApiCompatibility

Lit les arguments de position et les transmet à SetAutoBuyRule ou SetAutoSellRule.

Le script renvoie Unit ; la parole et l’anticipation ne sont pas évoquées.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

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

### Autoriser la vente d'un poignard

```vb
SUB Main()
    # Vérifiez le produit avant de l'allumer : la règle est enregistrée dans le profil.
    UO.AutoSell(0x0F51, -1, 1)
    # Ouvrez maintenant Sell de NPC, qui achète cet article.
END SUB
```

**Explication des paramètres et du déroulement:**

- 0x0F51 - Dague graphic, n'importe quel hue, 1 - une par offre. L'équipe ne sélectionne pas un serial spécifique et ne teste pas l'utilité/valeur de l'article. Sélectionnez le type/color exact de votre article.

### Vendez uniquement des robes d'une certaine couleur

```vb
SUB Main()
    # Robes Graphic, exactes hue 0x0044, jusqu'à unités 5 par offre.
    UO.AutoSell(0x1F03, 0x0044, 5)
    # Ouvrez Sell ; la robe d'un autre hue ne correspond pas à cette règle.
END SUB
```

**Explication des paramètres et du déroulement:**

- 0x1F03 est un exemple de robe graphic standard, 0x0044 est un exemple de hue. Remplacez les deux par votre produit. 5 - unités, pas prix ; le prix minimum et les paramètres de nom Sell/AutoSell ne sont pas acceptés. Le serveur doit inclure l'article dans l'offre de vente.

### Désactivez deux types de ventes avant d'accéder à NPC

```vb
SUB RemoveSaleRule(itemType, hue)
    # Un compte de zéro supprime exactement la règle de correspondance.
    UO.AutoSell(itemType, hue, 0)
END SUB

SUB Main()
    RemoveSaleRule(0x0F51, -1)     # Dagues de n’importe quel hue.
    RemoveSaleRule(0x1F03, 0x0044) # Seule la couleur spécifiée de la robe.
END SUB
```

**Explication des paramètres et du déroulement:**

- Le nom de la procédure est arbitraire ; itemType et hue sont ses paramètres. Les autres règles, achats et listes nommées personnalisées sont conservées. Si une autre liste activée vend également ces articles, désactivez la règle correspondante via les paramètres.

## Shop lists / Списки покупки и продажи

[Shop lists / Списки покупки и продажи](Shop-Lists)

---

[ru](API-UO-AutoSell) · [en](API-UO-AutoSell-en) · [uk](API-UO-AutoSell-uk) · [de](API-UO-AutoSell-de) · [fr](API-UO-AutoSell-fr) · [it](API-UO-AutoSell-it) · [es](API-UO-AutoSell-es) · [zh-tw](API-UO-AutoSell-zh-tw) · [ja](API-UO-AutoSell-ja) · [ko](API-UO-AutoSell-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
