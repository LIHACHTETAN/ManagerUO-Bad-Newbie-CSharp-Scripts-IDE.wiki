# UO.SetContextMenuHook

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Enregistre une sélection unique d’un élément de menu contextuel.

## Syntaxe exacte

```text
UO.SetContextMenuHook(MenuID:Any, EntryNumber:Any) -> Unit
```

## Paramètres

- `MenuID` — Objet de menu Serial, converti en uint ; 0 s’adapte à n’importe quel serial. Ce n'est pas server gump ID.
- `EntryNumber` — Indice d’élément à partir de zéro ; une valeur négative désactive le hook contextuel en attente. 0..GetArrayLength(UO.GetContextMenu())-1.

## Retour

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- Bridge transmet les données à _manager.SetContextMenuHook, où _contextMenuSerial/_contextMenuEntry est stocké. Le gestionnaire ProcessMenuHooks attend un context menu correspondant existant.
- Si SelectYokoItem réussit, les champs sont effacés en 0/-1. Le menu n'est pas demandé par ce setter : utilisez le RequestContextMenu seul. L'appel lui-même ne bloque ni ne confirme l'action du serveur.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Enregistre une sélection unique d’un élément de menu contextuel.

Bridge transmet les données à _manager.SetContextMenuHook, où _contextMenuSerial/_contextMenuEntry est stocké. Le gestionnaire ProcessMenuHooks attend un context menu correspondant existant.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. SetContextMenuHook

Bridge transmet les données à _manager.SetContextMenuHook, où _contextMenuSerial/_contextMenuEntry est stocké. Le gestionnaire ProcessMenuHooks attend un context menu correspondant existant.

Si SelectYokoItem réussit, les champs sont effacés en 0/-1. Le menu n'est pas demandé par ce setter : utilisez le RequestContextMenu seul. L'appel lui-même ne bloque ni ne confirme l'action du serveur.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `SetContextMenuHook`.

#### 3. SetContextMenuHook

Si SelectYokoItem réussit, les champs sont effacés en 0/-1. Le menu n'est pas demandé par ce setter : utilisez le RequestContextMenu seul. L'appel lui-même ne bloque ni ne confirme l'action du serveur.

Si SelectYokoItem réussit, les champs sont effacés en 0/-1. Le menu n'est pas demandé par ce setter : utilisez le RequestContextMenu seul. L'appel lui-même ne bloque ni ne confirme l'action du serveur.

Origine du projet: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; fonction `SetContextMenuHook`.

#### 4. ProcessMenuHooks

Si SelectYokoItem réussit, les champs sont effacés en 0/-1. Le menu n'est pas demandé par ce setter : utilisez le RequestContextMenu seul. L'appel lui-même ne bloque ni ne confirme l'action du serveur.

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Origine du projet: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; fonction `ProcessMenuHooks`.

Si SelectYokoItem réussit, les champs sont effacés en 0/-1. Le menu n'est pas demandé par ce setter : utilisez le RequestContextMenu seul. L'appel lui-même ne bloque ni ne confirme l'action du serveur.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Enregistre une sélection unique d’un élément de menu contextuel.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Enregistre une sélection unique d’un élément de menu contextuel.

    # Enregistre une sélection unique d’un élément de menu contextuel.
    UO.SetContextMenuHook(0, 0)
End Sub
```

**Explication des paramètres et du déroulement:**

- Enregistre une sélection unique d’un élément de menu contextuel.

### Option explicite

```vb
# Option explicite
#
# Enregistre une sélection unique d’un élément de menu contextuel.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Bridge transmet les données à _manager.SetContextMenuHook, où elles sont stockées
    # _contextMenuSerial/_contextMenuEntry. Le gestionnaire ProcessMenuHooks attend une correspondance existante
    # context menu.

    # Bridge transmet les données à _manager.SetContextMenuHook, où _contextMenuSerial/_contextMenuEntry est stocké. Le gestionnaire ProcessMenuHooks attend un context menu correspondant existant.
    Dim id = UO.GetSerial("lasttarget")
    UO.SetContextMenuHook(UO.Hex2Int(id), 0)
    UO.RequestContextMenu(id)
End Sub
```

**Explication des paramètres et du déroulement:**

- Bridge transmet les données à _manager.SetContextMenuHook, où _contextMenuSerial/_contextMenuEntry est stocké. Le gestionnaire ProcessMenuHooks attend un context menu correspondant existant.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Enregistre une sélection unique d’un élément de menu contextuel.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Si SelectYokoItem réussit, les champs sont effacés en 0/-1. Le menu n'est pas demandé par ce setter :
    # utilisez RequestContextMenu séparément. L'appel lui-même ne bloque ni ne confirme le serveur
    # actions.

    # Si SelectYokoItem réussit, les champs sont effacés en 0/-1. Le menu n'est pas demandé par ce setter : utilisez le RequestContextMenu seul. L'appel lui-même ne bloque ni ne confirme l'action du serveur.
    UO.SetContextMenuHook(0, -1)
    UO.Print(UO.GetContextMenu())
End Sub
```

**Explication des paramètres et du déroulement:**

- Si SelectYokoItem réussit, les champs sont effacés en 0/-1. Le menu n'est pas demandé par ce setter : utilisez le RequestContextMenu seul. L'appel lui-même ne bloque ni ne confirme l'action du serveur.

---

[ru](API-UO-SetContextMenuHook) · [en](API-UO-SetContextMenuHook-en) · [uk](API-UO-SetContextMenuHook-uk) · [de](API-UO-SetContextMenuHook-de) · [fr](API-UO-SetContextMenuHook-fr) · [it](API-UO-SetContextMenuHook-it) · [es](API-UO-SetContextMenuHook-es) · [zh-tw](API-UO-SetContextMenuHook-zh-tw) · [ja](API-UO-SetContextMenuHook-ja) · [ko](API-UO-SetContextMenuHook-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
