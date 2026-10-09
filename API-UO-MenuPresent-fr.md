# UO.MenuPresent

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

MenuPresent appelle directement WaitingMenu.

## Syntaxe exacte

```text
UO.MenuPresent() -> Any
```

## Paramètres

Aucun paramètre.

## Retour

Integer Boolean : 1 - oui server menu, 0 - non.

## Comportement

- MenuPresent appelle directement WaitingMenu. Ne vérifie pas GetGumpsCount, les menus contextuels ou hooks enregistré.
- Lit l’état local actuel. Il n'y a pas de package, target et mise à jour automatique ; les lectures individuelles peuvent voir différents états.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

MenuPresent appelle directement WaitingMenu.

MenuPresent appelle directement WaitingMenu. Ne vérifie pas GetGumpsCount, les menus contextuels ou hooks enregistré.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. MenuPresent

MenuPresent appelle directement WaitingMenu. Ne vérifie pas GetGumpsCount, les menus contextuels ou hooks enregistré.

Integer Boolean : 1 - oui server menu, 0 - non.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `MenuPresent`.

Lit l’état local actuel. Il n'y a pas de package, target et mise à jour automatique ; les lectures individuelles peuvent voir différents états.


## Exemples

### Appel direct

```vb
# Appel direct
#
# MenuPresent appelle directement WaitingMenu.
#
# Integer Boolean : 1 - oui server menu, 0 - non.

Sub Main()
    # MenuPresent appelle directement WaitingMenu.

    # MenuPresent appelle directement WaitingMenu.
    UO.Print(UO.MenuPresent())
End Sub
```

**Explication des paramètres et du déroulement:**

- MenuPresent appelle directement WaitingMenu.

### Option explicite

```vb
# Option explicite
#
# MenuPresent appelle directement WaitingMenu.
#
# Integer Boolean : 1 - oui server menu, 0 - non.

Sub Main()
    # MenuPresent appelle directement WaitingMenu. Ne vérifie pas GetGumpsCount, les menus contextuels ou
    # enregistré hooks.

    # MenuPresent appelle directement WaitingMenu. Ne vérifie pas GetGumpsCount, les menus contextuels ou hooks enregistré.
    If UO.MenuPresent() Then
        UO.Print(UO.GetLastMenuItems())
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- MenuPresent appelle directement WaitingMenu. Ne vérifie pas GetGumpsCount, les menus contextuels ou hooks enregistré.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# MenuPresent appelle directement WaitingMenu.
#
# Integer Boolean : 1 - oui server menu, 0 - non.

Sub Main()
    # Lit l’état local actuel. Il n'y a pas de package, target et mise à jour automatique ; séparé
    # les lectures peuvent voir différents états.

    # Lit l’état local actuel. Il n'y a pas de package, target et mise à jour automatique ; les lectures individuelles peuvent voir différents états.
    Dim before = UO.MenuPresent()
    UO.Wait(500)
    Dim after = UO.MenuPresent()
    UO.Print(before)
    UO.Print(after)
End Sub
```

**Explication des paramètres et du déroulement:**

- Lit l’état local actuel. Il n'y a pas de package, target et mise à jour automatique ; les lectures individuelles peuvent voir différents états.

---

[ru](API-UO-MenuPresent) · [en](API-UO-MenuPresent-en) · [uk](API-UO-MenuPresent-uk) · [de](API-UO-MenuPresent-de) · [fr](API-UO-MenuPresent-fr) · [it](API-UO-MenuPresent-it) · [es](API-UO-MenuPresent-es) · [zh-tw](API-UO-MenuPresent-zh-tw) · [ja](API-UO-MenuPresent-ja) · [ko](API-UO-MenuPresent-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
