# UO.IsContainer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Vérifie l'indicateur Container dans le type graphique tiledata de l'élément chargé.

## Syntaxe exacte

```text
UO.IsContainer(ObjID:Any) -> Integer
```

## Paramètres

- `ObjID` — serial/ID obligatoire d'un objet spécifique : Integer, chaîne hex ou alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse ou nom AddObject. Ce n'est pas graphic/type. Le nom non spécifié est résolu en 0 ; la commande n'ouvre aucun nouveau target.

## Retour

Integer 1 - un élément connu possède l'attribut conteneur dans ses données graphic. Integer 0 - il n'existe aucun signe de ce type, l'objet est mobile, inconnu ou supprimé. Il ne s'agit pas du nombre de choses contenues dans le conteneur, ni du signe d'une décharge ouverte, ni d'une confirmation de l'accès au contenu.

Résultat logique : 1 = TRUE, 0 = FALSE. Après VAR result = commande(...), utilisez IF result = TRUE THEN ou IF result = 1 THEN ; sinon IF result = FALSE THEN ou IF result = 0 THEN. TRUE/FALSE sans guillemets. Appelez une seule fois et conservez le résultat : un nouvel appel peut répéter l’action ou lire un état modifié.

## Comportement

- Le modèle client local est lu ; Il n'y a aucune requête au serveur, pas d'attente ni de déplacement.
- Le résultat fait référence au moment de la lecture. Après WAIT ou une autre action, l'objet et ses drapeaux peuvent changer.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Vérifie l'indicateur Container dans le type graphique tiledata de l'élément chargé.

Formulaires enregistrés :
```text
UO.IsContainer(ObjID:Any) -> Integer
```

Le modèle client local est lu ; Il n'y a aucune requête au serveur, pas d'attente ni de déplacement.

Fragment testé C# :
```csharp
case "iscontainer": return new InjectionValue(bridge.IsContainer(Arg(0)));
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. IsContainer

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Le résultat fait référence au moment de la lecture. Après WAIT ou une autre action, l'objet et ses drapeaux peuvent changer.

Fragment testé C# :
```csharp
public int IsContainer(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Item)?.ItemData.IsContainer == true ? 1 : 0);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `IsContainer`.

Integer 1 - un élément connu possède l'attribut conteneur dans ses données graphic. Integer 0 - il n'existe aucun signe de ce type, l'objet est mobile, inconnu ou supprimé. Il ne s'agit pas du nombre de choses contenues dans le conteneur, ni du signe d'une décharge ouverte, ni d'une confirmation de l'accès au contenu.


## Exemples

### Vérifier le dernier article utilisé

```vb
# Vérifier le dernier article utilisé
#
# Vérifie l'indicateur Container dans le type graphique tiledata de l'élément chargé.
#
# Integer 1 - un élément connu possède l'attribut conteneur dans ses données graphic. Integer 0 —
# il n'y a pas de signe de ce type, l'objet est mobile, inconnu ou supprimé. Ce n'est pas le nombre de choses dans
# conteneur, pas de signe de goupille ouverte et pas de confirmation d'accès au contenu.

SUB Main()
    # item est le serial de l'objet lastobject, pas son type.
    # La commande lit uniquement l'attribut du conteneur et ne l'ouvre pas.

    VAR item = UO.GetSerial('lastobject')
    IF UO.IsContainer(item) THEN
        UO.Print('Known container: ' + item)
    ELSE
        UO.Print('Not a known container')
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- item est le serial de l'objet lastobject, pas son type.
- La commande lit uniquement l'attribut du conteneur et ne l'ouvre pas.

### Sélectionnez le conteneur avant de rechercher

```vb
# Sélectionnez le conteneur avant de rechercher
#
# Vérifie l'indicateur Container dans le type graphique tiledata de l'élément chargé.
#
# Integer 1 - un élément connu possède l'attribut conteneur dans ses données graphic. Integer 0 —
# il n'y a pas de signe de ce type, l'objet est mobile, inconnu ou supprimé. Ce n'est pas le nombre de choses dans
# conteneur, pas de signe de goupille ouverte et pas de confirmation d'accès au contenu.

SUB Main()
    # bag doit être sélectionné à l’avance et le contenu doit être connu du client.
    # FindType reçoit de l'or type, n'importe quel conteneur hue et serial. Un résultat vide ne prouve pas
    # que le conteneur du serveur est vide.

    VAR bag = UO.GetSerial('lasttarget')
    IF UO.IsContainer(bag) THEN
        VAR found = UO.FindType(0x0EED, -1, bag)
        UO.Print('Known gold item: ' + found)
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- bag doit être sélectionné à l’avance et le contenu doit être connu du client.
- FindType reçoit de l'or type, n'importe quel conteneur hue et serial. Un résultat vide ne prouve pas que le conteneur du serveur est vide.

### Vérifier séparément la disponibilité et la classification

```vb
# Vérifier séparément la disponibilité et la classification
#
# Vérifie l'indicateur Container dans le type graphique tiledata de l'élément chargé.
#
# Integer 1 - un élément connu possède l'attribut conteneur dans ses données graphic. Integer 0 —
# il n'y a pas de signe de ce type, l'objet est mobile, inconnu ou supprimé. Ce n'est pas le nombre de choses dans
# conteneur, pas de signe de goupille ouverte et pas de confirmation d'accès au contenu.

SUB Main()
    # Exists et IsContainer répondent à des questions différentes sur le même serial.
    # Si tiledata n'est pas adapté ou n'est pas encore disponible, la classification peut différer de celle attendue ; pas
    # utilisez-le comme chèque pour les droits sur le coffre.

    VAR bag = UO.GetSerial('backpack')
    VAR exists = UO.Exists(bag)
    VAR container = UO.IsContainer(bag)
    UO.Print('Loaded: ' + STR(exists))
    UO.Print('Container flag: ' + STR(container))
END SUB
```

**Explication des paramètres et du déroulement:**

- Exists et IsContainer répondent à des questions différentes sur le même serial.
- Si tiledata n'est pas adapté ou n'est pas encore disponible, la classification peut différer de celle attendue ; ne l'utilisez pas pour vérifier les droits de la poitrine.

---

[ru](API-UO-IsContainer) · [en](API-UO-IsContainer-en) · [uk](API-UO-IsContainer-uk) · [de](API-UO-IsContainer-de) · [fr](API-UO-IsContainer-fr) · [it](API-UO-IsContainer-it) · [es](API-UO-IsContainer-es) · [zh-tw](API-UO-IsContainer-zh-tw) · [ja](API-UO-IsContainer-ja) · [ko](API-UO-IsContainer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
