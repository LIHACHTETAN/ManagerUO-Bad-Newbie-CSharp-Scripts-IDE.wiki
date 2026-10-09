# UO.MenuHookPresent

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit la présence de menu hooks enregistré.

## Syntaxe exacte

```text
UO.MenuHookPresent() -> Any
```

## Paramètres

Aucun paramètre.

## Retour

Integer Boolean : 1 - _manager.HasMenuHooks, 0 - hooks non. Le menu lui-même est peut-être encore manquant.

## Comportement

- Lit la présence de menu hooks enregistré. N'attend pas de menu, ne vérifie pas la présence du serveur gump et ne consomme pas hook.
- Lit l’état local actuel. Il n'y a pas de package, target et mise à jour automatique ; les lectures individuelles peuvent voir différents états.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Lit la présence de menu hooks enregistré.

Lit la présence de menu hooks enregistré. N'attend pas de menu, ne vérifie pas la présence du serveur gump et ne consomme pas hook.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. MenuHookPresent

Lit la présence de menu hooks enregistré. N'attend pas de menu, ne vérifie pas la présence du serveur gump et ne consomme pas hook.

Integer Boolean : 1 - _manager.HasMenuHooks, 0 - hooks non. Le menu lui-même est peut-être encore manquant.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `MenuHookPresent`.

Lit l’état local actuel. Il n'y a pas de package, target et mise à jour automatique ; les lectures individuelles peuvent voir différents états.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Lit la présence de menu hooks enregistré.
#
# Integer Boolean : 1 - _manager.HasMenuHooks, 0 - hooks non. Le menu lui-même est peut-être encore manquant.

Sub Main()
    # Lit la présence de menu hooks enregistré.

    # Lit la présence de menu hooks enregistré.
    UO.Print(UO.MenuHookPresent())
End Sub
```

**Explication des paramètres et du déroulement:**

- Lit la présence de menu hooks enregistré.

### Option explicite

```vb
# Option explicite
#
# Lit la présence de menu hooks enregistré.
#
# Integer Boolean : 1 - _manager.HasMenuHooks, 0 - hooks non. Le menu lui-même est peut-être encore manquant.

Sub Main()
    # Lit la présence de menu hooks enregistré. N'attend pas les menus, ne vérifie pas la disponibilité du serveur
    # gump et ne consomme pas de hook.

    # Lit la présence de menu hooks enregistré. N'attend pas de menu, ne vérifie pas la présence du serveur gump et ne consomme pas hook.
    UO.WaitMenu("Craft", "Tools")
    UO.Print(UO.MenuHookPresent())
End Sub
```

**Explication des paramètres et du déroulement:**

- Lit la présence de menu hooks enregistré. N'attend pas de menu, ne vérifie pas la présence du serveur gump et ne consomme pas hook.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Lit la présence de menu hooks enregistré.
#
# Integer Boolean : 1 - _manager.HasMenuHooks, 0 - hooks non. Le menu lui-même est peut-être encore manquant.

Sub Main()
    # Lit l’état local actuel. Il n'y a pas de package, target et mise à jour automatique ; séparé
    # les lectures peuvent voir différents états.

    # Lit l’état local actuel. Il n'y a pas de package, target et mise à jour automatique ; les lectures individuelles peuvent voir différents états.
    Dim before = UO.MenuHookPresent()
    UO.Wait(500)
    Dim after = UO.MenuHookPresent()
    UO.Print(before)
    UO.Print(after)
End Sub
```

**Explication des paramètres et du déroulement:**

- Lit l’état local actuel. Il n'y a pas de package, target et mise à jour automatique ; les lectures individuelles peuvent voir différents états.

---

[ru](API-UO-MenuHookPresent) · [en](API-UO-MenuHookPresent-en) · [uk](API-UO-MenuHookPresent-uk) · [de](API-UO-MenuHookPresent-de) · [fr](API-UO-MenuHookPresent-fr) · [it](API-UO-MenuHookPresent-it) · [es](API-UO-MenuHookPresent-es) · [zh-tw](API-UO-MenuHookPresent-zh-tw) · [ja](API-UO-MenuHookPresent-ja) · [ko](API-UO-MenuHookPresent-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
