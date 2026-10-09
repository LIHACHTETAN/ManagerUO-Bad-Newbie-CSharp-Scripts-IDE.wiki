# UO.RemoveUserStatic

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Supprime l'enregistrement utilisateur static par ID.

## Syntaxe exacte

```text
UO.RemoveUserStatic(ID:Any) -> Any
```

## Paramètres

- `ID` — Integer ID, a renvoyé AddUserStatic ; pas graphic/type.

## Retour

Integer Boolean : 1 - l'entrée a été supprimée, 0 - ID manquait.

## Comportement

- Premier state.UserStatics.Remove ; ce n'est que si la suppression réussit que bridge.RemoveUserStatic(id) est appelé. La suppression ne s'applique pas aux fichiers de cartes statiques standard.
- La géométrie personnalisée locale est supprimée de l'état actuel. Les éléments du serveur et autres ID ne changent pas.
- Dans le host client normal, ces données viennent de GetPersistentState du manager et sont partagées entre scripts/chat/macros du même monde/profil, pas privées à un script. Un autre processus ou un InjectionRuntimeState explicitement indépendant a un autre état. Le chargement/nettoyage du profil peut le remplacer ; les serial enregistrés doivent être vérifiés dans le monde chargé.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Supprime l'enregistrement utilisateur static par ID.

Premier state.UserStatics.Remove ; ce n'est que si la suppression réussit que bridge.RemoveUserStatic(id) est appelé. La suppression ne s'applique pas aux fichiers de cartes statiques standard.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. RemoveUserStatic

Premier state.UserStatics.Remove ; ce n'est que si la suppression réussit que bridge.RemoveUserStatic(id) est appelé. La suppression ne s'applique pas aux fichiers de cartes statiques standard.

Integer Boolean : 1 - l'entrée a été supprimée, 0 - ID manquait.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `RemoveUserStatic`.

La géométrie personnalisée locale est supprimée de l'état actuel. Les éléments du serveur et autres ID ne changent pas.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Supprime l'enregistrement utilisateur static par ID.
#
# Integer Boolean : 1 - l'entrée a été supprimée, 0 - ID manquait.

Sub Main()
    # Supprime l'enregistrement utilisateur static par ID.

    # Supprime l'enregistrement utilisateur static par ID.
    UO.Print(UO.RemoveUserStatic(1))
End Sub
```

**Explication des paramètres et du déroulement:**

- Supprime l'enregistrement utilisateur static par ID.

### Option explicite

```vb
# Option explicite
#
# Supprime l'enregistrement utilisateur static par ID.
#
# Integer Boolean : 1 - l'entrée a été supprimée, 0 - ID manquait.

Sub Main()
    # Premier state.UserStatics.Remove ; ce n'est que lorsque la suppression est réussie qu'il est appelé
    # bridge.RemoveUserStatic(id). La suppression ne s'applique pas aux fichiers de cartes statiques standard.

    # Premier state.UserStatics.Remove ; ce n'est que si la suppression réussit que bridge.RemoveUserStatic(id) est appelé. La suppression ne s'applique pas aux fichiers de cartes statiques standard.
    If UO.UserStaticExists(1) Then
        UO.Print(UO.RemoveUserStatic(1))
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- Premier state.UserStatics.Remove ; ce n'est que si la suppression réussit que bridge.RemoveUserStatic(id) est appelé. La suppression ne s'applique pas aux fichiers de cartes statiques standard.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Supprime l'enregistrement utilisateur static par ID.
#
# Integer Boolean : 1 - l'entrée a été supprimée, 0 - ID manquait.

Sub Main()
    # La géométrie personnalisée locale est supprimée de l'état actuel. Éléments du serveur et
    # les autres ID ne changent pas.

    # La géométrie personnalisée locale est supprimée de l'état actuel. Les éléments du serveur et autres ID ne changent pas.
    Dim records = UO.GetUserStatics()
    If UO.GetArrayLength(records) > 0 Then
        Dim id = records[0][0]
        UO.Print(UO.RemoveUserStatic(id))
        UO.Print(UO.UserStaticExists(id))
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- La géométrie personnalisée locale est supprimée de l'état actuel. Les éléments du serveur et autres ID ne changent pas.

---

[ru](API-UO-RemoveUserStatic) · [en](API-UO-RemoveUserStatic-en) · [uk](API-UO-RemoveUserStatic-uk) · [de](API-UO-RemoveUserStatic-de) · [fr](API-UO-RemoveUserStatic-fr) · [it](API-UO-RemoveUserStatic-it) · [es](API-UO-RemoveUserStatic-es) · [zh-tw](API-UO-RemoveUserStatic-zh-tw) · [ja](API-UO-RemoveUserStatic-ja) · [ko](API-UO-RemoveUserStatic-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
