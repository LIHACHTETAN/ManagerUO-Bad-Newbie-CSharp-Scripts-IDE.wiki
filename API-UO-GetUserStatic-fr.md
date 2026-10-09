# UO.GetUserStatic

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit un enregistrement static utilisateur enregistré.

## Syntaxe exacte

```text
UO.GetUserStatic(id:Any) -> String
```

## Paramètres

- `id` — Integer ID, reçu AddUserStatic ; pas le graphic/type et pas le serial du monde.

## Retour

String - enregistrement sérialisé enregistré ; inconnu ID donne une chaîne vide.

## Comportement

- state.UserStatics.TryGetValue renvoie la chaîne sans l'analyser. Notation géométrique - "graphic|x|y|z|hue|map" ; les anciennes entrées de texte peuvent être un texte différent.
- Lit l’état local actuel. Il n'y a pas de package, target et mise à jour automatique ; les lectures individuelles peuvent voir différents états.
- Dans le host client normal, ces données viennent de GetPersistentState du manager et sont partagées entre scripts/chat/macros du même monde/profil, pas privées à un script. Un autre processus ou un InjectionRuntimeState explicitement indépendant a un autre état. Le chargement/nettoyage du profil peut le remplacer ; les serial enregistrés doivent être vérifiés dans le monde chargé.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. GetUserStatic

Lit un enregistrement static utilisateur enregistré.

String - enregistrement sérialisé enregistré ; inconnu ID donne une chaîne vide.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `GetUserStatic`.

Lit l’état local actuel. Il n'y a pas de package, target et mise à jour automatique ; les lectures individuelles peuvent voir différents états.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Lit un enregistrement static utilisateur enregistré.
#
# String - enregistrement sérialisé enregistré ; inconnu ID donne une chaîne vide.

Sub Main()
    # Lit un enregistrement static utilisateur enregistré.

    # Lit un enregistrement static utilisateur enregistré.
    UO.Print(UO.GetUserStatic(1))
End Sub
```

**Explication des paramètres et du déroulement:**

- Lit un enregistrement static utilisateur enregistré.

### Option explicite

```vb
# Option explicite
#
# Lit un enregistrement static utilisateur enregistré.
#
# String - enregistrement sérialisé enregistré ; inconnu ID donne une chaîne vide.

Sub Main()
    # state.UserStatics.TryGetValue renvoie la chaîne sans l'analyser. Notation géométrique -
    # "graphic|x|y|z|hue|map"; les anciennes entrées de texte peuvent être un texte différent.

    # state.UserStatics.TryGetValue renvoie la chaîne sans l'analyser. Notation géométrique - "graphic|x|y|z|hue|map" ; les anciennes entrées de texte peuvent être un texte différent.
    If UO.UserStaticExists(1) Then
        UO.Print(UO.GetUserStatic(1))
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- state.UserStatics.TryGetValue renvoie la chaîne sans l'analyser. Notation géométrique - "graphic|x|y|z|hue|map" ; les anciennes entrées de texte peuvent être un texte différent.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Lit un enregistrement static utilisateur enregistré.
#
# String - enregistrement sérialisé enregistré ; inconnu ID donne une chaîne vide.

Sub Main()
    # Lit l’état local actuel. Il n'y a pas de package, target et mise à jour automatique ; séparé
    # les lectures peuvent voir différents états.

    # Lit l’état local actuel. Il n'y a pas de package, target et mise à jour automatique ; les lectures individuelles peuvent voir différents états.
    Dim records = UO.GetUserStatics()
    If UO.GetArrayLength(records) > 0 Then
        UO.Print(UO.GetUserStatic(records[0][0]))
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- Lit l’état local actuel. Il n'y a pas de package, target et mise à jour automatique ; les lectures individuelles peuvent voir différents états.

---

[ru](API-UO-GetUserStatic) · [en](API-UO-GetUserStatic-en) · [uk](API-UO-GetUserStatic-uk) · [de](API-UO-GetUserStatic-de) · [fr](API-UO-GetUserStatic-fr) · [it](API-UO-GetUserStatic-it) · [es](API-UO-GetUserStatic-es) · [zh-tw](API-UO-GetUserStatic-zh-tw) · [ja](API-UO-GetUserStatic-ja) · [ko](API-UO-GetUserStatic-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
