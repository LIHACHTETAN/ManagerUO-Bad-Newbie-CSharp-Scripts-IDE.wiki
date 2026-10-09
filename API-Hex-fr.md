# Hex

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Formate un entier en texte hexadécimal.

## Syntaxe exacte

```text
Hex(value:Integer) -> String
```

## Paramètres

- `value` — Entier signé Int32. Les valeurs négatives sont représentées par leurs bits complémentaires à deux 32.

## Retour

String - numéros 0..9/A..F sans le préfixe 0x et sans largeur minimale fixe. Hex(0) donne "0", Hex(-1) - "FFFFFFFF". Il s'agit d'un texte, pas de graphic ni de serial lui-même.

## Comportement

- S'exécute localement et n'accède pas au serveur de jeu. La chaîne d'origine ne change pas : le résultat doit être sauvegardé ou transmis.
- Les positions et les longueurs des lignes sont comptées en unités de UTF-16. Un symbole en dehors de BMP, tel que emoji, occupe deux unités. Il ne s'agit pas du nombre d'octets UTF-8.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. Register

Formate un entier en texte hexadécimal. S'exécute localement et n'accède pas au serveur de jeu. La chaîne d'origine ne change pas : le résultat doit être sauvegardé ou transmis. Les positions et les longueurs des lignes sont comptées en unités de UTF-16. Un symbole en dehors de BMP, tel que emoji, occupe deux unités. Il ne s'agit pas du nombre d'octets UTF-8.

```csharp
            metadata.Add(new NativeSubrutineDefinition("IsNumeric", (Func<InjectionValue, int>)BasicIsNumeric));
            metadata.Add(new NativeSubrutineDefinition("Hex", (Func<int, string>)(value => value.ToString("X", CultureInfo.InvariantCulture))));
            metadata.Add(new NativeSubrutineDefinition("Sin", 1,
                values => new InjectionValue(Math.Sin(BasicDouble(values[0]))), new[] { "radians" },
                new[] { "CALCULATION -> Math.Sin(radians)",
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; fonction `Register`.

Résultat de la commande externe : String - numéros 0..9/A..F sans préfixe 0x et sans largeur minimale fixe. Hex(0) donne "0", Hex(-1) - "FFFFFFFF". Il s'agit d'un texte, pas de graphic ni de serial lui-même.


## Exemples

### Graphique type comme hex

```vb
# Graphique type comme hex
#
# Formate un entier en texte hexadécimal.
#
# String - numéros 0..9/A..F sans le préfixe 0x et sans largeur minimale fixe. Hex(0) donne "0",
# Hex(-1) - "FFFFFFFF". Il s'agit d'un texte, pas de graphic ni de serial lui-même.

SUB Main()
    # 3821 est la valeur décimale de 0x0EED.
    # Résultat attendu : chaîne EED. result stocke le résultat de l'expression ; Print ne le montre
    # que.

    # 3821 est la valeur décimale de 0x0EED.
    VAR result = Hex(3821)
    UO.Print(CStr(result))
END SUB
```

**Explication des paramètres et du déroulement:**

- 3821 est la valeur décimale de 0x0EED.
- Résultat attendu : chaîne EED. result stocke le résultat de l'expression ; Print ne le montre que.

### Ajouter un préfixe pour la sortie serial

```vb
# Ajouter un préfixe pour la sortie serial
#
# Formate un entier en texte hexadécimal.
#
# String - numéros 0..9/A..F sans le préfixe 0x et sans largeur minimale fixe. Hex(0) donne "0",
# Hex(-1) - "FFFFFFFF". Il s'agit d'un texte, pas de graphic ni de serial lui-même.

SUB Main()
    # Le préfixe est ajouté explicitement ; Le numéro enregistre tous les bits 32.
    # Résultat attendu : chaîne 0x40001234. result stocke le résultat de l'expression ; Print ne le
    # montre que.

    # Le préfixe est ajouté explicitement ; Le numéro enregistre tous les bits 32.
    VAR result = '0x' + Hex(0x40001234)
    UO.Print(CStr(result))
END SUB
```

**Explication des paramètres et du déroulement:**

- Le préfixe est ajouté explicitement ; Le numéro enregistre tous les bits 32.
- Résultat attendu : chaîne 0x40001234. result stocke le résultat de l'expression ; Print ne le montre que.

### Valeur négative signée

```vb
# Valeur négative signée
#
# Formate un entier en texte hexadécimal.
#
# String - numéros 0..9/A..F sans le préfixe 0x et sans largeur minimale fixe. Hex(0) donne "0",
# Hex(-1) - "FFFFFFFF". Il s'agit d'un texte, pas de graphic ni de serial lui-même.

SUB Main()
    # -1 est représenté par les huit chiffres hex du Int32 bicomplémentaire.
    # Résultat attendu : chaîne FFFFFFFF. result stocke le résultat de l'expression ; Print ne le
    # montre que.

    # -1 est représenté par les huit chiffres hex du Int32 bicomplémentaire.
    VAR result = Hex(-1)
    UO.Print(CStr(result))
END SUB
```

**Explication des paramètres et du déroulement:**

- -1 est représenté par les huit chiffres hex du Int32 bicomplémentaire.
- Résultat attendu : chaîne FFFFFFFF. result stocke le résultat de l'expression ; Print ne le montre que.

---

[ru](API-Hex) · [en](API-Hex-en) · [uk](API-Hex-uk) · [de](API-Hex-de) · [fr](API-Hex-fr) · [it](API-Hex-it) · [es](API-Hex-es) · [zh-tw](API-Hex-zh-tw) · [ja](API-Hex-ja) · [ko](API-Hex-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
