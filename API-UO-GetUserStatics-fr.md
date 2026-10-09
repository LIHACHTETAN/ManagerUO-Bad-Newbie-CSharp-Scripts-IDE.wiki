# UO.GetUserStatics

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit state.UserStatics.

## Syntaxe exacte

```text
UO.GetUserStatics() -> Any
```

## Paramètres

Aucun paramètre.

## Retour

Lignes Array [id, serializedText], triées par id. Chaque id - Integer, serializedText - String ; un dictionnaire vide donne un tableau vide.

## Comportement

- Lit state.UserStatics. La notation géométrique est stockée sous la forme "graphic|x|y|z|hue|map" ; les anciennes entrées de texte AddUserStatic peuvent avoir un format différent. Il s'agit d'entrées d'utilisateurs locaux, et non de toutes les cartes statiques.
- Lit l’état local actuel. Il n'y a pas de package, target et mise à jour automatique ; les lectures individuelles peuvent voir différents états.
- Dans le host client normal, ces données viennent de GetPersistentState du manager et sont partagées entre scripts/chat/macros du même monde/profil, pas privées à un script. Un autre processus ou un InjectionRuntimeState explicitement indépendant a un autre état. Le chargement/nettoyage du profil peut le remplacer ; les serial enregistrés doivent être vérifiés dans le monde chargé.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. GetUserStatics

Lit state.UserStatics.

Lignes Array [id, serializedText], triées par id. Chaque id - Integer, serializedText - String ; un dictionnaire vide donne un tableau vide.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `GetUserStatics`.

Lit l’état local actuel. Il n'y a pas de package, target et mise à jour automatique ; les lectures individuelles peuvent voir différents états.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Lit state.UserStatics.
#
# Lignes Array [id, serializedText], triées par id. Chaque id - Integer, serializedText -
# String; un dictionnaire vide donne un tableau vide.

Sub Main()
    # Lit state.UserStatics.

    # Lit state.UserStatics.
    Dim records = UO.GetUserStatics()
    UO.Print(UO.GetArrayLength(records))
End Sub
```

**Explication des paramètres et du déroulement:**

- Lit state.UserStatics.

### Option explicite

```vb
# Option explicite
#
# Lit state.UserStatics.
#
# Lignes Array [id, serializedText], triées par id. Chaque id - Integer, serializedText -
# String; un dictionnaire vide donne un tableau vide.

Sub Main()
    # Lit state.UserStatics. La notation géométrique est stockée sous la forme "graphic|x|y|z|hue|map" ; vieux
    # Les entrées de texte AddUserStatic peuvent avoir un format différent. Ce sont des utilisateurs locaux
    # enregistrements, pas toutes les cartes statiques.

    # Lit state.UserStatics. La notation géométrique est stockée sous la forme "graphic|x|y|z|hue|map" ; les anciennes entrées de texte AddUserStatic peuvent avoir un format différent. Il s'agit d'entrées d'utilisateurs locaux, et non de toutes les cartes statiques.
    Dim records = UO.GetUserStatics()
    If UO.GetArrayLength(records) > 0 Then
        UO.Print(records[0][0])
        UO.Print(records[0][1])
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- Lit state.UserStatics. La notation géométrique est stockée sous la forme "graphic|x|y|z|hue|map" ; les anciennes entrées de texte AddUserStatic peuvent avoir un format différent. Il s'agit d'entrées d'utilisateurs locaux, et non de toutes les cartes statiques.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Lit state.UserStatics.
#
# Lignes Array [id, serializedText], triées par id. Chaque id - Integer, serializedText -
# String; un dictionnaire vide donne un tableau vide.

Sub Main()
    # Lit l’état local actuel. Il n'y a pas de package, target et mise à jour automatique ; séparé
    # les lectures peuvent voir différents états.

    # Lit l’état local actuel. Il n'y a pas de package, target et mise à jour automatique ; les lectures individuelles peuvent voir différents états.
    Dim before = UO.GetUserStatics()
    UO.Wait(500)
    Dim after = UO.GetUserStatics()
    UO.Print(before)
    UO.Print(after)
End Sub
```

**Explication des paramètres et du déroulement:**

- Lit l’état local actuel. Il n'y a pas de package, target et mise à jour automatique ; les lectures individuelles peuvent voir différents états.

---

[ru](API-UO-GetUserStatics) · [en](API-UO-GetUserStatics-en) · [uk](API-UO-GetUserStatics-uk) · [de](API-UO-GetUserStatics-de) · [fr](API-UO-GetUserStatics-fr) · [it](API-UO-GetUserStatics-it) · [es](API-UO-GetUserStatics-es) · [zh-tw](API-UO-GetUserStatics-zh-tw) · [ja](API-UO-GetUserStatics-ja) · [ko](API-UO-GetUserStatics-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
