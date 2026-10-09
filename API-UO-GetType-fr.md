# UO.GetType

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit le graphic numérique d'un élément ou le body d'un caractère.

## Syntaxe exacte

```text
UO.GetType(ObjID:Any) -> Any
```

## Paramètres

- `ObjID` — Obligatoire Objet de jeu serial/ID ou alias de chaîne "self", "backpack", "lasttarget" ou nom AddObject. Ce n'est pas graphic/type ou un nom comme Basic. Pour vous lire, transmettez explicitement "self" ; Il n’y a pas de forme sans arguments.

## Retour

Integer - graphic/type d'un objet ou body d'un personnage, par exemple 0x0EED (3821) pour l'or. La valeur 0 est renvoyée si l'objet n'est pas trouvé. GetType ne renvoie pas serial ni le texte "0x…" ; la forme de chaîne est donnée par GetGraphic.

## Comportement

- La commande lit les données locales du client. Il n'envoie pas target et ne modifie pas l'objet sur le serveur.
- Le nombre 0 peut être une valeur de données valide. Vérifiez l'absence d'un objet par Exists(serial), et pas seulement par la valeur de sa propriété.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Lit le graphic numérique d'un élément ou le body d'un caractère.

Formulaires enregistrés :
```text
UO.GetType(ObjID:Any) -> Any
```

La commande lit les données locales du client. Il n'envoie pas target et ne modifie pas l'objet sur le serveur.

Fragment testé C# :
```csharp
case "gettype": return new InjectionValue(bridge.GetGraphics(Arg(0)));
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. GetGraphics

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Le nombre 0 peut être une valeur de données valide. Vérifiez l'absence d'un objet par Exists(serial), et pas seulement par la valeur de sa propriété.

Fragment testé C# :
```csharp
public int GetGraphics(int id) => WithEntity(id, e => e.Graphic);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetGraphics`.

Integer - graphic/type d'un objet ou body d'un personnage, par exemple 0x0EED (3821) pour l'or. La valeur 0 est renvoyée si l'objet n'est pas trouvé. GetType ne renvoie pas serial ni le texte "0x…" ; la forme de chaîne est donnée par GetGraphic.


## Exemples

### Comparez le type numérique avec une constante

```vb
# Comparez le type numérique avec une constante
#
# Lit le graphic numérique d'un élément ou le body d'un caractère.
#
# Integer - graphic/type d'un objet ou body d'un personnage, par exemple 0x0EED (3821) pour l'or.
# La valeur 0 est renvoyée si l'objet n'est pas trouvé. GetType ne renvoie pas serial ni le texte "0x…" ;
# la forme de chaîne est donnée par GetGraphic.

SUB Main()
    # ObjID="lastobject" - alias d'un objet spécifique.
    # 0x0EED est le numéro de graphic ; la comparaison ne recherche pas un objet avec un tel serial.

    VAR graphic = UO.GetType('lastobject')
    IF graphic = 0x0EED THEN
        UO.Print('Gold graphic')
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- ObjID="lastobject" - alias d'un objet spécifique.
- 0x0EED est le numéro de graphic ; la comparaison ne recherche pas un objet avec un tel serial.

### Obtenez type votre propre sac à dos

```vb
# Obtenez type votre propre sac à dos
#
# Lit le graphic numérique d'un élément ou le body d'un caractère.
#
# Integer - graphic/type d'un objet ou body d'un personnage, par exemple 0x0EED (3821) pour l'or.
# La valeur 0 est renvoyée si l'objet n'est pas trouvé. GetType ne renvoie pas serial ni le texte "0x…" ;
# la forme de chaîne est donnée par GetGraphic.

SUB Main()
    # ObjID="backpack" - sac à dos actuel.
    # CStr formate le numéro renvoyé pour la sortie.

    VAR graphic = UO.GetType('backpack')
    UO.Print('Backpack type: ' + CStr(graphic))
END SUB
```

**Explication des paramètres et du déroulement:**

- ObjID="backpack" - sac à dos actuel.
- CStr formate le numéro renvoyé pour la sortie.

### Vérifiez l'existence de l'objet avant de lire type

```vb
# Vérifiez l'existence de l'objet avant de lire type
#
# Lit le graphic numérique d'un élément ou le body d'un caractère.
#
# Integer - graphic/type d'un objet ou body d'un personnage, par exemple 0x0EED (3821) pour l'or.
# La valeur 0 est renvoyée si l'objet n'est pas trouvé. GetType ne renvoie pas serial ni le texte "0x…" ;
# la forme de chaîne est donnée par GetGraphic.

SUB Main()
    # La chaîne vide FindType est vérifiée avant Exists.
    # Exists renvoie le booléen 1/0 ; GetType renvoie le nombre graphic.

    VAR item = UO.FindType(0x0EED, -1, 'backpack')
    IF item <> '' THEN
        IF UO.Exists(item) THEN
            UO.Print('Type: ' + CStr(UO.GetType(item)))
        END IF
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- La chaîne vide FindType est vérifiée avant Exists.
- Exists renvoie le booléen 1/0 ; GetType renvoie le nombre graphic.

---

[ru](API-UO-GetType) · [en](API-UO-GetType-en) · [uk](API-UO-GetType-uk) · [de](API-UO-GetType-de) · [fr](API-UO-GetType-fr) · [it](API-UO-GetType-it) · [es](API-UO-GetType-es) · [zh-tw](API-UO-GetType-zh-tw) · [ja](API-UO-GetType-ja) · [ko](API-UO-GetType-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
