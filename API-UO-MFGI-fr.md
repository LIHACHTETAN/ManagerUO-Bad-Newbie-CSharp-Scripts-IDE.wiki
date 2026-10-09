# UO.MFGI

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Imprime la liste actuelle des résultats de recherche.

## Syntaxe exacte

```text
UO.MFGI() -> Unit
```

## Paramètres

Aucun paramètre.

## Retour

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- ExecuteLegacyManualAlias lit GetFoundItems, formate chaque serial en 0xXXXXXXXX et concatène les lignes avec le délimiteur " | ". Aucune nouvelle recherche n'est effectuée ; une liste vide donne une chaîne vide.
- Modifie ou affiche uniquement les données locales spécifiées. Cette commande n'a pas de confirmation du serveur.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteLegacyManualAlias

Imprime la liste actuelle des résultats de recherche.

ExecuteLegacyManualAlias lit GetFoundItems, formate chaque serial en 0xXXXXXXXX et concatène les lignes avec le délimiteur " | ". Aucune nouvelle recherche n'est effectuée ; une liste vide donne une chaîne vide.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteLegacyManualAlias`.

#### 2. GetFoundItems

ExecuteLegacyManualAlias lit GetFoundItems, formate chaque serial en 0xXXXXXXXX et concatène les lignes avec le délimiteur " | ". Aucune nouvelle recherche n'est effectuée ; une liste vide donne une chaîne vide.

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetFoundItems`.

Modifie ou affiche uniquement les données locales spécifiées. Cette commande n'a pas de confirmation du serveur.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Imprime la liste actuelle des résultats de recherche.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Imprime la liste actuelle des résultats de recherche.

    # Imprime la liste actuelle des résultats de recherche.
    UO.MFGI()
End Sub
```

**Explication des paramètres et du déroulement:**

- Imprime la liste actuelle des résultats de recherche.

### Option explicite

```vb
# Option explicite
#
# Imprime la liste actuelle des résultats de recherche.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # ExecuteLegacyManualAlias lit GetFoundItems, formate chaque serial en 0xXXXXXXXX et
    # joint les lignes avec le délimiteur " | ". Aucune nouvelle recherche n'est effectuée ; la liste vide donne du vide
    # ligne.

    # ExecuteLegacyManualAlias lit GetFoundItems, formate chaque serial en 0xXXXXXXXX et concatène les lignes avec le délimiteur " | ". Aucune nouvelle recherche n'est effectuée ; une liste vide donne une chaîne vide.
    UO.FindType("0x0E21")
    UO.MFGI()
End Sub
```

**Explication des paramètres et du déroulement:**

- ExecuteLegacyManualAlias lit GetFoundItems, formate chaque serial en 0xXXXXXXXX et concatène les lignes avec le délimiteur " | ". Aucune nouvelle recherche n'est effectuée ; une liste vide donne une chaîne vide.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Imprime la liste actuelle des résultats de recherche.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Modifie ou affiche uniquement les données locales spécifiées. Confirmation du serveur à partir de ceci
    # il n'y a pas d'équipe.

    # Modifie ou affiche uniquement les données locales spécifiées. Cette commande n'a pas de confirmation du serveur.
    UO.MFGI()
    UO.Print(UO.GetArrayLength(UO.GetFoundItems()))
End Sub
```

**Explication des paramètres et du déroulement:**

- Modifie ou affiche uniquement les données locales spécifiées. Cette commande n'a pas de confirmation du serveur.

---

[ru](API-UO-MFGI) · [en](API-UO-MFGI-en) · [uk](API-UO-MFGI-uk) · [de](API-UO-MFGI-de) · [fr](API-UO-MFGI-fr) · [it](API-UO-MFGI-it) · [es](API-UO-MFGI-es) · [zh-tw](API-UO-MFGI-zh-tw) · [ja](API-UO-MFGI-ja) · [ko](API-UO-MFGI-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
