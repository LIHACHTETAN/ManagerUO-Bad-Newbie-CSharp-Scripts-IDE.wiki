# UO.IsHouse

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Vérifie l'attribut multi d'un objet chargé : une maison, un navire ou une autre structure multi-tuiles.

## Syntaxe exacte

```text
UO.IsHouse(ObjID:Any) -> Integer
```

## Paramètres

- `ObjID` — serial/ID obligatoire d'un objet spécifique : Integer, chaîne hex ou alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse ou nom AddObject. Ce n'est pas graphic/type. Le nom non spécifié est résolu en 0 ; la commande n'ouvre aucun nouveau target.

## Retour

Integer 1 est un objet avec le trait IsMulti. Integer 0 est un élément normal, mobile est un objet inconnu ou distant. Le nom ne limite pas le résultat aux maisons : un navire peut aussi donner 1. L'équipe ne rentre pas chez le propriétaire, la région ou la zone.

Résultat logique : 1 = TRUE, 0 = FALSE. Après VAR result = commande(...), utilisez IF result = TRUE THEN ou IF result = 1 THEN ; sinon IF result = FALSE THEN ou IF result = 0 THEN. TRUE/FALSE sans guillemets. Appelez une seule fois et conservez le résultat : un nouvel appel peut répéter l’action ou lire un état modifié.

## Comportement

- Le modèle client local est lu ; Il n'y a aucune requête au serveur, pas d'attente ni de déplacement.
- Le résultat fait référence au moment de la lecture. Après WAIT ou une autre action, l'objet et ses drapeaux peuvent changer.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Vérifie l'attribut multi d'un objet chargé : une maison, un navire ou une autre structure multi-tuiles.

Formulaires enregistrés :
```text
UO.IsHouse(ObjID:Any) -> Integer
```

Le modèle client local est lu ; Il n'y a aucune requête au serveur, pas d'attente ni de déplacement.

Fragment testé C# :
```csharp
case "ishouse": return new InjectionValue(bridge.IsHouse(Arg(0)));
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. IsHouse

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Le résultat fait référence au moment de la lecture. Après WAIT ou une autre action, l'objet et ses drapeaux peuvent changer.

Fragment testé C# :
```csharp
public int IsHouse(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Item)?.IsMulti == true ? 1 : 0);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `IsHouse`.

Integer 1 est un objet avec le trait IsMulti. Integer 0 est un élément normal, mobile est un objet inconnu ou distant. Le nom ne limite pas le résultat aux maisons : un navire peut aussi donner 1. L'équipe ne rentre pas chez le propriétaire, la région ou la zone.


## Exemples

### Vérifiez le design sélectionné

```vb
# Vérifiez le design sélectionné
#
# Vérifie l'attribut multi d'un objet chargé : maison, navire ou autre multi-tuile
# dessins.
#
# Integer 1 est un objet avec le trait IsMulti. Integer 0 - élément commun, mobile, inconnu ou
# objet distant. Le nom ne limite pas le résultat aux maisons : un navire peut aussi donner 1.
# L'équipe ne rentre pas chez le propriétaire, la région ou la zone.

SUB Main()
    # target doit contenir serial de l'objet multi, et non graphic d'un mur séparé.
    # 1 signifie classe multi ; Cela ne prouve pas que la structure soit un immeuble résidentiel.

    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsHouse(target) THEN
        UO.Print('Loaded multi structure')
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- target doit contenir serial de l'objet multi, et non graphic d'un mur séparé.
- 1 signifie classe multi ; Cela ne prouve pas que la structure soit un immeuble résidentiel.

### Séparez multi d’un article régulier

```vb
# Séparez multi d’un article régulier
#
# Vérifie l'attribut multi d'un objet chargé : maison, navire ou autre multi-tuile
# dessins.
#
# Integer 1 est un objet avec le trait IsMulti. Integer 0 - élément commun, mobile, inconnu ou
# objet distant. Le nom ne limite pas le résultat aux maisons : un navire peut aussi donner 1.
# L'équipe ne rentre pas chez le propriétaire, la région ou la zone.

SUB Main()
    # Tout d'abord, la présence est vérifiée, puis mobile est exclu.
    # Un zéro sans Exists pourrait signifier aucun objet, plutôt qu'un objet ordinaire.

    VAR target = UO.GetSerial('lasttarget')
    IF UO.Exists(target) THEN
        IF UO.IsNpc(target) = 0 THEN
            IF UO.IsHouse(target) THEN
                UO.Print('Multi')
            ELSE
                UO.Print('Ordinary item')
            END IF
        END IF
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Tout d'abord, la présence est vérifiée, puis mobile est exclu.
- Un zéro sans Exists pourrait signifier aucun objet, plutôt qu'un objet ordinaire.

### Ne confondez pas la position du personnage avec l'objet maison

```vb
# Ne confondez pas la position du personnage avec l'objet maison
#
# Vérifie l'attribut multi d'un objet chargé : maison, navire ou autre multi-tuile
# dessins.
#
# Integer 1 est un objet avec le trait IsMulti. Integer 0 - élément commun, mobile, inconnu ou
# objet distant. Le nom ne limite pas le résultat aux maisons : un navire peut aussi donner 1.
# L'équipe ne rentre pas chez le propriétaire, la région ou la zone.

SUB Main()
    # self - mobile, donc le premier résultat est égal à 0 même à l'intérieur de la maison.
    # Pour tester une conception, passez son propre serial ; l'équipe ne cherche pas de maison aux alentours
    # personnage.

    VAR selfIsMulti = UO.IsHouse('self')
    VAR selectedIsMulti = UO.IsHouse('lasttarget')
    UO.Print('Self: ' + STR(selfIsMulti))
    UO.Print('Selected object: ' + STR(selectedIsMulti))
END SUB
```

**Explication des paramètres et du déroulement:**

- self - mobile, donc le premier résultat est égal à 0 même à l'intérieur de la maison.
- Pour tester une conception, passez son propre serial ; l'équipe ne cherche pas une maison autour du personnage.

---

[ru](API-UO-IsHouse) · [en](API-UO-IsHouse-en) · [uk](API-UO-IsHouse-uk) · [de](API-UO-IsHouse-de) · [fr](API-UO-IsHouse-fr) · [it](API-UO-IsHouse-it) · [es](API-UO-IsHouse-es) · [zh-tw](API-UO-IsHouse-zh-tw) · [ja](API-UO-IsHouse-ja) · [ko](API-UO-IsHouse-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
