# UO.ClientTargetResponse

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Copie le résultat du dernier ClientRequest* local dans un tableau.

## Syntaxe exacte

```text
UO.ClientTargetResponse() -> Any
```

## Paramètres

Aucun paramètre.

## Retour

Array sur cinq Integer : [0]=objet serial (0 près du sol/statique), [1]=graphic/type, [2]=X, [3]=Y, [4]=Z. Un tableau vide est renvoyé avant la sélection, après avoir été réinitialisé par une nouvelle requête, ou lors d'une annulation ou d'une sélection inappropriée. hue, map, l'index de couche statique et l'attribut land/static sont manquants. Ce n'est pas un objet avec des champs nommés.

## Comportement

- La lecture ne consomme pas le résultat : il peut être relu. Le nouveau ClientRequest* le remplace.
- Vérifiez toujours GetArrayLength(result)=5 avant d'accéder aux index.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. ExecuteClientApiCompatibility

Copie le résultat du dernier ClientRequest* local dans un tableau. A ce stade, les `ClientTargetResponse` sont appelés. La lecture ne consomme pas le résultat : il peut être relu. Le nouveau ClientRequest* le remplace. Vérifiez toujours GetArrayLength(result)=5 avant d'accéder aux index.

```csharp
case "clienttargetresponse":
                    return new InjectionValue(bridge.ClientTargetResponse().Select(value => new InjectionValue(value)).ToArray());
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. ClientTargetResponse

La méthode `ClientTargetResponse` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public int[] ClientTargetResponse() => _clientTargetResponse.ToArray();
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `ClientTargetResponse`.

Résultat de la commande externe : Array sur cinq Integer : [0]=objet serial (0 proche du sol/statique), [1]=graphic/type, [2]=X, [3]=Y, [4]=Z. Un tableau vide est renvoyé avant la sélection, après avoir été réinitialisé par une nouvelle requête, ou lors d'une annulation ou d'une sélection inappropriée. hue, map, l'index de couche statique et l'attribut land/static sont manquants. Ce n'est pas un objet avec des champs nommés.


## Exemples

### Sélectionnez un élément ou un personnage

```vb
# Sélectionnez un élément ou un personnage
#
# Copie le résultat du dernier ClientRequest* local dans un tableau.
#
# Array sur cinq Integer : [0]=objet serial (0 près du sol/statique), [1]=graphic/type, [2]=X,
# [3]=Y, [4]=Z. Un tableau vide est renvoyé avant la sélection, après avoir été réinitialisé par
# une nouvelle requête, ou lors d'une annulation ou d'une sélection inappropriée. hue, map,
# l'index de couche statique et l'attribut land/static sont manquants. Ce n'est pas un objet
# avec des champs nommés.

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
# Copie le résultat du dernier ClientRequest* local dans un tableau.
#
# Array sur cinq Integer : [0]=objet serial (0 près du sol/statique), [1]=graphic/type, [2]=X,
# [3]=Y, [4]=Z. Un tableau vide est renvoyé avant la sélection, après avoir été réinitialisé par
# une nouvelle requête, ou lors d'une annulation ou d'une sélection inappropriée. hue, map,
# l'index de couche statique et l'attribut land/static sont manquants. Ce n'est pas un objet
# avec des champs nommés.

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
# Copie le résultat du dernier ClientRequest* local dans un tableau.
#
# Array sur cinq Integer : [0]=objet serial (0 près du sol/statique), [1]=graphic/type, [2]=X,
# [3]=Y, [4]=Z. Un tableau vide est renvoyé avant la sélection, après avoir été réinitialisé par
# une nouvelle requête, ou lors d'une annulation ou d'une sélection inappropriée. hue, map,
# l'index de couche statique et l'attribut land/static sont manquants. Ce n'est pas un objet
# avec des champs nommés.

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

[ru](API-UO-ClientTargetResponse) · [en](API-UO-ClientTargetResponse-en) · [uk](API-UO-ClientTargetResponse-uk) · [de](API-UO-ClientTargetResponse-de) · [fr](API-UO-ClientTargetResponse-fr) · [it](API-UO-ClientTargetResponse-it) · [es](API-UO-ClientTargetResponse-es) · [zh-tw](API-UO-ClientTargetResponse-zh-tw) · [ja](API-UO-ClientTargetResponse-ja) · [ko](API-UO-ClientTargetResponse-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
