# UO.Shop

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Imprime une liste locale des lignes commerciales.

## Syntaxe exacte

```text
UO.Shop() -> Unit
```

## Paramètres

Aucun paramètre.

## Retour

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- ExecuteLegacyManualAlias lit bridge.GetShopList et concatène les lignes via " | " pour SystemMessage. Le menu vendeur ne s'ouvre pas, l'achat/vente ne s'effectue pas.
- Modifie ou affiche uniquement les données locales spécifiées. Cette commande n'a pas de confirmation du serveur.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteLegacyManualAlias

Imprime une liste locale des lignes commerciales.

ExecuteLegacyManualAlias lit bridge.GetShopList et concatène les lignes via " | " pour SystemMessage. Le menu vendeur ne s'ouvre pas, l'achat/vente ne s'effectue pas.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteLegacyManualAlias`.

#### 2. GetShopList

ExecuteLegacyManualAlias lit bridge.GetShopList et concatène les lignes via " | " pour SystemMessage. Le menu vendeur ne s'ouvre pas, l'achat/vente ne s'effectue pas.

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetShopList`.

Modifie ou affiche uniquement les données locales spécifiées. Cette commande n'a pas de confirmation du serveur.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Imprime une liste locale des lignes commerciales.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Imprime une liste locale des lignes commerciales.

    # Imprime une liste locale des lignes commerciales.
    UO.Shop()
End Sub
```

**Explication des paramètres et du déroulement:**

- Imprime une liste locale des lignes commerciales.

### Option explicite

```vb
# Option explicite
#
# Imprime une liste locale des lignes commerciales.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # ExecuteLegacyManualAlias lit bridge.GetShopList et concatène les lignes via " | " pour
    # SystemMessage. Le menu vendeur ne s'ouvre pas, l'achat/vente ne s'effectue pas.

    # ExecuteLegacyManualAlias lit bridge.GetShopList et concatène les lignes via " | " pour SystemMessage. Le menu vendeur ne s'ouvre pas, l'achat/vente ne s'effectue pas.
    UO.Shop()
    UO.Print(UO.GetArrayLength(UO.GetShopList()))
End Sub
```

**Explication des paramètres et du déroulement:**

- ExecuteLegacyManualAlias lit bridge.GetShopList et concatène les lignes via " | " pour SystemMessage. Le menu vendeur ne s'ouvre pas, l'achat/vente ne s'effectue pas.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Imprime une liste locale des lignes commerciales.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Modifie ou affiche uniquement les données locales spécifiées. Confirmation du serveur à partir de ceci
    # il n'y a pas d'équipe.

    # Modifie ou affiche uniquement les données locales spécifiées. Cette commande n'a pas de confirmation du serveur.
    UO.Shop()
    UO.TextOpen()
    UO.TextPrint("Shop list was printed in the journal")
End Sub
```

**Explication des paramètres et du déroulement:**

- Modifie ou affiche uniquement les données locales spécifiées. Cette commande n'a pas de confirmation du serveur.

---

[ru](API-UO-Shop) · [en](API-UO-Shop-en) · [uk](API-UO-Shop-uk) · [de](API-UO-Shop-de) · [fr](API-UO-Shop-fr) · [it](API-UO-Shop-it) · [es](API-UO-Shop-es) · [zh-tw](API-UO-Shop-zh-tw) · [ja](API-UO-Shop-ja) · [ko](API-UO-Shop-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
