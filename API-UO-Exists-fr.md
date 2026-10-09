# UO.Exists

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Vérifie la présence d'un objet non supprimé dans le monde local du client.

## Syntaxe exacte

```text
UO.Exists(id:Integer) -> Integer
UO.Exists(id:String) -> Integer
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

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. Exists

Vérifie la présence d'un objet non supprimé dans le monde local du client. Le modèle client local est lu ; Il n'y a aucune requête au serveur, pas d'attente ni de déplacement. Le résultat fait référence au moment de la lecture. Après WAIT ou une autre action, l'objet et ses drapeaux peuvent changer.

```csharp
public int Exists(string id) => Exists(GetObject(id));
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `Exists`.

#### 2. Exists

La méthode `Exists` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source. A ce stade, les `Exists` sont appelés.

```csharp
public int Exists(int id) => bridge.Exists(id);
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `Exists`.

#### 3. Exists

La méthode `Exists` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source. A ce stade, les `Get` sont appelés.

```csharp
public int Exists(int id) => Invoke(() => _world.Get((uint)id) != null ? 1 : 0);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `Exists`.

Résumé de la commande externe : Integer 1 - serial est désormais résolu en élément chargé ou mobile. Integer 0 - l'objet est inconnu du client, supprimé ou l'alias n'est pas défini. Il ne s'agit pas d'une réponse du serveur sur l'existence d'un objet : un élément en dehors de la zone visible peut exister sur le serveur et donner ici 0.


## Exemples

### Vérifiez si un sac à dos est disponible

```vb
# Vérifiez si un sac à dos est disponible
#
# Vérifie la présence d'un objet non supprimé dans le monde local du client.
#
# Integer 1 - serial se résout désormais en un élément chargé ou mobile. Integer 0 - l'objet est
# inconnu du client, supprimé ou l'alias n'est pas défini. Il ne s'agit pas d'une réponse du
# serveur sur l'existence d'un objet : un élément en dehors de la zone visible peut exister sur
# le serveur et donner ici 0.
#
# Résultat logique : 1 = TRUE, 0 = FALSE. Après VAR result = commande(...), utilisez IF result =
# TRUE THEN ou IF result = 1 THEN ; sinon IF result = FALSE THEN ou IF result = 0 THEN.
# TRUE/FALSE sans guillemets. Appelez une seule fois et conservez le résultat : un nouvel appel
# peut répéter l’action ou lire un état modifié.

SUB Main()
    # L'argument backpack est un alias pour le sac à dos serial de votre propre personnage.
    # 1 ne signifie pas que le contenu du sac à dos a déjà été entièrement reçu ou qu'il a été
    # ouvert.

    # L'argument backpack est un alias pour le sac à dos serial de votre propre personnage.
    VAR present = UO.Exists('backpack')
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
# Integer 1 - serial se résout désormais en un élément chargé ou mobile. Integer 0 - l'objet est
# inconnu du client, supprimé ou l'alias n'est pas défini. Il ne s'agit pas d'une réponse du
# serveur sur l'existence d'un objet : un élément en dehors de la zone visible peut exister sur
# le serveur et donner ici 0.
#
# Résultat logique : 1 = TRUE, 0 = FALSE. Après VAR result = commande(...), utilisez IF result =
# TRUE THEN ou IF result = 1 THEN ; sinon IF result = FALSE THEN ou IF result = 0 THEN.
# TRUE/FALSE sans guillemets. Appelez une seule fois et conservez le résultat : un nouvel appel
# peut répéter l’action ou lire un état modifié.

SUB Main()
    # target stocke le serial spécifique. La nouvelle valeur lasttarget ne la remplacera pas.
    # Après une pause de 500 ms, l'objet peut devenir hors de visibilité, le contrôle est donc
    # effectué à nouveau.

    # target stocke le serial spécifique. La nouvelle valeur lasttarget ne la remplacera pas.
    VAR target = UO.GetSerial('lasttarget')
    WAIT(500)
    IF UO.Exists(target) THEN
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
# Integer 1 - serial se résout désormais en un élément chargé ou mobile. Integer 0 - l'objet est
# inconnu du client, supprimé ou l'alias n'est pas défini. Il ne s'agit pas d'une réponse du
# serveur sur l'existence d'un objet : un élément en dehors de la zone visible peut exister sur
# le serveur et donner ici 0.
#
# Résultat logique : 1 = TRUE, 0 = FALSE. Après VAR result = commande(...), utilisez IF result =
# TRUE THEN ou IF result = 1 THEN ; sinon IF result = FALSE THEN ou IF result = 0 THEN.
# TRUE/FALSE sans guillemets. Appelez une seule fois et conservez le résultat : un nouvel appel
# peut répéter l’action ou lire un état modifié.

SUB Main()
    # GetSerial formate le nombre 1073746484 en 0x40001234 même s'il n'y a aucun objet.
    # Seule la vérification suivante rapporte la présence de ce serial dans le monde local actuel.

    # GetSerial formate le nombre 1073746484 en 0x40001234 même s'il n'y a aucun objet.
    VAR serial = UO.GetSerial('1073746484')
    UO.Print('Serial: ' + serial)
    VAR present = UO.Exists(serial)
    UO.Print('Present 1/0: ' + STR(present))
END SUB
```

**Explication des paramètres et du déroulement:**

- GetSerial formate le nombre 1073746484 en 0x40001234 même s'il n'y a aucun objet.
- Seule la vérification suivante rapporte la présence de ce serial dans le monde local actuel.

---

[ru](API-UO-Exists) · [en](API-UO-Exists-en) · [uk](API-UO-Exists-uk) · [de](API-UO-Exists-de) · [fr](API-UO-Exists-fr) · [it](API-UO-Exists-it) · [es](API-UO-Exists-es) · [zh-tw](API-UO-Exists-zh-tw) · [ja](API-UO-Exists-ja) · [ko](API-UO-Exists-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
