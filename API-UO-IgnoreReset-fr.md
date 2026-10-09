# UO.IgnoreReset

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Efface la liste normale des serial ignorés.

## Syntaxe exacte

```text
UO.IgnoreReset() -> Unit
```

## Paramètres

Aucun paramètre.

## Retour

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- Bridge.IgnoreReset appelle State.IgnoredSerials.Clear. Supprime tous les serial de ce filtre, y compris ceux ajoutés par une autre recherche dans la session générale bridge.
- N'efface pas les AddIgnoreList nommés, ne supprime pas les objets ou ne réinitialise pas les résultats FindType.
- Dans le host client normal, ces données viennent de GetPersistentState du manager et sont partagées entre scripts/chat/macros du même monde/profil, pas privées à un script. Un autre processus ou un InjectionRuntimeState explicitement indépendant a un autre état. Le chargement/nettoyage du profil peut le remplacer ; les serial enregistrés doivent être vérifiés dans le monde chargé.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. IgnoreReset

Efface la liste normale des serial ignorés.

Bridge.IgnoreReset appelle State.IgnoredSerials.Clear. Supprime tous les serial de ce filtre, y compris ceux ajoutés par une autre recherche dans la session générale bridge.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `IgnoreReset`.

#### 2. IgnoreReset

Bridge.IgnoreReset appelle State.IgnoredSerials.Clear. Supprime tous les serial de ce filtre, y compris ceux ajoutés par une autre recherche dans la session générale bridge.

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `IgnoreReset`.

N'efface pas les AddIgnoreList nommés, ne supprime pas les objets ou ne réinitialise pas les résultats FindType.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Efface la liste normale des serial ignorés.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Efface la liste normale des serial ignorés.

    # Efface la liste normale des serial ignorés.
    UO.IgnoreReset()
End Sub
```

**Explication des paramètres et du déroulement:**

- Efface la liste normale des serial ignorés.

### Option explicite

```vb
# Option explicite
#
# Efface la liste normale des serial ignorés.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Bridge.IgnoreReset appelle State.IgnoredSerials.Clear. Supprime tous les serial de ce filtre,
    # y compris ceux ajoutés par une autre recherche dans la session générale bridge.

    # Bridge.IgnoreReset appelle State.IgnoredSerials.Clear. Supprime tous les serial de ce filtre, y compris ceux ajoutés par une autre recherche dans la session générale bridge.
    UO.Print(UO.GetIgnoreList())
    UO.IgnoreReset()
End Sub
```

**Explication des paramètres et du déroulement:**

- Bridge.IgnoreReset appelle State.IgnoredSerials.Clear. Supprime tous les serial de ce filtre, y compris ceux ajoutés par une autre recherche dans la session générale bridge.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Efface la liste normale des serial ignorés.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # N'efface pas les AddIgnoreList nommés, ne supprime pas les objets ou ne réinitialise pas les résultats FindType.

    # N'efface pas les AddIgnoreList nommés, ne supprime pas les objets ou ne réinitialise pas les résultats FindType.
    UO.Ignore("lasttarget")
    UO.IgnoreReset()
    UO.Print(UO.GetIgnoreList())
End Sub
```

**Explication des paramètres et du déroulement:**

- N'efface pas les AddIgnoreList nommés, ne supprime pas les objets ou ne réinitialise pas les résultats FindType.

---

[ru](API-UO-IgnoreReset) · [en](API-UO-IgnoreReset-en) · [uk](API-UO-IgnoreReset-uk) · [de](API-UO-IgnoreReset-de) · [fr](API-UO-IgnoreReset-fr) · [it](API-UO-IgnoreReset-it) · [es](API-UO-IgnoreReset-es) · [zh-tw](API-UO-IgnoreReset-zh-tw) · [ja](API-UO-IgnoreReset-ja) · [ko](API-UO-IgnoreReset-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
