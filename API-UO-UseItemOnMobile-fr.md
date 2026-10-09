# UO.UseItemOnMobile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Prépare la cible du personnage et utilise l'objet.

## Syntaxe exacte

```text
UO.UseItemOnMobile(ItemSerial:Any, TargetSerial:Any) -> Unit
```

## Paramètres

- `ItemSerial` — Objet Serial/ID : Integer, chaîne numérique/hex ou alias établi, par exemple "lasttarget". Ce n'est pas graphic/type. Vérifiez l’objet chargé avant d’agir.
- `TargetSerial` — Objet Serial/ID : Integer, chaîne numérique/hex ou alias établi, par exemple "lasttarget". Ce n'est pas graphic/type. Vérifiez l’objet chargé avant d’agir.

## Retour

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- ExecuteClientApiCompatibility appelle d'abord bridge.WaitTargetObject(TargetSerial), puis bridge.UseObject(ItemSerial). Les arguments ne sont pas échangés. Ces appels directs bridge ne mettent pas à jour runtime TicksTarget/TicksUse.
- Ne vérifie pas le type de cible/élément et n'attend pas cursor. La préparation de la cible avant utilisation évite qu'un target arrivant rapidement ne soit manqué, mais le serveur détermine toujours la validité de l'action.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Prépare la cible du personnage et utilise l'objet.

ExecuteClientApiCompatibility appelle d'abord bridge.WaitTargetObject(TargetSerial), puis bridge.UseObject(ItemSerial). Les arguments ne sont pas échangés. Ces appels directs bridge ne mettent pas à jour runtime TicksTarget/TicksUse.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. WaitTargetObject

ExecuteClientApiCompatibility appelle d'abord bridge.WaitTargetObject(TargetSerial), puis bridge.UseObject(ItemSerial). Les arguments ne sont pas échangés. Ces appels directs bridge ne mettent pas à jour runtime TicksTarget/TicksUse.

Ne vérifie pas le type de cible/élément et n'attend pas cursor. La préparation de la cible avant utilisation évite qu'un target arrivant rapidement ne soit manqué, mais le serveur détermine toujours la validité de l'action.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `WaitTargetObject`.

#### 3. UseObject

Ne vérifie pas le type de cible/élément et n'attend pas cursor. La préparation de la cible avant utilisation évite qu'un target arrivant rapidement ne soit manqué, mais le serveur détermine toujours la validité de l'action.

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `UseObject`.

Ne vérifie pas le type de cible/élément et n'attend pas cursor. La préparation de la cible avant utilisation évite qu'un target arrivant rapidement ne soit manqué, mais le serveur détermine toujours la validité de l'action.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Prépare la cible du personnage et utilise l'objet.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Prépare la cible du personnage et utilise l'objet.

    # Prépare la cible du personnage et utilise l'objet.
    UO.UseItemOnMobile("0x40001234", "self")
End Sub
```

**Explication des paramètres et du déroulement:**

- Prépare la cible du personnage et utilise l'objet.

### Option explicite

```vb
# Option explicite
#
# Prépare la cible du personnage et utilise l'objet.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # ExecuteClientApiCompatibility appelle d'abord bridge.WaitTargetObject(TargetSerial), puis
    # bridge.UseObject(ItemSerial). Les arguments ne sont pas échangés. Ces appels directs bridge ne sont pas
    # mise à jour runtime TicksTarget/TicksUse.

    # ExecuteClientApiCompatibility appelle d'abord bridge.WaitTargetObject(TargetSerial), puis bridge.UseObject(ItemSerial). Les arguments ne sont pas échangés. Ces appels directs bridge ne mettent pas à jour runtime TicksTarget/TicksUse.
    Dim item = UO.GetSerial("lastobject")
    Dim mobile = UO.GetSerial("lasttarget")
    If UO.Exists(item) And UO.Exists(mobile) Then
        UO.UseItemOnMobile(item, mobile)
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- ExecuteClientApiCompatibility appelle d'abord bridge.WaitTargetObject(TargetSerial), puis bridge.UseObject(ItemSerial). Les arguments ne sont pas échangés. Ces appels directs bridge ne mettent pas à jour runtime TicksTarget/TicksUse.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Prépare la cible du personnage et utilise l'objet.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Ne vérifie pas le type de cible/élément et n'attend pas cursor. Préparation de la cible avant utilisation
    # empêche le passage d'un target arrivé rapidement, mais le serveur détermine quand même la validité
    # actions.

    # Ne vérifie pas le type de cible/élément et n'attend pas cursor. La préparation de la cible avant utilisation évite qu'un target arrivant rapidement ne soit manqué, mais le serveur détermine toujours la validité de l'action.
    Dim item = UO.GetSerial("lastobject")
    If UO.Exists(item) Then
        UO.UseItemOnMobile(item, "self")
        UO.Print(UO.Waiting())
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- Ne vérifie pas le type de cible/élément et n'attend pas cursor. La préparation de la cible avant utilisation évite qu'un target arrivant rapidement ne soit manqué, mais le serveur détermine toujours la validité de l'action.

---

[ru](API-UO-UseItemOnMobile) · [en](API-UO-UseItemOnMobile-en) · [uk](API-UO-UseItemOnMobile-uk) · [de](API-UO-UseItemOnMobile-de) · [fr](API-UO-UseItemOnMobile-fr) · [it](API-UO-UseItemOnMobile-it) · [es](API-UO-UseItemOnMobile-es) · [zh-tw](API-UO-UseItemOnMobile-zh-tw) · [ja](API-UO-UseItemOnMobile-ja) · [ko](API-UO-UseItemOnMobile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
