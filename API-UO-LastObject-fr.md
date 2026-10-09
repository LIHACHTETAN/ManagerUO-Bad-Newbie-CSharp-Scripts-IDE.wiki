# UO.LastObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit serial du dernier objet utilisé.

## Syntaxe exacte

```text
UO.LastObject() -> Any
```

## Paramètres

Aucun paramètre.

## Retour

Integer — serial enregistré ; 0 signifie que serial n'est pas installé. Ce n'est pas Boolean ni graphic/type ; un ID non nul pourrait ne plus exister dans le monde.

## Comportement

- Source du terrain : _world.LastObject. La commande ne sélectionne, n’utilise ou n’attaque pas l’objet.
- Lit l’état local actuel. Il n'y a pas de package, target et mise à jour automatique ; les lectures individuelles peuvent voir différents états.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Lit serial du dernier objet utilisé.

Source du terrain : _world.LastObject. La commande ne sélectionne, n’utilise ou n’attaque pas l’objet.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. GetLastObject

Source du terrain : _world.LastObject. La commande ne sélectionne, n’utilise ou n’attaque pas l’objet.

Integer — serial enregistré ; 0 signifie que serial n'est pas installé. Ce n'est pas Boolean ni graphic/type ; un ID non nul pourrait ne plus exister dans le monde.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetLastObject`.

Lit l’état local actuel. Il n'y a pas de package, target et mise à jour automatique ; les lectures individuelles peuvent voir différents états.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Lit serial du dernier objet utilisé.
#
# Integer — serial enregistré ; 0 signifie que serial n'est pas installé. Ce n'est pas Boolean et non
# graphic/type ; un ID non nul pourrait ne plus exister dans le monde.

Sub Main()
    # Lit serial du dernier objet utilisé.

    # Lit serial du dernier objet utilisé.
    Dim id = UO.LastObject()
    UO.Print(Hex(id))
End Sub
```

**Explication des paramètres et du déroulement:**

- Lit serial du dernier objet utilisé.

### Option explicite

```vb
# Option explicite
#
# Lit serial du dernier objet utilisé.
#
# Integer — serial enregistré ; 0 signifie que serial n'est pas installé. Ce n'est pas Boolean et non
# graphic/type ; un ID non nul pourrait ne plus exister dans le monde.

Sub Main()
    # Source du terrain : _world.LastObject. La commande ne sélectionne, n’utilise ou n’attaque pas l’objet.

    # Source du terrain : _world.LastObject. La commande ne sélectionne, n’utilise ou n’attaque pas l’objet.
    Dim id = UO.LastObject()
    If id <> 0 And UO.Exists(id) Then
        UO.Print(UO.GetName(id))
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- Source du terrain : _world.LastObject. La commande ne sélectionne, n’utilise ou n’attaque pas l’objet.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Lit serial du dernier objet utilisé.
#
# Integer — serial enregistré ; 0 signifie que serial n'est pas installé. Ce n'est pas Boolean et non
# graphic/type ; un ID non nul pourrait ne plus exister dans le monde.

Sub Main()
    # Lit l’état local actuel. Il n'y a pas de package, target et mise à jour automatique ; séparé
    # les lectures peuvent voir différents états.

    # Lit l’état local actuel. Il n'y a pas de package, target et mise à jour automatique ; les lectures individuelles peuvent voir différents états.
    Dim before = UO.LastObject()
    UO.Wait(500)
    Dim after = UO.LastObject()
    UO.Print(before = after)
End Sub
```

**Explication des paramètres et du déroulement:**

- Lit l’état local actuel. Il n'y a pas de package, target et mise à jour automatique ; les lectures individuelles peuvent voir différents états.

---

[ru](API-UO-LastObject) · [en](API-UO-LastObject-en) · [uk](API-UO-LastObject-uk) · [de](API-UO-LastObject-de) · [fr](API-UO-LastObject-fr) · [it](API-UO-LastObject-it) · [es](API-UO-LastObject-es) · [zh-tw](API-UO-LastObject-zh-tw) · [ja](API-UO-LastObject-ja) · [ko](API-UO-LastObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
