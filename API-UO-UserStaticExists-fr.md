# UO.UserStaticExists

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Vérifie la présence de ID dans les enregistrements utilisateur static.

## Syntaxe exacte

```text
UO.UserStaticExists(id:Any) -> Integer
```

## Paramètres

- `id` — Integer ID AddUserStatic; pas graphic/type et pas serial.

## Retour

Integer Boolean : 1 - la clé est dans state.UserStatics, 0 - manquante.

## Comportement

- Seul ContainsKey est vérifié dans le dictionnaire runtime. La visibilité d'un objet sur la carte, la création réussie d'un objet bridge et le monde du serveur ne sont pas vérifiés.
- Lit l’état local actuel. Il n'y a pas de package, target et mise à jour automatique ; les lectures individuelles peuvent voir différents états.
- Dans le host client normal, ces données viennent de GetPersistentState du manager et sont partagées entre scripts/chat/macros du même monde/profil, pas privées à un script. Un autre processus ou un InjectionRuntimeState explicitement indépendant a un autre état. Le chargement/nettoyage du profil peut le remplacer ; les serial enregistrés doivent être vérifiés dans le monde chargé.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. UserStaticExists

Vérifie la présence de ID dans les enregistrements utilisateur static.

Integer Boolean : 1 - la clé est dans state.UserStatics, 0 - manquante.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `UserStaticExists`.

Lit l’état local actuel. Il n'y a pas de package, target et mise à jour automatique ; les lectures individuelles peuvent voir différents états.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Vérifie la présence de ID dans les enregistrements utilisateur static.
#
# Integer Boolean : 1 - la clé est dans state.UserStatics, 0 - manquante.

Sub Main()
    # Vérifie la présence de ID dans les enregistrements utilisateur static.

    # Vérifie la présence de ID dans les enregistrements utilisateur static.
    UO.Print(UO.UserStaticExists(1))
End Sub
```

**Explication des paramètres et du déroulement:**

- Vérifie la présence de ID dans les enregistrements utilisateur static.

### Option explicite

```vb
# Option explicite
#
# Vérifie la présence de ID dans les enregistrements utilisateur static.
#
# Integer Boolean : 1 - la clé est dans state.UserStatics, 0 - manquante.

Sub Main()
    # Seul ContainsKey est vérifié dans le dictionnaire runtime. Visibilité des objets sur la carte, réussie
    # La création d'objets bridge et le monde des serveurs ne sont pas vérifiés.

    # Seul ContainsKey est vérifié dans le dictionnaire runtime. La visibilité d'un objet sur la carte, la création réussie d'un objet bridge et le monde du serveur ne sont pas vérifiés.
    If UO.UserStaticExists(1) Then
        UO.Print(UO.GetUserStatic(1))
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- Seul ContainsKey est vérifié dans le dictionnaire runtime. La visibilité d'un objet sur la carte, la création réussie d'un objet bridge et le monde du serveur ne sont pas vérifiés.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Vérifie la présence de ID dans les enregistrements utilisateur static.
#
# Integer Boolean : 1 - la clé est dans state.UserStatics, 0 - manquante.

Sub Main()
    # Lit l’état local actuel. Il n'y a pas de package, target et mise à jour automatique ; séparé
    # les lectures peuvent voir différents états.

    # Lit l’état local actuel. Il n'y a pas de package, target et mise à jour automatique ; les lectures individuelles peuvent voir différents états.
    Dim records = UO.GetUserStatics()
    If UO.GetArrayLength(records) > 0 Then
        UO.Print(UO.UserStaticExists(records[0][0]))
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- Lit l’état local actuel. Il n'y a pas de package, target et mise à jour automatique ; les lectures individuelles peuvent voir différents états.

---

[ru](API-UO-UserStaticExists) · [en](API-UO-UserStaticExists-en) · [uk](API-UO-UserStaticExists-uk) · [de](API-UO-UserStaticExists-de) · [fr](API-UO-UserStaticExists-fr) · [it](API-UO-UserStaticExists-it) · [es](API-UO-UserStaticExists-es) · [zh-tw](API-UO-UserStaticExists-zh-tw) · [ja](API-UO-UserStaticExists-ja) · [ko](API-UO-UserStaticExists-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
