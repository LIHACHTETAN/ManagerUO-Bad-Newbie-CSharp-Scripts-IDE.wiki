# UO.IsObjectExists

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Vérifie la présence d'un objet non supprimé dans le monde local du client.

## Syntaxe exacte

```text
UO.IsObjectExists(ObjID:Any) -> Integer
```

## Paramètres

- `id` — serial/ID obligatoire d'un objet spécifique : Integer, chaîne hex ou alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse ou nom AddObject. Ce n'est pas graphic/type. Le nom non spécifié est résolu en 0 ; la commande n'ouvre aucun nouveau target.
- `ObjID` — serial/ID obligatoire d'un objet spécifique : Integer, chaîne hex ou alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse ou nom AddObject. Ce n'est pas graphic/type. Le nom non spécifié est résolu en 0 ; la commande n'ouvre aucun nouveau target.

## Retour

Integer 1 - serial se résout désormais en un élément chargé ou mobile. Integer 0 - l'objet est inconnu du client, supprimé ou l'alias n'est pas défini. Il ne s'agit pas d'une réponse du serveur sur l'existence d'un objet : un élément en dehors de la zone visible peut exister sur le serveur et donner ici 0.

Résultat logique : 1 = TRUE, 0 = FALSE. Après VAR result = commande(...), utilisez IF result = TRUE THEN ou IF result = 1 THEN ; sinon IF result = FALSE THEN ou IF result = 0 THEN. TRUE/FALSE sans guillemets. Appelez une seule fois et conservez le résultat : un nouvel appel peut répéter l’action ou lire un état modifié.

## Comportement

- Le modèle client local est lu ; Il n'y a aucune requête au serveur, pas d'attente ni de déplacement.
- Le résultat fait référence au moment de la lecture. Après WAIT ou une autre action, l'objet et ses drapeaux peuvent changer.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Vérifie la présence d'un objet non supprimé dans le monde local du client.

Formulaires enregistrés :
```text
UO.IsObjectExists(ObjID:Any) -> Integer
```

Le modèle client local est lu ; Il n'y a aucune requête au serveur, pas d'attente ni de déplacement.

Fragment testé C# :
```csharp
case "isobjectexists": return new InjectionValue(bridge.Exists(Arg(0)));
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. Exists

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Le résultat fait référence au moment de la lecture. Après WAIT ou une autre action, l'objet et ses drapeaux peuvent changer.

Fragment testé C# :
```csharp
public int Exists(int id) => Invoke(() => _world.Get((uint)id) != null ? 1 : 0);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `Exists`.

Integer 1 - serial se résout désormais en un élément chargé ou mobile. Integer 0 - l'objet est inconnu du client, supprimé ou l'alias n'est pas défini. Il ne s'agit pas d'une réponse du serveur sur l'existence d'un objet : un élément en dehors de la zone visible peut exister sur le serveur et donner ici 0.


## Exemples

### Vérifiez si un sac à dos est disponible

```vb
# Vérifiez si un sac à dos est disponible
#
# Vérifie la présence d'un objet non supprimé dans le monde local du client.
#
# Integer 1 - serial se résout désormais en un élément chargé ou mobile. Integer 0 - objet
# inconnu du client, supprimé ou alias non installé. Ceci n'est pas une réponse du serveur concernant l'existence
# object : un objet en dehors de la zone visible peut exister sur le serveur et donner ici 0.

SUB Main()
    # L'argument backpack est un alias pour le sac à dos serial de votre propre personnage.
    # 1 ne signifie pas que le contenu du sac à dos a déjà été entièrement reçu ou qu'il a été ouvert.

    VAR present = UO.IsObjectExists('backpack')
    IF present THEN
        UO.Print('Backpack is loaded')
    ELSE
        UO.Print('Backpack is unavailable')
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- L'argument backpack est un alias pour le sac à dos serial de votre propre personnage.
- 1 ne signifie pas que le contenu du sac à dos a déjà été entièrement reçu ou qu'il a été ouvert.

### Revérifiez le serial enregistré

```vb
# Revérifiez le serial enregistré
#
# Vérifie la présence d'un objet non supprimé dans le monde local du client.
#
# Integer 1 - serial se résout désormais en un élément chargé ou mobile. Integer 0 - objet
# inconnu du client, supprimé ou alias non installé. Ceci n'est pas une réponse du serveur concernant l'existence
# object : un objet en dehors de la zone visible peut exister sur le serveur et donner ici 0.

SUB Main()
    # target stocke le serial spécifique. La nouvelle valeur lasttarget ne la remplacera pas.
    # Après une pause de 500 ms, l'objet peut devenir hors de visibilité, le contrôle est donc effectué à nouveau.

    VAR target = UO.GetSerial('lasttarget')
    WAIT(500)
    IF UO.IsObjectExists(target) THEN
        UO.Print(UO.GetName(target))
    ELSE
        UO.Print('Saved target is no longer loaded')
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- target stocke le serial spécifique. La nouvelle valeur lasttarget ne la remplacera pas.
- Après une pause de 500 ms, l'objet peut devenir hors de visibilité, le contrôle est donc effectué à nouveau.

### Distinguer le formatage ID de la présence d'un objet

```vb
# Distinguer le formatage ID de la présence d'un objet
#
# Vérifie la présence d'un objet non supprimé dans le monde local du client.
#
# Integer 1 - serial se résout désormais en un élément chargé ou mobile. Integer 0 - objet
# inconnu du client, supprimé ou alias non installé. Ceci n'est pas une réponse du serveur concernant l'existence
# object : un objet en dehors de la zone visible peut exister sur le serveur et donner ici 0.

SUB Main()
    # GetSerial formate le nombre 1073746484 en 0x40001234 même s'il n'y a aucun objet.
    # Seule la vérification suivante rapporte la présence de ce serial dans le monde local actuel.

    VAR serial = UO.GetSerial('1073746484')
    UO.Print('Serial: ' + serial)
    VAR present = UO.IsObjectExists(serial)
    UO.Print('Present 1/0: ' + STR(present))
END SUB
```

**Explication des paramètres et du déroulement:**

- GetSerial formate le nombre 1073746484 en 0x40001234 même s'il n'y a aucun objet.
- Seule la vérification suivante rapporte la présence de ce serial dans le monde local actuel.

---

[ru](API-UO-IsObjectExists) · [en](API-UO-IsObjectExists-en) · [uk](API-UO-IsObjectExists-uk) · [de](API-UO-IsObjectExists-de) · [fr](API-UO-IsObjectExists-fr) · [it](API-UO-IsObjectExists-it) · [es](API-UO-IsObjectExists-es) · [zh-tw](API-UO-IsObjectExists-zh-tw) · [ja](API-UO-IsObjectExists-ja) · [ko](API-UO-IsObjectExists-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
