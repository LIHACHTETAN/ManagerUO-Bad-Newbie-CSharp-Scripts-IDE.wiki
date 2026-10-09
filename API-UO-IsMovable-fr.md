# UO.IsMovable

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Vérifie les signes locaux de portabilité d'un article connu selon les règles de sélection Classic UO.

## Syntaxe exacte

```text
UO.IsMovable(ObjID:Any) -> Integer
```

## Paramètres

- `ObjID` — serial/ID obligatoire d'un objet spécifique : Integer, chaîne hex ou alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse ou nom AddObject. Ce n'est pas graphic/type. Le nom non spécifié est résolu en 0 ; la commande n'ouvre aucun nouveau target.

## Retour

Integer 1 - L'article n'a pas été supprimé, n'est pas multi et n'est pas bloqué par la règle locale de poids/Movable pour les articles au sol. Integer 0 - mobile, multi, élément inconnu/supprimé ou élément bloqué au sol. 1 ne garantit pas le succès de Drag/MoveItem : la plage, l'accès, l'état du curseur et la décision finale du serveur sont vérifiés séparément.

Résultat logique : 1 = TRUE, 0 = FALSE. Après VAR result = commande(...), utilisez IF result = TRUE THEN ou IF result = 1 THEN ; sinon IF result = FALSE THEN ou IF result = 0 THEN. TRUE/FALSE sans guillemets. Appelez une seule fois et conservez le résultat : un nouvel appel peut répéter l’action ou lire un état modifié.

## Comportement

- Le modèle client local est lu ; Il n'y a aucune requête au serveur, pas d'attente ni de déplacement.
- Le résultat fait référence au moment de la lecture. Après WAIT ou une autre action, l'objet et ses drapeaux peuvent changer.
- Au sol, un objet est considéré comme verrouillé lorsque son poids record tiledata est supérieur à 90 et que le flag serveur Movable est manquant. Les poids 90 et inférieurs ne nécessitent pas ce drapeau.
- A l’intérieur d’un conteneur, la règle du blocage d’un objet au sol ne s’applique pas. Le poids de tiledata est ici un attribut de service, et non GetQuantity et non le poids actuel du personnage.
- D'autres documents client peuvent avoir des descriptions de poids différentes. La règle actuelle GameActions.PickUp de ce client est décrite ici.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Vérifie les signes locaux de portabilité d'un article connu selon les règles de sélection Classic UO.

Formulaires enregistrés :
```text
UO.IsMovable(ObjID:Any) -> Integer
```

Le modèle client local est lu ; Il n'y a aucune requête au serveur, pas d'attente ni de déplacement.

Fragment testé C# :
```csharp
case "ismovable": return new InjectionValue(bridge.IsMovable(Arg(0)));
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. IsMovable

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Le résultat fait référence au moment de la lecture. Après WAIT ou une autre action, l'objet et ses drapeaux peuvent changer.

Fragment testé C# :
```csharp
public int IsMovable(int id) => Invoke(() =>
            _world.Items.Get(unchecked((uint)id)) is Item item
            && !item.IsDestroyed && !item.IsMulti
            && (!item.OnGround || !item.IsLocked) ? 1 : 0);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `IsMovable`.

Integer 1 - L'article n'a pas été supprimé, n'est pas multi et n'est pas bloqué par la règle locale de poids/Movable pour les articles au sol. Integer 0 - mobile, multi, élément inconnu/supprimé ou élément bloqué au sol. 1 ne garantit pas le succès de Drag/MoveItem : la plage, l'accès, l'état du curseur et la décision finale du serveur sont vérifiés séparément.


## Exemples

### Vérifiez le dernier élément sans le déplacer

```vb
# Vérifiez le dernier élément sans le déplacer
#
# Vérifie les signes locaux de portabilité d'un article connu selon les règles de sélection Classic UO.
#
# Integer 1 - l'article n'est pas supprimé, ni multi et n'est pas bloqué par la règle de poids locale/Movable pour
# objets au sol. Integer 0 - mobile, multi, élément inconnu/supprimé ou
# objet bloqué au sol. 1 ne garantit pas le succès des Drag/MoveItem : portée, accès,
# l'état du curseur et la décision finale du serveur sont vérifiés séparément.

SUB Main()
    # item - serial du dernier élément utilisé. Le nombre movable n'est pas sa quantité.
    # L'exemple ne récupère rien et n'envoie rien au serveur.

    VAR item = UO.GetSerial('lastobject')
    VAR movable = UO.IsMovable(item)
    UO.Print('Locally movable 1/0: ' + STR(movable))
END SUB
```

**Explication des paramètres et du déroulement:**

- item - serial du dernier élément utilisé. Le nombre movable n'est pas sa quantité.
- L'exemple ne récupère rien et n'envoie rien au serveur.

### Estimez séparément le signe et la distance

```vb
# Estimez séparément le signe et la distance
#
# Vérifie les signes locaux de portabilité d'un article connu selon les règles de sélection Classic UO.
#
# Integer 1 - l'article n'est pas supprimé, ni multi et n'est pas bloqué par la règle de poids locale/Movable pour
# objets au sol. Integer 0 - mobile, multi, élément inconnu/supprimé ou
# objet bloqué au sol. 1 ne garantit pas le succès des Drag/MoveItem : portée, accès,
# l'état du curseur et la décision finale du serveur sont vérifiés séparément.

SUB Main()
    # Pour un article au sol, GetDistance indique la portée connue du client.
    # Même avec movable=1, l'objet est peut-être trop éloigné. Un résultat positif n'est pas
    # autorisation du serveur à transférer.

    VAR item = UO.GetSerial('lasttarget')
    IF UO.Exists(item) THEN
        VAR movable = UO.IsMovable(item)
        VAR distance = UO.GetDistance(item)
        UO.Print('Movable: ' + STR(movable))
        UO.Print('Distance: ' + STR(distance))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Pour un article au sol, GetDistance indique la portée connue du client.
- Même avec movable=1, l'objet est peut-être trop éloigné. Un résultat positif n'indique pas l'autorisation du serveur de transférer.

### Vérifiez toute la pile trouvée

```vb
# Vérifiez toute la pile trouvée
#
# Vérifie les signes locaux de portabilité d'un article connu selon les règles de sélection Classic UO.
#
# Integer 1 - l'article n'est pas supprimé, ni multi et n'est pas bloqué par la règle de poids locale/Movable pour
# objets au sol. Integer 0 - mobile, multi, élément inconnu/supprimé ou
# objet bloqué au sol. 1 ne garantit pas le succès des Drag/MoveItem : portée, accès,
# l'état du curseur et la décision finale du serveur sont vérifiés séparément.

SUB Main()
    # FindType sélectionne un or serial de n'importe quelle couleur dans le sac à dos.
    # IsMovable vérifie l'intégralité de l'élément. GetQuantity lit séparément le nombre de un ; résultat
    # IsMovable ne remplace pas ce compteur.

    VAR item = UO.FindType(0x0EED, -1, 'backpack')
    IF item <> '' THEN
        IF UO.IsMovable(item) THEN
            VAR units = UO.GetQuantity(item)
            UO.Print('Selected stack units: ' + STR(units))
        END IF
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- FindType sélectionne un or serial de n'importe quelle couleur dans le sac à dos.
- IsMovable vérifie l'intégralité de l'élément. GetQuantity lit séparément le nombre de un ; le résultat IsMovable ne remplace pas ce compteur.

---

[ru](API-UO-IsMovable) · [en](API-UO-IsMovable-en) · [uk](API-UO-IsMovable-uk) · [de](API-UO-IsMovable-de) · [fr](API-UO-IsMovable-fr) · [it](API-UO-IsMovable-it) · [es](API-UO-IsMovable-es) · [zh-tw](API-UO-IsMovable-zh-tw) · [ja](API-UO-IsMovable-ja) · [ko](API-UO-IsMovable-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
