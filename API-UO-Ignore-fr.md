# UO.Ignore

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Ajoute ou supprime serial à la liste des éléments ignorés de la recherche normale.

## Syntaxe exacte

```text
UO.Ignore(ObjID:Any) -> Unit
UO.Ignore(id:Any, stateValue:Any) -> Unit
UO.Ignore(id:Integer) -> Unit
UO.Ignore(id:String) -> Unit
```

## Paramètres

- `id` — Objet Serial/ID : Integer, chaîne numérique/hex ou alias établi, par exemple "lasttarget". Ce n'est pas graphic/type. Vérifiez l’objet chargé avant d’agir.
- `ObjID` — Objet Serial/ID : Integer, chaîne numérique/hex ou alias établi, par exemple "lasttarget". Ce n'est pas graphic/type. Vérifiez l’objet chargé avant d’agir.
- `stateValue` — Mode optionnel. Le nombre 0 s'éteint, non nul s'allume. Les lignes "off", "false" (insensible à la casse) et exactement "0" sont désactivées ; toute autre ligne inclut. Sans argument de mode - ajoutez.

## Retour

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- Ignore(id) appelle bridge.Ignore(serial), ce qui ajoute serial à State.IgnoredSerials. Ignore(id,stateValue) sélectionne Ignore ou Unignore. Toute chaîne non vide ne peut pas être considérée comme vraie : les mots d'échappement répertoriés sont traités séparément.
- Il s'agit d'un filtre de recherche qui ne masque ni ne supprime un objet. Les filtres nommés de types AddIgnoreList sont stockés séparément.
- Dans le host client normal, ces données viennent de GetPersistentState du manager et sont partagées entre scripts/chat/macros du même monde/profil, pas privées à un script. Un autre processus ou un InjectionRuntimeState explicitement indépendant a un autre état. Le chargement/nettoyage du profil peut le remplacer ; les serial enregistrés doivent être vérifiés dans le monde chargé.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. Ignore

Ajoute ou supprime serial à la liste des éléments ignorés de la recherche normale.

Ignore(id) appelle bridge.Ignore(serial), ce qui ajoute serial à State.IgnoredSerials. Ignore(id,stateValue) sélectionne Ignore ou Unignore. Toute chaîne non vide ne peut pas être considérée comme vraie : les mots d'échappement répertoriés sont traités séparément.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `Ignore`.

#### 2. Ignore

Ignore(id) appelle bridge.Ignore(serial), ce qui ajoute serial à State.IgnoredSerials. Ignore(id,stateValue) sélectionne Ignore ou Unignore. Toute chaîne non vide ne peut pas être considérée comme vraie : les mots d'échappement répertoriés sont traités séparément.

Il s'agit d'un filtre de recherche qui ne masque ni ne supprime un objet. Les filtres nommés de types AddIgnoreList sont stockés séparément.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `Ignore`.

#### 3. Unignore

Il s'agit d'un filtre de recherche qui ne masque ni ne supprime un objet. Les filtres nommés de types AddIgnoreList sont stockés séparément.

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `Unignore`.

Il s'agit d'un filtre de recherche qui ne masque ni ne supprime un objet. Les filtres nommés de types AddIgnoreList sont stockés séparément.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Ajoute ou supprime serial à la liste des éléments ignorés de la recherche normale.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Ajoute ou supprime serial à la liste des éléments ignorés de la recherche normale.

    # Ajoute ou supprime serial à la liste des éléments ignorés de la recherche normale.
    UO.Ignore("lasttarget")
End Sub
```

**Explication des paramètres et du déroulement:**

- Ajoute ou supprime serial à la liste des éléments ignorés de la recherche normale.

### Option explicite

```vb
# Option explicite
#
# Ajoute ou supprime serial à la liste des éléments ignorés de la recherche normale.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Ignore(id) appelle bridge.Ignore(serial), ce qui ajoute serial à State.IgnoredSerials.
    # Ignore(id,stateValue) sélectionne Ignore ou Unignore. Impossible de compter une chaîne non vide
    # vrai : les mots de commutation répertoriés sont traités séparément.

    # Ignore(id) appelle bridge.Ignore(serial), ce qui ajoute serial à State.IgnoredSerials. Ignore(id,stateValue) sélectionne Ignore ou Unignore. Toute chaîne non vide ne peut pas être considérée comme vraie : les mots d'échappement répertoriés sont traités séparément.
    UO.Ignore("lasttarget", "off")
End Sub
```

**Explication des paramètres et du déroulement:**

- Ignore(id) appelle bridge.Ignore(serial), ce qui ajoute serial à State.IgnoredSerials. Ignore(id,stateValue) sélectionne Ignore ou Unignore. Toute chaîne non vide ne peut pas être considérée comme vraie : les mots d'échappement répertoriés sont traités séparément.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Ajoute ou supprime serial à la liste des éléments ignorés de la recherche normale.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Il s'agit d'un filtre de recherche qui ne masque ni ne supprime un objet. Filtres nommés de types AddIgnoreList
    # sont stockés séparément.

    # Il s'agit d'un filtre de recherche qui ne masque ni ne supprime un objet. Les filtres nommés de types AddIgnoreList sont stockés séparément.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.Ignore(id, 1)
        UO.Print(UO.GetIgnoreList())
        UO.Ignore(id, 0)
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- Il s'agit d'un filtre de recherche qui ne masque ni ne supprime un objet. Les filtres nommés de types AddIgnoreList sont stockés séparément.

---

[ru](API-UO-Ignore) · [en](API-UO-Ignore-en) · [uk](API-UO-Ignore-uk) · [de](API-UO-Ignore-de) · [fr](API-UO-Ignore-fr) · [it](API-UO-Ignore-it) · [es](API-UO-Ignore-es) · [zh-tw](API-UO-Ignore-zh-tw) · [ja](API-UO-Ignore-ja) · [ko](API-UO-Ignore-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
