# UO.Int2Hex

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Formate Integer sous forme de chaîne hexadecimal serial.

## Syntaxe exacte

```text
UO.Int2Hex(value:Any) -> String
```

## Paramètres

- `value` — Integer ou numérique/hex-texte ; Decimal est tronqué à zéro avec un contrôle de débordement. L'alias de l'objet est introuvable.

## Retour

String "0xXXXXXXXX" : huit chiffres hex, tous les bits 32 Integer. Une valeur négative est représentée en complément à deux.

## Comportement

- NumberConversions.ToInt effectue la conversion, puis ToHex utilise le format X8. Par exemple -1 donne "0xFFFFFFFF". Un texte numérique non valide provoque une erreur ; ce n'est pas un test pour l'existence de serial.
- Pour représenter un nombre, la conversion suffit ; la présence de l'objet est vérifiée séparément par UO.Exists.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. Int2Hex

Formate Integer sous forme de chaîne hexadecimal serial.

NumberConversions.ToInt effectue la conversion, puis ToHex utilise le format X8. Par exemple -1 donne "0xFFFFFFFF". Un texte numérique non valide provoque une erreur ; ce n'est pas un test pour l'existence de serial.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `Int2Hex`.

#### 2. ToInt

NumberConversions.ToInt effectue la conversion, puis ToHex utilise le format X8. Par exemple -1 donne "0xFFFFFFFF". Un texte numérique non valide provoque une erreur ; ce n'est pas un test pour l'existence de serial.

Pour représenter un nombre, la conversion suffit ; la présence de l'objet est vérifiée séparément par UO.Exists.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/NumberConversions.cs`; fonction `ToInt`.

#### 3. ToHex

Pour représenter un nombre, la conversion suffit ; la présence de l'objet est vérifiée séparément par UO.Exists.

String "0xXXXXXXXX" : huit chiffres hex, tous les bits 32 Integer. Une valeur négative est représentée en complément à deux.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/NumberConversions.cs`; fonction `ToHex`.

Pour représenter un nombre, la conversion suffit ; la présence de l'objet est vérifiée séparément par UO.Exists.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Formate Integer sous forme de chaîne hexadecimal serial.
#
# String "0xXXXXXXXX" : huit chiffres hex, tous les bits 32 Integer. Valeur négative représentée
# en code supplémentaire.

Sub Main()
    # Formate Integer sous forme de chaîne hexadecimal serial.

    # Formate Integer sous forme de chaîne hexadecimal serial.
    UO.Print(UO.Int2Hex(1073746484))
End Sub
```

**Explication des paramètres et du déroulement:**

- Formate Integer sous forme de chaîne hexadecimal serial.

### Option explicite

```vb
# Option explicite
#
# Formate Integer sous forme de chaîne hexadecimal serial.
#
# String "0xXXXXXXXX" : huit chiffres hex, tous les bits 32 Integer. Valeur négative représentée
# en code supplémentaire.

Sub Main()
    # NumberConversions.ToInt effectue la conversion, puis ToHex utilise le format X8. Par exemple
    # -1 donne "0xFFFFFFFF". Un texte numérique non valide provoque une erreur ; ce n'est pas un contrôle d'existence
    # serial.

    # NumberConversions.ToInt effectue la conversion, puis ToHex utilise le format X8. Par exemple -1 donne "0xFFFFFFFF". Un texte numérique non valide provoque une erreur ; ce n'est pas un test pour l'existence de serial.
    UO.Print(UO.Int2Hex(-1))
End Sub
```

**Explication des paramètres et du déroulement:**

- NumberConversions.ToInt effectue la conversion, puis ToHex utilise le format X8. Par exemple -1 donne "0xFFFFFFFF". Un texte numérique non valide provoque une erreur ; ce n'est pas un test pour l'existence de serial.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Formate Integer sous forme de chaîne hexadecimal serial.
#
# String "0xXXXXXXXX" : huit chiffres hex, tous les bits 32 Integer. Valeur négative représentée
# en code supplémentaire.

Sub Main()
    # Pour représenter un nombre, la conversion suffit ; la présence de l'objet est vérifiée UO.Exists
    # séparément.

    # Pour représenter un nombre, la conversion suffit ; la présence de l'objet est vérifiée séparément par UO.Exists.
    Dim encoded = UO.Int2Hex(255)
    UO.Print(encoded)
    UO.Print(UO.Hex2Int(encoded))
End Sub
```

**Explication des paramètres et du déroulement:**

- Pour représenter un nombre, la conversion suffit ; la présence de l'objet est vérifiée séparément par UO.Exists.

---

[ru](API-UO-Int2Hex) · [en](API-UO-Int2Hex-en) · [uk](API-UO-Int2Hex-uk) · [de](API-UO-Int2Hex-de) · [fr](API-UO-Int2Hex-fr) · [it](API-UO-Int2Hex-it) · [es](API-UO-Int2Hex-es) · [zh-tw](API-UO-Int2Hex-zh-tw) · [ja](API-UO-Int2Hex-ja) · [ko](API-UO-Int2Hex-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
