# UO.SetShowZ

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Modifie le drapeau local showZ runtime.

## Syntaxe exacte

```text
UO.SetShowZ(stateValue:Any) -> Unit
```

## Paramètres

- `stateValue` — 0 s'éteint ; tout entier non nul inclut.

## Retour

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- Attribue à showZ la valeur de 0 ou 1 après NumberConversions.ToInt. Cette fonction elle-même ne modifie pas les coordonnées et n'envoie pas le paquet.
- Il s'agit du stockage compatibility du runtime actuel. Il n'y a aucun consommateur dans le projet private mulPath/showZ ; le changement ne réinitialise pas le assets et ne modifie pas l'affichage de l'altitude.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. SetShowZ

Modifie le drapeau local showZ runtime.

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `SetShowZ`.

Il s'agit du stockage compatibility du runtime actuel. Il n'y a aucun consommateur dans le projet private mulPath/showZ ; le changement ne réinitialise pas le assets et ne modifie pas l'affichage de l'altitude.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Modifie le drapeau local showZ runtime.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Modifie le drapeau local showZ runtime.

    # Modifie le drapeau local showZ runtime.
    UO.SetShowZ(1)
End Sub
```

**Explication des paramètres et du déroulement:**

- Modifie le drapeau local showZ runtime.

### Option explicite

```vb
# Option explicite
#
# Modifie le drapeau local showZ runtime.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Attribue à showZ la valeur de 0 ou 1 après NumberConversions.ToInt. Cette fonction elle-même n'est pas
    # change de coordonnées et n'envoie pas le paquet.

    # Attribue à showZ la valeur de 0 ou 1 après NumberConversions.ToInt. Cette fonction elle-même ne modifie pas les coordonnées et n'envoie pas le paquet.
    UO.SetShowZ(0)
End Sub
```

**Explication des paramètres et du déroulement:**

- Attribue à showZ la valeur de 0 ou 1 après NumberConversions.ToInt. Cette fonction elle-même ne modifie pas les coordonnées et n'envoie pas le paquet.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Modifie le drapeau local showZ runtime.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Il s'agit du stockage compatibility du runtime actuel. Il n'y a aucun consommateur dans le projet private
    # mulPath/showZ ; le changement ne réinitialise pas le assets ni ne modifie l'affichage de l'altitude.

    # Il s'agit du stockage compatibility du runtime actuel. Il n'y a aucun consommateur dans le projet private mulPath/showZ ; le changement ne réinitialise pas le assets et ne modifie pas l'affichage de l'altitude.
    ApplyValue(1)
End Sub

Sub ApplyValue(value)
    # value est transmis sans recherche d'objets cachés
    UO.SetShowZ(value)
End Sub
```

**Explication des paramètres et du déroulement:**

- Il s'agit du stockage compatibility du runtime actuel. Il n'y a aucun consommateur dans le projet private mulPath/showZ ; le changement ne réinitialise pas le assets et ne modifie pas l'affichage de l'altitude.

---

[ru](API-UO-SetShowZ) · [en](API-UO-SetShowZ-en) · [uk](API-UO-SetShowZ-uk) · [de](API-UO-SetShowZ-de) · [fr](API-UO-SetShowZ-fr) · [it](API-UO-SetShowZ-it) · [es](API-UO-SetShowZ-es) · [zh-tw](API-UO-SetShowZ-zh-tw) · [ja](API-UO-SetShowZ-ja) · [ko](API-UO-SetShowZ-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
