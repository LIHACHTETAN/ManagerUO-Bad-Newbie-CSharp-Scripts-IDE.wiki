# UO.LastContainer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit serial du dernier conteneur.

## Syntaxe exacte

```text
UO.LastContainer() -> Any
```

## Paramètres

Aucun paramètre.

## Retour

Integer — serial enregistré ; 0 signifie que serial n'est pas installé. Ce n'est pas Boolean ni graphic/type ; un ID non nul pourrait ne plus exister dans le monde.

## Comportement

- Source du terrain : _world.LastContainer. La commande ne sélectionne, n’utilise ou n’attaque pas l’objet.
- Lit l’état local actuel. Il n'y a pas de package, target et mise à jour automatique ; les lectures individuelles peuvent voir différents états.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Lit serial du dernier conteneur.

Source du terrain : _world.LastContainer. La commande ne sélectionne, n’utilise ou n’attaque pas l’objet.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. GetLastContainer

Source du terrain : _world.LastContainer. La commande ne sélectionne, n’utilise ou n’attaque pas l’objet.

Integer — serial enregistré ; 0 signifie que serial n'est pas installé. Ce n'est pas Boolean ni graphic/type ; un ID non nul pourrait ne plus exister dans le monde.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetLastContainer`.

Lit l’état local actuel. Il n'y a pas de package, target et mise à jour automatique ; les lectures individuelles peuvent voir différents états.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Lit serial du dernier conteneur.
#
# Integer — serial enregistré ; 0 signifie que serial n'est pas installé. Ce n'est pas Boolean et non
# graphic/type ; un ID non nul pourrait ne plus exister dans le monde.

Sub Main()
    # Lit serial du dernier conteneur.

    # Lit serial du dernier conteneur.
    Dim id = UO.LastContainer()
    UO.Print(Hex(id))
End Sub
```

**Explication des paramètres et du déroulement:**

- Lit serial du dernier conteneur.

### Option explicite

```vb
# Option explicite
#
# Lit serial du dernier conteneur.
#
# Integer — serial enregistré ; 0 signifie que serial n'est pas installé. Ce n'est pas Boolean et non
# graphic/type ; un ID non nul pourrait ne plus exister dans le monde.

Sub Main()
    # Source du terrain : _world.LastContainer. La commande ne sélectionne, n’utilise ou n’attaque pas l’objet.

    # Source du terrain : _world.LastContainer. La commande ne sélectionne, n’utilise ou n’attaque pas l’objet.
    Dim id = UO.LastContainer()
    If id <> 0 And UO.Exists(id) Then
        UO.Print(UO.GetName(id))
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- Source du terrain : _world.LastContainer. La commande ne sélectionne, n’utilise ou n’attaque pas l’objet.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Lit serial du dernier conteneur.
#
# Integer — serial enregistré ; 0 signifie que serial n'est pas installé. Ce n'est pas Boolean et non
# graphic/type ; un ID non nul pourrait ne plus exister dans le monde.

Sub Main()
    # Lit l’état local actuel. Il n'y a pas de package, target et mise à jour automatique ; séparé
    # les lectures peuvent voir différents états.

    # Lit l’état local actuel. Il n'y a pas de package, target et mise à jour automatique ; les lectures individuelles peuvent voir différents états.
    Dim before = UO.LastContainer()
    UO.Wait(500)
    Dim after = UO.LastContainer()
    UO.Print(before = after)
End Sub
```

**Explication des paramètres et du déroulement:**

- Lit l’état local actuel. Il n'y a pas de package, target et mise à jour automatique ; les lectures individuelles peuvent voir différents états.

---

[ru](API-UO-LastContainer) · [en](API-UO-LastContainer-en) · [uk](API-UO-LastContainer-uk) · [de](API-UO-LastContainer-de) · [fr](API-UO-LastContainer-fr) · [it](API-UO-LastContainer-it) · [es](API-UO-LastContainer-es) · [zh-tw](API-UO-LastContainer-zh-tw) · [ja](API-UO-LastContainer-ja) · [ko](API-UO-LastContainer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
