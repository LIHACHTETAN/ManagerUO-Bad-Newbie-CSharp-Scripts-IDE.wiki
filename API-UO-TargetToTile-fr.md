# UO.TargetToTile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Répond immédiatement à une cible de serveur déjà active avec les coordonnées des tuiles.

## Syntaxe exacte

```text
UO.TargetToTile(Tile:Any, X:Any, Y:Any, Z:Any) -> Unit
```

## Paramètres

- `Tile` — Carreau Graphic/type, 0..65535, pas serial. Zéro indique une cible de coordonnées sans graphiques spécifiés.
- `X` — Coordonnées mondiales X sur la carte actuelle, 0..65535. Il ne s'agit pas d'un pixel d'écran ou d'une coordonnée Gump.
- `x` — Coordonnées mondiales X sur la carte actuelle, 0..65535. Il ne s'agit pas d'un pixel d'écran ou d'une coordonnée Gump.
- `Y` — Coordonnées mondiales Y sur la carte actuelle, 0..65535.
- `y` — Coordonnées mondiales Y sur la carte actuelle, 0..65535.
- `Z` — La hauteur du point de jeu, pour le réseau target, utilisez -128..127. Il ne s'agit pas d'un sol ou d'une couche d'équipement.
- `z` — La hauteur du point de jeu, pour le réseau target, utilisez -128..127. Il ne s'agit pas d'un sol ou d'une couche d'équipement.

## Retour

Unit - Il n'y a pas de valeur de retour. Appelez sur une ligne séparée ; ne pas utiliser comme true/false, serial ou type. Les métadonnées Any pour les formulaires compatibles ne modifient pas le résultat réel Unit.

## Comportement

- Sans curseur de serveur actif, il ne fait rien et ne crée pas de réponse différée. Pour une préparation préliminaire, utilisez WaitTargetObject/WaitTargetTile/WaitTargetXYZ.
- Les viseurs locaux ClientRequest* et autres callback ne sont pas traités par cette commande.
- Une cible avec graphic=0 nécessite un réticule ; Le viseur d'objet n'accepte pas le sol.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Répond immédiatement à une cible de serveur déjà active avec les coordonnées des tuiles.

Formulaires enregistrés :
```text
UO.TargetToTile(Tile:Any, X:Any, Y:Any, Z:Any) -> Unit
```

Sans curseur de serveur actif, il ne fait rien et ne crée pas de réponse différée. Pour une préparation préliminaire, utilisez WaitTargetObject/WaitTargetTile/WaitTargetXYZ.

Fragment testé C# :
```csharp
case "targettotile":
                    bridge.TargetToTile(Arg(0), Arg(1), Arg(2), Arg(3)); return InjectionValue.Unit;
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. TargetToTile

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Les viseurs locaux ClientRequest* et autres callback ne sont pas traités par cette commande.

Fragment testé C# :
```csharp
public void TargetToTile(int type, int x, int y, int z) => Invoke(() =>
        {
            if (_world.TargetManager.IsServerTarget)
                _world.TargetManager.Target((ushort)type, (ushort)x, (ushort)y, (short)z);
        });
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `TargetToTile`.

Unit - Il n'y a pas de valeur de retour. Appelez sur une ligne séparée ; ne pas utiliser comme true/false, serial ou type. Les métadonnées Any pour les formulaires compatibles ne modifient pas le résultat réel Unit.


## Exemples

### Répondre à vue ouverte

```vb
# Répondre à vue ouverte
#
# Répond immédiatement à une cible de serveur déjà active avec les coordonnées des tuiles.
#
# Unit - Il n'y a pas de valeur de retour. Appelez sur une ligne séparée ; ne pas utiliser comme true/false,
# serial ou type. Les métadonnées Any pour les formulaires compatibles ne modifient pas le résultat réel Unit.

SUB Main()
    # Les paramètres donnent un exemple de point réel : remplacez les coordonnées et graphic par les valeurs souhaitées.
    # Rien n’est ajouté à la future file d’attente des portées.

    IF UO.TargetPresent() THEN
        UO.TargetToTile(0x0CCA, 1445, 1690, 0)
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Les paramètres donnent un exemple de point réel : remplacez les coordonnées et graphic par les valeurs souhaitées.
- Rien n’est ajouté à la future file d’attente des portées.

### Attends d'abord la vue

```vb
# Attends d'abord la vue
#
# Répond immédiatement à une cible de serveur déjà active avec les coordonnées des tuiles.
#
# Unit - Il n'y a pas de valeur de retour. Appelez sur une ligne séparée ; ne pas utiliser comme true/false,
# serial ou type. Les métadonnées Any pour les formulaires compatibles ne modifient pas le résultat réel Unit.

SUB Main()
    # 3000 — attente maximale en millisecondes ; l'action demandée par le viseur doit être effectuée
    # plus tôt.
    # La commande n'est appelée qu'après l'apparition du viseur ; l'action du jeu peut alors se terminer
    # panne de serveur.

    IF UO.WaitForTarget(3000) THEN
        UO.TargetToTile(0x0CCA, 1445, 1690, 0)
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
# Répond immédiatement à une cible de serveur déjà active avec les coordonnées des tuiles.
#
# Unit - Il n'y a pas de valeur de retour. Appelez sur une ligne séparée ; ne pas utiliser comme true/false,
# serial ou type. Les métadonnées Any pour les formulaires compatibles ne modifient pas le résultat réel Unit.

SUB Main()
    # CancelTarget ferme l'ancienne étendue et efface la file d'attente.
    # En l’absence d’un nouveau périmètre, le défi ne crée pas d’anticipation. La sortie de la file d'attente reste 0 si elle est différente
    # Le script n'y a rien changé.

    UO.CancelTarget()
    UO.TargetToTile(0x0CCA, 1445, 1690, 0)
    UO.Print('Queued: ' + STR(UO.IsWaitTargetActive()))
END SUB
```

**Explication des paramètres et du déroulement:**

- CancelTarget ferme l'ancienne étendue et efface la file d'attente.
- En l’absence d’un nouveau périmètre, le défi ne crée pas d’anticipation. La sortie de la file d'attente reste 0 sauf si un autre script l'a modifiée.

---

[ru](API-UO-TargetToTile) · [en](API-UO-TargetToTile-en) · [uk](API-UO-TargetToTile-uk) · [de](API-UO-TargetToTile-de) · [fr](API-UO-TargetToTile-fr) · [it](API-UO-TargetToTile-it) · [es](API-UO-TargetToTile-es) · [zh-tw](API-UO-TargetToTile-zh-tw) · [ja](API-UO-TargetToTile-ja) · [ko](API-UO-TargetToTile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
