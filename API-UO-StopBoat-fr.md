# UO.StopBoat

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Demande au bateau de s'arrêter.

## Syntaxe exacte

```text
UO.StopBoat() -> Unit
```

## Paramètres

Aucun paramètre.

## Retour

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- StopBoat appelle BoatMovingManager.MoveRequest avec la direction Player.Direction (ou North sans Player) et speed=0. La requête ne renvoie pas la position serveur du bateau.
- Dans les exemples, WAIT spécifie uniquement une pause de script ; la fin de la pause ne prouve pas que le serveur a complété la requête.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Demande au bateau de s'arrêter.

StopBoat appelle BoatMovingManager.MoveRequest avec la direction Player.Direction (ou North sans Player) et speed=0. La requête ne renvoie pas la position serveur du bateau.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. StopBoat

StopBoat appelle BoatMovingManager.MoveRequest avec la direction Player.Direction (ou North sans Player) et speed=0. La requête ne renvoie pas la position serveur du bateau.

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `StopBoat`.

Dans les exemples, WAIT spécifie uniquement une pause de script ; la fin de la pause ne prouve pas que le serveur a complété la requête.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Demande au bateau de s'arrêter.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Demande au bateau de s'arrêter.

    # Demande au bateau de s'arrêter.
    UO.StopBoat()
End Sub
```

**Explication des paramètres et du déroulement:**

- Demande au bateau de s'arrêter.

### Option explicite

```vb
# Option explicite
#
# Demande au bateau de s'arrêter.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # StopBoat appelle BoatMovingManager.MoveRequest avec la direction Player.Direction (ou North sans
    # Player) et speed=0. La requête ne renvoie pas la position serveur du bateau.

    # StopBoat appelle BoatMovingManager.MoveRequest avec la direction Player.Direction (ou North sans Player) et speed=0. La requête ne renvoie pas la position serveur du bateau.
    If UO.IsOnline() Then
        UO.StopBoat()
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- StopBoat appelle BoatMovingManager.MoveRequest avec la direction Player.Direction (ou North sans Player) et speed=0. La requête ne renvoie pas la position serveur du bateau.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Demande au bateau de s'arrêter.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Dans les exemples, WAIT spécifie uniquement une pause de script ; la fin de la pause ne prouve pas que la demande a été complétée
    # serveur.

    # Dans les exemples, WAIT spécifie uniquement une pause de script ; la fin de la pause ne prouve pas que le serveur a complété la requête.
    UO.StopBoat()
    UO.Wait(250)
    UO.Print(UO.GetX())
End Sub
```

**Explication des paramètres et du déroulement:**

- Dans les exemples, WAIT spécifie uniquement une pause de script ; la fin de la pause ne prouve pas que le serveur a complété la requête.

---

[ru](API-UO-StopBoat) · [en](API-UO-StopBoat-en) · [uk](API-UO-StopBoat-uk) · [de](API-UO-StopBoat-de) · [fr](API-UO-StopBoat-fr) · [it](API-UO-StopBoat-it) · [es](API-UO-StopBoat-es) · [zh-tw](API-UO-StopBoat-zh-tw) · [ja](API-UO-StopBoat-ja) · [ko](API-UO-StopBoat-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
