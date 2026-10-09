# UO.SetMulPath

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Enregistre la chaîne de chemin mulPath dans runtime.

## Syntaxe exacte

```text
UO.SetMulPath(pathValue:Any) -> Unit
```

## Paramètres

- `pathValue` — Texte via ToString ; enregistré comme transmis.

## Retour

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- Attribue mulPath = ToString ou une chaîne vide. Le fichier ne s'ouvre pas, les données cartographiques ne sont pas rechargées et la disponibilité du chemin n'est pas vérifiée par cette fonction.
- Il s'agit du stockage compatibility du runtime actuel. Il n'y a aucun consommateur dans le projet private mulPath/showZ ; le changement ne réinitialise pas le assets et ne modifie pas l'affichage de l'altitude.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. SetMulPath

Enregistre la chaîne de chemin mulPath dans runtime.

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `SetMulPath`.

Il s'agit du stockage compatibility du runtime actuel. Il n'y a aucun consommateur dans le projet private mulPath/showZ ; le changement ne réinitialise pas le assets et ne modifie pas l'affichage de l'altitude.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Enregistre la chaîne de chemin mulPath dans runtime.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Enregistre la chaîne de chemin mulPath dans runtime.

    # Enregistre la chaîne de chemin mulPath dans runtime.
    UO.SetMulPath("C:\Ultima Online")
End Sub
```

**Explication des paramètres et du déroulement:**

- Enregistre la chaîne de chemin mulPath dans runtime.

### Option explicite

```vb
# Option explicite
#
# Enregistre la chaîne de chemin mulPath dans runtime.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Attribue mulPath = ToString ou une chaîne vide. Le fichier ne s'ouvre pas, les données de la carte ne s'ouvrent pas
    # sont redémarrés et la disponibilité du chemin n'est pas vérifiée par cette fonction.

    # Attribue mulPath = ToString ou une chaîne vide. Le fichier ne s'ouvre pas, les données cartographiques ne sont pas rechargées et la disponibilité du chemin n'est pas vérifiée par cette fonction.
    UO.SetMulPath("")
End Sub
```

**Explication des paramètres et du déroulement:**

- Attribue mulPath = ToString ou une chaîne vide. Le fichier ne s'ouvre pas, les données cartographiques ne sont pas rechargées et la disponibilité du chemin n'est pas vérifiée par cette fonction.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Enregistre la chaîne de chemin mulPath dans runtime.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Il s'agit du stockage compatibility du runtime actuel. Il n'y a aucun consommateur dans le projet private
    # mulPath/showZ ; le changement ne réinitialise pas le assets ni ne modifie l'affichage de l'altitude.

    # Il s'agit du stockage compatibility du runtime actuel. Il n'y a aucun consommateur dans le projet private mulPath/showZ ; le changement ne réinitialise pas le assets et ne modifie pas l'affichage de l'altitude.
    ApplyValue("C:\Ultima Online")
End Sub

Sub ApplyValue(value)
    # value est transmis sans recherche d'objets cachés
    UO.SetMulPath(value)
End Sub
```

**Explication des paramètres et du déroulement:**

- Il s'agit du stockage compatibility du runtime actuel. Il n'y a aucun consommateur dans le projet private mulPath/showZ ; le changement ne réinitialise pas le assets et ne modifie pas l'affichage de l'altitude.

---

[ru](API-UO-SetMulPath) · [en](API-UO-SetMulPath-en) · [uk](API-UO-SetMulPath-uk) · [de](API-UO-SetMulPath-de) · [fr](API-UO-SetMulPath-fr) · [it](API-UO-SetMulPath-it) · [es](API-UO-SetMulPath-es) · [zh-tw](API-UO-SetMulPath-zh-tw) · [ja](API-UO-SetMulPath-ja) · [ko](API-UO-SetMulPath-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
