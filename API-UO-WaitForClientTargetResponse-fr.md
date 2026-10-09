# UO.WaitForClientTargetResponse

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Attend la fin de la sélection locale ClientRequestObjectTarget/ClientRequestTileTarget.

## Syntaxe exacte

```text
UO.WaitForClientTargetResponse(MaxWaitTimeMS:Any) -> Any
```

## Paramètres

- `MaxWaitTimeMS` — Temps maximum en millisecondes. 0 et les valeurs négatives donnent un contrôle, sans attendre indéfiniment.

## Retour

Integer 1 - une réponse a déjà été reçue, y compris une annulation ; 0 : le délai d'attente a expiré. Pour 1, vérifiez toujours la longueur de ClientTargetResponse. Avec 0, le curseur lui-même ne se ferme pas automatiquement.

Résultat logique : 1 = TRUE, 0 = FALSE. Après VAR result = commande(...), utilisez IF result = TRUE THEN ou IF result = 1 THEN ; sinon IF result = FALSE THEN ou IF result = 0 THEN. TRUE/FALSE sans guillemets. Appelez une seule fois et conservez le résultat : un nouvel appel peut répéter l’action ou lire un état modifié.

## Comportement

- L'attente se produit dans le thread de script à des intervalles allant jusqu'à 25 ms et est interrompue par l'arrêt du script.
- Sans le ClientRequest* précédent, une nouvelle sélection ne démarre pas.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Attend la fin de la sélection locale ClientRequestObjectTarget/ClientRequestTileTarget.

Formulaires enregistrés :
```text
UO.WaitForClientTargetResponse(MaxWaitTimeMS:Any) -> Any
```

L'attente se produit dans le thread de script à des intervalles allant jusqu'à 25 ms et est interrompue par l'arrêt du script.

Fragment testé C# :
```csharp
case "waitforclienttargetresponse": return new InjectionValue(bridge.WaitForClientTargetResponse(Arg(0)));
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. WaitForClientTargetResponse

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Sans le ClientRequest* précédent, une nouvelle sélection ne démarre pas.

Fragment testé C# :
```csharp
public int WaitForClientTargetResponse(int maxWaitMs)
        {
            DateTime deadline = DateTime.UtcNow.AddMilliseconds(Math.Max(0, maxWaitMs));
            do
            {
                if (_clientTargetResponsePresent) return 1;
                if (DateTime.UtcNow >= deadline) return 0;
                Wait(Math.Min(25, Math.Max(1, maxWaitMs)));
            } while (true);
        }
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `WaitForClientTargetResponse`.

Integer 1 - une réponse a déjà été reçue, y compris une annulation ; 0 : le délai d'attente a expiré. Pour 1, vérifiez toujours la longueur de ClientTargetResponse. Avec 0, le curseur lui-même ne se ferme pas automatiquement.


## Exemples

### Sélectionnez un élément ou un personnage

```vb
# Sélectionnez un élément ou un personnage
#
# Attend la fin de la sélection locale ClientRequestObjectTarget/ClientRequestTileTarget.
#
# Integer 1 - une réponse a déjà été reçue, y compris une annulation ; 0 : le délai d'attente a expiré. Avec 1 c'est pareil
# vérifiez la longueur ClientTargetResponse. Avec 0, le curseur lui-même ne se ferme pas automatiquement.

SUB Main()
    # 5000 : cliquez sur le délai d'attente en millisecondes. La nouvelle requête réinitialise le résultat précédent.
    # Un tableau de cinq champs indique l'objet sélectionné. result[0] - serial, pas type.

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
# Attend la fin de la sélection locale ClientRequestObjectTarget/ClientRequestTileTarget.
#
# Integer 1 - une réponse a déjà été reçue, y compris une annulation ; 0 : le délai d'attente a expiré. Avec 1 c'est pareil
# vérifiez la longueur ClientTargetResponse. Avec 0, le curseur lui-même ne se ferme pas automatiquement.

SUB Main()
    # result[1] - graphic, result[2]/[3]/[4] - X/Y/Z. La tuile monde serial result[0] est égale à 0.
    # Le type, les coordonnées et serial sont des champs distincts. Il n'y a pas d'index de couche statique dans ce tableau.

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
# Attend la fin de la sélection locale ClientRequestObjectTarget/ClientRequestTileTarget.
#
# Integer 1 - une réponse a déjà été reçue, y compris une annulation ; 0 : le délai d'attente a expiré. Avec 1 c'est pareil
# vérifiez la longueur ClientTargetResponse. Avec 0, le curseur lui-même ne se ferme pas automatiquement.

SUB Main()
    # CancelTarget annule la sélection locale ; callback renvoie un résultat vide.
    # ClientTargetResponsePresent donne 1, mais la longueur du tableau est 0. N'accédez pas à result[0] sans
    # contrôles de longueur.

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

[ru](API-UO-WaitForClientTargetResponse) · [en](API-UO-WaitForClientTargetResponse-en) · [uk](API-UO-WaitForClientTargetResponse-uk) · [de](API-UO-WaitForClientTargetResponse-de) · [fr](API-UO-WaitForClientTargetResponse-fr) · [it](API-UO-WaitForClientTargetResponse-it) · [es](API-UO-WaitForClientTargetResponse-es) · [zh-tw](API-UO-WaitForClientTargetResponse-zh-tw) · [ja](API-UO-WaitForClientTargetResponse-ja) · [ko](API-UO-WaitForClientTargetResponse-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
