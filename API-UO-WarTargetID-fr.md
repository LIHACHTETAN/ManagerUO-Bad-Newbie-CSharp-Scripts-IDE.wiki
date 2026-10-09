# UO.WarTargetID

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit serial de la dernière cible d'attaque.

## Syntaxe exacte

```text
UO.WarTargetID() -> Any
```

## Paramètres

Aucun paramètre.

## Retour

Integer — serial enregistré ; 0 signifie que serial n'est pas installé. Ce n'est pas Boolean ni graphic/type ; un ID non nul pourrait ne plus exister dans le monde.

## Comportement

- Source du terrain : bridge.LastAttack. La commande ne sélectionne, n’utilise ou n’attaque pas l’objet.
- Lit l’état local actuel. Il n'y a pas de package, target et mise à jour automatique ; les lectures individuelles peuvent voir différents états.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Lit serial de la dernière cible d'attaque.

Integer — serial enregistré ; 0 signifie que serial n'est pas installé. Ce n'est pas Boolean ni graphic/type ; un ID non nul pourrait ne plus exister dans le monde.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

Lit l’état local actuel. Il n'y a pas de package, target et mise à jour automatique ; les lectures individuelles peuvent voir différents états.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Lit serial de la dernière cible d'attaque.
#
# Integer — serial enregistré ; 0 signifie que serial n'est pas installé. Ce n'est pas Boolean et non
# graphic/type ; un ID non nul pourrait ne plus exister dans le monde.

Sub Main()
    # Lit serial de la dernière cible d'attaque.

    # Lit serial de la dernière cible d'attaque.
    Dim id = UO.WarTargetID()
    UO.Print(Hex(id))
End Sub
```

**Explication des paramètres et du déroulement:**

- Lit serial de la dernière cible d'attaque.

### Option explicite

```vb
# Option explicite
#
# Lit serial de la dernière cible d'attaque.
#
# Integer — serial enregistré ; 0 signifie que serial n'est pas installé. Ce n'est pas Boolean et non
# graphic/type ; un ID non nul pourrait ne plus exister dans le monde.

Sub Main()
    # Source du terrain : bridge.LastAttack. La commande ne sélectionne, n’utilise ou n’attaque pas l’objet.

    # Source du terrain : bridge.LastAttack. La commande ne sélectionne, n’utilise ou n’attaque pas l’objet.
    Dim id = UO.WarTargetID()
    If id <> 0 And UO.Exists(id) Then
        UO.Print(UO.GetName(id))
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- Source du terrain : bridge.LastAttack. La commande ne sélectionne, n’utilise ou n’attaque pas l’objet.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Lit serial de la dernière cible d'attaque.
#
# Integer — serial enregistré ; 0 signifie que serial n'est pas installé. Ce n'est pas Boolean et non
# graphic/type ; un ID non nul pourrait ne plus exister dans le monde.

Sub Main()
    # Lit l’état local actuel. Il n'y a pas de package, target et mise à jour automatique ; séparé
    # les lectures peuvent voir différents états.

    # Lit l’état local actuel. Il n'y a pas de package, target et mise à jour automatique ; les lectures individuelles peuvent voir différents états.
    Dim before = UO.WarTargetID()
    UO.Wait(500)
    Dim after = UO.WarTargetID()
    UO.Print(before = after)
End Sub
```

**Explication des paramètres et du déroulement:**

- Lit l’état local actuel. Il n'y a pas de package, target et mise à jour automatique ; les lectures individuelles peuvent voir différents états.

---

[ru](API-UO-WarTargetID) · [en](API-UO-WarTargetID-en) · [uk](API-UO-WarTargetID-uk) · [de](API-UO-WarTargetID-de) · [fr](API-UO-WarTargetID-fr) · [it](API-UO-WarTargetID-it) · [es](API-UO-WarTargetID-es) · [zh-tw](API-UO-WarTargetID-zh-tw) · [ja](API-UO-WarTargetID-ja) · [ko](API-UO-WarTargetID-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
