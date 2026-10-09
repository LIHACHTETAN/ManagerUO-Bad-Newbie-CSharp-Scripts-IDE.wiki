# UO.TargetToObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Répond immédiatement à une cible de serveur déjà active serial.

## Syntaxe exacte

```text
UO.TargetToObject(ObjID:Any) -> Unit
```

## Paramètres

- `ObjID` — Serial/ID d'un élément ou d'un caractère, d'un nombre ou d'une chaîne hex/décimale, self/backpack/lasttarget/lastobject ou du nom enregistré AddObject. Ce n'est pas type. Avant d'agir sur un objet nommé, vérifiez Exists ; un alias non résolu donne serial 0.

## Retour

Unit - Il n'y a pas de valeur de retour. Appelez sur une ligne séparée ; ne pas utiliser comme true/false, serial ou type. Les métadonnées Any pour les formulaires compatibles ne modifient pas le résultat réel Unit.

## Comportement

- Sans curseur de serveur actif, il ne fait rien et ne crée pas de réponse différée. Pour une préparation préliminaire, utilisez WaitTargetObject/WaitTargetTile/WaitTargetXYZ.
- Les viseurs locaux ClientRequest* et autres callback ne sont pas traités par cette commande.
- Le serveur détermine si la cible est valide. Pour serial non en mémoire, ID est envoyé avec zéro champ graphique/coordonnée.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Répond immédiatement à une cible de serveur déjà active serial.

Formulaires enregistrés :
```text
UO.TargetToObject(ObjID:Any) -> Unit
```

Sans curseur de serveur actif, il ne fait rien et ne crée pas de réponse différée. Pour une préparation préliminaire, utilisez WaitTargetObject/WaitTargetTile/WaitTargetXYZ.

Fragment testé C# :
```csharp
case "targettoobject": bridge.TargetToObject(Arg(0)); return InjectionValue.Unit;
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. TargetToObject

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Les viseurs locaux ClientRequest* et autres callback ne sont pas traités par cette commande.

Fragment testé C# :
```csharp
public void TargetToObject(int id) => Invoke(() => _world.TargetManager.TargetServerObject(unchecked((uint)id)));
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `TargetToObject`.

Unit - Il n'y a pas de valeur de retour. Appelez sur une ligne séparée ; ne pas utiliser comme true/false, serial ou type. Les métadonnées Any pour les formulaires compatibles ne modifient pas le résultat réel Unit.


## Exemples

### Répondre à vue ouverte

```vb
# Répondre à vue ouverte
#
# Répond immédiatement à une cible de serveur déjà active serial.
#
# Unit - Il n'y a pas de valeur de retour. Appelez sur une ligne séparée ; ne pas utiliser comme true/false,
# serial ou type. Les métadonnées Any pour les formulaires compatibles ne modifient pas le résultat réel Unit.

SUB Main()
    # Les paramètres définissent le personnage lui-même.
    # Rien n’est ajouté à la future file d’attente des portées.

    IF UO.TargetPresent() THEN
        UO.TargetToObject('self')
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Les paramètres définissent le personnage lui-même.
- Rien n’est ajouté à la future file d’attente des portées.

### Attends d'abord la vue

```vb
# Attends d'abord la vue
#
# Répond immédiatement à une cible de serveur déjà active serial.
#
# Unit - Il n'y a pas de valeur de retour. Appelez sur une ligne séparée ; ne pas utiliser comme true/false,
# serial ou type. Les métadonnées Any pour les formulaires compatibles ne modifient pas le résultat réel Unit.

SUB Main()
    # 3000 — attente maximale en millisecondes ; l'action demandée par le viseur doit être effectuée
    # plus tôt.
    # La commande n'est appelée qu'après l'apparition du viseur ; l'action du jeu peut alors se terminer
    # panne de serveur.

    IF UO.WaitForTarget(3000) THEN
        UO.TargetToObject('self')
    ELSE
        UO.Print('Target timeout')
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- 3000 — attente maximale en millisecondes ; L'action qui a demandé la vue doit être effectuée préalablement.
- La commande n'est appelée qu'après l'apparition du viseur ; l'action du jeu peut alors se terminer par une panne du serveur.

### Vérifiez s'il y a une réponse différée

```vb
# Vérifiez s'il y a une réponse différée
#
# Répond immédiatement à une cible de serveur déjà active serial.
#
# Unit - Il n'y a pas de valeur de retour. Appelez sur une ligne séparée ; ne pas utiliser comme true/false,
# serial ou type. Les métadonnées Any pour les formulaires compatibles ne modifient pas le résultat réel Unit.

SUB Main()
    # CancelTarget ferme l'ancienne étendue et efface la file d'attente.
    # En l’absence d’un nouveau périmètre, le défi ne crée pas d’anticipation. La sortie de la file d'attente reste 0 si elle est différente
    # Le script n'y a rien changé.

    UO.CancelTarget()
    UO.TargetToObject('self')
    UO.Print('Queued: ' + STR(UO.IsWaitTargetActive()))
END SUB
```

**Explication des paramètres et du déroulement:**

- CancelTarget ferme l'ancienne étendue et efface la file d'attente.
- En l’absence d’un nouveau périmètre, le défi ne crée pas d’anticipation. La sortie de la file d'attente reste 0 sauf si un autre script l'a modifiée.

---

[ru](API-UO-TargetToObject) · [en](API-UO-TargetToObject-en) · [uk](API-UO-TargetToObject-uk) · [de](API-UO-TargetToObject-de) · [fr](API-UO-TargetToObject-fr) · [it](API-UO-TargetToObject-it) · [es](API-UO-TargetToObject-es) · [zh-tw](API-UO-TargetToObject-zh-tw) · [ja](API-UO-TargetToObject-ja) · [ko](API-UO-TargetToObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
