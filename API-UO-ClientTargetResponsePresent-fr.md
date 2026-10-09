# UO.ClientTargetResponsePresent

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Vérifie si une réponse a été reçue à la dernière demande de sélection locale.

## Syntaxe exacte

```text
UO.ClientTargetResponsePresent() -> Any
```

## Paramètres

Aucun paramètre.

## Retour

Integer 1 - callback a déjà répondu, y compris l'annulation ; 0 - la nouvelle sélection n'est pas encore terminée. La valeur 1 ne garantit pas l'existence de l'objet : en cas d'annulation, ClientTargetResponse renvoie un Array vide.

Résultat logique : 1 = TRUE, 0 = FALSE. Après VAR result = commande(...), utilisez IF result = TRUE THEN ou IF result = 1 THEN ; sinon IF result = FALSE THEN ou IF result = 0 THEN. TRUE/FALSE sans guillemets. Appelez une seule fois et conservez le résultat : un nouvel appel peut répéter l’action ou lire un état modifié.

## Comportement

- Ne signifie pas la présence d'un viseur de serveur et ne décrit pas la file d'attente WaitTarget.
- La lecture du résultat n’efface pas cet indicateur ; il est réinitialisé par le prochain ClientRequest*.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. ExecuteClientApiCompatibility

Vérifie si une réponse a été reçue à la dernière demande de sélection locale. A ce stade, les `ClientTargetResponsePresent` sont appelés. Ne signifie pas la présence d'un viseur de serveur et ne décrit pas la file d'attente WaitTarget. La lecture du résultat n’efface pas cet indicateur ; il est réinitialisé par le prochain ClientRequest*.

```csharp
case "clienttargetresponsepresent": return new InjectionValue(bridge.ClientTargetResponsePresent());
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. ClientTargetResponsePresent

La méthode `ClientTargetResponsePresent` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public int ClientTargetResponsePresent() => _clientTargetResponsePresent ? 1 : 0;
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `ClientTargetResponsePresent`.

Résultat de la commande externe : Integer 1 - callback a déjà répondu, y compris annulation ; 0 - la nouvelle sélection n'est pas encore terminée. La valeur 1 ne garantit pas l'existence de l'objet : en cas d'annulation, ClientTargetResponse renvoie un Array vide.


## Exemples

### Sélectionnez un élément ou un personnage

```vb
# Sélectionnez un élément ou un personnage
#
# Vérifie si une réponse a été reçue à la dernière demande de sélection locale.
#
# Integer 1 - callback a déjà répondu, y compris l'annulation ; 0 - la nouvelle sélection n'est
# pas encore terminée. La valeur 1 ne garantit pas l'existence de l'objet : en cas d'annulation,
# ClientTargetResponse renvoie un Array vide.
#
# Résultat logique : 1 = TRUE, 0 = FALSE. Après VAR result = commande(...), utilisez IF result =
# TRUE THEN ou IF result = 1 THEN ; sinon IF result = FALSE THEN ou IF result = 0 THEN.
# TRUE/FALSE sans guillemets. Appelez une seule fois et conservez le résultat : un nouvel appel
# peut répéter l’action ou lire un état modifié.

SUB Main()
    # 5000 : cliquez sur le délai d'attente en millisecondes. La nouvelle requête réinitialise le
    # résultat précédent.
    # Un tableau de cinq champs indique l'objet sélectionné. result[0] - serial, pas type.

    # 5000 : cliquez sur le délai d'attente en millisecondes. La nouvelle requête réinitialise le résultat précédent.
    UO.ClientRequestObjectTarget()
    IF UO.WaitForClientTargetResponse(5000) THEN
        VAR result = UO.ClientTargetResponse()
        IF GetArrayLength(result) = 5 THEN
            UO.Print('Serial: ' + UO.Int2Hex(result[0]))
        ELSE
            UO.Print('Selection cancelled')
        END IF
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- 5000 : cliquez sur le délai d'attente en millisecondes. La nouvelle requête réinitialise le résultat précédent.
- Un tableau de cinq champs indique l'objet sélectionné. result[0] - serial, pas type.

### Lire les coordonnées de la tuile sélectionnée

```vb
# Lire les coordonnées de la tuile sélectionnée
#
# Vérifie si une réponse a été reçue à la dernière demande de sélection locale.
#
# Integer 1 - callback a déjà répondu, y compris l'annulation ; 0 - la nouvelle sélection n'est
# pas encore terminée. La valeur 1 ne garantit pas l'existence de l'objet : en cas d'annulation,
# ClientTargetResponse renvoie un Array vide.
#
# Résultat logique : 1 = TRUE, 0 = FALSE. Après VAR result = commande(...), utilisez IF result =
# TRUE THEN ou IF result = 1 THEN ; sinon IF result = FALSE THEN ou IF result = 0 THEN.
# TRUE/FALSE sans guillemets. Appelez une seule fois et conservez le résultat : un nouvel appel
# peut répéter l’action ou lire un état modifié.

SUB Main()
    # result[1] - graphic, result[2]/[3]/[4] - X/Y/Z. La tuile monde serial result[0] est égale à 0.
    # Le type, les coordonnées et serial sont des champs distincts. Il n'y a pas d'index de couche
    # statique dans ce tableau.

    # result[1] - graphic, result[2]/[3]/[4] - X/Y/Z. La tuile monde serial result[0] est égale à 0.
    UO.ClientRequestTileTarget()
    IF UO.WaitForClientTargetResponse(5000) THEN
        VAR result = UO.ClientTargetResponse()
        IF GetArrayLength(result) = 5 THEN
            UO.Print('Type: ' + UO.Int2Hex(result[1]))
            UO.Print(STR(result[2]) + ',' + STR(result[3]) + ',' + STR(result[4]))
        END IF
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- result[1] - graphic, result[2]/[3]/[4] - X/Y/Z. La tuile monde serial result[0] est égale à 0.
- Le type, les coordonnées et serial sont des champs distincts. Il n'y a pas d'index de couche statique dans ce tableau.

### Annuler est une réponse, mais pas un objet

```vb
# Annuler est une réponse, mais pas un objet
#
# Vérifie si une réponse a été reçue à la dernière demande de sélection locale.
#
# Integer 1 - callback a déjà répondu, y compris l'annulation ; 0 - la nouvelle sélection n'est
# pas encore terminée. La valeur 1 ne garantit pas l'existence de l'objet : en cas d'annulation,
# ClientTargetResponse renvoie un Array vide.
#
# Résultat logique : 1 = TRUE, 0 = FALSE. Après VAR result = commande(...), utilisez IF result =
# TRUE THEN ou IF result = 1 THEN ; sinon IF result = FALSE THEN ou IF result = 0 THEN.
# TRUE/FALSE sans guillemets. Appelez une seule fois et conservez le résultat : un nouvel appel
# peut répéter l’action ou lire un état modifié.

SUB Main()
    # CancelTarget annule la sélection locale ; callback renvoie un résultat vide.
    # ClientTargetResponsePresent donne 1, mais la longueur du tableau est 0. N'accédez pas à
    # result[0] sans vérifier la longueur.

    # CancelTarget annule la sélection locale ; callback renvoie un résultat vide.
    UO.ClientRequestObjectTarget()
    UO.CancelTarget()
    IF UO.ClientTargetResponsePresent() THEN
        VAR result = UO.ClientTargetResponse()
        UO.Print('Fields: ' + STR(GetArrayLength(result)))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- CancelTarget annule la sélection locale ; callback renvoie un résultat vide.
- ClientTargetResponsePresent donne 1, mais la longueur du tableau est 0. N'accédez pas à result[0] sans vérifier la longueur.

---

[ru](API-UO-ClientTargetResponsePresent) · [en](API-UO-ClientTargetResponsePresent-en) · [uk](API-UO-ClientTargetResponsePresent-uk) · [de](API-UO-ClientTargetResponsePresent-de) · [fr](API-UO-ClientTargetResponsePresent-fr) · [it](API-UO-ClientTargetResponsePresent-it) · [es](API-UO-ClientTargetResponsePresent-es) · [zh-tw](API-UO-ClientTargetResponsePresent-zh-tw) · [ja](API-UO-ClientTargetResponsePresent-ja) · [ko](API-UO-ClientTargetResponsePresent-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
