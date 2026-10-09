# UO.Version

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Imprime le nom du produit et la version runtime.

## Syntaxe exacte

```text
UO.Version() -> Unit
```

## Paramètres

Aucun paramètre.

## Retour

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- ExecuteLegacyManualAlias produit bridge.RuntimeProductName et bridge.RuntimeProductVersion via SystemMessage. Il s'agit d'une chaîne de journal et non du numéro de version renvoyé.
- Modifie ou affiche uniquement les données locales spécifiées. Cette commande n'a pas de confirmation du serveur.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteLegacyManualAlias

Imprime le nom du produit et la version runtime.

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteLegacyManualAlias`.

Modifie ou affiche uniquement les données locales spécifiées. Cette commande n'a pas de confirmation du serveur.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Imprime le nom du produit et la version runtime.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Imprime le nom du produit et la version runtime.

    # Imprime le nom du produit et la version runtime.
    UO.Version()
End Sub
```

**Explication des paramètres et du déroulement:**

- Imprime le nom du produit et la version runtime.

### Option explicite

```vb
# Option explicite
#
# Imprime le nom du produit et la version runtime.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Sorties ExecuteLegacyManualAlias bridge.RuntimeProductName et bridge.RuntimeProductVersion
    # via SystemMessage. Il s'agit d'une chaîne de journal et non du numéro de version renvoyé.

    # ExecuteLegacyManualAlias produit bridge.RuntimeProductName et bridge.RuntimeProductVersion via SystemMessage. Il s'agit d'une chaîne de journal et non du numéro de version renvoyé.
    UO.Version()
    UO.Help()
End Sub
```

**Explication des paramètres et du déroulement:**

- ExecuteLegacyManualAlias produit bridge.RuntimeProductName et bridge.RuntimeProductVersion via SystemMessage. Il s'agit d'une chaîne de journal et non du numéro de version renvoyé.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Imprime le nom du produit et la version runtime.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Modifie ou affiche uniquement les données locales spécifiées. Confirmation du serveur à partir de ceci
    # il n'y a pas d'équipe.

    # Modifie ou affiche uniquement les données locales spécifiées. Cette commande n'a pas de confirmation du serveur.
    UO.Version()
    UO.Print(UO.GetUserCodepage())
End Sub
```

**Explication des paramètres et du déroulement:**

- Modifie ou affiche uniquement les données locales spécifiées. Cette commande n'a pas de confirmation du serveur.

---

[ru](API-UO-Version) · [en](API-UO-Version-en) · [uk](API-UO-Version-uk) · [de](API-UO-Version-de) · [fr](API-UO-Version-fr) · [it](API-UO-Version-it) · [es](API-UO-Version-es) · [zh-tw](API-UO-Version-zh-tw) · [ja](API-UO-Version-ja) · [ko](API-UO-Version-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
