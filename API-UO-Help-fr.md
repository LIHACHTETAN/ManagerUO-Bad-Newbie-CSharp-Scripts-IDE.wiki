# UO.Help

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Affiche un indice local sur Basic IDE.

## Syntaxe exacte

```text
UO.Help() -> Unit
```

## Paramètres

Aucun paramètre.

## Retour

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- ExecuteLegacyManualAlias imprime une ligne sur UO.*, le préfixe de discussion configuré et Options > Basic IDE > Manual via SystemMessage. Aucune demande d'aide n'est envoyée au serveur.
- Modifie ou affiche uniquement les données locales spécifiées. Cette commande n'a pas de confirmation du serveur.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteLegacyManualAlias

Affiche un indice local sur Basic IDE.

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteLegacyManualAlias`.

Modifie ou affiche uniquement les données locales spécifiées. Cette commande n'a pas de confirmation du serveur.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Affiche un indice local sur Basic IDE.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Affiche un indice local sur Basic IDE.

    # Affiche un indice local sur Basic IDE.
    UO.Help()
End Sub
```

**Explication des paramètres et du déroulement:**

- Affiche un indice local sur Basic IDE.

### Option explicite

```vb
# Option explicite
#
# Affiche un indice local sur Basic IDE.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # ExecuteLegacyManualAlias imprime une ligne sur UO.*, le préfixe de discussion configuré et Options > Basic
    # IDE > Manual via SystemMessage. Aucune demande d'aide n'est envoyée au serveur.

    # ExecuteLegacyManualAlias imprime une ligne sur UO.*, le préfixe de discussion configuré et Options > Basic IDE > Manual via SystemMessage. Aucune demande d'aide n'est envoyée au serveur.
    UO.Help()
    UO.OpenIDE()
End Sub
```

**Explication des paramètres et du déroulement:**

- ExecuteLegacyManualAlias imprime une ligne sur UO.*, le préfixe de discussion configuré et Options > Basic IDE > Manual via SystemMessage. Aucune demande d'aide n'est envoyée au serveur.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Affiche un indice local sur Basic IDE.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Modifie ou affiche uniquement les données locales spécifiées. Confirmation du serveur à partir de ceci
    # il n'y a pas d'équipe.

    # Modifie ou affiche uniquement les données locales spécifiées. Cette commande n'a pas de confirmation du serveur.
    UO.Help()
    UO.Print("Options > Basic IDE > Manual")
End Sub
```

**Explication des paramètres et du déroulement:**

- Modifie ou affiche uniquement les données locales spécifiées. Cette commande n'a pas de confirmation du serveur.

---

[ru](API-UO-Help) · [en](API-UO-Help-en) · [uk](API-UO-Help-uk) · [de](API-UO-Help-de) · [fr](API-UO-Help-fr) · [it](API-UO-Help-it) · [es](API-UO-Help-es) · [zh-tw](API-UO-Help-zh-tw) · [ja](API-UO-Help-ja) · [ko](API-UO-Help-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
