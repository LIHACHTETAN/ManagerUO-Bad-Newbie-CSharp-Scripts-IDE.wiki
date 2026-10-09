# UO.WaitingMenu

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit _world.ServerMenus.Snapshot().Length != 0.

## Syntaxe exacte

```text
UO.WaitingMenu() -> Integer
```

## Paramètres

Aucun paramètre.

## Retour

Integer Boolean : 1 - ServerMenus a au moins un menu, contrairement à 0. C'est avoir un menu, pas attendre un script.

## Comportement

- Lit _world.ServerMenus.Snapshot().Length != 0. Legacy server menus sont séparés du serveur habituel gumps et des menus contextuels.
- Lit l’état local actuel. Il n'y a pas de package, target et mise à jour automatique ; les lectures individuelles peuvent voir différents états.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. WaitingMenu

Lit _world.ServerMenus.Snapshot().Length != 0.

Lit _world.ServerMenus.Snapshot().Length != 0. Legacy server menus sont séparés du serveur habituel gumps et des menus contextuels.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `WaitingMenu`.

#### 2. WaitingMenu

Lit _world.ServerMenus.Snapshot().Length != 0. Legacy server menus sont séparés du serveur habituel gumps et des menus contextuels.

Integer Boolean : 1 - ServerMenus a au moins un menu, contrairement à 0. C'est avoir un menu, pas attendre un script.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `WaitingMenu`.

Lit l’état local actuel. Il n'y a pas de package, target et mise à jour automatique ; les lectures individuelles peuvent voir différents états.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Lit _world.ServerMenus.Snapshot().Length != 0.
#
# Integer Boolean : 1 - ServerMenus a au moins un menu, contrairement à 0. C'est la présence d'un menu, pas
# en attente du script.

Sub Main()
    # Lit _world.ServerMenus.Snapshot().Length != 0.

    # Lit _world.ServerMenus.Snapshot().Length != 0.
    UO.Print(UO.WaitingMenu())
End Sub
```

**Explication des paramètres et du déroulement:**

- Lit _world.ServerMenus.Snapshot().Length != 0.

### Option explicite

```vb
# Option explicite
#
# Lit _world.ServerMenus.Snapshot().Length != 0.
#
# Integer Boolean : 1 - ServerMenus a au moins un menu, contrairement à 0. C'est la présence d'un menu, pas
# en attente du script.

Sub Main()
    # Lit _world.ServerMenus.Snapshot().Length != 0. Legacy server menus sont séparés de l'habituel
    # serveur gumps et menu contextuel.

    # Lit _world.ServerMenus.Snapshot().Length != 0. Legacy server menus sont séparés du serveur habituel gumps et des menus contextuels.
    If UO.WaitingMenu() Then
        UO.Print(UO.GetLastMenuItems())
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- Lit _world.ServerMenus.Snapshot().Length != 0. Legacy server menus sont séparés du serveur habituel gumps et des menus contextuels.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Lit _world.ServerMenus.Snapshot().Length != 0.
#
# Integer Boolean : 1 - ServerMenus a au moins un menu, contrairement à 0. C'est la présence d'un menu, pas
# en attente du script.

Sub Main()
    # Lit l’état local actuel. Il n'y a pas de package, target et mise à jour automatique ; séparé
    # les lectures peuvent voir différents états.

    # Lit l’état local actuel. Il n'y a pas de package, target et mise à jour automatique ; les lectures individuelles peuvent voir différents états.
    Dim before = UO.WaitingMenu()
    UO.Wait(500)
    Dim after = UO.WaitingMenu()
    UO.Print(before)
    UO.Print(after)
End Sub
```

**Explication des paramètres et du déroulement:**

- Lit l’état local actuel. Il n'y a pas de package, target et mise à jour automatique ; les lectures individuelles peuvent voir différents états.

---

[ru](API-UO-WaitingMenu) · [en](API-UO-WaitingMenu-en) · [uk](API-UO-WaitingMenu-uk) · [de](API-UO-WaitingMenu-de) · [fr](API-UO-WaitingMenu-fr) · [it](API-UO-WaitingMenu-it) · [es](API-UO-WaitingMenu-es) · [zh-tw](API-UO-WaitingMenu-zh-tw) · [ja](API-UO-WaitingMenu-ja) · [ko](API-UO-WaitingMenu-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
