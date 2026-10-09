# UO.Set

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Modifie l'un des trois paramètres legacy.

## Syntaxe exacte

```text
UO.Set(name:String, value:Integer) -> Unit
UO.Set(name:String, valueStr:String) -> Unit
```

## Paramètres

- `name` — Chaîne insensible à la casse : "finddistance", "grabdelay" ou "equipfordress". Le nom inconnu est ignoré en silence.
- `value` — Integer ou decimal/0x-texte. Pour la forme de chaîne TryStr2Int ; le texte invalide devient 0, pas une erreur.
- `valueStr` — Integer ou decimal/0x-texte. Pour la forme de chaîne TryStr2Int ; le texte invalide devient 0, pas une erreur.

## Retour

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- finddistance appelle bridge.SetFindDistance, grabdelay appelle bridge.SetGrabDelay, equipfordress attribue state.UseEquipForDress. Il s'agit de trois paramètres distincts ; Il n’existe pas de propriétés arbitraires universelles setter.
- La valeur de chaîne est d'abord convertie de TryStr2Int en fallback=0. Par conséquent, une faute de frappe peut écrire 0 dans le paramètre reconnu. Set lui-même ne cherche pas d'objets et ne change pas de vêtements.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. Set

Modifie l'un des trois paramètres legacy.

finddistance appelle bridge.SetFindDistance, grabdelay appelle bridge.SetGrabDelay, equipfordress attribue state.UseEquipForDress. Il s'agit de trois paramètres distincts ; Il n’existe pas de propriétés arbitraires universelles setter.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `Set`.

#### 2. SetFindDistance

finddistance appelle bridge.SetFindDistance, grabdelay appelle bridge.SetGrabDelay, equipfordress attribue state.UseEquipForDress. Il s'agit de trois paramètres distincts ; Il n’existe pas de propriétés arbitraires universelles setter.

La valeur de chaîne est d'abord convertie de TryStr2Int en fallback=0. Par conséquent, une faute de frappe peut écrire 0 dans le paramètre reconnu. Set lui-même ne cherche pas d'objets et ne change pas de vêtements.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `SetFindDistance`.

#### 3. SetGrabDelay

La valeur de chaîne est d'abord convertie de TryStr2Int en fallback=0. Par conséquent, une faute de frappe peut écrire 0 dans le paramètre reconnu. Set lui-même ne cherche pas d'objets et ne change pas de vêtements.

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `SetGrabDelay`.

La valeur de chaîne est d'abord convertie de TryStr2Int en fallback=0. Par conséquent, une faute de frappe peut écrire 0 dans le paramètre reconnu. Set lui-même ne cherche pas d'objets et ne change pas de vêtements.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Modifie l'un des trois paramètres legacy.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Modifie l'un des trois paramètres legacy.

    # Modifie l'un des trois paramètres legacy.
    UO.Set("finddistance", 10)
End Sub
```

**Explication des paramètres et du déroulement:**

- Modifie l'un des trois paramètres legacy.

### Option explicite

```vb
# Option explicite
#
# Modifie l'un des trois paramètres legacy.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # finddistance appelle bridge.SetFindDistance, grabdelay - bridge.SetGrabDelay, equipfordress
    # attribue state.UseEquipForDress. Il s'agit de trois paramètres distincts ; universel setter
    # il n'y a pas de propriétés arbitraires.

    # finddistance appelle bridge.SetFindDistance, grabdelay appelle bridge.SetGrabDelay, equipfordress attribue state.UseEquipForDress. Il s'agit de trois paramètres distincts ; Il n’existe pas de propriétés arbitraires universelles setter.
    UO.Set("grabdelay", "250")
End Sub
```

**Explication des paramètres et du déroulement:**

- finddistance appelle bridge.SetFindDistance, grabdelay appelle bridge.SetGrabDelay, equipfordress attribue state.UseEquipForDress. Il s'agit de trois paramètres distincts ; Il n’existe pas de propriétés arbitraires universelles setter.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Modifie l'un des trois paramètres legacy.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # La valeur de chaîne est d'abord convertie de TryStr2Int en fallback=0. Une faute de frappe peut donc
    # écrivez 0 dans le paramètre reconnu. Set lui-même ne cherche pas d'objets et ne change pas de vêtements.

    # La valeur de chaîne est d'abord convertie de TryStr2Int en fallback=0. Par conséquent, une faute de frappe peut écrire 0 dans le paramètre reconnu. Set lui-même ne cherche pas d'objets et ne change pas de vêtements.
    UO.Set("equipfordress", 1)
    UO.Print(UO.FindDistance())
End Sub
```

**Explication des paramètres et du déroulement:**

- La valeur de chaîne est d'abord convertie de TryStr2Int en fallback=0. Par conséquent, une faute de frappe peut écrire 0 dans le paramètre reconnu. Set lui-même ne cherche pas d'objets et ne change pas de vêtements.

---

[ru](API-UO-Set) · [en](API-UO-Set-en) · [uk](API-UO-Set-uk) · [de](API-UO-Set-de) · [fr](API-UO-Set-fr) · [it](API-UO-Set-it) · [es](API-UO-Set-es) · [zh-tw](API-UO-Set-zh-tw) · [ja](API-UO-Set-ja) · [ko](API-UO-Set-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
