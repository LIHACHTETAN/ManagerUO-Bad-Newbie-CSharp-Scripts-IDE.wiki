# UO.Inj2EUO

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Code le numéro de bit 32 serial avec les lettres A..Z pour EasyUO.

## Syntaxe exacte

```text
UO.Inj2EUO(serialValue:Any) -> String
```

## Paramètres

- `serialValue` — Numérotez via NumberConversions.ToInt, puis unsigned uint, en préservant les bits. Pour un alias, obtenez d’abord GetSerial/Hex2Int.

## Retour

String - chiffres de base réguliers 26 avec A=0..Z=25. Zéro donne "A". Ce n'est pas hex ou un nom d'objet.

## Comportement

- L'algorithme insère la lettre A + value % 26 à gauche et divise uint par 26 jusqu'à zéro. Il s'agit de la propre conversion du projet, et non du numéro de colonne Excel A1.
- EUO2Inj effectue la conversion inverse en chaîne hex. L'encodage ne crée pas d'objet et ne le demande pas au client.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. Inj2EUO

Code le numéro de bit 32 serial avec les lettres A..Z pour EasyUO.

L'algorithme insère la lettre A + value % 26 à gauche et divise uint par 26 jusqu'à zéro. Il s'agit de la propre conversion du projet, et non du numéro de colonne Excel A1.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `Inj2EUO`.

#### 2. EUO2Inj

L'algorithme insère la lettre A + value % 26 à gauche et divise uint par 26 jusqu'à zéro. Il s'agit de la propre conversion du projet, et non du numéro de colonne Excel A1.

String - chiffres de base réguliers 26 avec A=0..Z=25. Zéro donne "A". Ce n'est pas hex ou un nom d'objet.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `EUO2Inj`.

EUO2Inj effectue la conversion inverse en chaîne hex. L'encodage ne crée pas d'objet et ne le demande pas au client.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Code le numéro de bit 32 serial avec les lettres A..Z pour EasyUO.
#
# String - chiffres de base réguliers 26 avec A=0..Z=25. Zéro donne "A". Ce n'est pas hex ou un nom d'objet.

Sub Main()
    # Code le numéro de bit 32 serial avec les lettres A..Z pour EasyUO.

    # Code le numéro de bit 32 serial avec les lettres A..Z pour EasyUO.
    UO.Print(UO.Inj2EUO(0))
End Sub
```

**Explication des paramètres et du déroulement:**

- Code le numéro de bit 32 serial avec les lettres A..Z pour EasyUO.

### Option explicite

```vb
# Option explicite
#
# Code le numéro de bit 32 serial avec les lettres A..Z pour EasyUO.
#
# String - chiffres de base réguliers 26 avec A=0..Z=25. Zéro donne "A". Ce n'est pas hex ou un nom d'objet.

Sub Main()
    # L'algorithme insère la lettre A + value % 26 à gauche et divise uint par 26 jusqu'à zéro. C'est le vôtre
    # conversion de projet, pas le numéro de colonne Excel A1.

    # L'algorithme insère la lettre A + value % 26 à gauche et divise uint par 26 jusqu'à zéro. Il s'agit de la propre conversion du projet, et non du numéro de colonne Excel A1.
    UO.Print(UO.Inj2EUO(26))
    UO.Print(UO.Inj2EUO(25))
End Sub
```

**Explication des paramètres et du déroulement:**

- L'algorithme insère la lettre A + value % 26 à gauche et divise uint par 26 jusqu'à zéro. Il s'agit de la propre conversion du projet, et non du numéro de colonne Excel A1.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Code le numéro de bit 32 serial avec les lettres A..Z pour EasyUO.
#
# String - chiffres de base réguliers 26 avec A=0..Z=25. Zéro donne "A". Ce n'est pas hex ou un nom d'objet.

Sub Main()
    # EUO2Inj effectue la conversion inverse en chaîne hex. Le codage ne crée pas d'objet et ne
    # le demande au client.

    # EUO2Inj effectue la conversion inverse en chaîne hex. L'encodage ne crée pas d'objet et ne le demande pas au client.
    Dim value = UO.Hex2Int("0x40001234")
    Dim encoded = UO.Inj2EUO(value)
    UO.Print(encoded)
    UO.Print(UO.EUO2Inj(encoded))
End Sub
```

**Explication des paramètres et du déroulement:**

- EUO2Inj effectue la conversion inverse en chaîne hex. L'encodage ne crée pas d'objet et ne le demande pas au client.

---

[ru](API-UO-Inj2EUO) · [en](API-UO-Inj2EUO-en) · [uk](API-UO-Inj2EUO-uk) · [de](API-UO-Inj2EUO-de) · [fr](API-UO-Inj2EUO-fr) · [it](API-UO-Inj2EUO-it) · [es](API-UO-Inj2EUO-es) · [zh-tw](API-UO-Inj2EUO-zh-tw) · [ja](API-UO-Inj2EUO-ja) · [ko](API-UO-Inj2EUO-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
