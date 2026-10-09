# UO.ClientRequestObjectTarget

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Ouvre un réticule local pour sélectionner manuellement un élément ou un personnage.

## Syntaxe exacte

```text
UO.ClientRequestObjectTarget() -> Unit
```

## Paramètres

Aucun paramètre.

## Retour

Unit - Il n'y a pas de valeur de retour. Appelez sur une ligne séparée ; ne pas utiliser comme true/false, serial ou type. Les métadonnées Any pour les formulaires compatibles ne modifient pas le résultat réel Unit.

## Comportement

- Le résultat précédent de ce runtime est réinitialisé. La commande revient immédiatement, sans attendre un clic.
- Le résultat est lu via ClientTargetResponse après WaitForClientTargetResponse ou ClientTargetResponsePresent.
- L'arrêt d'une procédure en cours supprime la portée qui lui appartient dans la trame la plus proche. Si une autre requête a déjà remplacé le curseur, son annulation n'est pas affectée.
- Un réticule de l’interface client ne peut pas être utilisé simultanément pour deux sélections manuelles indépendantes. Ne démarrez pas une nouvelle demande tant que la précédente n'a pas été traitée.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. ExecuteClientApiCompatibility

Ouvre un réticule local pour sélectionner manuellement un élément ou un personnage. A ce stade, les `RequestClientTarget` sont appelés. Le résultat précédent de ce runtime est réinitialisé. La commande revient immédiatement, sans attendre un clic. Le résultat est lu via ClientTargetResponse après WaitForClientTargetResponse ou ClientTargetResponsePresent. L'arrêt d'une procédure en cours supprime la portée qui lui appartient dans la trame la plus proche. Si une autre requête a déjà remplacé le curseur, son annulation n'est pas affectée. Un réticule de l’interface client ne peut pas être utilisé simultanément pour deux sélections manuelles indépendantes. Ne démarrez pas une nouvelle demande tant que la précédente n'a pas été traitée.

```csharp
case "clientrequestobjecttarget": bridge.RequestClientTarget(false); return InjectionValue.Unit;
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. RequestClientTarget

La méthode `RequestClientTarget` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source. A ce stade, les `ReleaseObjectSelection` sont appelés.

```csharp
public void RequestClientTarget(bool tileTarget)
        {
            int request = Interlocked.Increment(ref _clientTargetRequest);
            _clientTargetResponsePresent = false;
            _clientTargetResponse = Array.Empty<int>();
            Invoke(() =>
            {
                _clientTargetCancellation.Unregister();
                Action<GameObject> callback = target =>
                {
                    if (request != Volatile.Read(ref _clientTargetRequest))
                        return;
                    _clientTargetCancellation.Unregister();
                    if (target == null || (!tileTarget && !(target is Entity)))
                        _clientTargetResponse = Array.Empty<int>();
                    else
                    {
                        int serial = target is Entity entity ? (int)entity.Serial : 0;
                        _clientTargetResponse = new[] { serial, (int)target.Graphic, target.X, target.Y, target.Z };
                    }
                    _clientTargetResponsePresent = true;
                };
                _world.TargetManager.SetTargeting(callback, 0, TargetType.Neutral);
                // Cancellation may run on a worker thread. Queue ownership-checked
                // cleanup without waiting for the game thread or clearing a newer cursor.
                _clientTargetCancellation = _cancellationToken.Register(
                    () => _manager.ReleaseObjectSelection(callback));
            });
        }
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `RequestClientTarget`.

Résultat de la commande externe : Unit - aucune valeur de retour. Appelez sur une ligne séparée ; ne pas utiliser comme true/false, serial ou type. Les métadonnées Any pour les formulaires compatibles ne modifient pas le résultat réel Unit.


## Exemples

### Sélectionnez un élément ou un personnage

```vb
# Sélectionnez un élément ou un personnage
#
# Ouvre un réticule local pour sélectionner manuellement un élément ou un personnage.
#
# Unit - Il n'y a pas de valeur de retour. Appelez sur une ligne séparée ; ne pas utiliser comme
# true/false, serial ou type. Les métadonnées Any pour les formulaires compatibles ne modifient
# pas le résultat réel Unit.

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
# Ouvre un réticule local pour sélectionner manuellement un élément ou un personnage.
#
# Unit - Il n'y a pas de valeur de retour. Appelez sur une ligne séparée ; ne pas utiliser comme
# true/false, serial ou type. Les métadonnées Any pour les formulaires compatibles ne modifient
# pas le résultat réel Unit.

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
# Ouvre un réticule local pour sélectionner manuellement un élément ou un personnage.
#
# Unit - Il n'y a pas de valeur de retour. Appelez sur une ligne séparée ; ne pas utiliser comme
# true/false, serial ou type. Les métadonnées Any pour les formulaires compatibles ne modifient
# pas le résultat réel Unit.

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

[ru](API-UO-ClientRequestObjectTarget) · [en](API-UO-ClientRequestObjectTarget-en) · [uk](API-UO-ClientRequestObjectTarget-uk) · [de](API-UO-ClientRequestObjectTarget-de) · [fr](API-UO-ClientRequestObjectTarget-fr) · [it](API-UO-ClientRequestObjectTarget-it) · [es](API-UO-ClientRequestObjectTarget-es) · [zh-tw](API-UO-ClientRequestObjectTarget-zh-tw) · [ja](API-UO-ClientRequestObjectTarget-ja) · [ko](API-UO-ClientRequestObjectTarget-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
