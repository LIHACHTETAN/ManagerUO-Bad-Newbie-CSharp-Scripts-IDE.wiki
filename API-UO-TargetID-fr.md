# UO.TargetID

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit l'ID du curseur cible actuel.

## Syntaxe exacte

```text
UO.TargetID() -> Any
```

## Paramètres

Aucun paramètre.

## Retour

Integer est le bit 32 du ID du curseur, pas le serial du dernier objet. S'il n'y a pas de curseur, 0 est renvoyé. Si le bit le plus significatif est défini, Integer est négatif ; Int2Hex enregistre ses bits. Le réel cursorID=0 et la portée locale peuvent également donner 0 : vérifiez l'activité de TargetPresent. Dans ce client, la substitution spéciale non nulle du zéro ID n'est pas utilisée.

## Comportement

- LastTarget/GetSerial("lasttarget") fait référence à l'objet sélectionné, TargetID fait référence à la requête cible. Ces valeurs ne peuvent pas être remplacées les unes par les autres.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Lit l'ID du curseur cible actuel.

Formulaires enregistrés :
```text
UO.TargetID() -> Any
```

LastTarget/GetSerial("lasttarget") fait référence à l'objet sélectionné, TargetID fait référence à la requête cible. Ces valeurs ne peuvent pas être remplacées les unes par les autres.

Fragment testé C# :
```csharp
case "targetid": return new InjectionValue(bridge.GetTargetCursorId());
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. GetTargetCursorId

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

LastTarget/GetSerial("lasttarget") fait référence à l'objet sélectionné, TargetID fait référence à la requête cible. Ces valeurs ne peuvent pas être remplacées les unes par les autres.

Fragment testé C# :
```csharp
public int GetTargetCursorId() => Invoke(() => unchecked((int)_world.TargetManager.CurrentCursorId));
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetTargetCursorId`.

Integer est le bit 32 du ID du curseur, pas le serial du dernier objet. S'il n'y a pas de curseur, 0 est renvoyé. Si le bit le plus significatif est défini, Integer est négatif ; Int2Hex enregistre ses bits. Le réel cursorID=0 et la portée locale peuvent également donner 0 : vérifiez l'activité de TargetPresent. Dans ce client, la substitution spéciale non nulle du zéro ID n'est pas utilisée.


## Exemples

### Imprimer ID du curseur actif

```vb
# Imprimer ID du curseur actif
#
# Lit l'ID du curseur cible actuel.
#
# Integer est le bit 32 du ID du curseur, pas le serial du dernier objet. Quand il n'y a pas de curseur
# 0 revient. Si le bit le plus significatif est défini, Integer est négatif ; Int2Hex enregistre ses bits.
# Le réel cursorID=0 et la vue locale peuvent également donner 0 : vérifiez TargetPresent pour
# détermination de l'activité. Dans ce client, la substitution spéciale non nulle pour zéro ID n'est pas
# utilisé.

SUB Main()
    # Il n'y a pas d'arguments.
    # Int2Hex permet de voir tous les bits de ID, y compris le bit le plus significatif.

    IF UO.TargetPresent() THEN
        UO.Print(UO.Int2Hex(UO.TargetID()))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Il n'y a pas d'arguments.
- Int2Hex permet de voir tous les bits de ID, y compris le bit le plus significatif.

### Distinguer deux types de ID

```vb
# Distinguer deux types de ID
#
# Lit l'ID du curseur cible actuel.
#
# Integer est le bit 32 du ID du curseur, pas le serial du dernier objet. Quand il n'y a pas de curseur
# 0 revient. Si le bit le plus significatif est défini, Integer est négatif ; Int2Hex enregistre ses bits.
# Le réel cursorID=0 et la vue locale peuvent également donner 0 : vérifiez TargetPresent pour
# détermination de l'activité. Dans ce client, la substitution spéciale non nulle pour zéro ID n'est pas
# utilisé.

SUB Main()
    # cursor - Viseur ID, objet object - serial.
    # Dans TargetToObject, object est transmis et non cursor.

    VAR cursor = UO.TargetID()
    VAR object = UO.GetSerial('lasttarget')
    UO.Print('Cursor: ' + UO.Int2Hex(cursor))
    UO.Print('Object: ' + object)
END SUB
```

**Explication des paramètres et du déroulement:**

- cursor - Viseur ID, objet object - serial.
- Dans TargetToObject, object est transmis et non cursor.

### Vérifiez après avoir attendu

```vb
# Vérifiez après avoir attendu
#
# Lit l'ID du curseur cible actuel.
#
# Integer est le bit 32 du ID du curseur, pas le serial du dernier objet. Quand il n'y a pas de curseur
# 0 revient. Si le bit le plus significatif est défini, Integer est négatif ; Int2Hex enregistre ses bits.
# Le réel cursorID=0 et la vue locale peuvent également donner 0 : vérifiez TargetPresent pour
# détermination de l'activité. Dans ce client, la substitution spéciale non nulle pour zéro ID n'est pas
# utilisé.

SUB Main()
    # 1000 — délai d'attente en millisecondes.
    # Le signe d'occurrence est le résultat WaitForTarget ; le signe de cursor n'est pas vérifié pour cela.

    IF UO.WaitForTarget(1000) THEN
        VAR cursor = UO.TargetID()
        UO.Print('Request: ' + UO.Int2Hex(cursor))
    ELSE
        UO.Print('No cursor arrived')
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- 1000 — délai d'attente en millisecondes.
- Le signe d'occurrence est le résultat WaitForTarget ; le signe de cursor n'est pas vérifié pour cela.

---

[ru](API-UO-TargetID) · [en](API-UO-TargetID-en) · [uk](API-UO-TargetID-uk) · [de](API-UO-TargetID-de) · [fr](API-UO-TargetID-fr) · [it](API-UO-TargetID-it) · [es](API-UO-TargetID-es) · [zh-tw](API-UO-TargetID-zh-tw) · [ja](API-UO-TargetID-ja) · [ko](API-UO-TargetID-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
